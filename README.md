In 1981, 97% of people in China lived on less than $3 a day; by 2020 almost nobody did. Worldwide it was about 820 million people in 2024, seven in ten of them in sub-Saharan Africa. World Bank estimates of extreme poverty for the world and its regions since 1981, and for 172 countries by survey year.

## Coverage and sources

How many people live in extreme poverty, and where? This dataset gives the World Bank's official estimates from its Poverty and Inequality Platform (PIP), September 2026 release (data version `20260922_2021_01_02_PROD`), measured in 2021 purchasing power parity (PPP) dollars per person per day. It has the share and number of people below the international poverty line of $3.00 a day, and below the higher $4.20 and $8.30 lines, for the world and its regions every year from 1981 to 2026, and country estimates for every household survey year from 1963 to 2025 (172 economies). Shares are ratios from 0 to 1; counts are people.

This is a frozen snapshot taken on 2026-11-22. It will not change when PIP publishes new releases, which revise past years too.

In 2024, the latest year PIP reports regional estimates (2025–26 are nowcasts), 824,298,368 people (10.1% of the world) lived on less than $3.00 a day. PIP's nowcast for 2026 is 810,946,777 (9.8%).

## What stands out

Extreme poverty has become concentrated in one region. In 1990, 2,300,636,087 people lived below $3.00 a day, and 320,618,795 of them (13.9%, about 1 in 7) were in Sub-Saharan Africa. In 2024 the world total was 824,298,368, and 580,628,061 of them (70.4%, about 7 in 10) were in Sub-Saharan Africa. Outside Sub-Saharan Africa the number fell by 87.7%, from 1,980,017,292 to 243,670,307; inside it, the number rose by 81.1%, even though the share of the region's people in extreme poverty fell from 61.5% to 45.0%: its population grew faster than the share fell. Both years are measured on the same 2021 PPP basis and $3.00 line. That line change raised Sub-Saharan Africa's measured poverty more than most regions' (the World Bank revised the region's 2022 rate from 37.0% to 45.5%), so the concentration looks sharper than in older $2.15 figures.

## Stories from this data

- [The world was ending extreme poverty. Why has it stalled?](https://datahub.io/blog/poverty-stall): For a generation the share of people living in extreme poverty fell by about a point a year. In the seven years since 2019 it has fallen by one point in all.

## Data

- `data/aggregates.csv`: `region_code`, `region_name`, `region_type`, `year`, `poverty_line`, `headcount_ratio`, `pop_in_poverty`, `population`, `poverty_gap`, `mean`, `estimate_type`. One row per region, year (1981 to 2026) and poverty line (3, 4.2, 8.3): the world, the seven World Bank regions (which add up to the world) and the two halves of Sub-Saharan Africa (AFE eastern and southern, AFW western and central; do not add these to the regions). 1,380 rows.
- `data/country-surveys.csv`: `country_code`, `country_name`, `region_code`, `year`, `survey_year`, `reporting_level`, `welfare_type`, `poverty_line`, `headcount_ratio`, `poverty_gap`, `mean`, `median`, `gini`, `population`, `survey_acronym`, `survey_coverage`, `distribution_type`, `survey_comparability`. One row per survey estimate and poverty line: 2,588 estimates for 172 economies, each at three lines, 7,764 rows. To get the latest figure for a country, take its newest `year` with `reporting_level` national (Argentina has urban data only).

How the numbers are made, and what to watch for:

- **Survey years and lined-up years.** Country poverty rates come from household surveys of income or consumption, which most countries run only every few years. The country table has survey years only. For the world and regional series, PIP "lines up" every country to each year, interpolating between surveys or extrapolating from the nearest one using growth in national accounts, and assumes countries with no survey have their region's average rate.
- **`estimate_type`.** PIP labels each regional figure `actual`, `projection` or `nowcast`. `nowcast` (2025 and 2026) is model-based, beyond the latest survey data. `projection` marks region-years with thin survey coverage (PIP's API labels region-years that fall below its survey-coverage rule, and are censored on the PIP site, as projection), where the figure rests mostly on extrapolation: for example Sub-Saharan Africa and Europe and Central Asia before 1990, and South Asia from 2015 to 2019 (PIP has no national survey for India between 2011 and 2022). The world figure for 2019 is also labelled `projection`. Treat both labels as less certain.
- **The 2021 PPP revision and the new lines.** In June 2025 the World Bank moved from 2017 to 2021 PPPs and raised the international poverty line from $2.15 to $3.00 a day, the lower-middle-income line from $3.65 to $4.20 and the upper-middle-income line from $6.85 to $8.30. The World Bank says most of the change in the line from $2.15 to $3.00 is explained by changes in the underlying national poverty lines. The revision raised measured extreme poverty: the World Bank's own estimate for 2022 went from 9.0% (713 million people) to 10.5% (838 million), a change that also includes new survey data. So these figures are not comparable with $2.15 or $1.90 figures in older publications; every year back to 1981 is recalculated here on the new basis.
- **Breaks within countries.** A change in `survey_comparability` marks a new survey design or welfare measure. India's 2022 and 2023 surveys (HCES) use a new questionnaire and are not comparable with its 2011 survey; much of South Asia's recent fall rests on them.
- **Income and consumption** measures are not directly comparable: richer countries mostly measure income, poorer ones consumption.
- Ratios are rounded to 6 decimal places and dollar amounts to 4; counts are as published, except that PIP's survey populations are fractional and are rounded to whole people in the CSV.

## Source and licence

Source: World Bank, [Poverty and Inequality Platform](https://pip.worldbank.org) (PIP), version 20260922_2021_01_02_PROD, retrieved through the [PIP API](https://pip.worldbank.org/api) on 22 November 2026. The raw API files are archived unchanged in `archive/` in the GitHub repository with their checksums; `scripts/fetch.mjs` downloads them (pinned to this version) and `scripts/build.mjs` rebuilds the CSVs. The numbers are as published, reshaped into long tables and rounded as noted above.

Licence: Creative Commons Attribution 4.0 (CC-BY-4.0). The World Bank Data Catalog lists the [Poverty and Equity Database (Poverty and Inequality Platform)](https://datacatalog.worldbank.org/search/dataset/0038020/poverty-and-equity-database-poverty-and-inequality-platform) as "licensed under Creative Commons Attribution 4.0", and its [licensing page](https://datacatalog.worldbank.org/public-licenses) says CC-BY 4.0 "is the default license for all Datasets produced by the World Bank itself". Please credit: World Bank, Poverty and Inequality Platform (version 20260922_2021_01_02_PROD), via DataHub.
