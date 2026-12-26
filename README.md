# CSV checker

A browser-based CSV profiler, cleaner, and SQL workbench built on DuckDB WebAssembly. Drop in a messy CSV, TSV, or gzipped file, inspect every detected issue, fix what you want in one click, inspect the exact DuckDB SQL behind every change, and export clean CSV or Parquet.

Live tool: [leviford.dev/csv/](https://leviford.dev/csv/)

![CSV checker running on a messy 308-row orders dataset](assets/preview.png)

## Why I built it

Half of business intelligence work is cleaning messy exports before you can trust a single number (currency symbols saved as text, mixed date formats, `N/A` typed into numeric columns, trailing whitespace, case variants like `Texas` / `TEXAS`, and duplicate rows). I wanted a tool that catches all of those automatically, keeps sensitive files completely off any server, and hands back plain DuckDB SQL you can actually read and rerun later.

## What it does

- **Ingests everything as raw text first (`all_varchar = true`).** Most loaders guess types immediately and silently break or drop edge cases. Reading every column as `VARCHAR` first lets the profiler see exactly what was typed in the file.
- **Profiles every column deterministically:**
  - Counts empty rows, exact duplicates, leading/trailing spaces, and missing-value stand-ins (`N/A`, `-`, `null`, `(blank)`, etc.).
  - Infers types by agreement across non-empty values (80%+ agreement flags mixed columns and surfaces the exact bad values).
  - Preserves leading-zero codes (like zip codes and IDs) as text instead of stripping zeros by casting them to integers.
  - Flags far outliers using 3x IQR bounds rather than 1.5x IQR, because 1.5x over-flags normal skewed revenue columns.
  - Detects case variants (`Texas` / `texas` / `TEXAS`), constant columns, empty columns, and correlation matrices across numeric fields.
- **Generates transparent, copyable DuckDB SQL.** Every checked fix compiles into one readable multi-stage CTE (`base`, `tidy`, `spelling`, `typed`, `final`) that creates the `clean` table. You can open "The SQL behind the fixes", copy it, and run it in any DuckDB CLI or pipeline.
- **Interactive DuckDB SQL console + one-click presets.** Query both `data` (raw text) and `clean` (typed output) right in the browser, or click dynamically generated preset queries for the active dataset.
- **Zero backend, single HTML file.** Runs entirely client-side with `@duckdb/duckdb-wasm` and vanilla JavaScript. Exports cleaned data as CSV or Parquet.

## Running locally and running the self-test

Serve the folder over HTTP (required for WebAssembly module loading):

```bash
python3 -m http.server 8123
```

Open `http://127.0.0.1:8123/` to use the tool, or open `http://127.0.0.1:8123/?selftest` to run the built-in end-to-end verification suite against the seeded 308-row sample dataset.

The self-test checks:

- Raw profiling counts (308 rows, 2 empty rows, 6 duplicates, leading-zero `Zip` kept as code, outlier on `Amount`, case variants on `Region`, constant `Currency` column)
- One-click cleaning output (300 clean rows, 4 normalized regions, 8 trimmed customers, exact DuckDB column types `DOUBLE`, `DATE`, `BOOLEAN`, `VARCHAR`, `BIGINT`)
- Dynamic SQL preset execution on the cleaned table

When all assertions pass, the page title updates to `SELFTEST PASS`.

## Stack

- Vanilla HTML, CSS, and ES module JavaScript (single file, no build step)
- DuckDB-WASM (`@duckdb/duckdb-wasm@1.32.0`)
- Hosted as a static asset on Cloudflare Workers at [leviford.dev/csv/](https://leviford.dev/csv/)
