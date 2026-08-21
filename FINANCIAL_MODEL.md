# FINANCIAL MODEL (P0.3)

## 1) Cash Gap vs Financing Cost

### Cash Gap
- `maxCashGap`, `cashGapPeakDay`, `fundingDurationDays` считаются **всегда** из cash flow.
- Эти значения **не зависят** от `financing.enabled` и `annualRate`.

### Financing Cost
- `financingCost` считается только если финансирование включено и ставка > 0.
- При `financing disabled` или `annualRate = 0`: `financingCost = 0`.

Таким образом:
- включение/выключение финансирования меняет только `financingCost`,
- но не `maxCashGap`.

## 2) Payment terms and absolute dates

- Ограничение `<= 365` относится к **term** (отсрочка платежа), а не к абсолютному дню cash flow.
- Абсолютный день может быть > 365 (пример: delivery 60 + term 365 = day 425).
- Silent clamp абсолютной даты до 365 запрещен.

## 3) Supplier deferral effect

Сценарии:
- A: без отсрочки,
- B: с фактической отсрочкой.

`supplierDeferralSaving = financing(A) - financing(B)`

`cashGapReduction = cashGap(A) - cashGap(B)`

## 4) Minimum price / maximum discount

- `minimumPrice` определяется через binary search по условию целевой маржи.
- Если цель недостижима: `minimumPriceUnavailable = true`.
- `maximumDiscountAmount` и `%` рассчитываются от `minimumPrice`.

## 5) Snapshot immutability

После `APPROVED` snapshot версии становится immutable.

Редактирование approved версии:
- создает новую `DRAFT` версию,
- не изменяет approved snapshot.

## 6) Non-finite guard

Добавлена рекурсивная проверка nested структур результата (`findNonFinitePaths`).
При обнаружении NaN/Infinity возвращается контролируемый error-result с blocking error.

## 7) VAT

VAT split:
- included: `net = gross / (1 + vatRate/100)`
- excluded: `gross = net + net*vatRate/100`

Ограничение: cash VAT timing отдельно пока не моделируется.
