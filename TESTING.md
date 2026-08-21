# TESTING (P0.3)

## Commands

```bash
npm run typecheck
npm test
npm run lint
npm run build
```

## Regression coverage

### P0.2 baseline (kept)
- What-if percent/amount
- weighted payment day
- supplier due bases
- minimum price / max discount
- exchange-rate/discount/retention validation
- risk formula and no double count

### P0.3 critical
- Financing OFF + gap: gap stays, financingCost=0
- Financing ON + same gap: financingCost>0
- Approved snapshot immutability after edit
- Supplier deferral saving exactness (A-B)
- Supplier deferral test D (financing with deferral = 0)
- term 365 valid / term 366 invalid
- delivery 60 + term 365 => absolute day 425
- recursive nested NaN/Infinity detection
- multi-interval financing exact formula
- final interval financing inclusion

## Mathematical checkpoints

1. Multi-interval financing:
`(5m*30 + 4m*30 + 3m*30) * 30% / 365 = 295,890.41`

2. Final interval:
`1m * 180 * 30% / 365 = 147,945.21`
