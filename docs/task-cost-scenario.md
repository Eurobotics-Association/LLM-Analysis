# Restored effort-curve diagram — 13 December 2026

The restored 12 December 13:34 UTC diagram has 38 AA effort observations and the Eurobotics logo. The x-axis is AA's weighted reference-provider cost per task, not OpenRouter. Its legend separately shows partial OpenRouter input/output scenarios using 50% assumed cache reads. Missing cache writes, tools, tiers, fallback and unverified effort token counts prevent full OpenRouter task-cost curves. Source data: [AA observations](../data/aa_task_reference_eurobotics_261212_1334.csv) and [OpenRouter scenarios](../data/openrouter_scenarios_eurobotics_261212_1334.csv).

# Task-cost scenario: Artificial Analysis × OpenRouter

**Snapshot: 12 December 2026; rendered 13 December 2026 UTC.** This is an illustrative, partial cost per weighted average benchmark task, not a quote, invoice or full benchmark-run cost.

## Calculation

For each plotted model and observed effort, use Artificial Analysis Intelligence Index v5.0.2 and AA's published rounded weighted-average input and output tokens per task. Multiply the input tokens by the selected OpenRouter route's input and cache-read prices, assuming 50% cache reads; multiply the output tokens by its output price:

`partial USD/task = input tokens × (0.5 × input price + 0.5 × cache-read price) + output tokens × output price`

All rates are USD per token. **50% is a scenario, not a measured cache hit rate**. Cache writes, tools, fallback, context-tier and time-tier effects are omitted, so the plotted amount is neither a complete cost nor a guaranteed bound. Reasoning tokens already included in output are not counted again. Different models may solve tasks differently. The source figures are weighted benchmark averages, not an identical individual task or a successful result.

## Sources and route selection

The [score and route table](../analysis/task-cost-snapshot/aa_task_reference_eurobotics_261213_1602.csv) gives per-model sources, efforts, selected provider, revision, quantization, service tier, pricing categories, tier overrides and audit date. The [scenario table](../analysis/task-cost-snapshot/openrouter_scenarios_eurobotics_261213_1602.csv) records the quantities and calculations. The [OpenRouter endpoint snapshot](../analysis/task-cost-snapshot/openrouter_endpoints_eurobotics_261212_1317.json) includes the returned endpoints. Selected routes are examples with status 0 and discount 0; they are not proven to be the cheapest for a workload. Discount fields and availability can change; confirm them and account eligibility yourself.

AA scores may reflect another provider or quantization. The OpenRouter route's declared support for reasoning effort does not guarantee that its implementation or quality matches AA's. Models and efforts lacking verified token quantities are omitted; GPT-6.1 Sol is named in the legend as unplotted. Claude Sonnet 5.5 and Fable 5.2 are excluded because their AA scores use a fallback setup that cannot be repriced as a single route. This is not a comprehensive model census.

## Relation to previous charts

The prior token-price chart plotted output-token tariffs, not task costs. This chart instead uses published token quantities and real OpenRouter prices under explicit assumptions. The older v1.8 calculation scaled AA's full benchmark cost by a ratio of 7:2:1 blended prices. That approximation was withdrawn because the actual token categories and cache writes were not known. This chart does not reinstate that formula or claim to measure the cost of the full evaluation. See [issue #9](https://github.com/Eurobotics-Association/LLM-Analysis/issues/9) for the unresolved work.

## Reproduction

Run `python3 analysis/task-cost-snapshot/preview.py`. The standard-library script reads the captured endpoint snapshot and the score/token observations in the script and emits timestamped SVG and CSV files in the same folder. It does not refresh its source data. Review current model scores, prices, promotions, availability, rights and limitations before publishing a new snapshot.

Sources: [Artificial Analysis benchmarking methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking), [Artificial Analysis attribution guidance](https://artificialanalysis.ai/brand-kit/), and [OpenRouter endpoints](https://openrouter.ai/docs/api/reference/overview). Eurobotics logo: [official association site](https://sites.google.com/view/eurobotics/home). Issues are open for corrections and improvement requests.
