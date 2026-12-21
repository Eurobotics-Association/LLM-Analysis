# Eurobotics LLM Intelligence and Task-Cost Comparison

Artificial Analysis Intelligence Index v5.1 versus weighted average reference-provider task cost. Colors and shapes identify models, and curves connect observed effort levels.

![AA v5.1 intelligence and reference task cost by effort](analysis/dec21/task_cost_refresh_eurobotics_261221_1930.svg)

**21 December 2026 snapshot.** The horizontal axis uses AA reference-provider costs. The legend shows separate illustrative partial OpenRouter costs using 50% assumed cache reads, excluding cache writes, tools, tiers and fallback. The chart includes 65 observed points across 19 models and fourteen effort curves.

[Chart](analysis/dec21/task_cost_refresh_eurobotics_261221_1930.svg) · [Observations and routes](analysis/dec21/aa_task_reference_eurobotics_261221_1930.csv) · [OpenRouter scenarios](analysis/dec21/openrouter_scenarios_eurobotics_261221_1930.csv) · [Methodology](docs/task-cost-scenario.md) · [Issues](https://github.com/Eurobotics-Association/LLM-Analysis/issues)


GLM-5.4 Low (index 27, AA reference $3.47/task) and DeepSeek V4.1 Flash 1214 High (index 36, AA reference $0.96/task) are included. The dashed GLM segment connects verified Low and Max observations across the unavailable High score. The OpenRouter legend remains based on the headline effort with verified token quantities. Sources: [GLM comparison](https://artificialanalysis.ai/models/comparisons/gemini-helium-vs-glm-5-4), [DeepSeek comparison](https://artificialanalysis.ai/models/comparisons/deepseek-v4-1-flash-vs-step-5).


Claude Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 are included at all five published effort levels. AA measures Fable, Opus and Sonnet with default fallback, so the legend omits their single-route OpenRouter scenarios while retaining their published AA reference costs. Haiku's partial scenario uses the standard endpoint's base rate; context pricing overrides are recorded in the source CSV. All four have verified non-promotional Anthropic endpoint quotes. The logo is self-contained SVG geometry derived from the official association site image, so embedded raster data URLs are unnecessary. Sources: [Anthropic benchmark table](https://artificialanalysis.ai/providers/anthropic), [OpenRouter Anthropic models](https://openrouter.ai/anthropic), [Eurobotics](https://eurobotics.org/).

## December update

Added Gemini Helium (five efforts), Gemini 4 Carbon (three), Mistral 5 Flash and Nano, DeepSeek V4.1 Flash 1214 and GLM-5.4. Hydrogen and the previous DeepSeek and GLM Flash models remain. AA released a revised index on 19 December. GPT-6.2 Astra and GPT-6.1 Sol have no comparable v5.1 scores in the consulted sources, so their curves remain in the [12 December historical diagram](charts/preview/restored_effort_chart_eurobotics_261213_1607.svg). 

## How to read the diagram

The x-axis is AA's weighted average cost per benchmark task using its reference-provider pricing; it is not the price of an OpenRouter task or the total cost of the full benchmark. The y-axis is AA Intelligence Index v5.1. The legend's OpenRouter numbers are separate examples using 50% assumed cache reads and selected non-promotional OpenRouter routes. They are partial, not invoices. Models may use different numbers of tokens and routes may use different providers or quantizations.

## Previous diagrams

The [nine-point OpenRouter scenario](analysis/task-cost-snapshot/task_cost_scenario_eurobotics_261213_1602.svg) and [22 November output-token-price diagram](charts/preview/aa_v5_output_price_eurobotics_261121_2322.svg) are retained. The [withdrawn v1.8 full-benchmark chart](charts/latest/llm_cost_performance_latest_eurobotics_261030_1801.svg) is historical. Missing token quantities needed to fully reprice each effort through OpenRouter remain tracked in [issue #9](https://github.com/Eurobotics-Association/LLM-Analysis/issues/9).

## Why we changed the methodology

The original chart estimated the full AA evaluation cost through an assumed blended-price ratio. Missing measured token categories made that approximation unreliable. We then compared scores to output-token prices, but that did not show cost per task. This restored diagram shows AA's own reference task costs and measured effort curves; its separate OpenRouter examples use available token quantities and a 50% cache assumption. They do not establish full task costs through OpenRouter. See the [methodology](docs/task-cost-scenario.md).
