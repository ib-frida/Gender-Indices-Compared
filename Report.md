# What does the Gender Inequality Index miss in Mexico?

Frida Ibarra, December 2026

## Summary

- **UNDP's Gender Inequality Index (GII) does not measure violence, unpaid care or pay.** Mexico's own surveys do, for all 32 states.
- **The gaps are large.** Women do 21.5 more hours of unpaid work a week than men, and 20.7% report partner violence in the past 12 months.
- **Chiapas looks best on two measures and close to worst on three.** It has the lowest reported partner violence and no clear pay gap. It also has the widest gaps in unpaid work and labour force participation, and the second highest teen birth rate.
- **Chiapas is an exception.** I expected low reported violence and small pay gaps to mislead across Mexico. The data do not support that.
- **For monitoring:** track care, violence and pay by state, and check any good result on violence or pay against the other indicators before reporting it as progress.

## What the index sees

| In the GII | Not in the GII |
|---|---|
| Maternal mortality, teen births | Violence against women |
| Seats in parliament, secondary education | Unpaid care and housework |
| Labour force participation | Pay |

Mexico's GII is 0.329 in 2025, where 0 means equality. I found no current official GII by state, so this report compares states on five indicators: the three missing ones, plus two from the index where Mexico lags its region, teen births and the labour force gap.

## Five measures, 32 states

![Five measures by state](figures/five_measures.png)

| Indicator | National | Lowest | Highest | Chiapas |
|---|---|---|---|---|
| Extra unpaid hours a week for women | 21.5 | 14.6, Mexico City | 26.7, Chiapas | **Widest** |
| Births per 1,000 women aged 15 to 19 | 50.6 | 19.2, Mexico City | 82.1, Guerrero | 78.6 |
| Labour force gap, points | 29.7 | 18.6, Mexico City | 49.8, Chiapas | **Widest** |
| Women reporting partner violence, past 12 months, % | 20.7 | 12.6, Chiapas | 25.9, Guerrero | **Lowest** |
| Pay gap per hour, median, % | 5.1 | -7.4, Chiapas | 15.7, Oaxaca | **Lowest** |

A negative pay gap means the median woman earns more per hour than the median man. In Chiapas the margin of error includes zero, so the safe reading is that there is no clear gap.

**The pay gap here is per hour.** IMCO, a Mexican think tank, reports that women earn 12.8% less than men, but that figure compares [average monthly income](https://imco.org.mx/wp-content/uploads/2026/07/Anexo-metodologico_Estados-ConLupaDeGenero-2026.pdf) in 2025, and women work fewer paid hours. An hourly gap of 5.1% does not mean women and men take home similar pay.

## Do good results mislead?

I chose two tests before opening the data files. A rank correlation runs from -1 to 1. With 32 states, only values beyond about 0.35 in either direction stand out from chance. I already knew some of Chiapas's figures, so a pattern had to hold without it.

| Test | Expected | 32 states | Without Chiapas |
|---|---|---|---|
| Is the pay gap smaller where fewer women work? | Positive | 0.19 | 0.11 |
| Is less violence reported where the care gap is wider? | Negative | 0.32 | 0.45 |

### Pay: no clear pattern

![Pay gap and women's participation](figures/pay_and_work.png)

In Chiapas, 32% of women are in the labour force, against 46% nationally. Its pay figure describes a minority of women. Across the other states, though, the share of women in the labour force says little about the size of the pay gap. IMCO had already warned that a small gap in Chiapas does not mean better conditions. This test suggests the warning should not be extended to every state.

### Violence: the opposite of what I expected

![Partner violence and unpaid work](figures/violence_and_care.png)

Outside Chiapas, women report more partner violence where the care gap is wider. Chiapas breaks that pattern, with the widest care gap and the fewest reports.

This result is fragile. It falls below the threshold when Chiapas is included, and it does not hold for violence by any aggressor (-0.25 without Chiapas).

The data cannot say why Chiapas differs. Violence may be less common there, or women may report it less. I found no study that settles it.

## What this suggests for programmes in Mexico

1. **Add unpaid work to the indicators you track.** It is measured in every state, and 17 of the 32 differ clearly from the national figure.
2. **Report the pay gap next to women's labour force participation.** In Chiapas, the pay gap alone leaves out the two thirds of women who are outside the labour force.
3. **Do not read a low violence figure as success by itself.** Look at teen births, care and work in the same state, and ask local organisations whether women can report safely.
4. **Say whether a pay gap is hourly or monthly, median or mean.** The published figures for Mexico here range from 2.1% (hourly mean) to 12.8% (IMCO, monthly mean).

## Method

- **Data:** INEGI's published tables. ENDIREH 2021 (violence), ENUT 2024 (unpaid work), ENOE 2024 (pay and participation, average of four quarters) and ENADID 2023 (teen births, 2018 to 2022).
- **Check:** the table matches 29 figures printed in INEGI's reports.
- **Pay:** I use the median. With the mean, only 3 states differ clearly from the national figure, too few to compare states. I made this choice after seeing the margins of error and before running the tests.
- **Margins of error:** 90%, as INEGI publishes them. For pay and participation I use those of a single quarter, which is cautious.

## Limits

- **The years differ.** Violence covers October 2020 to October 2021, during the pandemic. Care and pay are from 2024.
- **The violence data will be replaced.** INEGI's 2026 survey is under way. I found no release date.
- **Reported violence is not the same as experienced violence.** INEGI records 96.5% of interviews as fully private, but publishes this only at national level.
- **About 14% of workers do not state their income.** It is 41% in Aguascalientes, 40% in Morelos and 36% in Querétaro. Leaving those three out, along with Chiapas, does not change the pay result (0.15).
- **State averages hide differences** between towns, rural areas and Indigenous communities.
- **Not causal.** These are comparisons between 32 states, not between women.

## Related work

- IMCO, [Estados #ConLupaDeGénero 2026](https://imco.org.mx/wp-content/uploads/2026/07/Reporte_Estados-ConLupaDeGenero-2026.pdf): ranks the states on 16 indicators, including unpaid work and income.
- Díaz Barajas and Zamora Torres (2024), [an expanded GII by state for 2020](https://doi.org/10.20318/femeris.2024.8338): adds unpaid work and finds Chiapas the most unequal.
