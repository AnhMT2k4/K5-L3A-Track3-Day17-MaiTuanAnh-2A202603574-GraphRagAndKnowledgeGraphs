# Benchmark results

25 questions · generator = MODEL_STRONG (`gemini-3.5-flash-lite`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 0.3 / 2.5 · fast 0.1 / 0.4

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 34% | 0% | 1.86 | 1.0 | 41 / 75 | 0.0002 | 0 |
| flat | 96% | 93% | 2.09 | 1.0 | 1057 / 64 | 0.0005 | 0 |
| agentic | 98% | 92% | 12.94 | 2.4 | 2262 / 107 | 0.0006 | 0 |
| wiki | 68% | 94% | 2.21 | 1.0 | 1576 / 44 | 0.0006 | 0 |
| graph | 80% | 78% | 3.03 | 1.0 | 2608 / 48 | 0.0009 | 0 |
| hybrid | 40% | 46% | 61.48 | 0.4 | 1207 / 20 | 0.0004 | 14 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 25% | 75% | 100% | 25% | 50% | 0% |
| conflict (n=1) | 0% | 50% | 50% | 100% | 50% | 0% |
| cross_component (n=3) | 17% | 100% | 100% | 33% | 100% | 67% |
| multi_hop (n=4) | 38% | 100% | 100% | 75% | 50% | 50% |
| single_hop (n=13) | 38% | 100% | 100% | 73% | 88% | 46% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 0% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 22 | 43882 / 20547 | 235.6 | 0.0645 |
| graph | 110 | 116553 / 28728 | 317.6 | 0.1068 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q03 | single_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q04 | single_hop | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 0.5 | 1.0 | 0.5 | 0.0 | 0.0 |
| q08 | single_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q10 | cross_component | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.0 | 0.5 | 0.5 | 1.0 | 0.5 | 0.0 |
| q12 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 0.0 | 0.0 |
| q14 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 0.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 0.0 |
| q16 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 0.0 |
| q17 | multi_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.0 | 0.0 |
| q18 | multi_hop | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 | 1.0 |
| q19 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 0.5 | 0.0 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 |
| q21 | aggregation | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 0.0 |
| q22 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 0.0 |
| q23 | multi_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 0.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
