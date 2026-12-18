# Joakim Arvidsson

**Senior Data Engineer · Applied ML & AI evaluation · Brisbane, Australia**

[Portfolio](https://joakimarvidsson.github.io/) · [Research and interactive demos](https://joakimarvidsson.github.io/research/) · [Contact](https://joakimarvidsson.github.io/contact/)

I built [Franchise Loan Stats](https://franchiseloanstats.com/) to help buyers compare historical SBA loan outcomes. I also tested three coding tools on 36 data pipeline tasks. **Five repairs passed visible examples but failed additional checks.** [Read the 324-trial study](https://joakimarvidsson.github.io/pipelinebench/cross-provider/).

## Featured projects

### [PipelineBench](https://github.com/joakimarvidsson/pipelinebench) · AI evaluation

I ran Claude Code, Codex and Cursor three times per task. Only visible failures triggered a retry. [See what the retry policy missed](https://github.com/joakimarvidsson/joakimarvidsson/blob/main/writing/repair-tests.md) · [Download the data](https://joakimarvidsson.github.io/pipelinebench/cross-provider/results.csv)

In a [separate multi-file study](https://joakimarvidsson.github.io/pipelinebench/incidents/), 35 of 36 Codex sessions passed on the first try. [See how a retry fixed a stale label](https://github.com/joakimarvidsson/pipelinebench/blob/main/docs/incident-pilot.md).

### [OpenLakehouse](https://github.com/joakimarvidsson/OpenLakehouse) · Self-hosted data platform

I’m building a workspace for SQL, pipelines and machine learning on Apache Iceberg, with Apache Polaris managing the catalog. The [market-data pipeline](https://github.com/joakimarvidsson/OpenLakehouse/blob/main/domains/markets/src/openlakehouse_markets/pipeline.py) quarantines invalid rows, deduplicates synthetic daily prices and computes returns and volatility. AI assistants can [query the catalog through read-only MCP tools](https://github.com/joakimarvidsson/OpenLakehouse/blob/main/docs/mcp.md).

[Architecture](https://github.com/joakimarvidsson/OpenLakehouse/blob/main/ARCHITECTURE.md) · [Pre-1.0 capabilities and limitations](https://github.com/joakimarvidsson/OpenLakehouse/blob/main/docs/capability-matrix.md)

### [Agentic Data Engineer](https://github.com/joakimarvidsson/agentic-data-engineer) · Repair workflow

A failed pipeline becomes a reviewable patch. The agent tests a proposed change in Docker and leaves the original workspace intact. [Six offline demonstrations](https://github.com/joakimarvidsson/agentic-data-engineer/blob/main/reports/comparison.md) show how the workflow handles common defects using deterministic rules. The [incident exchange](https://github.com/joakimarvidsson/agentic-data-engineer/blob/main/reports/incident-exchange.md) separates the feedback an author sees from the final evaluation.

### [Franchise Loan Stats](https://franchiseloanstats.com/) · Independent data product

I built a public site for buyers who want to see how borrowers financing the same franchise have fared. The pipeline resolves brand identities across nearly two million SBA approval records and publishes the results with uncertainty intervals.

[![Search historical SBA loan outcomes by franchise](https://raw.githubusercontent.com/joakimarvidsson/franchise-loan-stats/main/docs/home.png)](https://franchiseloanstats.com/)

[Explore a brand](https://franchiseloanstats.com/brands/subway/) · [Read the source](https://github.com/joakimarvidsson/franchise-loan-stats)

### [Temporal ML Lab](https://github.com/joakimarvidsson/temporal-ml-lab) · Applied machine learning

Boosted trees beat a historical baseline on two scoring rules in five annual backtests. They also overestimated charge-offs every year. [Six studies](https://github.com/joakimarvidsson/temporal-ml-lab/blob/main/research.md) explore calibration, leakage, changing populations, ensembles and feature exposure.

[![Five annual cohorts showing the gap between predicted and observed rates](https://raw.githubusercontent.com/joakimarvidsson/temporal-ml-lab/main/rates.svg)](https://github.com/joakimarvidsson/temporal-ml-lab/blob/main/report.md)

## Engineering and research

- **Databricks cost analysis** — [Lakehouse Cost Audit](https://github.com/joakimarvidsson/lakehouse-cost-audit) reconciles signed usage with historical rates. [Inspect the synthetic ledger](https://joakimarvidsson.github.io/research/#finops) to see why a smaller bill alone cannot establish savings.
- **Quantitative diagnostics** — [Numerai Unity EDA](https://github.com/joakimarvidsson/numerai-unity-eda) uses a [simulated panel](https://joakimarvidsson.github.io/research/#unity) to show how stable feature bins can conceal changes in coverage and missingness.
- **Reliability** — [Lakehouse Reliability Lab](https://github.com/joakimarvidsson/lakehouse-reliability-lab) tests twelve ways a data refresh can fail, from a missing partition to an interrupted write. [Read the recovery runbook](https://github.com/joakimarvidsson/lakehouse-reliability-lab/blob/main/docs/recovery.md).
- **Data platforms** — [AWS NDIS Data Pipeline](https://github.com/joakimarvidsson/aws-ndis-data-pipeline) pairs local validation and replay tests on public aggregates with Terraform and Spark examples.
- **Developer tooling** — [repo-radar](https://github.com/joakimarvidsson/repo-radar) finds duplicate repositories and produces a [ranked handoff](https://github.com/joakimarvidsson/repo-radar/blob/main/examples/agent_handoff.md) for coding agents.
- **Quantitative research** — I use time-aware validation and study how models behave across changing market conditions in competitive ML.

## Selected technical writing

- [Five pipeline repairs that passed the examples and still failed](https://github.com/joakimarvidsson/joakimarvidsson/blob/main/writing/repair-tests.md)
- [Designing data pipelines that survive failure](https://github.com/joakimarvidsson/lakehouse-reliability-lab/blob/main/docs/reliability.md)
- [How one brand can have several loan histories](https://github.com/joakimarvidsson/franchise-loan-stats/blob/main/docs/engineering.md)
- [When a better Brier score still leaves a calibration gap](https://github.com/joakimarvidsson/temporal-ml-lab/blob/main/report.md)
- [How PipelineBench separates repair from evaluation](https://github.com/joakimarvidsson/pipelinebench/blob/main/docs/architecture.md)

## Professional background

[LinkedIn](https://www.linkedin.com/in/joakim-arvidsson-7a2ab8) · [Kaggle](https://www.kaggle.com/joebeachcapital) — Discussions Legacy Grandmaster, Competitions Expert
