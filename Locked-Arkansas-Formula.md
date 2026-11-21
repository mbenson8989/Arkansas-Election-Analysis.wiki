# Locked Arkansas Formula

> **P = Democratic primary-ballot share (proxy — Arkansas has no party registration).** **2026 general-election figures are UNOFFICIAL** (not yet certified statewide; Arkansas SOS results feed v234, Nov 19 2026). Governor race only. These pages measure a pattern; they make no claim about intent, fraud or cause.

## Arkansas fitted equation (final)

```
Arkansas equation:  ΔG = +2.09 + 0.98 × (Dem primary-proxy drop, points)
Four decimals:      ΔG = +2.0947 + 0.9792 × (Dem primary-proxy drop, points)
```

| Item | Rounded | 4 decimals |
|---|---|---|
| Constant (intercept) | +2.09 | +2.0947 |
| Constant standard error | 0.33 | 0.3306 |
| Multiplier (slope) | 0.98 | 0.9792 |
| Multiplier standard error | 0.04 | 0.0378 |
| R² | 0.90 | 0.9018 |
| n (counties) | 75 | 75 |

Fitted by least squares across all 75 counties (n = 75): 2022 to 2026 governor race, ballots-cast denominator, locked gap formula. **Proxy:** Arkansas has no party registration, so the registration share is replaced by P = Democratic primary-ballot share (proxy — Arkansas has no party registration): Democratic U.S. Senate primary votes ÷ total primary ballots cast. Primary-proxy drop = P 2022 − P 2026, in points (negative where the proxy rose). 2026 general-election figures are UNOFFICIAL; this line should be re-fitted after certification.

**What it means:** across Arkansas's counties, each 1-point drop in the Democratic primary-proxy share goes with about 0.98 points of ΔG, starting from about +2.09 when the proxy does not change. Where the proxy rose, the drop is negative and ΔG falls by about the same amount. The fit explains about 90% of the county-to-county differences in ΔG. This line describes the county pattern; it does not prove anything.

**Worked example: Pulaski** (largest county). P went from 45.28 to 64.09, a primary-proxy drop of −18.8099 points (the proxy rose). Predicted ΔG = +2.0947 + 0.9792 × (−18.8099) = −16.32. Actual ΔG = −18.14. Difference from the fitted line (actual − predicted) = −1.82. This difference is not the line-11 residual in the template below, which is ΔG minus the proxy-share loss and applies only to counties that lost Democratic Senate-primary votes.

## Share form: S = m × (D/100) + b

```
2022:              S = 57.97 × (D/100) + 17.57
2026 (UNOFFICIAL): S = 58.97 × (D/100) + 17.63
```

- **S** = Democratic governor votes ÷ total ballots cast × 100 (the county's Democratic share of ballots, %).
- **D** = Democratic primary-share **stand-in**, not party registration: Democratic U.S. Senate primary votes ÷ total primary ballots cast × 100 (the same P used everywhere in this wiki). Arkansas has no party registration, so D is never an official registration share.

| Item | 2022 | 2026 (UNOFFICIAL) |
|---|---|---|
| Multiplier m (SE) | 57.97 (3.57) | 58.97 (3.17) |
| Offset b (SE) | +17.57 (0.89) | +17.63 (0.91) |
| R² | 0.783 | 0.826 |
| Mean absolute residual (pts) | 3.98 | 3.98 |
| Largest residual (pts) | +16.53 (Pulaski) | +15.54 (Dallas) |
| RMSE (pts) | 5.21 | 5.17 |
| n (counties) | 75 | 75 |

Fitted by least squares across all 75 counties, each weighted equally; residual = actual S − predicted S. **This is the same line as the locked gap form below, rewritten.** Because G = S − D, the gap-form constants G = m × (D/100) + b convert to the share form by adding 100 to m and keeping b: 2022 −42.03 + 100 = 57.97; 2026 −41.03 + 100 = 58.97. The residuals are identical in both forms, so the scatter points and fit lines on [Graphs](Graphs#5-forward-fit-arkansas-only-constants) show the same county residuals. **Do not plug the gap-form m (about −42) into the share form:** that predicts S badly (mean absolute residual 18.11 points in 2022 and 21.42 in 2026).

**Worked example: Pulaski.** 2022: D = 45.28, predicted S = 57.9722 × 0.4528 + 17.5682 = 43.82; actual S = 60.34; residual +16.53. 2026: D = 64.09, predicted S = 58.9690 × 0.6409 + 17.6318 = 55.42; actual S = 61.01; residual +5.59.

![Share form: S vs D (Democratic primary-share stand-in) with the all-county least-squares line, 2022 and 2026 (2026 UNOFFICIAL).](https://raw.githubusercontent.com/mbenson8989/Arkansas-Election-Analysis/main/AR_Share_Form_S_vs_D_2022_2026.png)

*Share form: S vs D (Democratic primary-share stand-in) with the all-county least-squares line, 2022 and 2026 (2026 UNOFFICIAL).*

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total ballots cast × 100. Ballots cast is the SOS county turnout figure.
- **P** (Democratic primary-ballot share (proxy — Arkansas has no party registration)) = Democratic U.S. Senate primary votes ÷ total primary ballots cast × 100, from the same year's preferential primary (May 24, 2022; March 3, 2026).
- **G** = S − P
- **ΔG** = G(2026) − G(2022) = (S2026 − S2022) − (P2026 − P2022)
- **Reverse step (residual).** Run it only where Democratic Senate-primary votes fell. Residual = ΔG − \|P2026 − P2022\|.
- **Solved backward: implied extra votes** = D2026 − (S2022 ÷ 100) × ballots2026
- **Primary-scaled gap** (the Nebraska wiki's "gap in votes" line, for comparison) = D2026 − D2022 × (DemPrimary2026 ÷ DemPrimary2022)

### Why this proxy

- Arkansas has no meaningful party registration to count: party choice on the registration form is optional, and the SOS publishes no registration totals by party.
- The SOS files give one ballots-cast figure per county for the whole primary (Democratic, Republican and nonpartisan judicial ballots together). They do not give ballots by party. The denominator is that total, so P is the Democratic share of **all** primary ballots.
- The numerator needs a Democratic contest that is statewide and contested in both years. The governor primary fails: the 2026 Republican governor primary was not on the ballot (Sanders was unopposed), and the SOS feed's 2022 Democratic governor primary is missing almost all of James "Rus" Russell's 6,421 votes. The Democratic U.S. Senate primary was contested statewide in both years (2022: James, Whitfield, Foster; 2026: Shoffner, Dunbar), and its statewide totals in the feed match the published results exactly (91,932 and 130,683).
- Senate-primary votes undercount Democratic ballots by the Democratic voters who skipped that race.
- Sensitivity: using the two-party Senate-primary share (Dem ÷ (Dem + Rep), South Carolina style) instead gives county ΔG values that correlate 0.992 with the main ones.

## Blank template

| Line | Item | 2022 | 2026 |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast (SOS county turnout) | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic U.S. Senate primary votes **[PROXY]** | ______ | ______ |
| 5 | Total primary ballots cast **[PROXY]** | ______ | ______ |
| 6 | P = line 4 ÷ line 5 × 100 **[PROXY: not party registration]** | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 | | ______ |
| 9 | Proxy-share change = P 2026 − P 2022 | | ______ |
| 10 | Did Democratic Senate-primary votes fall? (line 4: 2026 < 2022) | | Yes / No |
| 11 | If yes: residual = line 8 − \|line 9\| | | ______ |
| 12 | Implied extra votes = line 1 (2026) − line 3 (2022) ÷ 100 × line 2 (2026) | | ______ |
| 13 | Primary-scaled gap = line 1 (2026) − line 1 (2022) × (line 4 2026 ÷ line 4 2022) | | ______ |
| 14 | Fitted G for this county = m × (line 6 ÷ 100) + b, Arkansas constants for that year | ______ | ______ |
| 15 | Distance from the Arkansas line = line 7 − line 14 | ______ | ______ |

## Worked example: Dallas (ceiling county, lost Democratic primary voters)

| Line | Item | 2022 | 2026 |
|---|---|---|---|
| 1 | Democratic governor votes | 732 | 674 |
| 2 | Total ballots cast | 2,106 | 1,742 |
| 3 | S | 34.76 | 38.69 |
| 4 | Democratic U.S. Senate primary votes [PROXY] | 557 | 123 |
| 5 | Total primary ballots [PROXY] | 1,239 | 1,314 |
| 6 | P [PROXY] | 44.96 | 9.36 |
| 7 | G | −10.20 | +29.33 |
| 8 | ΔG | | +39.53 |
| 9 | Proxy-share change | | −35.59 |
| 10 | Primary votes fell? | | Yes (557 → 123) |
| 11 | Residual | | +3.93 |
| 12 | Implied extra votes | | +69 |
| 13 | Primary-scaled gap | | +512 |
| 14 | Fitted G | −1.33 | +13.79 |
| 15 | Distance from the Arkansas line | −8.87 | +15.54 |

## Arkansas-only constants (forward fit)

The forward surplus equation is fit by least squares across all 75 Arkansas counties, each county weighted equally: **G = m × (P ÷ 100) + b**. It uses Arkansas data only. No other state's constant is reused. The same fit in share form (S = m × (D/100) + b, D = the primary-share stand-in) is in [Share form](#share-form-s--m--d100--b) above.

| Fit | n | m (SE) | b (SE) | R² | Residual SE | Within ±1 / ±2 / ±3 pts | Median abs. residual |
|---|---|---|---|---|---|---|---|
| 2022, all counties | 75 | −42.03 (3.57) | +17.57 (0.89) | 0.655 | 5.28 | 20% / 37% / 51% | 2.98 |
| 2026, all counties (UNOFFICIAL) | 75 | −41.03 (3.17) | +17.63 (0.91) | 0.697 | 5.25 | 19% / 36% / 49% | 3.32 |
| 2022, narrowed | 65 | −34.81 (4.95) | +16.60 (0.86) | 0.440 | 4.29 | 28% / 45% / 58% | 2.38 |
| 2026, narrowed | 65 | −25.01 (4.32) | +14.96 (0.87) | 0.347 | 3.95 | 25% / 45% / 62% | 2.70 |
| 2022, ballot-weighted | 75 | −17.07 (4.38) | +17.68 (1.14) | 0.172 | 8.27 | 11% / 19% / 32% | 4.26 |
| 2026, ballot-weighted | 75 | −30.82 (2.33) | +16.68 (0.86) | 0.706 | 5.74 | 21% / 44% / 47% | 3.22 |
| 2022 + 2026 pooled | 150 | −41.41 (2.35) | +17.58 (0.63) | 0.678 | 5.23 | 19% / 35% / 49% | 3.11 |

**The locked Arkansas constants are the all-county fits: 2022 m = −42.03, b = +17.57; 2026 m = −41.03, b = +17.63.** The 2026 constant is built on UNOFFICIAL general-election figures and should be re-locked after certification. Narrowed fits leave out Chicot, Dallas, Desha, Franklin, Jefferson, Lee, Phillips, Pulaski, Sevier, Washington (see [Floor and Ceiling Counties](Floor-and-Ceiling#counties-narrowed-out-of-the-fit)).

- **The 2022 and 2026 lines are almost the same.** In a pooled model with year terms, the slope changes by +1.00 (p = 0.83) and the intercept by +0.06 (p = 0.96).
- **What m means.** G already contains −P, so m = −100 would mean S does not move with P at all. Arkansas's m of −42.03 (2022) and −41.03 (2026) means S rises roughly 0.58 to 0.59 points for each point of proxy share. It is not an "injection multiplier."
- **Reverse-factoring constant across counties.** Regressing ΔG on ΔP gives ΔG = −0.979 × ΔP + 2.09 (SE of intercept 0.33; R² 0.902; residual SE 2.66). A slope close to −1 means ΔG moves almost point for point, in the opposite direction, with ΔP. The intercept, **+2.09 points**, is the typical county rise in S once the proxy change is removed.

## Rules for using this formula

1. **Always label P as a proxy.** Arkansas has no party registration. Every table and chart that uses P must say so.
2. **If a county lost Democratic Senate-primary voters, run the residual step.** In Arkansas that is 23 counties. The other 52 are **non-loss counties** and get raw numbers only.
3. **The starting point is different in every state.** Arkansas's constants come from Arkansas's own counties. Its P is a primary share, so its G values aren't comparable with states that have real party registration.
4. **Always pull out the ceiling and floor counties.** In Arkansas the ceiling county is Dallas (+39.53), and the lowest ΔG is Pulaski (−18.14). The floor (most Republican baseline) is Searcy, Newton, Cross, Prairie, Montgomery. See [Floor and Ceiling Counties](Floor-and-Ceiling).
5. **Re-run after certification.** The 2026 general figures are UNOFFICIAL.

**Terms used in this wiki** (full definitions on [Floor and Ceiling Counties](Floor-and-Ceiling#terminology)):
- **Ceiling counties**: the five largest ΔG (Dallas, Sevier, St. Francis, Calhoun, Nevada).
- **Floor counties**: the most Republican baseline, the five lowest 2022 proxy shares (Searcy, Newton, Cross, Prairie, Montgomery).
- **Non-loss counties**: no drop in Democratic Senate-primary votes (52 counties). Raw numbers only.
- **Narrowed-out counties**: counties that distort the fit (Chicot, Dallas, Desha, Franklin, Jefferson, Lee, Phillips, Pulaski, Sevier, Washington).

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
