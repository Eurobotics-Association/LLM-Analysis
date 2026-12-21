## 21 December 2026 — v5.1 refresh

The current diagram uses AA v5.1 score and weighted reference cost observations, with 65 points and fourteen measured effort curves. Previous v5.0.2 values remain historical. The OpenRouter scenario applies published average input and output token amounts for the named headline effort to a selected standard route at 50% assumed cache reads. This is a partial cost component. Both Mistral models have live 50% promotions; the legend uses the explicitly displayed regular Mistral ZDR list prices ($0.21/$0.60/$0.025 and $0.105/$0.30/$0.0125 per million input/output/cache-read respectively). The original promotion flag is retained in the audit. [Flash](https://openrouter.ai/mistralai/mistral-5-flash), [Nano](https://openrouter.ai/mistralai/mistral-5-nano). Helium and Carbon have available standard routes with discount 0. [Helium](https://openrouter.ai/google/gemini-helium), [Carbon](https://openrouter.ai/google/gemini-4-carbon). The raw endpoint snapshot records both audit times.

AA v5.1 currently lacks comparable results for the older GPT-6.2 Astra and GPT-6.1 Sol. Their preceding curves are retained in the 12 December snapshot. DeepSeek 1017 and 1214 are distinct revisions and their available headline points are retained. The published AA data do not establish complete OpenRouter effort-level token volumes. [AA releases](https://artificialanalysis.ai/models/releases) and [AA provider data](https://artificialanalysis.ai/providers/google).

Reproduce with `python3 analysis/dec21/refresh_v51.py`. The output is timestamped. Source observations, route capture and scenario CSV are in [analysis/dec21](../analysis/dec21). Routes are selected standard examples, with quantization, tiers and unavailable categories disclosed. Issues welcome.

# Restored effort-curve diagram — 13 December 2026

The restored 12 December 13:34 UTC diagram has 38 AA effort observations and the Eurobotics logo. The x-axis is AA's weighted reference-provider cost per task, not OpenRouter. Its legend separately shows partial OpenRouter input/output scenarios using 50% assumed cache reads. Missing cache writes, tools, tiers, fallback and unverified effort token counts prevent full OpenRouter task-cost curves. Source data: [AA observations](../data/aa_task_reference_eurobotics_261212_1334.csv) and [OpenRouter scenarios](../data/openrouter_scenarios_eurobotics_261212_1334.csv).

# Task-cost scenario: Artificial Analysis × OpenRouter

**Snapshot: 12 December 2026; rendered 13 December 2026 UTC.** This is an illustrative, partial cost per weighted average benchmark task, not a quote, invoice or full benchmark-run cost.


GLM-5.4 Low (index 27, AA reference $3.47/task) and DeepSeek V4.1 Flash 1214 High (index 36, AA reference $0.96/task) are included. The dashed GLM segment connects verified Low and Max observations across the unavailable High score. The OpenRouter legend remains based on the headline effort with verified token quantities. Sources: [GLM comparison](https://artificialanalysis.ai/models/comparisons/gemini-helium-vs-glm-5-4), [DeepSeek comparison](https://artificialanalysis.ai/models/comparisons/deepseek-v4-1-flash-vs-step-5).


Claude Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 are included at all five published effort levels. AA measures Fable, Opus and Sonnet with default fallback. Their asterisked Max OpenRouter scenarios price all observed aggregate tokens at the primary model's standard endpoint tariff. This conditional scenario assumes 50% cache reads; the fallback model token breakdown and its true cost remain unknown. Their five published AA effort points are unchanged. Haiku's partial scenario uses the standard endpoint's base rate; context pricing overrides are recorded in the source CSV. All four have verified non-promotional Anthropic endpoint quotes. The logo is self-contained SVG geometry derived from the official association site image, so embedded raster data URLs are unnecessary. Sources: [Anthropic benchmark table](https://artificialanalysis.ai/providers/anthropic), [OpenRouter Anthropic models](https://openrouter.ai/anthropic), [Eurobotics](https://eurobotics.org/).


**Asterisked Claude scenarios.** At Max, AA reports weighted average input/output quantities of 53.2M/333k for Fable, 29.4M/202k for Opus, and 60.9M/347k for Sonnet. Applying the captured Anthropic OpenRouter standard route tariffs in USD per million (input/output/cache read: 8/40/0.20, 4/20/0.20, 2/10/0.10 respectively) and the existing assumed 50% cache-read formula produces $231.44, $65.78 and $67.42 per weighted task. The calculation prices all aggregate tokens at the primary model rate even when AA's default fallback was triggered. It excludes cache writes, tools, tiers and any separate fallback charges. These are conditional partial scenarios, not measured OpenRouter costs or guaranteed bounds. The AA scores and reference costs on the plotted curves remain as published. Sources: [Fable](https://artificialanalysis.ai/models/claude-fable-5-2), [Opus](https://artificialanalysis.ai/models/claude-opus-5-5), [Sonnet](https://artificialanalysis.ai/models/claude-sonnet-5-5), [OpenRouter Anthropic routes](https://openrouter.ai/anthropic).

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
