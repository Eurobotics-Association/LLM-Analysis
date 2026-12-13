# Eurobotics LLM Intelligence and Task-Cost Scenario

This diagram compares Artificial Analysis Intelligence Index scores with an illustrative task-cost calculation using OpenRouter prices. Lower estimated cost is left; higher score is up. Shapes and colors distinguish models.

![Artificial Analysis Intelligence Index versus partial OpenRouter task-cost scenario](analysis/task-cost-snapshot/task_cost_scenario_eurobotics_261213_1602.svg)

**This is a partial scenario, not a bill or complete task cost.** It assumes 50% cache reads and excludes cache writes, tools, tier changes and fallback. The AA scores and OpenRouter prices were checked on 12 December 2026. Some effort levels are omitted because comparable token quantities were unavailable.

[Open the diagram](analysis/task-cost-snapshot/task_cost_scenario_eurobotics_261213_1602.svg) · [Scenario data](analysis/task-cost-snapshot/openrouter_scenarios_eurobotics_261213_1602.csv) · [Methodology](docs/task-cost-scenario.md) · [Suggest a correction](https://github.com/Eurobotics-Association/LLM-Analysis/issues)

## How to read this diagram

The x-axis combines the published weighted-average input and output token quantities with a selected non-promotional OpenRouter route. It does not show the actual cost for your own work. The y-axis shows Artificial Analysis Intelligence Index v5.0.2. Providers, quantizations and fallback behavior may differ between the benchmark and the selected route. We show only points with available token quantities; other effort levels are not inferred.

## Previous token-price diagram

The [22 November output-token-price diagram](charts/preview/aa_v5_output_price_eurobotics_261121_2322.svg) and [its methodology](docs/token-price-methodology.md) are retained. The output-token price is a tariff per million tokens, not a task cost.

## Previous task-cost diagram

The [v1.8 snapshot](charts/latest/llm_cost_performance_latest_eurobotics_261030_1801.svg) and its [source data](data/eurobotics_v18_aa_v5_openrouter_nopromo_eurobotics_261030_1759.csv) are retained for transparency, but their task-cost positions were withdrawn. The existing legacy renderer uses that method and automated rendering remains suspended; the new diagram and prices are not refreshed automatically. See [issue #9](https://github.com/Eurobotics-Association/LLM-Analysis/issues/9) and the [historical methodology](docs/methodology.md).

## Why we changed the methodology

The original chart estimated the cost of the full Artificial Analysis benchmark by multiplying its reported total by a ratio of 7:2:1 blended prices. Missing token categories and cache writes made that approximation unreliable, so it was withdrawn. The next chart compared scores against output-token rates alone.

This scenario returns to an illustrative task-cost comparison: it combines AA's published token quantities with OpenRouter prices and a 50% cache-read assumption. It is not the former full-benchmark method, and missing token counts prevent us from drawing every effort curve. Cache-write and other excluded charges mean the numbers are partial. See the [methodology](docs/task-cost-scenario.md) and [issue #9](https://github.com/Eurobotics-Association/LLM-Analysis/issues/9).
