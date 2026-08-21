# CHANGELOG

## 2.3.0 - P0.3 critical stability fixes

### Fixed
- Cash gap no longer zeroed when financing is disabled.
- Financing metrics and cash-gap metrics separated correctly.
- Approved snapshot overwrite path removed (immutable protection strengthened).
- `ensureDealEditable` / `ensureEditableDeal` behavior unified for approved edit flow.
- Silent clamp of absolute supplier payment day removed.
- Terms (`payment.day`) validated independently from absolute event day.
- What-if silent day clamp removed (validation now sees true values).

### Added
- Recursive nested non-finite detector (`findNonFinitePaths`).
- Controlled error-result on non-finite calculation output.
- New P0.3 regression tests (cash gap independence, immutable snapshot, deferral exactness incl. test D, term vs absolute day, nested NaN/Infinity).

### Regression status
- P0.2 regression: PASS
- P0.3 regression: PASS
