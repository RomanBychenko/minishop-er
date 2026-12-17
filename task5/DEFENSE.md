# DEFENSE — Завдання 5: Архітектура (Component Diagram)

Биченко Роман В'ячеславович, ІМ-54. Варіант Б — з AI

## 1. Намір і критерії

Моя мета — показати архітектуру MiniShop з одним Backend, однією БД та горизонтальними шарами. Я затвердив 11 рішень і попросив AI створити Component Diagram у PlantUML, SVG та трасування до завдань 1–4, не змінюючи бізнес-правил

[Специфікація](spec.md) · [Діаграма V2](component.svg) · [Промпти](ai/01-analysis.md) · [Генерація V1](ai/04-generation.md)

## 2. Топ-3 розбіжності V1 — V2

| Розбіжність | Виправлення | Коміт |
|---|---|---|
| 1. Неявні ролі авторизації (критерій 4) | Уточнено захищені операції, отримання customerId із сесії та фільтрацію власника | [11b07c1](https://github.com/RomanBychenko/minishop-er/commit/11b07c1) |
| 2. Неоднозначний опис порожнього замовлення і зміни цін (критерій 4) | Відхиляється саме оформлення порожнього замовлення; оновлюються показані ціни та підсумок | [11b07c1](https://github.com/RomanBychenko/minishop-er/commit/11b07c1) |
| 3. Стрілка OrderRepository → ProductRepository біля кутів блоків (критерій 5) | Горизонтальне з'єднання бокових меж, проміжок близько 64 px | [11b07c1](https://github.com/RomanBychenko/minishop-er/commit/11b07c1) |

[V1 — f78a1a5](https://github.com/RomanBychenko/minishop-er/commit/f78a1a5) · [Аудит](review-01.md) · [Уточнення spec — 9e264d3](https://github.com/RomanBychenko/minishop-er/commit/9e264d3) · [Промпт виправлення](ai/05-feedback-regeneration.md)

## 3. Ключове рішення

Обрав OrderRepository як власника спільної транзакції з ProductRepository, щоб зберегти логіку SC-05: блокування цін, атомарний запис і rollback. Альтернатива — OrderService або окремий TransactionManager — потребувала б зміни попередньої моделі

[ADR](adr/0001-order-architecture.md) · [be24ba4](https://github.com/RomanBychenko/minishop-er/commit/be24ba4)

## 4. Перевірка

Локально виконав `-checkonly` та `-tsvg` (PlantUML 1.2026.11beta1, 84e23a1) — обидва exit code 0. Збережений SVG V2: 1159 × 1923 px. Перевірено 13 компонентів, 22 зв'язки, 11 рішень та всі три виправлення. Повторний рендер AI у PlantUML 1.2025.10 збігся з наданим SVG. Реальний застосунок і швидкодія не тестувалися

[Трасування](traceability.md) · [Повторна перевірка](review-01.md#повторна-перевірка-v2)

AI допоміг з аналізом вимог, виявленням прогалин, пропонуванням альтернатив, генерацією та виправленню діаграми

