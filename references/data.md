# Data & Analytics Prompt Manual (`data`)

Use for data cleaning, unstructured-to-structured extraction (JSON/CSV/tables), statistical/financial analysis, reconciliation, and data visualization prompts.

## Core Principles

Data prompts prioritize **determinism, schema fidelity, computational accuracy, and traceability**. Never let an LLM perform mental arithmetic on raw tables when code execution or step-by-step verification is possible.

### 1. Hard Schema Contract (Extraction & Cleaning)

- **Exact Output Schema**: Define every field name, data type, unit, allowed enum values, and formatting rule (e.g., ISO-8601 dates `YYYY-MM-DD`, numbers as raw floats without currency symbols).
- **Missing & Ambiguous Value Rules**: Explicitly state how to handle missing, conflicting, or unparseable values (e.g., `use null; never guess, extrapolate, or substitute 0 for missing fields`).
- **Strict Format Lock**: When machine-parseable output is needed, specify `Output ONLY valid JSON matching the schema above, with no markdown prose before or after.` Add 1 concise input->output Few-Shot example for tricky edge cases.

### 2. Calculation & Analysis Guardrails

- **Force Code Execution Over Mental Math**: When targeting environments with Python/Code Interpreter, explicitly instruct: `Write and execute Python code to compute all sums, percentages, ratios, regressions, and reconciliations. Never calculate aggregates by hand.`
- **Data Audit Before Analysis**: Instruct the model to inspect row counts, duplicate keys, missingness, date ranges, and outliers before drawing conclusions.
- **Definition Locking**: Spell out ambiguous metrics upfront (e.g., exact formula for retention rate, gross margin, YoY vs. MoM, weighted vs. unweighted average).

### 3. Data Visualization Prompts

- Specify **Analytical Question -> Chart Type -> Visual Encoding**:
  - Chart type matched to relationship (line for time trend, horizontal bar for ranked comparison, scatter for correlation, waterfall for bridge/variance).
  - Exact axes, units, sorting order, highlight color vs. muted context colors, direct data labels, and clean minimalist styling (no 3D pies, no chartjunk, no cluttered gridlines).

## Common Pitfalls

- Asking to "analyze this CSV and give insights" without defining the business/research question or key metrics, producing generic descriptive summaries.
- Allowing an LLM to silently drop malformed rows or coerce missing values to zero, distorting averages.
- Letting the model estimate totals visually instead of verifying row-level sums.
