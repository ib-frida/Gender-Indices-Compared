# Gender gaps in Mexico's 32 states: violence, unpaid care and pay

UNDP's Gender Inequality Index (GII) leaves out violence, unpaid care and pay. I used Mexico's national surveys to measure all three by state, and to test whether low reported violence or a small pay gap can be read as a good result.

## Main findings

- Women do 21.5 more hours of unpaid work a week than men. The gap runs from 14.6 hours in Mexico City to 26.7 in Chiapas.
- Chiapas has the lowest reported partner violence (12.6%) and no clear hourly pay gap. It also has the widest gaps in unpaid work and labour force participation.
- Chiapas appears to be an exception. Across the other states, small pay gaps do not go with fewer women in the labour force, and partner violence is reported more where the care gap is wider.
- A good result on violence or pay should be checked against the other indicators before it is reported as progress.

Full findings, programme suggestions and limits are in [Report.md](Report.md).

![Five measures by state](figures/five_measures.png)

## Method in short

1. Five indicators for 32 states, with INEGI's margins of error. The table matches 29 figures printed in INEGI's reports.
2. An indicator is compared across states only if at least 8 of 32 differ clearly from the national figure.
3. Two rank correlations, chosen before opening the data and run with and without Chiapas. They are descriptive and do not show causes.

## Files

| File | Content |
|---|---|
| `gender_gaps_mexico.ipynb` | Full analysis |
| `Report.md` | Findings, programme suggestions and limits |
| `design.md` | The plan, what changed and why |
| `data/raw/` | INEGI source files, unchanged |
| `data/states.csv` | Clean data: one row per state, with standard errors (`_se`) |
| `figures/` | Charts |

## Run it

```
pip install -r requirements.txt
jupyter notebook gender_gaps_mexico.ipynb
```

## Data credit

Source: INEGI, [ENDIREH 2021](https://www.inegi.org.mx/programas/endireh/2021/), [ENUT 2024](https://www.inegi.org.mx/programas/enut/2024/), [ENOE 2024](https://www.inegi.org.mx/programas/enoe/15ymas/) and [ENADID 2023](https://www.inegi.org.mx/programas/enadid/2023/), used under INEGI's free-use terms. Changes: gaps between women and men calculated from the published figures, and the four quarters of ENOE averaged. INEGI does not endorse this analysis.

The code is under the [MIT licence](LICENSE). The data keeps INEGI's terms.
