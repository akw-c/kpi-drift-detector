# KPI Drift Detector

**Did the KPI improve because the business improved, or because someone changed the definition?**

This project splits a change in Net Revenue Retention (NRR) into three causes: business, FX and definition.

> All data is invented: company, customers, ARR and FX rates. FX rates are illustrative, not market rates.

## The example

A fictional SaaS company reports NRR up from 104.2% to 106.4%. During the quarter it also started excluding customers with opening ARR below USD 150 thousand.

| Step                                   | NRR         |
| -------------------------------------- | ----------- |
| Quarter ended 30-Jun-2026, as reported | 104.2%      |
| Business change                        | -3.9 points |
| FX change (GBP/USD)                    | +1.9 points |
| Definition change                      | +4.2 points |
| Quarter ended 30-Sep-2026, as reported | 106.4%      |

The board sees +2.2 points. On the old definition and at constant currency, NRR fell 3.9 points. The seven customers removed by the new definition had an NRR of 57.7%.

Source: `nrr-drift-detector.xlsx`, Bridge tab. Grain: one company, one 12-month customer cohort per quarter end.

## Files

| File                      | Purpose                                                          |
| ------------------------- | ---------------------------------------------------------------- |
| `nrr-drift-detector.xlsx` | Model, bridge, eight control checks and three logic tests        |
| `nrr-definition.md`       | The KPI definition. Its history shows what changed, when and why |
| `SKILL.md`                | Instructions that teach Claude to run the same analysis          |

## How to use it

1. Open the workbook and confirm that the Checks tab shows OK.
2. Read the result on the Bridge tab.
3. Run the three logic tests at the bottom of the Checks tab.

## Limits

- NRR is a non-GAAP operating metric. It does not reconcile to US GAAP revenue.
- The split depends on the order: business, then FX, then definition. The definition effect is measured on the current quarter. Another order gives a different split.
- The size test uses USD at the opening rate, so a GBP customer near the limit can cross it on FX alone.
- Version 1 covers one KPI and two currencies, USD and GBP.

## Next

More KPIs, then a CFO dashboard where every number shows its source, GAAP status and the date its definition last changed.

Author: Alex Kotler. Built with Claude.
