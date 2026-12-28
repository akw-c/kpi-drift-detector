---
name: kpi-drift-check
description: Splits a KPI change between two periods into business, FX and definition effects. Use when a KPI such as NRR moved and its definition, scope or exchange rates may also have changed.
---

# KPI drift check

Answer one question: did the KPI move because of the business, FX, or a change in its definition?

## Before calculating

Collect these items. If one is missing, ask for it. Never guess.

1. KPI values as published for both periods
2. The definition used in each period, including thresholds and exclusions
3. Customer-level data at the opening and closing dates of both periods, in contract currency
4. FX rates for those dates, with their source
5. Control totals from the source system

If only totals are available, say that the split cannot be calculated and stop.

## Steps

1. Compare the two definitions line by line. List every difference.
2. Tie the customer data to the control totals. If they differ, stop and report the difference.
3. Recalculate the prior-period KPI with its own definition. It must match the published figure to the published rounding. If not, report that history has changed.
4. Calculate the KPI with the old definition at constant currency, for both periods.
5. Calculate it with the old definition at reported rates, for both periods.
6. Calculate it with the new definition at reported rates, for both periods.
7. Build the bridge:
   - Business = current less prior, old definition, constant currency
   - FX = current FX effect less prior FX effect, old definition
   - Definition = new less old definition, current period, reported rates
8. Confirm that the prior KPI plus the three effects equals the current KPI.
9. Analyze the customers that the new definition removes or adds: number, opening value, closing value and their own KPI.

Constant currency means closing amounts translated at the opening-date rate.

## Report

1. One sentence: reported change, and how much came from the business
2. The bridge table
3. What the new definition hides or adds
4. The prior period recast to the new definition
5. Limits and open questions

## Rules

- State the source and grain of every number.
- Label the KPI as GAAP or non-GAAP. ARR and NRR are never revenue.
- State that the split depends on the calculation order.
- Do the arithmetic with formulas or code, not from memory.
- Never change source data. Never plug a difference to make the bridge tie.
- Do not accuse anyone of manipulation. A definition change can be legitimate; the finding is whether it was disclosed.
