# Five pipeline repairs that passed the examples and still failed

A retry policy has a blind spot. If a repair passes the checks that decide whether to retry, the agent never learns that anything is wrong.

I saw this in [324 PipelineBench trials](https://joakimarvidsson.github.io/pipelinebench/cross-provider/). With tool calls disabled, three coding agents each attempted the same 36 single-file tasks in three fresh sessions. I supplied the starter, public examples and sample data. Each session had ten minutes and up to three proposals. Only a failed public check triggered a revision. After the session closed, I scored the submitted code against the combined suite, including withheld cases.

## Follow the failures

Of 324 initial proposals, **322 passed the examples**. Five of those 322 failed the combined checks. Both initial proposals that failed the examples were repaired on retry. That left five failures in the final results, all invisible to the retry policy.

| Task | Initial failures across all nine sessions | Visible to the agent | Still failing at the end |
| --- | ---: | ---: | ---: |
| Bounded top-k | 2 | 0 | 2 |
| Sorted range join | 1 | 0 | 1 |
| Silent unit drift | 2 | 0 | 2 |
| Parquet schema drift | 1 | 1 | 0 |
| Slowly changing dimension intervals | 1 | 1 | 0 |

The five misses clustered on three tasks. Every one also had successful runs. A single recorded demo could have shown a correct answer on all three.

## What I would change in a review

The [public currency migration contract](https://github.com/joakimarvidsson/pipelinebench/blob/v0.3.0/benchmark/tasks/silent_unit_drift/problem.md) accepts USD text in `amount` and an integer in `amount_cents`. When both appear, they must agree. Start with `{"amount":"1.20","amount_cents":120,"id":1}`. Change 120 to 12 and require rejection. Both fields still pass their individual type checks. The disagreement appears only when you compare them.

That example illustrates a test design principle. It does not reconstruct the withheld fixture. For a top-k pipeline, I would check the amount of state retained as input grows. For a sorted join, I would test repeated keys and both ends of the allowed range.

I would put these checks in two places. Give the developer enough public tests to diagnose a failure. Then keep a separate set for the release decision. When a withheld case exposes a defect, add a related public regression test for the next version and refresh the independent cases.

## Reproduce the counts

Download [the frozen CSV](https://raw.githubusercontent.com/joakimarvidsson/pipelinebench/5ea98cf4083ada93632056ad12c658beb16e7198/leaderboard/cross-provider.csv) as `results.csv` and run this Python code in the same directory.

```python
import csv
from collections import Counter

with open("results.csv", newline="", encoding="utf-8") as source:
    rows = list(csv.DictReader(source))
assert len(rows) == len({(r["provider"], r["task"], r["repetition"]) for r in rows}) == 324
visible = [r for r in rows if r["first_visible"] == "True"]
misses = [r for r in visible if r["first_combined"] == "False"]
fixed = [r for r in rows if r["first_combined"] == "False" and r["eventual_combined"] == "True"]
print(len(visible), len(misses), len(fixed))
print(Counter(r["task"] for r in misses))
```

The [study notes](https://github.com/joakimarvidsson/pipelinebench/blob/5ea98cf4083ada93632056ad12c658beb16e7198/docs/cross-provider.md) document six runtime corrections, excluded retries and tool versions. These were single-file tasks with no agent tool use. Repetitions share tasks, the CLI configurations ran at different times, and the benchmark is public. The study cannot tell us whether extra feedback would have fixed the five misses or predict production incident rates.
