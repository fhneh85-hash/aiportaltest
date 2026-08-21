# P1.1 HARD AUDIT

## Audit Matrix

| Block | Implemented | Actually Correct | Test Sufficient | Correction needed |
|---|---|---|---|---|
| Scenario Engine | Yes | **PARTIAL** | No | Current tests didn't catch if it's full recalculation. Both values were 0. Need case with significant financing. |
| Sensitivity | Yes | **YES** | No | Logic seems correct (it calls calculateDeal), but need to verify monotonicity and absolute correctness. |
| Minimum Price | Yes | **YES** | No | Logic uses binary search. Need boundary tests. |
| Negotiation | Yes | **PARTIAL** | No | Currently it generates candidates and maps to results. Does it rank them? Does it check all constraints? |
| Decision | Yes | **YES** | No | Logic is centralized. Need to verify consistency. |
| VAT/P&L | Yes | **PARTIAL** | No | `economicProfit` currently uses `grossRevenue` in some places? Need to verify requirement 23. |
| Export | Yes | **YES** | No | Export uses `calculateDeal` directly. Consistent. |

## Discovered Issues

1.  **Scenario Engine**: The `BEST` case test failed because the default deal had no financing cost. Need a deal with a definite gap.
2.  **P&L vs VAT**: The code `economicProfit = revenueVatSplit.gross - totalEconomicCost` might be using GROSS amounts. Requirement 23 says: `Revenue NET - COGS NET - Operating Expenses NET - Financing - Risk = Economic Profit`.
3.  **Negotiation Engine**: `generateNegotiationCandidates` only generates 4 fixed scenarios. It doesn't "search" for the best combination or rank them by "effort to negotiate".
4.  **Floating Point**: I'm using `roundMoney` but I should ensure all intermediary steps are safe.

## Audit Plan

1.  **Correction A**: Fix `economicProfit` to be truly NET-based according to Requirement 23.
2.  **Correction B**: Update `negotiationEngine` to actually rank recommendations and potentially offer better candidates.
3.  **Correction C**: Improve `Scenario Engine` tests with a "High Financing" deal.
4.  **Correction D**: Add Golden Tests with pre-calculated values.
