# AUDIT P0.1 BEFORE

Ниже зафиксирован аудит текущей реализации **до внесения исправлений**.

| ID | Файл | Проблема | Причина | План исправления |
|---|---|---|---|---|
| P0.1-01 | `src/types/deal.ts`, `src/domain/calculations/dealCalculator.ts` | Нет `paymentDueFrom`, расчет дней поставщика не учитывает базу (order/shipment/delivery) | Используется только `payment.day` | Добавить `paymentDueFrom`, `shipmentDay`, единую функцию `calculateSupplierPaymentDay()` и заменить все прямые расчеты дней |
| P0.1-02 | `src/domain/calculations/dealCalculator.ts` | Нет единого `CashFlowEvent` engine | Локальные `EventPoint` и частичная агрегация | Ввести тип `CashFlowEvent`, единый пайплайн событий, агрегацию cashIn/cashOut/net/cumulative/maxGap |
| P0.1-03 | `src/types/deal.ts`, `src/domain/calculations/dealCalculator.ts` | Economic P&L и Cash Flow смешаны в итоговой модели | Поля частично пересекаются семантически | Разделить итог: блок economic и блок cashFlowSummary, документировать в `FINANCIAL_MODEL.md` |
| P0.1-04 | `src/domain/calculations/dealCalculator.ts`, `src/features/calculator/DealCalculatorApp.tsx` | Используется простое среднее delay вместо weighted | `average*Delay()` по дням без веса сумм | Добавить `calculateWeightedPaymentDay()` и использовать в scoring/approval/dashboard |
| P0.1-05 | `src/domain/calculations/dealCalculator.ts` | Финансирование не имеет полного слоя защит и не возвращает детализацию периода | Расчет базовый, проверки ограничены | Усилить engine: отрицательный cumulative по интервалам, guard от NaN/Infinity/negative, disable/rate=0 |
| P0.1-06 | `src/domain/calculations/dealCalculator.ts` | Экономия отсрочки поставщика считается приближенной формулой | `directCosts * rate * averageDelay / 365` | Считать через 2 сценария cash flow (без отсрочки / с фактической отсрочкой), вернуть `supplierDeferralSaving`, `cashGapReduction` |
| P0.1-07 | `src/domain/calculations/dealCalculator.ts` | Minimum price алгебраический, без полного пересчета сделки | Нет `calculateDealAtPrice` | Добавить `calculateDealAtPrice` + binary search по целевой марже |
| P0.1-08 | `src/domain/calculations/dealCalculator.ts`, `src/features/calculator/DealCalculatorApp.tsx` | Max discount только в %, без денежного эквивалента и без нового minimum-price engine | Текущая формула упрощенная | Пересчитать от binary-search minimum price, вывести amount и percent (0..100) |
| P0.1-09 | `src/types/deal.ts`, `src/features/calculator/defaults.ts`, `src/features/calculator/DealCalculatorApp.tsx` | Нет `calculationSettingsSnapshot` и `calculationVersion` для исторических версий | Версия сделки хранит только deal/result | Добавить snapshot в версию, использовать его для исторического пересчета и неизменности approved |
| P0.1-10 | `src/features/calculator/DealCalculatorApp.tsx` | Approved сделка редактируется напрямую | Нет защиты immutable approved | Добавить guard: при попытке изменения approved создавать новую draft-версию |
| P0.1-11 | `src/types/deal.ts`, `src/features/calculator/DealCalculatorApp.tsx` | Нет истории approval actions | Хранятся только текущие статусы | Добавить `DealApprovalAction[]`, логировать submitted/approved/rejected/returned/cancelled |
| P0.1-12 | `src/domain/calculations/dealCalculator.ts` | Валидация нецентрализованная, нет blocking/warnings структуры | `validateDeal()` возвращает просто string[] | Сделать validation layer с уровнями severities и централизованными правилами |
| P0.1-13 | `src/domain/calculations/dealCalculator.ts` | Несистемная денежная арифметика (`Math.round` локально) | Нет единых round-правил | Создать `money.ts` (`roundMoney`, `roundPercent`, `roundDays`, safe number ops) |
| P0.1-14 | `src/types/deal.ts`, `src/domain/calculations/dealCalculator.ts` | Risk model ограничен категориями и не документирован как derived | Нет категории legal/payment/other, expectedLoss не типизирован | Расширить категории и гарантировать derived expected risk без двойного учета |
| P0.1-15 | `src/types/deal.ts`, `src/domain/calculations/dealCalculator.ts`, `src/features/calculator/defaults.ts` | Нет явной модели warranty | Warranty только как общая категория расходов/рисков | Добавить модель warranty и расчет `warrantyReserveByPercent`, `expectedWarrantyLoss`, `totalWarrantyCost` |
| P0.1-16 | `src/types/deal.ts`, `src/domain/calculations/dealCalculator.ts` | Нет структурированной модели банковских расходов | Банковские затраты только через generic expenses | Добавить banking config и формулы комиссий по базе |
| P0.1-17 | `src/storage/local.ts`, `src/features/calculator/DealCalculatorApp.tsx` | Импорт JSON без schema validation, возможна потеря данных | `JSON.parse() as Deal` | Ввести import envelope schemaVersion=2.0, полную валидацию, atomic import |
| P0.1-18 | `src/storage/local.ts`, `src/types/deal.ts` | Нет метаданных createdAt/updatedAt/revision | Local-first есть, но без защиты ревизий | Добавить metadata и merge-strategy по revision |
| P0.1-19 | `src/db/schema.ts`, UI/доки | PostgreSQL schema пустая, но проект fullstack-шаблон | База не используется в бизнес-потоке | Явно документировать local-first и убрать/не допускать ложные claims о полной PostgreSQL persistence |
| P0.1-20 | `src/app/api/*`, `src/features/calculator/DealCalculatorApp.tsx` | role switch в UI не является безопасностью | Нет auth/authz abstraction | Добавить `getCurrentUser()/requireRole()` abstraction с явным ограничением до реальной auth |
| P0.1-21 | `src/types/deal.ts`, `src/domain/calculations/dealCalculator.ts` | VAT model неполная | Только `vatIncluded` флаг | Ввести `vatRate`, net/gross/vat split, задокументировать, что cash VAT timing пока не моделируется |
| P0.1-22 | `src/features/calculator/DealCalculatorApp.tsx` | KPI вывод неполный по новой целевой модели | Нет cashIn/cashOut, peak day, discount amount | Обновить блок результата менеджера согласно требуемому набору |
| P0.1-23 | `src/features/calculator/DealCalculatorApp.tsx` | Риск ломки существующих экранов при правках | Монолитный компонент | Исправлять точечно, не удаляя вкладки/реестр/экспорт/версионирование |
| P0.1-24 | `src/domain/calculations/dealCalculator.test.ts` | Нет полного regression набора по P0.1 | Есть только базовые тесты | Добавить 13 тестов из требований |
| P0.1-25 | `package.json`, CI-процедура | Нет скрипта `test` в package.json | Сейчас есть только typecheck/lint/build | Добавить test script через `npm pkg set` и прогнать typecheck/lint/test/build |
| P0.1-26 | `docs/ARCHITECTURE.md`, новые docs | Нет полной финансовой документации по новой модели | Доки краткие | Добавить/обновить `FINANCIAL_MODEL.md`, `ARCHITECTURE.md`, `TESTING.md`, `CHANGELOG.md`, `P0_1_IMPLEMENTATION_REPORT.md` |

## Дополнительно по структуре репозитория

- `src/domain/constants/*` отсутствует.
- `src/components/calculator/*` отсутствует (функционал находится в `src/features/calculator/DealCalculatorApp.tsx`).
- `src/components/dashboard/*` отсутствует (dashboard встроен в тот же файл).
- `tests/*` как отдельная папка отсутствует (тесты в `src/domain/calculations/dealCalculator.test.ts`).
