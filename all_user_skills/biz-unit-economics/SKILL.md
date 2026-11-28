---
name: biz-unit-economics
description: First-principles unit economics, gross margin, CAC payback, working capital, and capital-allocation skill triggered by @biz-unit-economics. Strips away vanity revenue to test whether every unit, customer, or hardware build actually creates durable cash and margin.
allowed-tools: execute_bash google
---
# biz-unit-economics

Master unit-economics and capital-allocation skill triggered by `@biz-unit-economics`. Separates real cash-generating businesses from "profitable in theory, bankrupt in practice" growth traps.

## When to Use

- Pricing a software product, hardware device, or creative service offer.
- Calculating gross margin, contribution margin, fully loaded CAC, LTV, and CAC payback period.
- Deciding how to allocate limited money, compute, or time across competing projects.

## Steps

1. **Compute True Unit Economics (No Vanity Revenue)**:

   - Separate **Contribution Margin** (Revenue minus variable costs per unit) from **Gross Margin** (Revenue minus full COGS including cloud/API inference, support, payment fees, and hardware BOM/shipping).
   - Calculate **LTV** using gross-margin dollars (`ARPU x Gross Margin % x 1 / Churn`), never gross revenue.
   - Calculate **CAC Payback** (`Fully Loaded CAC / (Monthly ARPU x Gross Margin %)`). Flag payback stretching past 12 to 18 months as a working-capital danger even if LTV:CAC looks high.

2. **Price from Raw Physics and Alternatives**: Compare your cost floor (BOM, API tokens, hours) against the customer's actual cost of doing nothing or hiring an alternative.

3. **Stress-Test Cash Timing and Downside**: Identify where cash leaves before it returns (inventory, hardware parts, ad spend) and model the worst-case churn or defect rate.

## Gotchas

- Never double-apply gross margin when comparing already gross-profit-adjusted LTV:CAC ratios.
- Never confuse top-line revenue growth with profitable unit economics; negative-margin growth accelerates failure.
