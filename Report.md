# What does the Gender Inequality Index miss in Mexico?

Frida Ibarra, December 2026

## Summary

UNDP's Gender Inequality Index (GII) does not measure violence, unpaid care or pay. Mexico's national surveys do, for all 32 states. Women do 21.5 more hours of unpaid work a week than men, and 20.7% of women aged 15 and over report partner violence in the past 12 months.

I examined whether low reported violence and small pay gaps can be read as good results. Chiapas suggests caution: it has the lowest reported partner violence and no clear pay gap, but also the widest gaps in unpaid work and labour force participation and the second highest teen birth rate. I expected to find the same contradiction across Mexico. The data do not support that, and Chiapas appears to be an exception.

For monitoring, this suggests tracking care, violence and pay by state, and checking a good result on violence or pay against the other indicators before reporting it as progress.

## What the index measures

| In the GII | Not in the GII |
|---|---|
| Maternal mortality, teen births | Violence against women |
| Seats in parliament, secondary education | Unpaid care and housework |
| Labour force participation | Pay |

Mexico's GII was 0.329 in 2025, where 0 means equality. I found no current official GII by state, so I compare the states on five indicators: the three missing from the index, plus teen births and the labour force gap, the two GII components where Mexico lags its region.

## Five indicators across 32 states

![Five measures by state](figures/five_measures.png)

| Indicator | National | Lowest | Highest | Chiapas |
|---|---|---|---|---|
| Extra unpaid hours a week for women | 21.5 | 14.6, Mexico City | 26.7, Chiapas | **Widest** |
| Births per 1,000 women aged 15 to 19 | 50.6 | 19.2, Mexico City | 82.1, Guerrero | 78.6 |
| Labour force gap, points | 29.7 | 18.6, Mexico City | 49.8, Chiapas | **Widest** |
| Women reporting partner violence, past 12 months, % | 20.7 | 12.6, Chiapas | 25.9, Guerrero | **Lowest** |
| Pay gap per hour, median, % | 5.1 | -7.4, Chiapas | 15.7, Oaxaca | **Lowest** |

A negative pay gap means that the median woman earns more per hour than the median man. In Chiapas the margin of error includes zero, so the estimate is best read as no clear gap.

These are hourly figures. IMCO, a Mexican think tank, reports that women earn 12.8% less than men, but it compares [average monthly income](https://imco.org.mx/wp-content/uploads/2026/07/Anexo-metodologico_Estados-ConLupaDeGenero-2026.pdf) in 2025, and women work fewer paid hours. An hourly gap of 5.1% therefore does not mean that women and men take home similar pay.

## Can a good result be taken at face value?

I chose two tests before opening the data files. Both use rank correlations, which run from -1 to 1; with 32 states, only values beyond about 0.35 in either direction stand out from chance. Because I already knew some of the published figures for Chiapas, I required any pattern to hold without it.

| Test | Expected | 32 states | Without Chiapas |
|---|---|---|---|
| Is the pay gap smaller where fewer women work? | Positive | 0.19 | 0.11 |
| Is less violence reported where the care gap is wider? | Negative | 0.32 | 0.45 |

### Pay and labour force participation

![Pay gap and women's participation](figures/pay_and_work.png)

There is no clear pattern. In Chiapas, 32% of women are in the labour force, against 46% nationally, so its pay figure describes a minority of women. Across the other states, however, women's participation says little about the size of the pay gap. IMCO had already warned that the small gap in Chiapas does not necessarily mean better working conditions. My results give no reason to extend that warning to every state.

### Reported violence and unpaid work

![Partner violence and unpaid work](figures/violence_and_care.png)

The association runs in the opposite direction to the one I expected. Outside Chiapas, women tend to report more partner violence in states where the care gap is wider. Chiapas departs from this, with the widest care gap and the lowest reported partner violence.

The result is fragile. It falls below the threshold when Chiapas is included, and it does not hold for violence by any aggressor (-0.25 without Chiapas). Nor can these data explain why Chiapas differs. Violence may be less common there, or women may be less likely to report it, and I found no study that settles the question.

## Implications for programmes in Mexico

1. **Add unpaid work to the indicators tracked.** INEGI measures it in every state, and 17 of the 32 differ clearly from the national figure.
2. **Report the pay gap alongside women's labour force participation.** In Chiapas, about two thirds of women are outside the labour force, and the pay gap does not describe them.
3. **Do not treat a low violence figure as evidence of success on its own.** Compare it with teen births, care and work in the same state, and ask local organisations whether women can report safely.
4. **State whether a pay gap is hourly or monthly, and median or mean.** The national figures cited in this report range from 2.1% (hourly mean, my calculation) to 12.8% (monthly mean, IMCO).

## Data and method

I used tables published by INEGI, Mexico's statistics office: ENDIREH 2021 for violence, ENUT 2024 for unpaid work, ENOE 2024 for pay and participation (average of four quarters), and ENADID 2023 for teen births (2018 to 2022). The resulting table matches 29 figures printed in INEGI's reports.

The pay gap compares medians. With means, only 3 states differ clearly from the national figure, too few to support a comparison. I made this choice after seeing the margins of error and before running the tests.

Margins of error are at the 90% level, as INEGI publishes them. For pay and participation I used those of a single quarter, which is a cautious choice for a four-quarter average.

## Limitations

- The surveys cover different years. Violence refers to October 2020 to October 2021, during the pandemic, while care and pay are from 2024.
- INEGI's 2026 violence survey is under way and will supersede the 2021 data. I found no release date.
- Reported violence is not the same as experienced violence. INEGI records 96.5% of interviews as fully private, but publishes this figure only at national level.
- About 14% of workers do not state their income. The share is 41% in Aguascalientes, 40% in Morelos and 36% in Querétaro. Leaving out those three states and Chiapas does not change the pay result (0.15).
- State averages hide differences between towns, rural areas and Indigenous communities.
- The analysis is descriptive. It compares 32 states, not individual women, and does not identify causes.

## Related work

- IMCO, [Estados #ConLupaDeGénero 2026](https://imco.org.mx/wp-content/uploads/2026/07/Reporte_Estados-ConLupaDeGenero-2026.pdf): ranks the states on 16 indicators, including unpaid work and income.
- Díaz Barajas and Zamora Torres (2024), [an expanded GII by state for 2020](https://doi.org/10.20318/femeris.2024.8338): adds unpaid work and finds Chiapas the most unequal.
