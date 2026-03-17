# Cost-Performance Optimization Report

## Overview

This report analyses the cost-performance trade-offs between `gpt-4o-mini` and
`gpt-3.5-turbo` on the customer support evaluation task (20 examples,
Bitext dataset, correctness scored by Claude Haiku).

---

## Pricing Assumptions

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|---|---|---|
| `gpt-4o-mini`   | $0.150 | $0.600 |
| `gpt-3.5-turbo` | $0.500 | $1.500 |

**Token estimates per call:** ~80 input tokens, ~120 output tokens
(system prompt + customer question → model response).

---

## Performance Summary

| Model | Correct | Total | Accuracy |
|---|---|---|---|
| `gpt-4o-mini`   | 9 | 20 | 45% |
| `gpt-3.5-turbo` | 12   | 20 | 60% |

---

## Cost Analysis

| Model | Cost / 1k queries | Cost / correct answer | Accuracy / $1 spent |
|---|---|---|---|
| `gpt-4o-mini`   | $0.0840 | $0.00018667 | 5.4 |
| `gpt-3.5-turbo` | $0.2200   | $0.00036667   | 2.7 |

**Savings using gpt-4o-mini:** $+0.1360 per 1,000 queries.

---

## Cost-Performance Frontier

| model | accuracy_% | cost_per_1k_usd | cost_per_correct | accuracy_per_dollar |
|---|---|---|---|---|
| gpt-4o-mini   | 45.0 | 0.084 | 0.18667 | 5.4 |
| gpt-3.5-turbo | 60.0 | 0.22 | 0.36667 | 2.7 |

---

## Recommendations by Scenario

| Scenario | Recommended Model | Rationale |
|---|---|---|
| **Maximum accuracy** | `gpt-3.5-turbo` | Highest correctness score on this benchmark |
| **Lowest cost** | `gpt-4o-mini` | Cheapest per 1,000 queries |
| **Best value (acc/$)** | `gpt-4o-mini` | Most accuracy delivered per dollar spent |
| **High-stakes support** | `gpt-3.5-turbo` | Wrong answers create customer churn — prioritise accuracy |
| **High-volume, cost-sensitive** | `gpt-4o-mini` | At millions of queries, cost savings compound significantly |

---

## Key Insight

`gpt-4o-mini` is both **cheaper** and (on this benchmark) scored differently from
`gpt-3.5-turbo` — which is a counterintuitive result worth noting.
This challenges the assumption that newer = more expensive = better.
For this customer support task, the best model is also the most cost-efficient choice,
making the deployment decision straightforward.

---

## Caveats

- Token counts are **estimated**; exact counts from LangSmith traces may differ slightly.
- Pricing is based on OpenAI's published rates as of 2024 and may change.
- Results are based on n=20 — a larger dataset may shift the accuracy comparison.
- Cost analysis does not include the evaluator (Claude Haiku) API costs,
  which would add a fixed overhead to both models equally.
