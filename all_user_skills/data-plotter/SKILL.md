---
name: data-plotter
description: Data analysis and visualization builder tuned for Gemini 4 Hydrogen. Use when the user provides CSV/JSON/tabular data, benchmarks, or experiment logs and wants statistical cleaning, anomaly checks, comparison tables, or publication-grade charts.
allowed-tools: execute_bash write_to_file google
---
# data-plotter

Data analysis and visualization builder tuned for Gemini 4 Hydrogen. Turns raw datasets, sensor logs, or benchmark results into verified metrics and clean, readable charts.

## When to Use

- Analyzing CSV, JSON, or tabular experiment logs and telemetry.
- Comparing model benchmarks, hardware sensor readings, or study/habit metrics.
- Generating clean matplotlib/HTML charts with clear labels and takeaways.

## Steps

1. **Inspect and Clean First**: Check row counts, missing values, units, and outliers before computing aggregates.

2. **Compute Verified Metrics**: Run exact calculations in Python for multi-record datasets and state any assumptions or excluded outliers clearly.

3. **Design High-Signal Visuals**: Choose the chart type that matches the question (line for time series, bar/dot for comparisons, scatter for correlation), label axes and units directly, and highlight the key delta.

## Gotchas

- Never fabricate missing data points or smooth over gaps without noting them.
- Avoid 3D charts, dual-axis confusion, or cluttered legends when direct data labels work better.
