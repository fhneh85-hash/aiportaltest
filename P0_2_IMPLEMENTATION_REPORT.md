# P0.2 IMPLEMENTATION REPORT

## 1. Исправленные проблемы

### P0.2-01
- **Проблема:** What-if ломал скидку при `discountType=amount`.
- **Причина:** amount трактовался как percent.
- **Исправление:** добавлен `buildWhatIfDeal()` с нормализацией через текущий процент скидки.
- **Файлы:** `src/domain/scenarios/whatIf.ts`, `src/features/calculator/DealCalculatorApp.tsx`, тесты.

### P0.2-02
- **Проблема:** approved версия могла стать изменяемой через обычные update-пути.
- **Причина:** неполная защита только в локальных местах.
- **Исправление:** централизован `ensureDealEditable()` в lifecycle update pipeline.
- **Файлы:** `src/domain/dealLifecycle.ts`, `src/features/calculator/DealCalculatorApp.tsx`.

### P0.2-03
- **Проблема:** обход immutable через отдельные пути изменения.
- **Причина:** разные update-паттерны.
- **Исправление:** все mutation пути завязаны на `patchDeal -> ensureDealEditable`.
- **Файлы:** `src/features/calculator/DealCalculatorApp.tsx`.

### P0.2-04
- **Проблема:** approved snapshot недостаточно полный.
- **Причина:** snapshot-модель неполная.
- **Исправление:** расширен `DealVersionSnapshot` (status, approvedAt/by/comment, calculationResultSnapshot и т.д.).
- **Файлы:** `src/types/deal.ts`, `src/domain/dealLifecycle.ts`.

### P0.2-05
- **Проблема:** version lifecycle не гарантировал неизменность предыдущей approved версии.
- **Причина:** отсутствовал строгий immutable переход.
- **Исправление:** approved редактирование переводит в новую draft-версию (`version+1`) и сохраняет approved snapshot.
- **Файлы:** `src/domain/dealLifecycle.ts`.

### P0.2-06
- **Проблема:** stale state при последовательных изменениях.
- **Причина:** использование захваченного `deal` при построении новых массивов.
- **Исправление:** ключевые mutation paths переписаны на functional updates (`prev`).
- **Файлы:** `src/features/calculator/DealCalculatorApp.tsx`.

### P0.2-07
- **Проблема:** неполная валидация supplier дат.
- **Причина:** отсутствовали проверки order/shipment/delivery отношений.
- **Исправление:** расширены blocking/warning rules + поддержка `deliveryDay`.
- **Файлы:** `src/domain/validation/financialValidation.ts`, `src/types/deal.ts`, `src/domain/calculations/paymentDays.ts`.

### P0.2-08
- **Проблема:** `exchangeRate || 1` скрывал некорректные данные.
- **Причина:** fallback в расчетном ядре.
- **Исправление:** fallback удален, exchangeRate>0 enforced validation.
- **Файлы:** `src/domain/calculations/dealCalculator.ts`, `src/domain/validation/financialValidation.ts`.

### P0.2-09
- **Проблема:** неполная validation скидки.
- **Исправление:** amount <= nominalPrice, percent 0..100, amount >=0.
- **Файлы:** `src/domain/validation/financialValidation.ts`.

### P0.2-10
- **Проблема:** retention должен игнорироваться при disabled.
- **Исправление:** `retentionEnabled` добавлен и учтен в расчете + validation.
- **Файлы:** `src/types/deal.ts`, `src/features/calculator/defaults.ts`, `src/domain/calculations/dealCalculator.ts`, `src/domain/validation/financialValidation.ts`.

### P0.2-11 / P0.2-12
- **Проблема:** требуется доказуемая интервальная модель финансирования и final interval покрытие.
- **Исправление:** добавлены точные regression tests с формульной проверкой.
- **Файлы:** `src/domain/calculations/dealCalculator.test.ts`.

### P0.2-13
- **Проблема:** supplier deferral saving требовал строгих сценарных проверок.
- **Исправление:** добавлены A/B/C сценарии тестирования.
- **Файлы:** `src/domain/calculations/dealCalculator.test.ts`.

### P0.2-14
- **Проблема:** minimum price в edge cases (высокая target margin).
- **Исправление:** `minimumPriceUnavailable` + message + регрессии.
- **Файлы:** `src/types/deal.ts`, `src/domain/calculations/dealCalculator.ts`, тесты.

### P0.2-15
- **Проблема:** max discount regression.
- **Исправление:** тест с кейсом nominal=10m/min=8m.
- **Файлы:** `src/domain/calculations/dealCalculator.test.ts`.

### P0.2-16
- **Проблема:** риск NaN/Infinity.
- **Исправление:** guards + тесты no NaN/no Infinity.
- **Файлы:** `src/domain/calculations/dealCalculator.ts`, `src/domain/money.ts`, тесты.

### P0.2-17
- **Проблема:** риск двойного учета risk reserve.
- **Исправление:** regression test подтверждает single-count.
- **Файлы:** `src/domain/calculations/dealCalculator.test.ts`.

### P0.2-18
- **Проблема:** warranty трактовка требовала прозрачности.
- **Исправление:** test coverage и явная формула в документации.
- **Файлы:** тесты + `FINANCIAL_MODEL.md`.

### P0.2-19
- **Проблема:** VAT нельзя ломать, но нужна проверка ограничений.
- **Исправление:** модель сохранена, формулы и ограничения документированы.
- **Файлы:** `FINANCIAL_MODEL.md`.

### P0.2-20
- **Проблема:** save мог опираться на неактуальный result.
- **Исправление:** перед save/status result пересчитывается от актуального `prevDeal`.
- **Файлы:** `src/features/calculator/DealCalculatorApp.tsx`.

### P0.2-21
- **Проблема:** consistency calculator/report/dashboard.
- **Исправление:** dashboard продолжает использовать `calculateDeal` как единый источник (DealCalculationResult).
- **Файлы:** `src/features/calculator/DealCalculatorApp.tsx`.

### P0.2-22
- **Исправление:** обновлены docs.
- **Файлы:** `FINANCIAL_MODEL.md`, `docs/ARCHITECTURE.md`, `TESTING.md`, `CHANGELOG.md`.

### P0.2-23
- **Исправление:** расширен test suite.
- **Файлы:** `src/domain/calculations/dealCalculator.test.ts`.

## 2. Financial Engine

Изменения:
- exchangeRate fallback удален;
- retention учитывается только при `retentionEnabled`;
- minimum price search использует effective margin (`economicProfit/grossRevenue`), а не только округленный margin;
- добавлен флаг недостижимой целевой маржи.

## 3. Versioning

Текущая модель:

`DRAFT -> ON_APPROVAL -> APPROVED`

При редактировании approved:
- создается новая draft версия (`version+1`),
- approved snapshot сохраняется неизменным.

## 4. Tests

- Всего: **25**
- Passed: **25**
- Failed: **0**

## 5. Build

**PASS**

## 6. Typecheck

**PASS**

## 7. Lint

**PASS**

## 8. Остаточные проблемы

### P0
- Нет открытых P0 по текущему объему P0.2.

### P1
- Нужен dedicated UI для просмотра исторических approved snapshots по версиям (сейчас snapshot хранится, но UX минимален).
- Нет server-side authz enforcement (local-first ограничение).

### P2
- Factoring extension point есть, полноценное сравнение вариантов в UI не завершено.

## 9. Что НЕ было изменено

- Не переписывался financial engine с нуля.
- Не удалялись existing функции (registry, dashboard, import/export, print, versioning).
- Не внедрялась тяжелая серверная многопользовательская архитектура.
- VAT cash timing не моделировался отдельно (ограничение сохранено и документировано).

## 10. Production readiness

**MVP READY**

(Не `PRODUCTION READY` для enterprise multi-user сценария до внедрения полноценной server auth/security/audit trail.)
