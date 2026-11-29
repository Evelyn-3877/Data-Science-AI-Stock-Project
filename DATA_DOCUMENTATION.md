# Phase 3 — Data Documentation

The [project data ZIP](ai-data-science-data.zip) contains 52 CSV files covering ChatGPT, Google Gemini, DeepSeek, and Meta Muse. Each event folder contains six stock-price files, one public-interest file, and six stock-search-interest files. The stock files cover AMD, AMZN, AVGO, META, MSFT, and NVDA. These datasets support comparisons from the event date through 20 trading days afterward.

## Dataset sizes

Each entry gives the number of files and the number of data rows × columns **per file**. Row counts exclude headers and export metadata.

| Event | Stock prices | Public interest | Stock search interest |
| --- | --- | --- | --- |
| ChatGPT | 6 files, 35 × 2 each | 1 file, 52 × 2 | 6 files, 52 × 2 each |
| Google Gemini | 6 files, 35 × 2 each | 1 file, 53 × 2 | 6 files, 53 × 2 each |
| DeepSeek | 6 files, 35 × 2 each | 1 file, 55 × 2 | 6 files, 55 × 2 each |
| Meta Muse | AMD is 35 × 2. The other 5 files are 38 × 2 each. | 1 file, 51 × 2 | 6 files, 51 × 2 each |

## Sources and columns

| Dataset | Source | Columns |
| --- | --- | --- |
| Stock prices | Fidelity historical closing-price CSV exports, stored in the stock-price subfolder for each event. | `Date` is the trading-session date stored as a UTC timestamp. `Close` is the closing price in U.S. dollars. |
| Public interest | Google Trends exports for the AI announcement search terms. | `Time` is the calendar date. The second column (`ChatGPT`, `google gemini`, `DeepSeek`, or `Meta Muse`) is the daily relative search-interest score for that term. |
| Stock search interest | Google Trends exports for stock-related queries such as `NVDA stock`. | `Time` is the calendar date. The second column is named for the search query and holds its daily relative search-interest score. |

The event study also uses a separate local export, `Benchmarks SPY QQQ SOXX.csv`, outside the 52-file ZIP. It has **992 rows × 4 columns**. `Date` is the trading-session date. `SPY`, `QQQ`, and `SOXX` are the respective ETF closing prices in U.S. dollars. SPY is the main benchmark, and QQQ is used to check whether results change when using a different benchmark. The original benchmark data provider was not recorded.

## Data quality and limitations

- **File checks.** The 52 archived CSVs and the separate benchmark file have no blank data cells or repeated dates within a file.
- **Trading days and calendar days.** Price files follow trading sessions, while search data include weekends and holidays. Match the series by date. Five Meta Muse price files contain extra sessions, so restrict comparisons to the same event window.
- **Stock price adjustments.** The exports label the price field `Close`. Their dividend and split adjustment conventions are undocumented, which can affect comparisons across dates.
- **Search-interest scale.** Google Trends scores run from 0 to 100 and are scaled within each export. A zero can reflect low search volume. Scores from separate exports may represent different search volumes even when the numbers match. Stock-related searches may also reflect earnings or other news. [Google Trends methodology](https://support.google.com/trends/answer/4365533?hl=en)
- **Sample and event timing.** The study covers four events and a small set of related U.S. stocks. Other news can affect stock prices during the same window. The DeepSeek analysis uses January 27, 2025, as the main market-reaction date, so results can depend on the choice of event date.
