# Cleaning a Messy Supply Chain Emissions Dataset (Google Sheets)

## Overview
A data-cleaning exercise on US supply chain emission factors by industry (2018 USD).
The raw file had delimiter problems that stopped rows splitting into the right columns.

## Dataset
- 264 records: 66 commodity groups × 4 substances (carbon dioxide, methane, nitrous oxide, other GHGs)
- 7 columns: code, name, substance, unit, emission factor without margins, margins, factor with margins
- Source: ALX Data Analytics course exercise (student version)

## Problems found
| Issue | Where | Fix |
|---|---|---|
| `~`-delimited text in one column | Rows 2–21 | Split text to columns / `SPLIT(A2,"~")` |
| `\|`-delimited text, values stuck in text | Rows 226–237 | Split text to columns / `SPLIT(B226,"\|")` |
| Codes stored as text and numbers | Column A | Converted all to text |
| Typo ("inludes") and double spaces | Rows 242–245 | Find and replace |

## Method
1. Kept the raw sheet and worked on a copy
2. Fixed each delimiter group
3. Validated every row with `COUNTA` (expected 7) and `ISNUMBER`
4. Removed duplicates (none found) and exported to Excel

## Result
264 clean rows, all numeric columns validated, no duplicates.

## Before and after
![Messy data](images/before.png)
![Clean data](images/after.png)

## Files
- `Supply_chain_emissions_clean.xlsx`: cleaned dataset
- `images/`: before and after screenshots

## Key lesson
Always inspect how data was split before analysing it. One hidden delimiter can silently break results.

## Tools
Google Sheets, Gemini AI (formula support)
