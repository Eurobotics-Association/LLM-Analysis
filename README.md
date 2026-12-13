# Eurobotics LLM Intelligence and Task-Cost Comparison

This diagram compares Artificial Analysis Intelligence Index scores and its weighted average benchmark cost per task. Colors and shapes distinguish models; curves connect observed effort levels.

![Artificial Analysis Intelligence Index and reference task costs by model and effort](charts/preview/restored_effort_chart_eurobotics_261213_1607.svg)

**The horizontal axis uses Artificial Analysis reference-provider costs, not OpenRouter costs.** The legend separately shows an illustrative partial OpenRouter calculation at 50% assumed cache reads, where the necessary token quantities are available. These partial amounts exclude cache writes, tools, tiers and fallback. Scores and prices were observed on 12 December 2026.

[Open the diagram](charts/preview/restored_effort_chart_eurobotics_261213_1607.svg) · [Scores and reference data](data/aa_task_reference_eurobotics_261212_1334.csv) · [OpenRouter scenario data](data/openrouter_scenarios_eurobotics_261212_1334.csv) · [Methodology](docs/task-cost-scenario.md) · [Suggest a correction](https://github.com/Eurobotics-Association/LLM-Analysis/issues)

## How to read the diagram

The x-axis is AA's weighted average cost per benchmark task using its reference-provider pricing; it is not the price of an OpenRouter task or the total cost of the full benchmark. The y-axis is AA Intelligence Index v5.0.2. The legend's OpenRouter numbers are separate examples using 50% assumed cache reads and selected non-promotional OpenRouter routes. They are partial, not invoices. Models may use different numbers of tokens and routes may use different providers or quantizations.

## Previous diagrams

The [nine-point OpenRouter scenario](analysis/task-cost-snapshot/task_cost_scenario_eurobotics_261213_1602.svg) and [22 November output-token-price diagram](charts/preview/aa_v5_output_price_eurobotics_261121_2322.svg) are retained. The [withdrawn v1.8 full-benchmark chart](charts/latest/llm_cost_performance_latest_eurobotics_261030_1801.svg) is historical. Missing token quantities needed to fully reprice each effort through OpenRouter remain tracked in [issue #9](https://github.com/Eurobotics-Association/LLM-Analysis/issues/9).

## Why we changed the methodology

The original chart estimated the full AA evaluation cost through an assumed blended-price ratio. Missing measured token categories made that approximation unreliable. We then compared scores to output-token prices, but that did not show cost per task. This restored diagram shows AA's own reference task costs and measured effort curves; its separate OpenRouter examples use available token quantities and a 50% cache assumption. They do not establish full task costs through OpenRouter. See the [methodology](docs/task-cost-scenario.md).
