# Amazon Fine Food Customer Reviews Dataset (568K+ Reviews, ZSTD Parquet)

> 568,000+ Amazon fine food product reviews with star ratings, helpfulness votes, and full review text — columnar ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-568,191-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`568,191` total rows, `102.9 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/amazon-fine-food-reviews-parquet/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `Reviews.parquet` | 568,191 | 102.94 MB | [Download Parquet](https://github.com/everyinfra/amazon-fine-food-reviews-parquet/releases |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `Reviews.parquet` | 568,191 | 102.94 MB | Id, ProductId, UserId, ProfileName, HelpfulnessNumerator |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/amazon-fine-food-reviews-parquet/releases/download/v2026.12/Reviews.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("Reviews.parquet")
```

## Schema Preview (`Reviews.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Id` | `VARCHAR` |
| `ProductId` | `VARCHAR` |
| `UserId` | `VARCHAR` |
| `ProfileName` | `VARCHAR` |
| `HelpfulnessNumerator` | `VARCHAR` |
| `HelpfulnessDenominator` | `VARCHAR` |
| `Score` | `VARCHAR` |
| `Time` | `VARCHAR` |
| `Summary` | `VARCHAR` |
| `Text` | `VARCHAR` |
| `column010` | `VARCHAR` |
| `column011` | `VARCHAR` |
| `column012` | `VARCHAR` |
| `column013` | `VARCHAR` |
| `column014` | `VARCHAR` |
| `column015` | `VARCHAR` |
| `column016` | `VARCHAR` |
| `column017` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Collect live Amazon product listings, seller prices, and verified reviews via EveryInfra API.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-amzfood-a&utm_source=github&utm_medium=dataset&utm_campaign=amazon-fine-food-reviews-parquet
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset snap/amazon-fine-food-reviews and original public platform records) and enriched with reproducible refresh tooling._
