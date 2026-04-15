# Business Impact Model

A formula-driven Excel workbook for quantifying and comparing the business impact of product initiatives.

## The Problem It Solves

Every product team has more ideas than capacity. RICE and ICE give you a relative score, but they don't answer "how much is this worth in dollars?" When leadership asks for a business case or you need to justify why Feature A should ship before Feature B, you need revenue impact, ROI, and payback period, not abstract scores.

## What It Calculates

From your inputs, the model computes:

| Output | Formula |
|--------|---------|
| **Direct Revenue** | Base Users x Adoption % x ARPU x Usage Multiplier |
| **Retention Benefit** | ARR at Risk x Churn Avoided % |
| **Risk Avoidance** | Risk Impact $ x Risk Probability % |
| **Velocity Unlock** | % Dev Time Freed x Monthly Roadmap Impact x 12 |
| **Sales Uplift** | Win Rate Increase % x Annual Pipeline $ |
| **Gross Annual Benefit** | Sum of above + Enablement Value + Internal Efficiency Savings |
| **Confidence-Weighted Benefit** | Gross Benefit x Confidence % |
| **Build Cost** | (Eng Hours x Eng Rate) + (Design Hours x Design Rate) + (PM Hours x PM Rate) + One-time Costs |
| **Ongoing Annual Cost** | Monthly Cost x 12 |
| **Net Annual Benefit** | Confidence-Weighted Benefit - Ongoing Annual Cost |
| **Year-1 ROI** | (Weighted Benefit - Total Cost) / Total Cost |
| **Payback Period** | Build Cost / (Net Annual Benefit / 12) |
| **Priority Score** | Weighted Benefit / Total Cost |

## How to Use

1. Open `Business_Impact_Model_v2.xlsx` in Excel or Google Sheets
2. Go to the **INPUTS** tab
3. Fill in the yellow cells for each initiative (one row per initiative)
4. Review results on the **OUTPUTS** tab
5. See ranked priorities on the **PORTFOLIO** tab
6. Run the **QC** tab checks before presenting

## Tab Guide

| Tab | Purpose | Editable? |
|-----|---------|-----------|
| READ ME | Instructions, input guidance, methodology notes | No |
| INPUTS | Your initiative data (yellow cells only) | Yes (yellow cells) |
| OUTPUTS | Calculated benefits, costs, ROI, exec summary | No (formulas) |
| PORTFOLIO | Ranked priority list with ROI and payback | No (formulas) |
| QC | Data integrity checks | Notes column only |

## Input Fields

| Field | Description | Where to Find It |
|-------|-------------|------------------|
| Initiative Name | What you're evaluating | You name it |
| Type | Feature, Tech Debt, Infra, Compliance | Your categorization |
| Owner | Responsible PM or lead | Your team |
| Base Users (U) | Total eligible accounts/users | Product analytics, CRM |
| Adoption % (A) | Expected adoption rate (0-100) | Comparable launches, betas |
| Annual ARPU (R) | Revenue per adopter per year | Finance, BI |
| Usage Multiplier (M) | Engagement adjustment (1.0 = neutral) | Product data |
| ARR at Risk ($) | Revenue likely to churn without this | CS insights, churn analysis |
| Churn Avoided % (C) | Realistic save rate (0-100) | Retention data |
| Risk Impact $ | Cost of the risk event | Compliance, legal, engineering |
| Risk Probability % | Likelihood without this initiative (0-100) | Reliability teams |
| Velocity % Dev Time Freed | Engineering capacity recovered (0-100) | Eng leadership |
| Monthly Roadmap $ Impact | Dollar value of throughput increase | Sprint/feature value data |
| Sales Win Rate Increase % | Estimated win rate lift (0-100) | Sales ops |
| Annual Pipeline $ | Total influenced pipeline | CRM |
| Enablement Value ($) | Future value unlocked by this initiative | Strategic judgment |
| Internal Efficiency ($) | Annual savings from automation/process | Operations data |
| Confidence % | Data certainty (0-100) | Your honest assessment |
| Build Hours (Eng/Design/PM) | Estimated effort | Cross-functional estimate |
| Hourly Rates | Fully burdened rates | Finance/HR |
| One-time Costs | Vendor tools, licensing, setup | Procurement |
| Ongoing Monthly Cost | Maintenance, subscriptions | Operations |
| Strategic Enablement Note | What this unlocks for the future | Free text |

## Tips

- **Conservative inputs produce better decisions.** Overestimating adoption or underestimating build cost is the most common failure mode. Use the lower end of your confidence range.
- **Confidence % is the most important input.** A $1M benefit at 30% confidence is worth $300K. A $400K benefit at 90% confidence is worth $360K. The second initiative wins on confidence-weighted benefit despite a lower gross number.
- **Zero is a valid input.** Not every initiative has direct revenue impact. Tech debt initiatives often score zero on revenue but high on velocity unlock or risk avoidance. The model handles this correctly.
- **The executive summary is copy-pasteable.** Column P on the OUTPUTS tab generates a one-line summary for each initiative. Drop it directly into a PRD, roadmap doc, or Slack message.

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0 | April 2026 | Open source release. Sanitized examples. Added Enablement Value and Internal Efficiency columns. |
| 1.7 | November 2025 | Added QC tab, strategic enablement note field |
| 1.0 | September 2025 | Initial build |
