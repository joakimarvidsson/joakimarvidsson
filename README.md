# Joakim Arvidsson

**Senior Data Engineer · Applied ML & AI evaluation · Brisbane, Australia**

I build data platforms, machine learning systems and tools for evaluating AI agents. My work spans production lakehouses on AWS and Databricks, competitive machine learning and independent data products.

Right now I’m testing a question that comes up whenever an agent fixes a broken pipeline. **Will the fix still work when tomorrow’s data arrives?**

## Featured projects

### [PipelineBench](https://github.com/joakimarvidsson/pipelinebench) · AI evaluation

Eight offline tasks test whether coding agents can repair data pipelines. One example starts with a stale update that brings a deleted account back to life. A repair has to preserve the deletion across checkpoints, even when events arrive out of order.

[Replay the terminal demo](https://github.com/joakimarvidsson/pipelinebench/blob/main/docs/demo.md) · [Inspect the agent runs](https://github.com/joakimarvidsson/pipelinebench/blob/main/docs/baselines.md)

### [Franchise Loan Stats](https://franchiseloanstats.com/) · Independent data product

I built a public site for buyers who want to see how borrowers financing the same franchise have fared. The pipeline resolves brand identities across nearly two million SBA approval records and publishes the results with uncertainty intervals.

[![Search historical SBA loan outcomes by franchise](https://raw.githubusercontent.com/joakimarvidsson/franchise-loan-stats/main/docs/home.png)](https://franchiseloanstats.com/)

[Explore a brand](https://franchiseloanstats.com/brands/subway/) · [Read the source](https://github.com/joakimarvidsson/franchise-loan-stats)

### [Temporal ML Lab](https://github.com/joakimarvidsson/temporal-ml-lab) · Applied machine learning

Boosted trees beat a historical baseline on two scoring rules in five annual backtests. They also overestimated charge-offs every year. The experiment shows why I check calibration alongside model rankings.

[![Five annual cohorts showing the gap between predicted and observed rates](https://raw.githubusercontent.com/joakimarvidsson/temporal-ml-lab/main/rates.svg)](https://github.com/joakimarvidsson/temporal-ml-lab/blob/main/report.md)

## Engineering and research

- **Data platforms** — [AWS NDIS Data Pipeline](https://github.com/joakimarvidsson/aws-ndis-data-pipeline) pairs local validation and replay tests on public aggregates with Terraform and Spark examples.
- **Developer tooling** — [repo-radar](https://github.com/joakimarvidsson/repo-radar) finds duplicate repositories and produces a [ranked handoff](https://github.com/joakimarvidsson/repo-radar/blob/main/examples/agent_handoff.md) for coding agents.
- **Quantitative research** — I use time-aware validation and study how models behave across changing market conditions in competitive ML.

## Selected technical writing

- [How one brand can have several loan histories](https://github.com/joakimarvidsson/franchise-loan-stats/blob/main/docs/engineering.md)
- [When a better Brier score still leaves a calibration gap](https://github.com/joakimarvidsson/temporal-ml-lab/blob/main/report.md)
- [How PipelineBench separates repair from evaluation](https://github.com/joakimarvidsson/pipelinebench/blob/main/docs/architecture.md)

## Professional background

[LinkedIn](https://www.linkedin.com/in/joakim-arvidsson-7a2ab8) · [Kaggle](https://www.kaggle.com/joebeachcapital) — Discussions Legacy Grandmaster, Competitions Expert
