# BabyNameScore: U.S. baby name trends (open data)

Three small tables behind pages on BabyNameScore: our 2027 rising-names forecast, a look at what chatbots guess the most popular names will be in 2030 to 2050, and 73 Roman and Latin name entries (72 distinct names) with 10-year birth changes.

Cite as: BabyNameScore (2026), https://www.babynamescore.com

License: CC BY 4.0 for the files in this package (see LICENSE). Underlying U.S. birth counts are public domain U.S. government data from the Social Security Administration (SSA).

All files are UTF-8 with LF line endings. Names keep their display spelling exactly. Sex is F or M, as in SSA records. A blank cell means the value is unknown or was not published, never zero.

## Files

### rising_2027_forecast.csv (126 rows)
Names we expect to climb the U.S. rankings by 2027, girls and boys. Page: https://www.babynamescore.com/baby-names-rising-2027

How the numbers were made: births_2015, births_2022 and births_2025 and the 2025 ranks are SSA national counts. The 2027 figures are our own forecast, built by BabyNameScore from U.S. birth data through 2025. It is a forecast, not a promise; the low and high columns show the range we consider likely.

| Column | Meaning |
|---|---|
| name | Name, display spelling |
| sex | F or M |
| group | Which list on the page: "Next into the top 100", "Biggest climbs in the top 500", or "Discoveries beyond the top 500" |
| position_in_group | Place on the page within that sex and group (top-100 group by forecast rank; the other two by forecast places gained) |
| rank_2025 | U.S. rank for that sex in 2025 (SSA) |
| births_2025, births_2022, births_2015 | U.S. births with that name and sex (SSA); blank if not published for that year |
| forecast_rank_2027 | Our forecast U.S. rank for that sex in 2027 |
| forecast_births_2027 | Our forecast of 2027 U.S. births |
| forecast_births_2027_low, forecast_births_2027_high | Lower and upper ends of our forecast range |
| page_url | Page where the name appears |

### time_machine.csv (480 rows)
The top 20 girls' and boys' names for 2030, 2035, 2040 and 2050 as answered by three chatbots (ChatGPT, Gemini and Claude), shown next to each name's real 2025 U.S. rank. Pages: https://www.babynamescore.com/baby-names-2030, https://www.babynamescore.com/baby-names-2035, https://www.babynamescore.com/baby-names-2040, https://www.babynamescore.com/baby-names-2050

How the numbers were made: in November 2026 we put the same question to each chatbot, giving it no data: name the twenty most popular girls' and boys' names in the United States in the target year. Each chatbot answered five times, and we merged its five answers into one list, giving more weight to higher places. These are chatbot guesses, not forecasts. The 2025 ranks are SSA national data.

| Column | Meaning |
|---|---|
| year | Target year: 2030, 2035, 2040 or 2050 |
| sex | F or M |
| list_source | Which chatbot's merged list: ChatGPT, Gemini or Claude |
| rank_in_list | Place in that merged top 20 |
| name | Name, display spelling |
| rank_2025 | Actual U.S. rank for that sex in 2025 (SSA); blank if outside the ranking we hold |
| page_url | Page for that year |

### roman_names.csv (73 rows, 72 distinct names)
Ancient Roman and Latin names with meanings and U.S. births in 2015 and 2025. August appears twice because it is used for both girls and boys. Page: https://www.babynamescore.com/roman-baby-names

How the numbers were made: 2025 births are SSA national counts. births_2015 is the 2025 count plus or minus the change published on the page, or the 2015 count the page states directly. Meanings are our own wording; where scholars disagree the meaning text says so.

| Column | Meaning |
|---|---|
| name | Name, display spelling |
| sex | F or M (the sex the row's counts are for) |
| meaning | Meaning as shown on the page |
| births_2015, births_2025 | U.S. births (SSA); blank where SSA does not publish a count under 5 |
| births_2015_note, births_2025_note | "fewer than 5" where the count is not published |
| page_url | Page where the name appears |

## Not included

Nothing from other name websites, licensed datasets or raw source files. Every figure comes from what the pages above already show.

## Questions and corrections

Visit https://www.babynamescore.com
