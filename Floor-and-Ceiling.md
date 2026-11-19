# Floor and Ceiling Counties

> **P = Democratic primary-ballot share (proxy — Arkansas has no party registration).** **2026 general-election figures are UNOFFICIAL** (not yet certified statewide; Arkansas SOS results feed v234, Nov 19 2026). Governor race only. These pages measure a pattern; they make no claim about intent, fraud or cause.

## How to read floor and ceiling counties

- **Ceiling counties** have the five largest ΔG. All five lost Democratic Senate-primary votes, so their ΔG is mostly a fall in the proxy, not a rise in S.
- **Floor counties** have the most Republican baseline: the five lowest 2022 proxy shares.
- The lowest ΔG in the state is Pulaski (−18.14), where the proxy rose sharply.

## Terminology

- **Ceiling counties**: the five largest ΔG: Dallas, Sevier, St. Francis, Calhoun, Nevada.
- **Floor counties**: the five lowest 2022 proxy shares P: Searcy, Newton, Cross, Prairie, Montgomery.
- **Non-loss counties**: no drop in Democratic Senate-primary votes from 2022 to 2026 (52 counties). Raw numbers only.
- **Loss counties**: Democratic Senate-primary votes fell (23 counties). These run the residual step.
- **Narrowed-out counties**: counties left out of the narrowed fit because they distort it (Chicot, Dallas, Desha, Franklin, Jefferson, Lee, Phillips, Pulaski, Sevier, Washington).

## Ceiling and floor detail

**Ceiling counties (largest ΔG)**

| County | Region | Population | P 2022 → 2026 [PROXY] | S 2022 → 2026 | ΔP | ΔS | ΔG | Lost Dem primary votes? |
|---|---|---|---|---|---|---|---|---|
| Dallas† | South | 6,011 | 44.96% → 9.36% | 34.76% → 38.69% | −35.59 | +3.93 | +39.53 | Yes |
| Sevier† | South | 15,758 | 15.57% → 1.45% | 21.21% → 28.88% | −14.12 | +7.67 | +21.79 | Yes |
| St. Francis† | Northeast | 21,800 | 60.03% → 46.91% | 49.14% → 53.78% | −13.12 | +4.63 | +17.75 | Yes |
| Calhoun† | South | 4,632 | 18.93% → 10.74% | 20.24% → 23.22% | −8.20 | +2.99 | +11.18 | Yes |
| Nevada† | South | 7,942 | 38.73% → 30.48% | 31.30% → 33.51% | −8.25 | +2.21 | +10.46 | Yes |

**Floor counties (lowest 2022 proxy share)**

| County | Region | Population | P 2022 → 2026 [PROXY] | S 2022 → 2026 | ΔP | ΔS | ΔG | Lost Dem primary votes? |
|---|---|---|---|---|---|---|---|---|
| Searcy | Northwest | 7,848 | 2.10% → 4.36% | 15.34% → 17.91% | +2.26 | +2.57 | +0.31 | No |
| Newton | Northwest | 7,026 | 2.38% → 8.41% | 17.89% → 20.63% | +6.03 | +2.74 | −3.29 | No |
| Cross | Northeast | 16,186 | 3.51% → 10.85% | 23.48% → 29.78% | +7.34 | +6.30 | −1.04 | No |
| Prairie | Central | 7,923 | 3.55% → 3.83% | 17.03% → 18.22% | +0.28 | +1.20 | +0.91 | No |
| Montgomery | Central | 8,579 | 3.74% → 4.37% | 18.01% → 18.11% | +0.63 | +0.09 | −0.54 | No |

**Lowest five ΔG**: Pulaski (−18.14), Columbia (−16.34), Franklin (−15.51), Jefferson (−13.55), Faulkner (−12.21).

## Regional constants

Regions group Arkansas's eight planning and development districts (Ark. Code § 14-166-202) into four: Northwest (Northwest + Western), Central (Central + West Central), Northeast (White River + East), South (Southwest + Southeast).

| Region | Year | n | m | b | R² |
|---|---|---|---|---|---|
| Northwest | 2022 | 15 | +32.85 | +11.84 | 0.29 |
| Central | 2022 | 16 | +0.49 | +13.51 | 0.00 |
| Northeast | 2022 | 22 | −47.35 | +17.71 | 0.90 |
| South | 2022 | 22 | −45.41 | +16.80 | 0.72 |
| Northwest | 2026 | 15 | −10.37 | +12.55 | 0.04 |
| Central | 2026 | 16 | −28.67 | +15.48 | 0.86 |
| Northeast | 2026 | 22 | −40.98 | +16.54 | 0.78 |
| South | 2026 | 22 | −53.69 | +22.24 | 0.84 |

- **2022:** separate regional lines fit better than one statewide line (p = 0.0000002; 0.0012 after narrowing).
- **2026:** p = 0.0055 with all counties, 0.61 after narrowing: the regional difference rests on the narrowed-out counties.
- **ΔG by region (median):** Northwest −2.61, Central −1.82, Northeast −2.04, South +1.01. Kruskal-Wallis p = 0.15: no clear regional difference in ΔG.

## Counties narrowed out of the fit

Rule: Cook's distance > 4/n (0.053) or absolute externally studentized residual > 2.5, in either year's fit.

| County | Cook's D 2022 | Studentized 2022 | Cook's D 2026 | Studentized 2026 | P 2022 | G 2022 | P 2026 | G 2026 |
|---|---|---|---|---|---|---|---|---|
| Chicot | 0.035 | −0.73 | 0.142 | −1.37 | 65.34 | −13.51 | 78.42 | −21.21 |
| Dallas | 0.072 | −1.75 | 0.084 | +3.17 | 44.96 | −10.20 | 9.36 | +29.33 |
| Desha | 0.218 | −1.85 | 0.126 | −1.46 | 65.47 | −18.98 | 71.92 | −19.07 |
| Franklin | 0.000 | −0.04 | 0.049 | −2.63 | 7.75 | +14.10 | 14.37 | −1.41 |
| Jefferson | 0.117 | +1.63 | 0.000 | +0.08 | 56.98 | +1.77 | 72.70 | −11.78 |
| Lee | 0.271 | −1.88 | 0.131 | −1.41 | 70.08 | −20.93 | 74.74 | −19.96 |
| Phillips | 0.039 | −0.72 | 0.145 | −1.35 | 68.93 | −14.94 | 79.84 | −21.68 |
| Pulaski | 0.255 | +3.44 | 0.054 | +1.11 | 45.28 | +15.06 | 64.09 | −3.08 |
| Sevier | 0.007 | −1.03 | 0.057 | +2.05 | 15.57 | +5.64 | 1.45 | +27.42 |
| Washington | 0.073 | +2.81 | 0.048 | +1.67 | 29.98 | +19.00 | 45.24 | +7.58 |

## Over-ballot check

Checks in each year: total governor votes > ballots cast; Democratic + Republican governor votes > ballots cast; ballots cast > registered voters; governor votes > registered voters; Democratic + Republican Senate-primary votes > primary ballots.

| Check | 2022 | 2026 (UNOFFICIAL) |
|---|---|---|
| Governor votes > ballots cast | Yell | none |
| Dem + Rep governor votes > ballots cast | Yell | none |
| Ballots cast > registered voters | none | none |
| Governor votes > registered voters | none | none |
| Dem + Rep Senate-primary votes > primary ballots | none | none |
| Closest margin, ballots − governor votes | Yell (−256) | Calhoun (+11) |

- **Yell County, 2022 (flag):** 5,289 governor votes (4,172 Sanders, 1,022 Jones, 95 Harrington) against 5,033 ballots cast and 9,962 registered voters. Both passes and the published county table show the same vote counts. Every other statewide race in Yell also has more votes than 5,033, so the published ballots-cast figure looks too low rather than one race too high. Yell's 2022 S (20.31%) is computed on that ballots figure.
- **SOS bulk file (Pass A), 2022:** White and Conway precinct rows also exceed their own ballots cast (see [Home](Home)). These are file errors; the certified county totals do not exceed ballots.

## Data sources

| Data | Source | Link |
|---|---|---|
| 2022 general (election 1844) | Arkansas SOS results system | https://arkansas.tally-enr.com/#election=1844 |
| 2022 preferential primary, May 24 (election 1843) | Arkansas SOS results system | https://arkansas.tally-enr.com/#election=1843 |
| 2026 general, Nov 3 (UNOFFICIAL; feed v234) | Arkansas SOS results system | https://arkansas.tally-enr.com/#election=11b07106-031e-4d7c-911a-d01fb473d6dd |
| 2026 preferential primary, Mar 3 (feed v3318, official) | Arkansas SOS results system | https://arkansas.tally-enr.com/#election=7f77a178-af02-40ec-92db-c5cc50882c68 |
| Pass A bulk files | FullDataFile.json per election | https://results.tally-enr.com/results/arkansas/1844/FullDataFile.json (same pattern for each election) |
| Pass B API files | GetContestResults, GetTurnout, GetElectionInfo, GetContestSearchList | https://enr-results-api.totalresults.com/Turnout/GetTurnout?cId=arkansas&electionID=1844 (same pattern) |
| Election list | Arkansas SOS election results page | https://www.sos.arkansas.gov/elections/research/election-results |
| White County certified 2022 totals (check) | White County Citizen, Nov 18, 2022 | https://www.whitecountycitizen.com/official-general-election-results-for-white-county/article_f6723bd8-8f0f-5a19-979e-da6c15e93f2e.html |
| Third county table and statewide primary totals (check) | Wikipedia 2022 and 2026 governor and U.S. Senate election articles | https://en.wikipedia.org/wiki/2022_Arkansas_gubernatorial_election |
| Party choice optional | EAC NVRA state instructions, Arkansas | https://www.eac.gov/nvra-instructions-arkansas-english |
| County population, July 1, 2025 (sort order only) | U.S. Census Bureau Vintage 2025 estimates | https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv |
| Regions | Ark. Code § 14-166-202 planning and development districts | https://law.justia.com/codes/arkansas/title-14/subtitle-10/chapter-166/subchapter-2/section-14-166-202/ |

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked Arkansas Formula](Locked-Arkansas-Formula) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
