# Benchmark results

25 questions · generator = MODEL_STRONG (`gpt-4.1`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 2 / 8 · fast 0.4 / 1.6

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 32% | 0% | 2.05 | 1.0 | 52 / 70 | 0.0007 | 0 |
| flat | 96% | 93% | 1.24 | 1.0 | 1000 / 63 | 0.0025 | 0 |
| agentic | 94% | 92% | 2.59 | 2.1 | 1690 / 96 | 0.0024 | 0 |
| wiki | 26% | 0% | 0.98 | 1.0 | 1026 / 10 | 0.0021 | 0 |
| graph | 88% | 86% | 1.38 | 1.0 | 1920 / 60 | 0.0043 | 0 |
| hybrid | 90% | 93% | 1.24 | 1.0 | 2001 / 65 | 0.0045 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 0% | 75% | 50% | 50% | 75% | 75% |
| conflict (n=1) | 50% | 50% | 50% | 100% | 50% | 50% |
| cross_component (n=3) | 83% | 100% | 100% | 0% | 100% | 100% |
| multi_hop (n=4) | 25% | 100% | 100% | 12% | 88% | 100% |
| single_hop (n=13) | 31% | 100% | 100% | 15% | 88% | 88% |
| unanswerable (n=2) | 0% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| graph | 110 | 119430 / 81336 | 479.1 | 0.8895 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q03 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 0.0 | 0.0 |
| q04 | single_hop | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 0.5 | 0.0 | 0.0 | 0.5 | 0.5 |
| q08 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q11 | conflict | 0.5 | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 |
| q12 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 0.5 | 1.0 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q14 | cross_component | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q18 | multi_hop | 0.0 | 1.0 | 1.0 | 0.0 | 0.5 | 1.0 |
| q19 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 0.5 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q21 | aggregation | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q24 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
