# Design: gender gaps in Mexico's 32 states

Frida Ibarra, December 2026

This is the plan for the analysis, with the changes made along the way and the reason for each. The findings are in [Report.md](Report.md).

## 1. Aim

UNDP's Gender Inequality Index (GII) leaves out violence, unpaid care and pay. This project measures them in the 32 states with Mexico's own surveys, and checks whether each number can be taken at face value.

**Why the check matters.** In published reports, Chiapas looks like this:

| Indicator | Chiapas | Reads as |
|---|---|---|
| Women reporting violence by anyone, past 12 months, 2021 | 26.9%, lowest | Good |
| Income gap, men against women (IMCO 2026) | 0.1%, smallest | Good |
| Extra unpaid hours a week for women, 2024 | 26.7, widest | Bad |
| Births per 1,000 women aged 15 to 19, 2018 to 2022 | 78.6, second highest | Bad |

A programme that tracked only violence and pay could conclude that Chiapas is doing well. The analysis checks whether this is one state or a wider problem with those two indicators.

**Decision it informs:** which indicators a gender programme in Mexico should track, and which should not be read alone.

## 2. What already exists

| Work | What it did | Difference here |
|---|---|---|
| [IMCO, Estados #ConLupaDeGénero 2026](https://imco.org.mx/wp-content/uploads/2026/07/Reporte_Estados-ConLupaDeGenero-2026.pdf) | Ranks 32 states on 16 indicators. Already warns that a small income gap in Chiapas does not mean better conditions | No ranking. Adds survey-reported violence and margins of error. Tests the warning across all states |
| [Díaz Barajas and Zamora Torres, 2024](https://doi.org/10.20318/femeris.2024.8338) | An expanded GII by state for 2020, with unpaid work added | No new index. Adds violence and pay |
| [PNUD México](https://files.acquia.undp.org/public/migration/mx/DHyG-baja-res.pdf) | GII by state. The latest I found is for 2012 | Recent surveys |

I searched the web, not journal databases.

## 3. Data

Published tables from INEGI, Mexico's statistics office. No individual records.

| Indicator | Measure | Source | Period |
|---|---|---|---|
| Violence | Women aged 15+ reporting partner violence in the past 12 months | [ENDIREH 2021](https://www.inegi.org.mx/programas/endireh/2021/) | Oct 2020 to Oct 2021 |
| Unpaid care and housework | Weekly hours, women minus men, age 12+ | [ENUT 2024](https://www.inegi.org.mx/programas/enut/2024/) | Oct to Nov 2024 |
| Pay | Income per hour worked, gap between men and women | [ENOE](https://www.inegi.org.mx/programas/enoe/15ymas/) | Four quarters of 2024 |
| Teen births (in the GII) | Births per 1,000 women aged 15 to 19 | [ENADID 2023](https://www.inegi.org.mx/programas/enadid/2023/) | 2018 to 2022 |
| Labour force participation (in the GII) | Men minus women, and women's level | ENOE | Four quarters of 2024 |

**Choices**

- **Partner violence** is the main measure because it is closer to what the SDGs track. Violence by anyone is the check.
- **Pay per hour**, not per month. Women work fewer paid hours, so a monthly gap mixes pay with hours.
- **2024 for pay**, to match the unpaid work survey. Averaging four quarters reduces noise.
- **INEGI for teen births**, not the population council CONAPO. The two differ a lot: 19.2 against 47.1 for Mexico City.

## 4. Tests, chosen before opening the data files

| Pair | Would suggest the indicator misleads |
|---|---|
| Pay gap and women's participation | Smaller gaps where fewer women work |
| Reported violence and unpaid hours gap | Fewer reports where the care gap is wider |

**Rules set in advance**

- I already knew some published figures, above all Chiapas's. So both pairs are run with and without it, and a pattern that depends on Chiapas counts as a warning about one state.
- With 32 states, only a rank correlation beyond about 0.35 stands out from chance. Anything weaker is reported as "no clear pattern".
- An indicator is compared across states only if at least 8 of 32 differ clearly from the national figure.
- A pattern would not prove under-reporting. Low reported violence may be real.

## 5. What changed after opening the files

I made these changes after checking coverage and margins of error, and before running the two tests. By then I had seen every state's pay gap, unpaid hours gap and teen birth rate.

1. **Median hourly pay gap instead of the mean.** A few high earners pull the mean, and only 3 of 32 states differ clearly from the national figure. With the median, 13 do. The mean stays as a check.
2. **No privacy check by state.** INEGI publishes interview privacy only at national level.
3. **An extra run without three states.** In Aguascalientes, Morelos and Querétaro, between 36% and 41% of workers do not state their income, against about 14% nationally.

**Differences between states.** At INEGI's 90% confidence level, treating each state and the national figure as separate, which is approximate:

| Indicator | National | State range | Clearly different |
|---|---|---|---|
| Partner violence, past 12 months, % | 20.7 | 12.6 to 25.9 | 21 of 32 |
| Unpaid hours gap | 21.5 | 14.6 to 26.7 | 17 |
| Labour force gap, points | 29.7 | 18.6 to 49.8 | 17 |
| Births per 1,000 women aged 15 to 19 | 50.6 | 19.2 to 82.1 | 10 |
| Pay gap per hour, median, % | 5.1 | -7.4 to 15.7 | 13 |
| Pay gap per hour, mean, % | 2.1 | -21.9 to 9.7 | 3, fails the rule |

Pay and participation use the margin of error of a single quarter. INEGI interviews many of the same households in consecutive quarters, so four quarters are not four separate samples.

## 6. Results of the two tests

| Pair | 32 states | Without Chiapas | Reading |
|---|---|---|---|
| Pay gap and women's participation | 0.19 | 0.11 | No clear pattern |
| Partner violence and unpaid hours gap | 0.32 | 0.45 | The opposite of what was expected, and fragile |

The general claim, that these two indicators mislead across Mexico, is not supported.

## 7. Left out on purpose

A new index, a ranking of states, a trend over time and machine learning.
