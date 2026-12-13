# Joakim Arvidsson

**Senior Data Engineer · Applied ML & AI evaluation · Brisbane, Australia**

[Portfolio](https://joakimarvidsson.github.io/) · [Research and interactive demos](https://joakimarvidsson.github.io/research/) · [Contact](https://joakimarvidsson.github.io/contact/)

I build data platforms, machine learning systems and tools for evaluating AI agents. My work spans production lakehouses on AWS and Databricks, competitive machine learning and independent data products.

Right now I’m testing a question that comes up whenever an agent fixes a broken pipeline. **Will the fix still work when tomorrow’s data arrives?**

## Featured projects

### [PipelineBench](https://github.com/joakimarvidsson/pipelinebench) · AI evaluation

The original 36 offline tasks now have a separate [12-incident track](https://github.com/joakimarvidsson/pipelinebench/blob/main/docs/incidents.md) for repairs spanning two files. A host-side scorer compares each response with answers kept outside the container. One example starts with a stale update that brings a deleted account back to life. A repair has to preserve the deletion across checkpoints, even when events arrive out of order.

Both tools passed all 12 tasks in the first matched pilot. [Explore the results](https://joakimarvidsson.github.io/pipelinebench/) or [read why the tie leaves the hardest question open](https://github.com/joakimarvidsson/pipelinebench/blob/main/docs/pilot.md).

### [Agentic Data Engineer](https://github.com/joakimarvidsson/agentic-data-engineer) · Repair workflow

A failed pipeline becomes a reviewable patch. The agent tests a proposed change in Docker and leaves the original workspace intact. [Six offline demonstrations](https://github.com/joakimarvidsson/agentic-data-engineer/blob/main/reports/comparison.md) show how the workflow handles common defects using deterministic rules. In a [separate comparison](https://github.com/joakimarvidsson/agentic-data-engineer/blob/main/reports/handoff.md), all three workflows passed on the first attempt across twelve tasks. The study leaves the value of retries open.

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

- [Designing data pipelines that survive failure](https://github.com/joakimarvidsson/lakehouse-reliability-lab/blob/main/docs/reliability.md)
- [How one brand can have several loan histories](https://github.com/joakimarvidsson/franchise-loan-stats/blob/main/docs/engineering.md)
- [When a better Brier score still leaves a calibration gap](https://github.com/joakimarvidsson/temporal-ml-lab/blob/main/report.md)
- [How PipelineBench separates repair from evaluation](https://github.com/joakimarvidsson/pipelinebench/blob/main/docs/architecture.md)

## Professional background

[LinkedIn](https://www.linkedin.com/in/joakim-arvidsson-7a2ab8) · [Kaggle](https://www.kaggle.com/joebeachcapital) — Discussions Legacy Grandmaster, Competitions Expert
