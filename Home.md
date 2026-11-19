# Arkansas 2022 vs 2026 Governor Race: ΔG Method (proxy version)

> **P = Democratic primary-ballot share (proxy — Arkansas has no party registration).** **2026 general-election figures are UNOFFICIAL** (not yet certified statewide; Arkansas SOS results feed v234, Nov 19 2026). Governor race only. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). It began with her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki). That audit is where the ΔG method and the reverse step come from. This wiki applies the same arithmetic to all 75 Arkansas counties. Arkansas publishes no party-registration counts (party choice on the registration form is optional), so the registration share is replaced by a primary-ballot proxy, as in the South Carolina version. Data: Arkansas Secretary of State election results ([arkansas.tally-enr.com](https://arkansas.tally-enr.com/), linked from [sos.arkansas.gov](https://www.sos.arkansas.gov/elections/research/election-results)). Population comes from the U.S. Census Bureau. Compiled Nov 19, 2026. Code and data: [Arkansas-Election-Analysis](https://github.com/mbenson8989/Arkansas-Election-Analysis).

## Contents

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method started
2. [Home](Home): this page, statewide summary and verification
3. [Bottom-Up Reverse Math](Reverse-Math): Dallas → the six largest counties → all 75 counties, then solved backward for implied extra votes
4. [Locked Arkansas Formula](Locked-Arkansas-Formula): the statewide fitted equation, the equation, the proxy, a blank template, and the Arkansas-only constants
5. [Floor and Ceiling Counties](Floor-and-Ceiling): the floor and ceiling counties, regional constants, narrowed-out counties and the over-ballot check
6. [Graphs](Graphs): slope chart, ΔG by population, the ΔS and ΔP components, forward fit, regional fits and the over-ballot check

## Statewide at a glance

| Measure | 2022 | 2026 (UNOFFICIAL general) | Change |
|---|---|---|---|
| Democratic U.S. Senate primary votes | 91,932 | 130,683 | +38,751 |
| Total primary ballots cast (all ballot types) | 457,856 | 437,247 | −20,609 |
| **P**: Democratic primary-ballot share (proxy — Arkansas has no party registration) | 20.08% | 29.89% | +9.81 pts |
| Democratic governor votes | 319,242 | 343,057 | +23,815 |
| Total ballots cast | 914,227 | 895,505 | −18,722 |
| **S**: Dem share of ballots cast | 34.92% | 38.31% | +3.39 pts |
| **G** = S − P | +14.84 | +8.42 | ΔG −6.42 |

Primaries: May 24, 2022 and March 3, 2026 (Arkansas moved its primary to March in 2026). Both primaries are official in the SOS feed.

## County results in brief

- **S rose in 66 counties and fell in 9.** County ΔS ranges from −8.89 (Franklin) to +7.67 (Sevier), median +2.17.
- **The proxy moved more than S.** P rose in 57 counties and fell in 18, from −35.59 (Dallas) to +20.29 (Columbia). Democratic Senate-primary votes rose 42% statewide while total primary ballots fell 5%.
- **ΔG tracks the proxy change.** Across counties, ΔG = −0.979 × ΔP + 2.09 (R² 0.90). ΔG rose in 27 counties and fell in 48; county median −1.28 (range −18.14 Pulaski to +39.53 Dallas).
- **Ceiling counties** (largest ΔG): Dallas (+39.53), Sevier (+21.79), St. Francis (+17.75), Calhoun (+11.18), Nevada (+10.46). **Floor counties** (lowest 2022 proxy share): Searcy (2.10%), Newton (2.38%), Cross (3.51%), Prairie (3.55%), Montgomery (3.74%). See [Floor and Ceiling Counties](Floor-and-Ceiling).
- **Residual step:** 23 counties lost Democratic Senate-primary votes and run the residual step (median residual +1.74). The other 52 are non-loss counties: raw numbers only.
- **Solved backward (hypothesis):** implied extra votes sum to 23,537 across 75 counties (30,353 on pooled statewide numbers). The proxy share rose statewide, so there is no registration-loss offset to cover.
- **Arkansas-only constants** (G = m × P/100 + b, 75 counties): 2022 m = −42.03, b = +17.57 (R² 0.65); 2026 m = −41.03, b = +17.63 (R² 0.70). See [Locked Arkansas Formula](Locked-Arkansas-Formula).
- **Over-ballot check:** **Yell County, 2022** has 5,289 governor votes against 5,033 ballots cast (256 more votes than ballots; Democratic + Republican alone exceed ballots by 161). No other county is flagged in either year, and no county has ballots or votes above registered voters. 2026: no county flagged (UNOFFICIAL data). Details on [Floor and Ceiling Counties](Floor-and-Ceiling#over-ballot-check).

## Verification: two independent passes over the raw SOS files

- **Pass A** read the bulk `FullDataFile.json` for each of the 4 elections (host results.tally-enr.com) and built county vote totals by summing precinct rows. Turnout came from the same file's county turnout block.
- **Pass B** used separate code on different files: the results API that the SOS site itself calls (host enr-results-api.totalresults.com). County vote totals came from the published county rows of `GetContestResults`; registered voters and ballots came from `GetTurnout`, read with regex.
- **Result:** 1,725 figure comparisons (75 counties × 23 figures). **1,709 matched, 16 mismatched.** All 825 comparisons for 2026 matched. Every comparison outside two counties matched (1,679 of 1,679).
- **The 16 mismatches are all in White and Conway counties, 2022 (general and primary), and all come from the bulk download file.** In that file, White's precinct rows add up to 24,278 governor votes against 23,300 ballots in its own turnout block, and Conway's to 6,952 against 6,820. Both are impossible. Pass B's figures match the White County Election Commission's certified totals (Sanders 18,010, Jones 4,613, Harrington 502) and a third published county table for all 75 counties (Pass B: 0 differences in 300 figures; Pass A: 8). Pass B's statewide primary sums equal the published statewide totals; Pass A exceeds them by exactly the White + Conway differences. These pages use the Pass B figures, marked ‡ in tables. 12 of the 16 mismatches are in figures used in calculations, and all of those are resolved. The other 4 (2022 governor-primary votes) are not used in any calculation.
- **Data problem in the SOS feed, 2022 Democratic governor primary:** the feed shows James "Rus" Russell with 11 votes; published results give him 6,421. That is why P uses the Democratic **U.S. Senate** primary, whose statewide totals match the published results in both years.

## Read this before using the numbers

- **The proxy is not registration.** It is the share of all primary ballots (Democratic, Republican and nonpartisan) that carried a vote in the Democratic U.S. Senate primary. Contested local primaries pull voters onto one party's ballot. In 2026 a new rule let only Republican or unaffiliated registrants take a Republican ballot, while the Democratic primary stayed open.
- **The ceiling counties are driven by the proxy.** Dallas's Democratic Senate-primary votes fell from 557 to 123, so P fell 35.59 points. Its S rose 3.93 points.
- **2026 general figures are UNOFFICIAL** and still changing; the SOS feed was last updated Nov 19, 2026, 10:36 AM CST.
- **A residual is not evidence of altered votes.** Candidate choice, crossover voting, turnout and primary competitiveness all move these numbers.

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Locked Arkansas Formula](Locked-Arkansas-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
