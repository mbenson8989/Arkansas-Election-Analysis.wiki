# Bottom-Up Reverse Math

> **P = Democratic primary-ballot share (proxy — Arkansas has no party registration).** **2026 general-election figures are UNOFFICIAL** (not yet certified statewide; Arkansas SOS results feed v234, Nov 19 2026). Governor race only. These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic at three levels: one county, then the six largest, then the whole state. It is then solved backward for implied extra votes. S = Democratic governor votes ÷ total ballots cast. The method comes from the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska.

## Step 1: Dallas County (the ceiling county)

| Step | Value |
|---|---|
| Democratic share of ballots (S) | 34.76% (2022: 732 of 2,106) → 38.69% (2026: 674 of 1,742): **+3.93 points** |
| Proxy P [Democratic primary-ballot share (proxy — Arkansas has no party registration)] | 44.96% (557 of 1,239) → 9.36% (123 of 1,314): **−35.59 points** |
| ΔG = ΔS − ΔP | 3.93 − (−35.59) = **+39.53 points**, the largest in Arkansas |
| Reverse step: ΔG − proxy-share loss | 39.53 − 35.59 = **+3.93** (the residual) |
| Implied extra votes | 674 − 34.76% × 1,742 = **about +69** |
| Primary-scaled gap (Nebraska "gap in votes", for comparison) | 674 − 732 × (123 ÷ 557) = about +512 |

Dallas's ΔG is large because its proxy share collapsed: Democratic Senate-primary votes fell from 557 to 123 while total primary ballots went from 1,239 to 1,314. Its residual, +3.93, is close to the state's typical ΔS (median +2.17).

## Step 2: the six largest counties

Largest to smallest population.

| County | Population | Dem Senate primary 2022 → 2026 [PROXY] | P 2022 → 2026 [PROXY] | Dem gov votes 2022 → 2026 | Ballots 2022 → 2026 | ΔS (pts) | ΔP (pts) | ΔG (pts) | Implied extra votes |
|---|---|---|---|---|---|---|---|---|---|
| Pulaski | 404,611 | 26,976 → 40,674 | 45.28% → 64.09% | 75,393 → 80,314 | 124,940 → 131,636 | +0.67 | +18.81 | −18.14 | +880 |
| Benton | 332,554 | 4,973 → 10,128 | 14.46% → 31.52% | 33,000 → 41,506 | 91,522 → 99,809 | +5.53 | +17.06 | −11.53 | +5,518 |
| Washington | 271,213 | 8,874 → 15,822 | 29.98% → 45.24% | 34,842 → 40,561 | 71,132 → 76,798 | +3.83 | +15.25 | −11.42 | +2,944 |
| Faulkner | 133,979 | 3,309 → 5,350 | 16.51% → 31.53% | 14,131 → 15,294 | 40,537 → 40,608 | +2.80 | +15.01 | −12.21 | +1,138 |
| Saline | 133,288 | 2,624 → 4,778 | 12.98% → 24.94% | 12,532 → 14,253 | 43,434 → 43,840 | +3.66 | +11.96 | −8.30 | +1,604 |
| Sebastian | 130,641 | 2,576 → 3,376 | 13.83% → 23.09% | 10,734 → 11,245 | 34,601 → 33,738 | +2.31 | +9.26 | −6.95 | +779 |

ΔG is negative in all six largest counties. None of the six lost Democratic Senate-primary votes. Pulaski has the lowest ΔG in the state (−18.14): its proxy rose 18.81 points while S rose 0.67.

## Step 3: all 75 counties

| Group | Counties | Dem share of ballots | Proxy P [PROXY] | ΔS | ΔP | Pooled ΔG | County median ΔG (range) | Implied extra votes |
|---|---|---|---|---|---|---|---|---|
| Six largest counties | 6 | 44.47% → 47.65% | 27.04% → 44.19% | +3.17 | +17.15 | −13.98 | −11.48 (−18.14 to −6.95) | +12,863 |
| Other counties | 69 | 27.28% → 29.82% | 15.47% → 19.75% | +2.54 | +4.29 | −1.75 | −0.96 (−16.34 to +39.53) | +10,674 |
| All Arkansas counties | 75 | 34.92% → 38.31% | 20.08% → 29.89% | +3.39 | +9.81 | −6.42 | −1.28 (−18.14 to +39.53) | +23,537 |

- ΔG rose in 27 of 75 counties and fell in 48. The county-level SD of ΔG is 8.42 points, against an SD of ΔS of 2.64.
- **County size.** Smaller counties have higher ΔG: r = −0.46 against log population (p = 0.00003). This comes from the proxy: ΔP rises with county size (r = +0.53), while ΔS does not track size (r = +0.16, p = 0.16).

## Residual step: the 23 counties that lost Democratic primary voters

| County | Population | Dem Senate primary 2022 → 2026 [PROXY] | P change | ΔG | Residual = ΔG − \|ΔP\| | Implied extra votes |
|---|---|---|---|---|---|---|
| Baxter† | 42,982 | 638 → 537 | −0.52 | +2.48 | +1.96 | +282 |
| Johnson† | 26,225 | 401 → 389 | +1.46 | +0.09 | −1.37 | +104 |
| St. Francis† | 21,800 | 1,463 → 882 | −13.12 | +17.75 | +4.63 | +228 |
| Conway†‡ | 21,393 | 964 → 847 | −5.28 | +4.06 | −1.22 | −81 |
| Hempstead† | 19,080 | 441 → 402 | −1.47 | +8.80 | +7.33 | +302 |
| Ashley† | 17,831 | 440 → 435 | +9.72 | −7.26 | −16.98 | +130 |
| Drew† | 17,054 | 731 → 623 | +1.79 | −0.43 | −2.23 | +70 |
| Arkansas† | 15,836 | 459 → 394 | +6.03 | −3.28 | −9.30 | +114 |
| Sevier† | 15,758 | 267 → 37 | −14.12 | +21.79 | +7.67 | +240 |
| Clay† | 14,052 | 128 → 108 | −1.41 | +1.97 | +0.56 | +19 |
| Lincoln† | 12,764 | 315 → 174 | −7.68 | +10.21 | +2.53 | +63 |
| Stone† | 12,703 | 237 → 212 | −1.00 | +0.02 | −0.98 | −43 |
| Howard† | 12,306 | 469 → 327 | +1.02 | +2.11 | +1.09 | +103 |
| Little River† | 11,763 | 350 → 249 | −4.91 | +6.81 | +1.90 | +72 |
| Desha† | 9,984 | 1,424 → 1,355 | +6.45 | −0.09 | −6.54 | +186 |
| Scott† | 9,965 | 116 → 72 | −1.79 | −0.96 | −2.75 | −73 |
| Pike† | 9,964 | 187 → 167 | −0.61 | +2.72 | +2.11 | +62 |
| Bradley† | 9,828 | 288 → 272 | −3.53 | +6.70 | +3.17 | +74 |
| Nevada† | 7,942 | 615 → 338 | −8.25 | +10.46 | +2.21 | +47 |
| Cleveland† | 7,224 | 177 → 81 | −5.51 | +7.25 | +1.74 | +41 |
| Dallas† | 6,011 | 557 → 123 | −35.59 | +39.53 | +3.93 | +69 |
| Woodruff† | 5,710 | 281 → 247 | −1.42 | +1.64 | +0.22 | +4 |
| Calhoun† | 4,632 | 160 → 115 | −8.20 | +11.18 | +2.99 | +42 |

6 of these counties lost Democratic primary votes but their proxy share still rose (total primary ballots fell faster); the formula subtracts \|ΔP\| either way, as in the Cedar audit. The other 52 counties are **non-loss counties** and get raw numbers only.

## Solving backward: implied extra votes (hypothesis)

For each county, implied extra votes = 2026 Democratic votes − (2022 Democratic share of ballots × 2026 ballots). The 75 counties sum to +23,537; on pooled statewide numbers it is +30,353. Largest: Benton (+5,518), Washington (+2,944), Saline (+1,604). Smallest: Franklin (−464), Logan (−203), Conway (−81).

> **Hypothesis label.** Turning the residual into "implied extra votes" and calling them injected, switched or offset votes is a hypothesis the arithmetic cannot test. The same number reflects candidate appeal, turnout and crossover voting.

## What the arithmetic cannot tell you

- Who cast the ballots, or why S moved.
- Whether a primary-ballot shift reflects party loyalty or one contested local race. Dallas's collapse in Democratic Senate-primary votes is exactly the kind of move a local race can cause.
- Anything certified about 2026: the general-election figures are UNOFFICIAL.

## Full county table (75 counties, largest to smallest population)

† lost Democratic Senate-primary votes (residual step) · ‡ 2022 figures from Pass B; the SOS bulk file is internally impossible for this county (see [Home](Home)) · § Yell 2022: governor votes exceed ballots cast (over-ballot flag). P = Democratic primary-ballot share (proxy — Arkansas has no party registration). 2026 general figures UNOFFICIAL.

| County | Region | Population 2025 | Dem Senate primary 2022 | Primary ballots 2022 | P 2022 | Dem gov 2022 | Ballots 2022 | S 2022 | G 2022 | Dem Senate primary 2026 | Primary ballots 2026 | P 2026 | Dem gov 2026 | Ballots 2026 | S 2026 | G 2026 | ΔG |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Pulaski | Central | 404,611 | 26,976 | 59,576 | 45.28 | 75,393 | 124,940 | 60.34 | +15.06 | 40,674 | 63,464 | 64.09 | 80,314 | 131,636 | 61.01 | −3.08 | −18.14 |
| Benton | Northwest | 332,554 | 4,973 | 34,401 | 14.46 | 33,000 | 91,522 | 36.06 | +21.60 | 10,128 | 32,133 | 31.52 | 41,506 | 99,809 | 41.59 | +10.07 | −11.53 |
| Washington | Northwest | 271,213 | 8,874 | 29,598 | 29.98 | 34,842 | 71,132 | 48.98 | +19.00 | 15,822 | 34,977 | 45.24 | 40,561 | 76,798 | 52.82 | +7.58 | −11.42 |
| Faulkner | Central | 133,979 | 3,309 | 20,037 | 16.51 | 14,131 | 40,537 | 34.86 | +18.35 | 5,350 | 16,970 | 31.53 | 15,294 | 40,608 | 37.66 | +6.14 | −12.21 |
| Saline | Central | 133,288 | 2,624 | 20,215 | 12.98 | 12,532 | 43,434 | 28.85 | +15.87 | 4,778 | 19,155 | 24.94 | 14,253 | 43,840 | 32.51 | +7.57 | −8.30 |
| Sebastian | Northwest | 130,641 | 2,576 | 18,629 | 13.83 | 10,734 | 34,601 | 31.02 | +17.19 | 3,376 | 14,623 | 23.09 | 11,245 | 33,738 | 33.33 | +10.24 | −6.95 |
| Craighead | Northeast | 116,957 | 1,755 | 12,031 | 14.59 | 8,980 | 27,919 | 32.16 | +17.58 | 2,915 | 10,828 | 26.92 | 9,903 | 26,346 | 37.59 | +10.67 | −6.91 |
| Garland | Central | 99,695 | 2,352 | 14,204 | 16.56 | 10,493 | 33,593 | 31.24 | +14.68 | 3,804 | 15,305 | 24.85 | 10,434 | 31,948 | 32.66 | +7.80 | −6.87 |
| White‡ | Northeast | 80,085 | 1,083 | 12,665 | 8.55 | 4,613 | 23,300 | 19.80 | +11.25 | 1,378 | 10,600 | 13.00 | 4,648 | 22,574 | 20.59 | +7.59 | −3.66 |
| Lonoke | Central | 76,664 | 1,046 | 9,704 | 10.78 | 5,287 | 22,624 | 23.37 | +12.59 | 1,603 | 12,180 | 13.16 | 5,712 | 22,836 | 25.01 | +11.85 | −0.74 |
| Pope | Central | 64,976 | 939 | 10,395 | 9.03 | 4,418 | 17,740 | 24.90 | +15.87 | 1,252 | 8,785 | 14.25 | 4,557 | 16,742 | 27.22 | +12.97 | −2.90 |
| Jefferson | South | 62,987 | 5,622 | 9,867 | 56.98 | 10,466 | 17,814 | 58.75 | +1.77 | 6,970 | 9,588 | 72.70 | 10,613 | 17,422 | 60.92 | −11.78 | −13.55 |
| Crawford | Northwest | 62,657 | 775 | 10,626 | 7.29 | 3,778 | 18,080 | 20.90 | +13.60 | 1,056 | 7,504 | 14.07 | 3,779 | 16,192 | 23.34 | +9.27 | −4.34 |
| Greene | Northeast | 47,411 | 528 | 6,987 | 7.56 | 2,330 | 11,650 | 20.00 | +12.44 | 699 | 6,734 | 10.38 | 2,538 | 10,707 | 23.70 | +13.32 | +0.88 |
| Crittenden | Northeast | 46,210 | 2,110 | 4,145 | 50.90 | 5,294 | 10,899 | 48.57 | −2.33 | 2,253 | 3,730 | 60.40 | 6,166 | 11,162 | 55.24 | −5.16 | −2.83 |
| Baxter† | Northwest | 42,982 | 638 | 8,794 | 7.25 | 3,293 | 15,785 | 20.86 | +13.61 | 537 | 7,973 | 6.74 | 3,282 | 14,379 | 22.82 | +16.09 | +2.48 |
| Miller | South | 42,357 | 528 | 5,675 | 9.30 | 2,523 | 11,336 | 22.26 | +12.95 | 998 | 5,755 | 17.34 | 2,940 | 10,818 | 27.18 | +9.84 | −3.12 |
| Independence | Northeast | 38,785 | 361 | 6,267 | 5.76 | 2,316 | 10,646 | 21.75 | +15.99 | 676 | 5,976 | 11.31 | 2,136 | 9,210 | 23.19 | +11.88 | −4.11 |
| Boone | Northwest | 38,628 | 384 | 6,667 | 5.76 | 2,319 | 12,840 | 18.06 | +12.30 | 469 | 6,554 | 7.16 | 2,343 | 11,529 | 20.32 | +13.17 | +0.87 |
| Mississippi | Northeast | 37,828 | 531 | 2,962 | 17.93 | 3,092 | 8,937 | 34.60 | +16.67 | 646 | 2,361 | 27.36 | 3,285 | 7,911 | 41.52 | +14.16 | −2.51 |
| Union | South | 36,926 | 1,053 | 4,859 | 21.67 | 3,695 | 11,916 | 31.01 | +9.34 | 1,165 | 4,274 | 27.26 | 4,244 | 11,636 | 36.47 | +9.22 | −0.12 |
| Hot Spring | Central | 33,451 | 759 | 5,217 | 14.55 | 2,528 | 10,014 | 25.24 | +10.70 | 841 | 5,197 | 16.18 | 2,324 | 8,617 | 26.97 | +10.79 | +0.09 |
| Carroll | Northwest | 29,263 | 617 | 5,124 | 12.04 | 3,158 | 9,099 | 34.71 | +22.67 | 861 | 5,290 | 16.28 | 3,466 | 8,802 | 39.38 | +23.10 | +0.44 |
| Johnson† | Central | 26,225 | 401 | 4,570 | 8.77 | 1,791 | 7,044 | 25.43 | +16.65 | 389 | 3,799 | 10.24 | 1,808 | 6,700 | 26.99 | +16.75 | +0.09 |
| Cleburne | Northeast | 25,672 | 327 | 6,028 | 5.42 | 1,608 | 10,111 | 15.90 | +10.48 | 535 | 5,155 | 10.38 | 1,545 | 9,645 | 16.02 | +5.64 | −4.84 |
| Poinsett | Northeast | 22,483 | 226 | 2,703 | 8.36 | 1,050 | 5,637 | 18.63 | +10.27 | 262 | 2,256 | 11.61 | 1,105 | 5,308 | 20.82 | +9.20 | −1.06 |
| Columbia | South | 21,894 | 529 | 3,585 | 14.76 | 1,937 | 6,152 | 31.49 | +16.73 | 635 | 1,812 | 35.04 | 2,059 | 5,811 | 35.43 | +0.39 | −16.34 |
| St. Francis† | Northeast | 21,800 | 1,463 | 2,437 | 60.03 | 2,527 | 5,142 | 49.14 | −10.89 | 882 | 1,880 | 46.91 | 2,640 | 4,909 | 53.78 | +6.86 | +17.75 |
| Ouachita | South | 21,731 | 871 | 2,678 | 32.52 | 2,863 | 7,087 | 40.40 | +7.87 | 913 | 3,352 | 27.24 | 2,765 | 6,521 | 42.40 | +15.16 | +7.29 |
| Logan | Northwest | 21,633 | 281 | 4,173 | 6.73 | 1,265 | 6,301 | 20.08 | +13.34 | 310 | 3,938 | 7.87 | 946 | 5,721 | 16.54 | +8.66 | −4.68 |
| Conway†‡ | Central | 21,393 | 964 | 3,885 | 24.81 | 2,176 | 6,820 | 31.91 | +7.09 | 847 | 4,336 | 19.53 | 2,056 | 6,699 | 30.69 | +11.16 | +4.06 |
| Clark | Central | 20,938 | 809 | 3,071 | 26.34 | 2,589 | 6,205 | 41.72 | +15.38 | 991 | 2,782 | 35.62 | 2,537 | 5,935 | 42.75 | +7.12 | −8.26 |
| Yell§ | Central | 19,956 | 194 | 3,665 | 5.29 | 1,022 | 5,033 | 20.31 | +15.01 | 222 | 3,099 | 7.16 | 1,013 | 4,632 | 21.87 | +14.71 | −0.31 |
| Polk | Northwest | 19,486 | 204 | 2,921 | 6.98 | 1,123 | 6,953 | 16.15 | +9.17 | 257 | 3,032 | 8.48 | 921 | 5,342 | 17.24 | +8.76 | −0.40 |
| Hempstead† | South | 19,080 | 441 | 2,846 | 15.50 | 1,316 | 4,760 | 27.65 | +12.15 | 402 | 2,866 | 14.03 | 1,443 | 4,126 | 34.97 | +20.95 | +8.80 |
| Randolph | Northeast | 18,876 | 252 | 3,320 | 7.59 | 1,026 | 5,403 | 18.99 | +11.40 | 281 | 2,841 | 9.89 | 873 | 4,484 | 19.47 | +9.58 | −1.82 |
| Grant | South | 18,756 | 236 | 3,534 | 6.68 | 1,055 | 6,327 | 16.67 | +10.00 | 306 | 4,006 | 7.64 | 858 | 5,257 | 16.32 | +8.68 | −1.31 |
| Madison | Northwest | 18,410 | 201 | 3,928 | 5.12 | 1,304 | 5,885 | 22.16 | +17.04 | 209 | 3,945 | 5.30 | 1,296 | 5,218 | 24.84 | +19.54 | +2.50 |
| Sharp | Northeast | 18,122 | 201 | 3,991 | 5.04 | 1,056 | 6,087 | 17.35 | +12.31 | 298 | 2,524 | 11.81 | 1,056 | 5,453 | 19.37 | +7.56 | −4.75 |
| Ashley† | South | 17,831 | 440 | 2,836 | 15.51 | 1,386 | 5,496 | 25.22 | +9.70 | 435 | 1,724 | 25.23 | 1,462 | 5,283 | 27.67 | +2.44 | −7.26 |
| Franklin | Northwest | 17,725 | 272 | 3,510 | 7.75 | 1,213 | 5,552 | 21.85 | +14.10 | 368 | 2,561 | 14.37 | 676 | 5,218 | 12.96 | −1.41 | −15.51 |
| Marion | Northwest | 17,593 | 238 | 3,652 | 6.52 | 1,119 | 6,050 | 18.50 | +11.98 | 382 | 3,304 | 11.56 | 1,184 | 5,657 | 20.93 | +9.37 | −2.61 |
| Drew† | South | 17,054 | 731 | 2,905 | 25.16 | 1,871 | 5,345 | 35.00 | +9.84 | 623 | 2,311 | 26.96 | 1,858 | 5,109 | 36.37 | +9.41 | −0.43 |
| Jackson | Northeast | 16,741 | 263 | 2,684 | 9.80 | 1,106 | 4,070 | 27.17 | +17.38 | 319 | 2,559 | 12.47 | 926 | 3,321 | 27.88 | +15.42 | −1.96 |
| Lawrence | Northeast | 16,273 | 168 | 2,894 | 5.81 | 876 | 4,679 | 18.72 | +12.92 | 261 | 2,509 | 10.40 | 734 | 3,910 | 18.77 | +8.37 | −4.55 |
| Van Buren | Northeast | 16,238 | 342 | 3,673 | 9.31 | 1,335 | 6,318 | 21.13 | +11.82 | 389 | 3,876 | 10.04 | 1,081 | 5,479 | 19.73 | +9.69 | −2.13 |
| Cross | Northeast | 16,186 | 113 | 3,220 | 3.51 | 1,174 | 5,000 | 23.48 | +19.97 | 306 | 2,821 | 10.85 | 1,300 | 4,366 | 29.78 | +18.93 | −1.04 |
| Arkansas† | South | 15,836 | 459 | 2,927 | 15.68 | 1,231 | 4,521 | 27.23 | +11.55 | 394 | 1,815 | 21.71 | 1,239 | 4,133 | 29.98 | +8.27 | −3.28 |
| Sevier† | South | 15,758 | 267 | 1,715 | 15.57 | 784 | 3,697 | 21.21 | +5.64 | 37 | 2,547 | 1.45 | 905 | 3,134 | 28.88 | +27.42 | +21.79 |
| Izard | Northeast | 14,405 | 166 | 3,337 | 4.97 | 861 | 4,641 | 18.55 | +13.58 | 245 | 2,311 | 10.60 | 780 | 4,514 | 17.28 | +6.68 | −6.90 |
| Phillips | Northeast | 14,255 | 1,706 | 2,475 | 68.93 | 2,415 | 4,473 | 53.99 | −14.94 | 2,353 | 2,947 | 79.84 | 2,493 | 4,286 | 58.17 | −21.68 | −6.74 |
| Clay† | Northeast | 14,052 | 128 | 2,457 | 5.21 | 798 | 3,994 | 19.98 | +14.77 | 108 | 2,844 | 3.80 | 705 | 3,432 | 20.54 | +16.74 | +1.97 |
| Lincoln† | South | 12,764 | 315 | 1,624 | 19.40 | 730 | 2,793 | 26.14 | +6.74 | 174 | 1,485 | 11.72 | 719 | 2,508 | 28.67 | +16.95 | +10.21 |
| Stone† | Northeast | 12,703 | 237 | 3,182 | 7.45 | 1,070 | 5,177 | 20.67 | +13.22 | 212 | 3,288 | 6.45 | 853 | 4,333 | 19.69 | +13.24 | +0.02 |
| Fulton | Northeast | 12,492 | 136 | 2,733 | 4.98 | 834 | 4,024 | 20.73 | +15.75 | 160 | 2,459 | 6.51 | 737 | 3,513 | 20.98 | +14.47 | −1.28 |
| Howard† | South | 12,306 | 469 | 2,571 | 18.24 | 1,000 | 3,676 | 27.20 | +8.96 | 327 | 1,698 | 19.26 | 996 | 3,284 | 30.33 | +11.07 | +2.11 |
| Little River† | South | 11,763 | 350 | 2,391 | 14.64 | 835 | 3,858 | 21.64 | +7.01 | 249 | 2,559 | 9.73 | 884 | 3,754 | 23.55 | +13.82 | +6.81 |
| Perry | Central | 10,309 | 248 | 2,402 | 10.32 | 871 | 3,854 | 22.60 | +12.28 | 262 | 2,193 | 11.95 | 692 | 3,274 | 21.14 | +9.19 | −3.09 |
| Desha† | South | 9,984 | 1,424 | 2,175 | 65.47 | 1,464 | 3,149 | 46.49 | −18.98 | 1,355 | 1,884 | 71.92 | 1,548 | 2,929 | 52.85 | −19.07 | −0.09 |
| Scott† | Northwest | 9,965 | 116 | 1,878 | 6.18 | 407 | 2,992 | 13.60 | +7.43 | 72 | 1,640 | 4.39 | 289 | 2,662 | 10.86 | +6.47 | −0.96 |
| Pike† | Central | 9,964 | 187 | 2,312 | 8.09 | 552 | 3,748 | 14.73 | +6.64 | 167 | 2,232 | 7.48 | 493 | 2,928 | 16.84 | +9.36 | +2.72 |
| Bradley† | South | 9,828 | 288 | 1,290 | 22.33 | 846 | 2,656 | 31.85 | +9.53 | 272 | 1,447 | 18.80 | 816 | 2,330 | 35.02 | +16.22 | +6.70 |
| Chicot | South | 9,107 | 1,131 | 1,731 | 65.34 | 1,782 | 3,438 | 51.83 | −13.51 | 1,457 | 1,858 | 78.42 | 1,775 | 3,103 | 57.20 | −21.21 | −7.71 |
| Montgomery | Central | 8,579 | 82 | 2,194 | 3.74 | 578 | 3,209 | 18.01 | +14.27 | 87 | 1,990 | 4.37 | 474 | 2,618 | 18.11 | +13.73 | −0.54 |
| Lee | Northeast | 8,029 | 1,169 | 1,668 | 70.08 | 1,012 | 2,059 | 49.15 | −20.93 | 1,805 | 2,415 | 74.74 | 1,140 | 2,081 | 54.78 | −19.96 | +0.97 |
| Nevada† | South | 7,942 | 615 | 1,588 | 38.73 | 780 | 2,492 | 31.30 | −7.43 | 338 | 1,109 | 30.48 | 712 | 2,125 | 33.51 | +3.03 | +10.46 |
| Prairie | Central | 7,923 | 66 | 1,861 | 3.55 | 459 | 2,696 | 17.03 | +13.48 | 67 | 1,749 | 3.83 | 429 | 2,354 | 18.22 | +14.39 | +0.91 |
| Searcy | Northwest | 7,848 | 53 | 2,525 | 2.10 | 492 | 3,207 | 15.34 | +13.24 | 106 | 2,429 | 4.36 | 460 | 2,568 | 17.91 | +13.55 | +0.31 |
| Cleveland† | South | 7,224 | 177 | 1,835 | 9.65 | 479 | 2,844 | 16.84 | +7.20 | 81 | 1,958 | 4.14 | 435 | 2,341 | 18.58 | +14.44 | +7.25 |
| Newton | Northwest | 7,026 | 54 | 2,265 | 2.38 | 557 | 3,113 | 17.89 | +15.51 | 149 | 1,771 | 8.41 | 611 | 2,961 | 20.63 | +12.22 | −3.29 |
| Monroe | Central | 6,244 | 298 | 1,007 | 29.59 | 977 | 2,274 | 42.96 | +13.37 | 368 | 884 | 41.63 | 925 | 2,098 | 44.09 | +2.46 | −10.91 |
| Dallas† | South | 6,011 | 557 | 1,239 | 44.96 | 732 | 2,106 | 34.76 | −10.20 | 123 | 1,314 | 9.36 | 674 | 1,742 | 38.69 | +29.33 | +39.53 |
| Lafayette | South | 5,888 | 213 | 1,102 | 19.33 | 674 | 2,005 | 33.62 | +14.29 | 280 | 1,010 | 27.72 | 652 | 1,887 | 34.55 | +6.83 | −7.46 |
| Woodruff† | Northeast | 5,710 | 281 | 1,173 | 23.96 | 695 | 2,115 | 32.86 | +8.90 | 247 | 1,096 | 22.54 | 609 | 1,841 | 33.08 | +10.54 | +1.64 |
| Calhoun† | South | 4,632 | 160 | 845 | 18.93 | 324 | 1,601 | 20.24 | +1.30 | 115 | 1,071 | 10.74 | 327 | 1,408 | 23.22 | +12.49 | +11.18 |

---
**Related:** [Home](Home) · [Locked Arkansas Formula](Locked-Arkansas-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
