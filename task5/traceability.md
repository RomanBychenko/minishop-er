# MiniShop — трасування Component Diagram V2

Підстава: затверджений [spec.md](spec.md) та [review-01.md](review-01.md) (три уточнення V1 → V2). Діаграма: [component.puml](component.puml), [component.svg](component.svg). Посилання нижче відносні до `task5/` у репозиторії.

Джерела: [ER](../task1/README.md), [Use Cases](../task2/use-cases.puml), [вимоги](../task2/requirements.md), [сценарії](../task2/scenarios.feature), [специфікація UC](../task2/spec.md), [Sequence](../task3/spec.md), [ADR транзакції](../task3/adr/0001-order-confirmation.md), [Activity](../task4/activity.puml), [специфікація процесу](../task4/spec.md).

## 1. Компоненти, межі та дані

| Компонент | Відповідальність | Трасування і підстава |
|---|---|---|
| ShopUI | Каталог, реєстрація, редагування тимчасових позицій, підтвердження, власні замовлення | UC-01–06; [SC-01](../task3/sc-01.puml)–[SC-05](../task3/sc-05.puml), учасник ShopUI; доріжка Покупець у Activity (взаємодія з UI); NFR-04, 05 |
| Router | Єдиний вхід HTTP та маршрутизація до контролерів, виклик перевірки сесії для захищених операцій | UC-01–06; деталізація переходу ShopUI → OrderService у SC-01–05, затверджена spec №5 (не окремий учасник попередніх діаграм) |
| AuthMiddleware | Перевірка вже авторизованої серверної сесії лише для захищених операцій | Передумова в UC-03 і SC-01–05; UC-06, NFR-07; деталізація за spec №5 |
| CatalogController | Обробка HTTP-запитів перегляду каталогу | UC-01; цілі користувача у task2/spec.md; деталізація за spec №5 |
| CustomerController | Обробка HTTP-запиту реєстрації | UC-02; унікальний email у task1/README.md та task2/spec.md; деталізація за spec №5 |
| OrderController | Прийняття запитів оформлення й перегляду власних замовлень, повернення результатів | UC-03–06; виклики UI → OrderService у SC-01–05; Activity, сигнали підтвердження й переривання; NFR-07; деталізація за spec №5 |
| CatalogService | Отримання товарів та категорій | UC-01; ER: CATEGORY, PRODUCT; NFR-01 |
| CustomerService | Реєстрація CUSTOMER з унікальним email | UC-02; ER: CUSTOMER.email UK; task2/spec.md |
| OrderService | Керує оформленням: перевіряє кількість, відхиляє підтвердження порожнього замовлення, отримує результати підтвердження; отримує customerId із серверної сесії та передає його для оформлення і перегляду власних замовлень | UC-03–06; FR-05–14, 16–26; SC-01–05 (учасник OrderService); task4/spec.md §3; NFR-02, 06, 07 |
| CustomerRepository | Доступ до CUSTOMER, збереження унікальності email | ER: CUSTOMER (customer_id, full_name, email UK); UC-02 та task2/spec.md; деталізація за spec №5 |
| ProductRepository | Доступ до CATEGORY, PRODUCT; актуальні ціни, читання із блокуванням у спільній транзакції | ER: CATEGORY, PRODUCT.price; UC-01; SC-01, SC-02: findProduct(); SC-05: getCurrentPricesForUpdate(); task4/spec.md §3 |
| OrderRepository | Атомарне оформлення, історичні ціни, належність замовлення, список і деталі за покупцем | ER: PURCHASE_ORDER, ORDER_ITEM; FR-12–14, 19–25; SC-05: confirmAndSave(); ADR транзакції; task4/spec.md §3; UC-06, NFR-06, 07 |
| TemporaryOrder | Ізольований тимчасовий стан серверної сесії: productId, quantity, shownPrice, стан очікування повторного підтвердження, підсумок та очищення | FR-05–11, 16–18, 26; SC-01–05 (учасник TemporaryOrder); task3/spec.md критерії 4–10; task4/spec.md §3. Не є ER-сутністю; серверне сховище одного Backend |
| MiniShop DB (сховище) | Постійне зберігання п'яти сутностей з ER, SQL і транзакції | task1/README.md: усі 5 сутностей і 4 зв'язки; task2/requirements.md: «Узгодженість з ER-моделлю»; SC-01, 02, 05, Database; NFR-06 |

Межа MiniShop System збігається з областю системи в Use Case. Актор «Користувач» зовні — загальний актор UC-01, батьківський для Гостя й Покупця. ShopUI, компонент-контейнер MiniShop Backend і MiniShop DB усередині системи; БД поза Backend. Доріжка MiniShop у task4/activity.puml розкрита через ці внутрішні частини, а не перенесена як новий компонент.

Підрахунок: 13 функціональних компонентів (1 UI + 5 API + 3 Services + 4 Data Access), окремо 1 контейнер Backend і 1 БД. Пакети — логічні шари, не додаткові виконувані компоненти. Відповідно до лекції №11 (§11.5, 11.6, 11.8, 11.10), порти належать Backend, а зовнішніх інтеграцій немає.

## 2. Трасування всіх видимих зв'язків

Стрілка залежності спрямована від споживача до постачальника. HTTP API та SQL — assembly-з'єднання required/provided; показані socket і lollipop. Зв'язок порту HTTP in з Router — делегування, а не ще один HTTP-контракт. У таблиці окремо наведено обидві половини кожного assembly, щоб зіставити всі видимі сегменти рендера.

| № | Зв'язок | Підстава / операція |
|---|---|---|
| 1 | Користувач → ShopUI | task2/use-cases.puml: User, Guest, Customer; SC-01–05: Customer → ShopUI; Activity: дія покупця |
| 2 | ShopUI — HTTP API (required) | SC-01–05: UI ініціює виклики; UC-01–06; HTTP — деталізація в task5/spec.md |
| 3 | HTTP in — HTTP API (provided) | SC-01–05: система приймає виклики; task5/spec.md визначає контракт Backend для UI |
| 4 | HTTP in → Router (делегування) | UI → OrderService у SC-01–05 деталізовано входом HTTP і маршрутизацією; task5/spec.md; лекція §11.6, 11.10 |
| 5 | Router → AuthMiddleware | UC-03: авторизація як передумова; UC-06; SC-01–05: авторизована сесія; NFR-07. Деталізація за spec №5 |
| 6 | Router → CatalogController | UC-01; каталожний запит, task2/spec.md; деталізація API за spec №5 |
| 7 | Router → CustomerController | UC-02; реєстрація, task2/spec.md; деталізація API за spec №5 |
| 8 | Router → OrderController | UC-03–06; SC-01–05: запити UI; деталізація API за spec №5 |
| 9 | CatalogController → CatalogService | UC-01, task2/spec.md; розподіл HTTP/логіки за spec №5 |
| 10 | CustomerController → CustomerService | UC-02, task2/spec.md; розподіл HTTP/логіки за spec №5 |
| 11 | OrderController → OrderService | SC-01–05: OrderService приймає addItem, changeQuantity, removeItem, confirmOrder, cancelCheckout; UC-03–06 |
| 12 | CatalogService → ProductRepository | UC-01; ER CATEGORY і PRODUCT; task5/spec.md визначає репозиторій каталогу |
| 13 | CustomerService → CustomerRepository | UC-02; ER CUSTOMER.email UK; реєстрація з унікальним email |
| 14 | OrderService → TemporaryOrder | SC-01: addOrIncrease, removeItem, setQuantity, getSnapshot, applyConfirmationResult; SC-02: повторне додавання; SC-03: порожній snapshot; SC-04: getSummary; SC-05: оновлення ціни, clear; FR-05–11, 16–18, 26 |
| 15 | OrderService → ProductRepository | SC-01, SC-02: findProduct(productId); актуальна ціна нової позиції; FR-06, 08, 09; task4/spec.md §3 |
| 16 | OrderService → OrderRepository | SC-01, SC-02, SC-05: confirmAndSave(customerId, items); UC-06 і NFR-07: список/деталі лише власних замовлень; FR-12–14, 19–25 |
| 17 | OrderRepository → ProductRepository | SC-05, рядки 50–54: getCurrentPricesForUpdate(tx, productIds); ADR транзакції; task4/spec.md §3. Той самий tx, без зворотної залежності |
| 18 | CustomerRepository → SQL out | UC-02; CUSTOMER у ER та унікальність email; SQL-контракт за spec №5 |
| 19 | ProductRepository → SQL out | SC-01, SC-02: readProduct; SC-05: readAndLockProductPrices(tx, productIds); ER CATEGORY і PRODUCT |
| 20 | OrderRepository → SQL out | SC-05: beginTransaction, insertOrderAndItems, commit, rollbackIfActive; ER PURCHASE_ORDER, ORDER_ITEM; NFR-06, 07 |
| 21 | SQL out — SQL (required) | Sequence: репозиторії звертаються до Database; spec №5 уточнює SQL через спільний вихідний порт Backend |
| 22 | MiniShop DB — SQL (provided) | ER-модель; SC-01, 02, 05: Database; ADR транзакції; spec №5 визначає SQL як контракт DB |

Router, контролери, CatalogService, CustomerService і CustomerRepository — архітектурна деталізація вже наявних UC, а не нові сценарії. UC-01, 02, 06 не мають окремих EARS FR у task2/requirements.md, тому трасуються до Use Cases, task2/spec.md, ER та відповідних NFR. Умови реєстрації не означають додавання нового механізму входу. Приховані layout-зв'язки у PlantUML невидимі, семантичними залежностями не є.

## 3. Покриття сценаріїв, правил і NFR

| Вимога / сценарій | Відповідальна частина | Узгодженість |
|---|---|---|
| SC-01, успішне оформлення | ShopUI → HTTP/API → OrderService, TemporaryOrder, ProductRepository, OrderRepository, DB | FR-05–14, 16, 17, 19–26: коректні позиції, підсумок, перевірені ціни, NEW, один атомарний запис з усіма позиціями; ідентифікатори string і created_at; після commit очищення та номер; старі unit_price незмінні |
| SC-02, повторне додавання | OrderService, TemporaryOrder, ProductRepository, OrderRepository | FR-07–09, 25: збільшення кількості за productId без дублювання, показана ціна наявної позиції не змінюється |
| SC-03, порожнє замовлення | OrderService, TemporaryOrder | FR-10, 16, 26: порожні тимчасові позиції допустимі; підтвердження порожнього замовлення відхиляється, snapshot не передається для запису |
| SC-04, некоректна кількість | OrderService, TemporaryOrder | FR-07: лише додатне ціле; неправильна кількість не змінює і не створює позицію |
| SC-05, зміна ціни | OrderRepository → ProductRepository, SQL/DB; OrderService → TemporaryOrder | FR-11, 13, 18, 23, 26; ADR №3: коротка спільна транзакція з блокуванням всіх поточних цін, порівняння за productId, rollback без записів при зміні хоча б однієї ціни, оновлення показаних цін (shownPrice) і підсумку в сесії без зміни товарів і кількостей; повторне підтвердження навіть за незмінної загальної суми |
| Процес task4/spec.md §3 | OrderService, TemporaryOrder, OrderRepository, ProductRepository | Порівняння вже отриманих цін першої та решти позицій через fork/join — внутрішня поведінка транзакційної операції, не окрема черга чи компонент. У стані очікування немає редагування, лише повторне підтвердження або переривання; після помилки позиції залишаються; rollback лише якщо транзакція активна; очищення після commit або переривання |
| UC-01 / NFR-01 | ShopUI, CatalogController, CatalogService, ProductRepository, DB | Каталог до 2 с при заданому навантаженні — ціль |
| UC-02 | ShopUI, CustomerController, CustomerService, CustomerRepository, DB | Реєстрація та унікальний email |
| NFR-02, NFR-03 | ShopUI, Backend, DB | Оформлення до 3 с, до 50 одночасних користувачів — цілі |
| NFR-04, NFR-05 | ShopUI | Ширина 360–1920 px, українська мова — цілі |
| NFR-06 | OrderRepository, ProductRepository, DB | Спільний tx, commit тільки після запису всіх даних; rollback без часткових записів |
| UC-06 / NFR-07 | AuthMiddleware, OrderService, OrderRepository, DB | AuthMiddleware перевіряє сесію лише для захищених операцій; OrderService отримує customerId із серверної сесії; OrderRepository фільтрує список і деталі за власником, а не довіряє customerId від UI |

Нефункціональні цілі швидкодії та поведінка майбутньої реалізації не підтверджуються самим SVG: тести застосунку не проводилися. Тут перевіряється архітектурне покриття.

## 4. Уточнення V1 → V2

| № | Зауваження з review-01.md | Виправлення та підтвердження |
|---|---|---|
| 1 | Неявна роль AuthMiddleware та джерело customerId | Легенда явно уточнює захищені операції, отримання customerId саме OrderService із серверної сесії та фільтрацію власника в OrderRepository. Spec, критерій 4; NFR-07, SC-01–05. |
| 2 | Неоднозначна заборона порожнього замовлення, неявне оновлення показаних цін | Легенда: «порожнє замовлення не оформлюється»; при зміні ціни — rollback без записів, оновлення показаних цін і підсумку, повторне підтвердження навіть за незмінної загальної суми. FR-10, 11, 18; SC-03, SC-05; task4/spec.md §3. |
| 3 | Стрілка OrderRepository → ProductRepository проходила біля нижніх кутів | Збільшено відстань між вузлами та прибрано суперечливе приховане обмеження розкладки. У SVG стрілка проходить горизонтально між серединами бокових меж блоків з проміжком приблизно 64 px; напрямок збережено. Spec, критерій 5; SC-05, рядки 50–54. |

Це уточнення представлення моделі, не зміни архітектури та бізнес-правил. Усі 11 затверджених рішень чинні; склад компонентів, меж, портів, інтерфейсів і семантичних залежностей не змінився.

## 5. Перевірка V2

- PlantUML 1.2025.10, Graphviz 2.42.4, Java OpenJDK. У робочому каталозі V2 виконано:
  - `java -jar ../plantuml.jar -checkonly task5/component.puml` — exit code 0.
  - `java -jar ../plantuml.jar -tsvg task5/component.puml` — exit code 0.
  - `java -jar ../plantuml.jar -tpng task5/component.puml` — exit code 0 (проміжний огляд, PNG не входить у комплект).
- SVG згенеровано PlantUML; XML розібрано, розмір 1159 × 1923 px. Переглянуто растровий експорт саме SVG: шари, компоненти, підписи й стрілки читабельні, ненавмисних перекриттів не виявлено.
- Порівняння XML V1 і V2: множини ідентифікаторів усіх видимих зв'язків, сутностей діаграми та контейнерів збігаються. 13 функціональних компонентів, 1 Backend, 1 DB, 22 видимі зв'язки, зокрема 16 внутрішніх пунктирних залежностей з незмінними напрямками, два provided/required-контракти й два порти.
- OrderRepository → ProductRepository: обидва блоки мають однакові вертикальні межі (1167,7969–1230,3907); лінія проходить на y=1199,2969. Проміжок між компонентами 64,1582 px; наконечник спрямований до ProductRepository. Отже, стрілку відокремлено від нижніх кутів.
- Відповідність специфікації та трасування завдань 1–4 перевірені на рівні моделі; це не підтвердження фактичного виконання NFR швидкодії чи тестів застосунку.

Компонентний рівень не деталізує алгоритми SC-01–05 чи механізм отримання авторизованої сесії. Усі попередні бізнес-правила, вимоги та рішення залишаються чинними.
