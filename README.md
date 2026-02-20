# Credit Rating Database

## Overview
Consolidated credit rating dataset combining multiple sources:
- **1,150,624 total observations** (credit rating data points)
- **5,820 unique companies**
- **5,003 companies with SEC CIK** (ready for 10-K downloads)
- **Date range:** 1993-2018 (25 years)

## Files

### master_credit_ratings_database.csv (91.6 MB)
Unified dataset combining all sources with columns:
- `cik` - SEC Central Index Key
- `company_name` - Company name
- `ticker` - Stock ticker
- `sector` - Industry sector
- `rating` - Credit rating (S&P, Moody's, Fitch, Egan-Jones)
- `rating_agency` - Rating agency name
- `rating_date` - Date of rating
- `source` - Data source
- `gvkey` - Compustat GVKEY (where applicable)

### master_cik_list.txt (201 KB)
List of 5,003 unique SEC CIKs ready for 10-K filings download.

### gvkey_cik_mapping.csv (1.8 MB)
GVKEY-to-CIK mapping table (48,517 mappings) from farr R package.

## Data Sources

| Source | Observations | Companies | Date Range | 2018 Data |
|--------|-------------|-----------|------------|
| Compustat | 1,139,866 | 4,106 | 1993-2018 |
| Kaggle | 7,805 | 1,377 | 2010-2016 | - |
| file_22 | 1,833 | 593 | 2005-2016 | - |
| Bloomberg Bonds | 467 | 86 | 1999-2018 | ✓ 45 obs |

## Rating Distribution (Top 15)

| Rating | Count |
|--------|-------|
| A- | 130,148 |
| BBB | 120,713 |
| BBB+ | 119,062 |
| A | 108,588 |
| A+ | 96,346 |
| BBB- | 94,460 |
| AA- | 70,400 |
| BB- | 67,151 |
| B+ | 66,764 |
| BB | 60,338 |
| BB+ | 54,887 |
| B | 45,667 |
| AA | 28,636 |
| B- | 24,233 |
| AAA | 18,074 |

## Distressed/Default Ratings

| Rating | Count |
|--------|-------|
| CCC+ | 9,165 |
| D (default) | 6,295 |
| CCC | 4,175 |
| CC | 1,890 |
| CCC- | 1,555 |
| SD (selective default) | 1,463 |
| C | 19 |

**Total distressed/default:** 23,099 observations

## Usage

This dataset is designed for:
- Credit risk modeling
- Machine learning (combining ratings with 10-K text data)
- Historical credit analysis
- Financial research

## S3 Backup

Full dataset also available at:
`s3://financial-model-report-templates/credit-ratings/`

## Created

2026-02-20 04:48:55 UTC

