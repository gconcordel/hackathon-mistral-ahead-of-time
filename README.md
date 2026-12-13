# 6 Hours Ahead

**See an SSH attack coming 6 hours before it peaks, and let a human decide how to stop it.**

Built in one day at the Mistral AI x ClickHouse hackathon (Paris, December 5, 2026).
Codename in the code and the console: *Ahead of Time*.

![Demo: an attack is injected, the forecast flags it, the agents work the case, a human approves the block](docs/demo.gif)

[Full demo video (77 s)](docs/demo.mp4) · [Pitch deck (PDF)](docs/pitch.pdf)

## The problem

Security teams react to attacks once they are already hammering the server, and drown in alerts while doing it: a
typical SOC gets about 3,800 alerts a day and leaves 62% of them uninvestigated
([Vectra, 2024](https://www.vectra.ai/about/news/research-reveals-growing-distrust-for-threat-detection-tools-as-soc-teams-struggle-to-identify-real-attacks)).

## What it does

It forecasts where each attack campaign is heading, alerts only when the forecast crosses the threshold, and hands
the on-call engineer a response that is ready to approve.

![Architecture: ClickHouse, Timestral, four Mistral agents, Langfuse and the human analyst](docs/architecture.png)

1. **Data (ClickHouse).** 655,000 real SSH log lines ([Loghub OpenSSH](https://github.com/logpai/loghub)) are
   loaded and parsed in SQL into one hourly series of failed logins per attacking /24 network: 147 networks,
   in about 10 seconds.
2. **Forecast (Timestral).** [Timestral-28M](https://github.com/mistralai/timestral), Mistral's time-series
   foundation model, forecasts the next 6 hours of every series, zero-shot, on a laptop CPU.
3. **Agents (Mistral Large).** When a network heads past the threshold, an orchestrator calls a data agent and a
   forecast agent through function calling and proposes one action: block, rate limit or monitor. A critic agent
   can only make it softer. A drafter writes the ticket; the firewall rule itself comes from code.
4. **Guardrails.** A network with successful logins is never proposed for a block, and nothing is executed without
   a human click.
5. **Observability (Langfuse).** One incident is one trace: each Mistral call, its tokens, its cost, the critic's
   change and the human's decision.

| Recommendation, ready to approve | The forecast behind it |
| --- | --- |
| ![Recommendation](docs/recommendation.png) | ![Forecast](docs/forecast.png) |

## Results

Backtest on a held-out week the model never saw (Timestral-28M, 147 networks, 6 hours ahead, threshold 100):

| Alert rule | False-alarm episodes | Escalating campaigns caught |
| --- | --- | --- |
| Persistence ("last hour x 6", the usual baseline) | 104 | 14 / 19 |
| **Timestral median over the threshold** | **16 (-85%)** | **12 / 19** |

85% fewer pages for the on-call, at the cost of 2 campaigns that the baseline catches and this rule misses.

When it fires, it is right about 9 times out of 10 (174 escalations caught, 16 false alarms).
Honest limits: the threshold was chosen on that same week, so a fresh period is needed for a clean estimate, and
on raw hourly accuracy Timestral ties persistence (MAE 5.10 vs 4.83). Details in [soc/README.md](soc/README.md).

## Run it without any API key

Local ClickHouse plus rule-based agents (`MISTRAL_MOCK=1`, shown as "mock" in the console). Requires
[uv](https://docs.astral.sh/uv/getting-started/installation/) and [ClickHouse](https://clickhouse.com/docs/install)
(`brew install clickhouse` on macOS).

```bash
git clone https://github.com/gconcordel/hackathon-mistral-ahead-of-time.git
cd hackathon-mistral-ahead-of-time
uv venv --python 3.12 && source .venv/bin/activate
uv pip install torch --index-url https://download.pytorch.org/whl/cpu
uv pip install -r requirements.txt

# in another terminal: a local ClickHouse server, in UTC
TZ=UTC clickhouse server -- --listen_host=127.0.0.1 --timezone=UTC

cat > .env <<'EOF'
CLICKHOUSE_HOST=127.0.0.1
CLICKHOUSE_PORT=8123
CLICKHOUSE_SECURE=0
CLICKHOUSE_USER=default
CLICKHOUSE_PASSWORD=
MISTRAL_MOCK=1
EOF

python -m soc.ingest      # download the log, parse it in SQL, build the hourly series (~10 s)
python -m soc.backtest    # held-out backtest + live forecast (~2 min on CPU)
python -m soc.serve       # console on http://localhost:8501
```

In the console, **Simulate attack** injects a ramping attack, then **Start** in *Live loop* runs the agents on it.
`python -m soc.simulate --reset` removes it.

With real Mistral agents and Langfuse traces: copy `.env.example` to `.env` and fill in `MISTRAL_API_KEY`,
`LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY` (never commit `.env`).

## Repository map

| Path | What |
| --- | --- |
| `soc/` | The product, built on the day: ingest, forecast and backtest, attack simulator, agents, live loop, console |
| `soc/agents/` | Orchestrator, critic and drafter, the live loop and the replay harness |
| `hack/`, `checks/`, `scripts/` | Generic building blocks prepared before the event (load a series into ClickHouse, forecast, backtest, trace an agent) |
| `data/dataset/` | A doubled SSH dataset with three more held-out weeks, for future evaluations |

## At the hackathon

| | | |
| --- | --- | --- |
| ![Mistral AI opening talk](docs/hackathon-1.jpg) | ![The venue](docs/hackathon-2.jpg) | ![Teams at work](docs/hackathon-4.jpg) |
| ![Coffee break](docs/hackathon-3.jpg) | ![Pitch](docs/hackathon-5.jpg) | |

## Team

- [Stephan Lagerwaard](https://github.com/stephlow)
- [Julien Nicolas](https://github.com/nicolaj0) (original repository: [nicolaj0/ahead-of-time-hack](https://github.com/nicolaj0/ahead-of-time-hack))
- [Gabriel Concordel](https://github.com/gconcordel)

Thanks to Mistral AI, ClickHouse and Langfuse.

## License

MIT, see [LICENSE](LICENSE).
