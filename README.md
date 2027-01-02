> **Upstream Provenance & License Notice**: Original author: **xiaoyangyyy (GitHub)**; original source: https://github.com/xiaoyangyyy/scientific-data-catalog; original license: **No License Specified (All Rights Reserved / LICENSE=NONE)**. Processing by Open Data Benchmarks: converted source files into columnar ZSTD Parquet / UTF-8 CSV and added schema documentation. No ownership is claimed; the original upstream license governs all use and redistribution.

# Scientific Data Papers & Open Repository Links Catalog (9,300+ Articles)

> Structured catalog of Nature Scientific Data articles with direct open dataset repository URLs grouped by research field — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-21,539-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`21,539` total rows, `14.9 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/scientific-data-papers-catalog/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `scientific_data_papers_catalog.parquet` | 21,539 | 14.90 MB | [Download Parquet](https://github.com/open-data-benchmarks/scientific-data-papers-catalog/ |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `scientific_data_papers_catalog.parquet` | 21,539 | 14.90 MB | 研究方向, 英文领域, 文章数, 有数据链接, 未找到来源 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/scientific-data-papers-catalog/releases/download/v2026.12/scientific_data_papers_catalog.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("scientific_data_papers_catalog.parquet")
```

## Schema Preview (`scientific_data_papers_catalog.parquet`)

| Column | Parquet Type |
| --- | --- |
| `研究方向` | `VARCHAR` |
| `英文领域` | `VARCHAR` |
| `文章数` | `VARCHAR` |
| `有数据链接` | `VARCHAR` |
| `未找到来源` | `VARCHAR` |
| `文件夹` | `VARCHAR` |
| `publication_date` | `VARCHAR` |
| `publication_year` | `VARCHAR` |
| `title` | `VARCHAR` |
| `research_direction` | `VARCHAR` |
| `research_field` | `VARCHAR` |
| `research_domain` | `VARCHAR` |
| `research_subfield` | `VARCHAR` |
| `research_topic` | `VARCHAR` |
| `authors` | `VARCHAR` |
| `author_count` | `VARCHAR` |
| `abstract` | `VARCHAR` |
| `data_summary` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-scidata-d&utm_source=github&utm_medium=dataset&utm_campaign=scientific-data-papers-catalog) for structured `scholar` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/scientific-data-catalog and original public open records) and enriched with reproducible refresh tooling._
