# Investment in Digital Assets of Ukrainian Agriculture in Wartime – Replication Package

*Українська версія: [README.uk.md](README.uk.md)*

[![DOI](https://zenodo.org/badge/github/1517906223.svg)](https://doi.org/10.5281/zenodo.25788422)

## Overview

This repository contains the data and calculations (primary statistical files, Excel workbooks with live formulas, CSV tables and the figure) for the article:

**Dmytro Kondratiuk.** *Investment in Digital Assets of Ukrainian Agriculture in Wartime* (*Інвестиції в цифрові активи сільського господарства України в умовах війни*).

## How to Check the Results

Open `excel/digital_investments_ua.xlsx` (English) or `excel/digital_investments_ua.uk.xlsx` (Ukrainian). No other software is needed.

1. The `Inputs` sheet holds the statistical data (blue font). The values can be compared with `data/source/` and with the primary files in `data/raw/`.
2. All other figures are live formulas (black font). Click a cell to see how it was calculated.
3. The sheets correspond to the article: `Table1_Real` – Table 1, `Fig1_Shares` – Figure 1, `Table2_Intensity` – Table 2. The `Structure_A` sheet shows the structure of investment of the agricultural sector by type of asset.

## Repository Structure

```text
.
├── data/
│   ├── raw/          # 13 primary files and MANIFEST.json (dates, sizes, SHA-256)
│   ├── source/       # national series for 2019–2025 selected from raw/
│   └── results/      # calculated tables (CSV) and their summary, tables.md
├── excel/
│   ├── digital_investments_ua.xlsx      # workbook in English
│   └── digital_investments_ua.uk.xlsx   # workbook in Ukrainian
├── CITATION.cff
├── LICENSE.md
├── README.md
└── README.uk.md
```

## Data Sources and Download Dates

| Data | Source and code | Files in `data/raw/` | Downloaded | Updated by the source |
|---|---|---|---|---|
| Capital investment by type of asset, UAH thousand, current prices | State Statistics Service of Ukraine (SSSU), `DF_CAPITAL_INVESTMENTS_A` (v3.0.1) | `ukrstat_CAPINV_NACE_A`, `_01`, `_10`, `_11` | 2026-10-10 | 2026-07-31 |
| The same | The same | `ukrstat_CAPINV_NACE_C`, `_T` | 2026-12-13 | 2026-07-31 |
| Number of active enterprises | SSSU, `DF_ECONOMY_STRUCTURAL_CHANGES_ENTERPRISE` (v13.0.0), indicator `EP_25` | `ukrstat_EP_25_NACE_A`, `_01` | 2026-10-10 | 2026-10-09 |
| The same | The same | `ukrstat_EP_25_NACE_10`, `_11` | 2026-12-13 | 2026-11-30 |
| Gross fixed capital formation in current and constant prices, consumer price index | World Bank, World Development Indicators: `NE.GDI.FTOT.CN`, `NE.GDI.FTOT.KN`, `FP.CPI.TOTL` | `wb_*.json` | 2026-12-13 | 2026-11-11 |

## How to Obtain the Data from the Statistical Sources

### State Statistics Service of Ukraine

The data can be viewed in the SSSU data bank: [capital investment by type of asset](https://stat.gov.ua/uk/explorer?urn=SSSU%3ADF_CAPITAL_INVESTMENTS_A%28~%29) and [number of active enterprises](https://stat.gov.ua/uk/explorer?urn=SSSU%3ADF_ECONOMY_STRUCTURAL_CHANGES_ENTERPRISE%28~%29).

To download a series as a CSV file, open a direct link in a browser. Capital investment of the agricultural sector (section A):

```text
https://stat.gov.ua/sdmx/workspaces/default:integration/registry/sdmx/3.0/data/dataflow/SSSU/DF_CAPITAL_INVESTMENTS_A/~/CAP_INV_UAH.*.UA00000000000000000.*.*.A._T.A
```

Number of active enterprises in agriculture (division 01):

```text
https://stat.gov.ua/sdmx/workspaces/default:integration/registry/sdmx/3.0/data/dataflow/SSSU/DF_ECONOMY_STRUCTURAL_CHANGES_ENTERPRISE/~/EP_25.UA00000000000000000.*.*.01.*.A
```

For another industry, replace its code in the link: `.A._T.A` at the end of the first link and `.01.*.A` at the end of the second one. For example, for manufacturing the first link ends with `.C._T.A`.

| Industry in the article | Code in the link |
|---|---|
| Agricultural sector (agriculture, forestry and fishing) | `A` |
| Agriculture | `01` |
| Food industry (sum of two series) | `10` and `11` |
| Manufacturing | `C` |
| Economy as a whole | `_T` |

If the browser does not return a CSV file, request it from the command line:

```bash
curl -H "Accept: application/vnd.sdmx.data+csv;version=2.0.0" -o capinv_A.csv "https://stat.gov.ua/sdmx/workspaces/default:integration/registry/sdmx/3.0/data/dataflow/SSSU/DF_CAPITAL_INVESTMENTS_A/~/CAP_INV_UAH.*.UA00000000000000000.*.*.A._T.A"
```

Download the series one at a time. The portal sometimes returns error 500 or does not respond. In that case repeat the request.

Rows to select in the downloaded files (`TIME_PERIOD` from 2019 to 2025, the value is in `OBS_VALUE`):

| Indicator | `BREAKDOWN_CATEGORY` | `BREAKDOWN` |
|---|---|---|
| Total capital investment | `_T` | `_T` |
| Software and databases | `ASST_TYPE` | `INTANG_ASSET_PURCH_SOFT` |
| Intangible assets | `ASST_TYPE` | `INTANG_ASSET` |
| Machinery and equipment | `ASST_TYPE` | `TANG_GOODS_MACH_EQUIP_INV` |
| Active enterprises, total | `_T` | `_T` |

Capital investment is given in thousands of hryvnias. An empty `OBS_VALUE` with `c` in `OBS_FLAG` means confidential data.

Files downloaded this way contain only national data, whereas some files in `data/raw/` also include other breakdowns. Their size and checksum therefore differ, but the values used in the article are the same. After an update by the SSSU the values may change.

### World Bank

Open the links in a browser (JSON format):

- https://api.worldbank.org/v2/country/UKR/indicator/NE.GDI.FTOT.CN?format=json
- https://api.worldbank.org/v2/country/UKR/indicator/NE.GDI.FTOT.KN?format=json
- https://api.worldbank.org/v2/country/UKR/indicator/FP.CPI.TOTL?format=json

The same series are available at https://data.worldbank.org by indicator code.

The investment deflator is the ratio of `NE.GDI.FTOT.CN` to `NE.GDI.FTOT.KN`, normalised to 2021 = 1. The consumer price index is normalised in the same way.

## Methodological Decisions and Limitations

- **Period 2019–2025.** Data for 2018 have no breakdown by type of asset.
- **Confidential data.** Investment of agriculture (division 01) in software in 2023 is not disclosed. The value for the agricultural sector, UAH 127.0 million in current prices, is the upper bound.
- **Territorial coverage.** From 2022 the data do not cover the territories temporarily occupied by the russian federation, which limits comparability with 2019–2021.
- **Coverage of digital spending.** Capital investment does not include current cloud subscriptions, and the electronics embedded in machinery is not shown separately.
- **Deflator.** An economy-wide investment deflator was applied, as there is no industry index. Results by the consumer price index are given for comparison.
- **Descriptive nature.** The series covers seven years, so no causal conclusions are drawn.

## Licence and Citation

Derived data, workbooks and figures are distributed under **CC BY 4.0**. The primary files in `data/raw/` remain subject to the terms of their publishers. Details: [LICENSE.md](LICENSE.md). Citation data: [CITATION.cff](CITATION.cff).
