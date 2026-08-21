# P0.3 IMPLEMENTATION REPORT

## 1. Исправлено

### P0.3-01
- **Проблема:** `maxCashGap` обнулялся при `financing disabled`.
- **Причина:** ранний `return` в `calculateFinancingFromCashFlow` обнулял gap-метрики вместе со стоимостью финансирования.
- **Решение:** расчет gap/peak/duration всегда выполняется; условным стал только `financingCost`.
- **Файлы:** `src/domain/calculations/dealCalculator.ts`
- **Тест:** `P0.3-01 A/B`

### P0.3-02 / P0.3-03 / P0.3-21 / P0.3-22
- **Проблема:** возможна перезапись approved snapshot через upsert по тому же `versionId`.
- **Причина:** merge logic не различал mutable/immutable snapshots.
- **Решение:** введен merge с проверкой immutability (`status=approved` => no overwrite).
- **Файлы:** `src/domain/dealLifecycle.ts`
- **Тест:** `P0.3-02/03/04/05/06`

### P0.3-04
- **Проблема:** потенциально разное поведение путей `ensureDealEditable`/`ensureEditableDeal`.
- **Причина:** обходные пути с неполным контекстом.
- **Решение:** унификация через `ensureDealEditable`, `ensureEditableDeal` как alias.
- **Файлы:** `src/domain/dealLifecycle.ts`
- **Тест:** `P0.3-02/03/04/05/06`

### P0.3-05 / P0.3-06
- **Проблема:** нет строгого regression-подтверждения неизменности approved snapshot после edit.
- **Решение:** добавлен тест сравнения snapshot before/after edit (deep equality).
- **Файлы:** `src/domain/calculations/dealCalculator.test.ts`

### P0.3-07 / P0.3-08
- **Проблема:** слабый тест supplier deferral saving.
- **Решение:** добавлены строгие тесты:
  - exact saving = financingWithout - financingWith,
  - test D: financingWithDeferral=0 и saving равен financingWithout.
- **Файлы:** `src/domain/calculations/dealCalculator.test.ts`

### P0.3-09 / P0.3-10 / P0.3-13
- **Проблема:** silent clamp абсолютных дней до 365.
- **Решение:** убраны верхние clamp для абсолютных payment-event days; term-ограничения оставлены в validation.
- **Файлы:** `src/domain/calculations/paymentDays.ts`, `src/domain/calculations/dealCalculator.ts`, `src/domain/scenarios/whatIf.ts`
- **Тест:** `P0.3-09/10/11/12`

### P0.3-11 / P0.3-12
- **Проблема:** отсутствие четкой валидации payment term <=365 отдельно от absolute day.
- **Решение:** centralized validation term days через `validatePaymentTermDays`; absolute day >365 разрешен.
- **Файлы:** `src/domain/calculations/paymentDays.ts`, `src/domain/validation/financialValidation.ts`
- **Тест:** `P0.3-09/10/11/12`

### P0.3-14 / P0.3-15
- **Проблема:** плоская проверка `Object.values` не ловит nested NaN/Infinity.
- **Решение:** добавлен рекурсивный `findNonFinitePaths`; расчет завершаетcя controlled error-result.
- **Файлы:** `src/domain/calculations/dealCalculator.ts`
- **Тест:** `P0.3-14/15`

### P0.3-16 / P0.3-17
- **Решение:** What-if и P0.2 regression сохранены и проверены.
- **Тесты:** P0.2 regression блок в `dealCalculator.test.ts`

### P0.3-18 / P0.3-19
- **Решение:** разделены смысловые поля `maxCashGap/cashGapPeakDay/fundingDurationDays` и `financingCost`; UI получает их отдельно через единый result.
- **Файлы:** `src/domain/calculations/dealCalculator.ts`, `src/features/calculator/DealCalculatorApp.tsx`

### P0.3-20
- **Решение:** lifecycle path подтвержден тестами `approved -> edit -> new draft`.
- **Файлы:** `src/domain/dealLifecycle.ts`, `src/domain/calculations/dealCalculator.test.ts`

## 2. Tests

### Существующие тесты
- P0.2 regression набор сохранен (what-if, weighted day, supplier bases, minimum price/discount, validation, risk).

### Новые тесты P0.3
- Financing OFF + gap / Financing ON + same gap
- Approved snapshot immutable after edit
- Supplier deferral exactness + Test D
- term 365 valid / term 366 invalid / absolute day 425
- Recursive nested NaN/Infinity
- Интервальная формула финансирования + final interval

### Результат
- **19 passed / 0 failed**

## 3. Validation

- **TypeScript:** PASS
- **Lint:** PASS
- **Tests:** PASS
- **Build:** PASS

## 4. Regression

- **P0.2 regression:** PASS
- **P0.3 regression:** PASS

## 5. Остаточные проблемы

- P0: не обнаружено.
- P1: enterprise auth/authz и multi-user hard security (не в scope P0.3).
- P2: расширенный reporting UX по historical snapshots.
