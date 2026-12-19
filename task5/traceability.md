# MiniShop — трасування Component Diagram V3

Підстава: актуальний затверджений [spec.md](spec.md) та [review-02.md](review-02.md) (три виправлення V2 → V3). Діаграма: [component.puml](component.puml), [component.svg](component.svg). Посилання нижче відносні до `task5/` у репозиторії.

Джерела: [ER](../task1/README.md), [Use Cases](../task2/use-cases.puml), [вимоги](../task2/requirements.md), [сценарії](../task2/scenarios.feature), [специфікація UC](../task2/spec.md), [Sequence](../task3/spec.md), [ADR транзакції](../task3/adr/0001-order-confirmation.md), [Activity](../task4/activity.puml), [специфікація процесу](../task4/spec.md).

## 1. Компоненти, межі та дані

| Компонент | Відповідальність | Трасування і підстава |
|---|---|---|
| ShopUI | Каталог, реєстрація, редагування тимчасових позицій, підтвердження, власні замовлення | UC-01–06; [SC-01](../task3/sc-01.puml)–[SC-05](../task3/sc-05.puml), учасник ShopUI; доріжка Покупець у Activity (взаємодія з UI); NFR-04, 05 |
| Router | Єдиний вхід HTTP та маршрутизація; для захищених операцій викликає AuthMiddleware, отримує перевірений контекст і передає його OrderController | UC-01–06; деталізація переходу ShopUI → OrderService у SC-01–05, затверджена spec №5 (не окремий учасник попередніх діаграм) |
| AuthMiddleware | Перевіряє авторизовану серверну сесію лише для захищених операцій, отримує з неї довірений customerId і повертає перевірений контекст Router | Передумова в UC-03 і SC-01–05; UC-06, NFR-07; деталізація за spec №5 |
| CatalogController | Обробка HTTP-запитів перегляду каталогу | UC-01; цілі користувача у task2/spec.md; деталізація за spec №5 |
| CustomerController | Обробка HTTP-запиту реєстрації | UC-02; унікальний email у task1/README.md та task2/spec.md; деталізація за spec №5 |
| OrderController | Прийняття запитів оформлення й перегляду власних замовлень, передача перевіреного контексту від Router до OrderService, повернення результатів | UC-03–06; виклики UI → OrderService у SC-01–05; Activity, сигнали підтвердження й переривання; NFR-07; деталізація за spec №5 |
| CatalogService | Отримання товарів та категорій | UC-01; ER: CATEGORY, PRODUCT; NFR-01 |
| CustomerService | Реєстрація CUSTOMER з унікальним email | UC-02; ER: CUSTOMER.email UK; task2/spec.md |
| OrderService | Керує оформленням: перевіряє кількість, відхиляє підтвердження порожнього замовлення, отримує результати підтвердження; отримує перевірений контекст від OrderController та передає довірений customerId до OrderRepository для оформлення і перегляду власних замовлень | UC-03–06; FR-05–14, 16–26; SC-01–05 (учасник OrderService); task4/spec.md §3; NFR-02, 06, 07 |
| CustomerRepository | Доступ до CUSTOMER, збереження унікальності email | ER: CUSTOMER (customer_id, full_name, email UK); UC-02 та task2/spec.md; деталізація за spec №5 |
| ProductRepository | Доступ до CATEGORY, PRODUCT; актуальні ціни, читання із блокуванням у спільній транзакції | ER: CATEGORY, PRODUCT.price; UC-01; SC-01, SC-02: findProduct(); SC-05: getCurrentPricesForUpdate(); task4/spec.md §3 |
| OrderRepository | Атомарне оформлення, історичні ціни; приймає довірений customerId від OrderService та фільтрує список і деталі виключно за власником | ER: PURCHASE_ORDER, ORDER_ITEM; FR-12–14, 19–25; SC-05: confirmAndSave(); ADR транзакції; task4/spec.md §3; UC-06, NFR-06, 07 |
| TemporaryOrder | Services: бізнес-логіка оновлення тимчасових позицій та розрахунку підсумку (calculateTotal()); ізольований стан серверної сесії (productId, quantity, shownPrice, очікування повторного підтвердження), очищення | FR-05–11, 16–18, 26; SC-01–05 (учасник TemporaryOrder; SC-01, рядки 46, 69, 84 — calculateTotal()); SC-05, рядок 96 — оновлення ціни та розрахунок підсумку; task3/spec.md критерії 4–10; task4/spec.md §3. Не є ER-сутністю; серверне сховище одного Backend |
| MiniShop DB (сховище) | Постійне зберігання п'яти сутностей з ER, SQL і транзакції | task1/README.md: усі 5 сутностей і 4 зв'язки; task2/requirements.md: «Узгодженість з ER-моделлю»; SC-01, 02, 05, Database; NFR-06 |

Межа MiniShop System збігається з областю системи в Use Case. Актор «Користувач» зовні — загальний актор UC-01, батьківський для Гостя й Покупця. ShopUI, компонент-контейнер MiniShop Backend і MiniShop DB усередині системи; БД поза Backend. Доріжка MiniShop у task4/activity.puml розкрита через ці внутрішні частини, а не перенесена як новий компонент.

Підрахунок: 13 функціональних компонентів (1 UI + 5 API + 4 Services + 3 Data Access), окремо 1 контейнер Backend і 1 БД. Пакети — логічні шари, не додаткові виконувані компоненти. Відповідно до лекції №11 (§11.5, 11.6, 11.8, 11.10), порти належать Backend, а зовнішніх інтеграцій немає.

## 2. Трасування всіх видимих зв'язків

Стрілка залежності спрямована від споживача до постачальника. HTTP API — єдине assembly-з'єднання required/provided (socket і lollipop). Зв'язок порту HTTP in з Router — делегування, а не ще один HTTP-контракт. Для єдиної MiniShop DB обрано пряму пунктирну залежність SQL out → MiniShop DB, без SQL lollipop/socket (§11.4 лекції №11). У таблиці обидві половини HTTP assembly наведено окремо: разом 21 видимий сегмент.

| № | Зв'язок | Підстава / операція |
|---|---|---|
| 1 | Користувач → ShopUI | task2/use-cases.puml: User, Guest, Customer; SC-01–05: Customer → ShopUI; Activity: дія покупця |
| 2 | ShopUI — HTTP API (required) | SC-01–05: UI ініціює виклики; UC-01–06; HTTP — деталізація в task5/spec.md |
| 3 | HTTP in — HTTP API (provided) | SC-01–05: система приймає виклики; task5/spec.md визначає контракт Backend для UI |
| 4 | HTTP in → Router (делегування) | UI → OrderService у SC-01–05 деталізовано входом HTTP і маршрутизацією; task5/spec.md; лекція §11.6, 11.10 |
| 5 | Router → AuthMiddleware | UC-03: авторизація як передумова; UC-06; SC-01–05: авторизована сесія; NFR-07. Виклик перевірки сесії; підпис «← довірений customerId» означає результат AuthMiddleware, який отримує Router, а не зворотну архітектурну залежність. |
| 6 | Router → CatalogController | UC-01; каталожний запит, task2/spec.md; деталізація API за spec №5 |
| 7 | Router → CustomerController | UC-02; реєстрація, task2/spec.md; деталізація API за spec №5 |
| 8 | Router → OrderController | UC-03–06; SC-01–05: запити UI; передача перевіреного контексту (customerId) від Router; spec №5, NFR-07 |
| 9 | CatalogController → CatalogService | UC-01, task2/spec.md; розподіл HTTP/логіки за spec №5 |
| 10 | CustomerController → CustomerService | UC-02, task2/spec.md; розподіл HTTP/логіки за spec №5 |
| 11 | OrderController → OrderService | SC-01–05: OrderService приймає addItem, changeQuantity, removeItem, confirmOrder, cancelCheckout; UC-03–06, NFR-07. OrderController передає перевірений контекст (customerId) до OrderService |
| 12 | CatalogService → ProductRepository | UC-01; ER CATEGORY і PRODUCT; task5/spec.md визначає репозиторій каталогу |
| 13 | CustomerService → CustomerRepository | UC-02; ER CUSTOMER.email UK; реєстрація з унікальним email |
| 14 | OrderService → TemporaryOrder (у межах Services) | SC-01: addOrIncrease, removeItem, setQuantity, getSnapshot, applyConfirmationResult; SC-02: повторне додавання; SC-03: порожній snapshot; SC-04: getSummary; SC-05: оновлення ціни, clear; FR-05–11, 16–18, 26 |
| 15 | OrderService → ProductRepository | SC-01, SC-02: findProduct(productId); актуальна ціна нової позиції; FR-06, 08, 09; task4/spec.md §3 |
| 16 | OrderService → OrderRepository | SC-01, SC-02, SC-05: confirmAndSave(customerId, items); SC-05, рядки 15, 42; передача довіреного customerId для оформлення та фільтрації списку/деталей (UC-06, NFR-07); FR-12–14, 19–25 |
| 17 | OrderRepository → ProductRepository | SC-05, рядки 50–54: getCurrentPricesForUpdate(tx, productIds); ADR транзакції; task4/spec.md §3. Той самий tx, без зворотної залежності |
| 18 | CustomerRepository → SQL out | UC-02; CUSTOMER у ER та унікальність email; вихід через SQL out за spec №5 |
| 19 | ProductRepository → SQL out | SC-01, SC-02: readProduct; SC-05: readAndLockProductPrices(tx, productIds); ER CATEGORY і PRODUCT |
| 20 | OrderRepository → SQL out | SC-05: beginTransaction, insertOrderAndItems, commit, rollbackIfActive; ER PURCHASE_ORDER, ORDER_ITEM; NFR-06, 07 |
| 21 | SQL out → MiniShop DB | Пряма пунктирна залежність через порт Backend до єдиної DB; ER-модель, SC-01, 02, 05: Database; ADR транзакції; spec №5 та лекція №11 §11.4, §11.6. Без SQL provided/required. |

Router, контролери, CatalogService, CustomerService і CustomerRepository — архітектурна деталізація вже наявних UC, а не нові сценарії. UC-01, 02, 06 не мають окремих EARS FR у task2/requirements.md, тому трасуються до Use Cases, task2/spec.md, ER та відповідних NFR. Умови реєстрації не означають додавання нового механізму входу. Приховані layout-зв'язки у PlantUML невидимі, семантичними залежностями не є.

## 3. Покриття сценаріїв, правил і NFR

| Вимога / сценарій | Відповідальна частина | Узгодженість |
|---|---|---|
| SC-01, успішне оформлення | ShopUI → HTTP/API → OrderService, TemporaryOrder, ProductRepository, OrderRepository, DB | FR-05–14, 16, 17, 19–26: коректні позиції, підсумок, перевірені ціни, NEW, один атомарний запис з усіма позиціями; ідентифікатори string і created_at; після commit очищення та номер; старі unit_price незмінні |
| SC-02, повторне додавання | OrderService, TemporaryOrder, ProductRepository, OrderRepository | FR-07–09, 25: збільшення кількості за productId без дублювання, показана ціна наявної позиції не змінюється |
| SC-03, порожнє замовлення | OrderService, TemporaryOrder | FR-10, 16, 26: порожні тимчасові позиції допустимі; підтвердження порожнього замовлення відхиляється, snapshot не передається для запису |
| SC-04, некоректна кількість | OrderService, TemporaryOrder | FR-07: лише додатне ціле; неправильна кількість не змінює і не створює позицію |
| SC-05, зміна ціни | OrderRepository → ProductRepository, SQL out → DB; OrderService → TemporaryOrder | FR-11, 13, 18, 23, 26; ADR №3: коротка спільна транзакція з блокуванням всіх поточних цін, порівняння за productId, rollback без записів при зміні хоча б однієї ціни, оновлення показаних цін (shownPrice) і підсумку в сесії без зміни товарів і кількостей; повторне підтвердження навіть за незмінної загальної суми |
| Процес task4/spec.md §3 | OrderService, TemporaryOrder, OrderRepository, ProductRepository | Порівняння вже отриманих цін першої та решти позицій через fork/join — внутрішня поведінка транзакційної операції, не окрема черга чи компонент. У стані очікування немає редагування, лише повторне підтвердження або переривання; після помилки позиції залишаються; rollback лише якщо транзакція активна; очищення після commit або переривання |
| UC-01 / NFR-01 | ShopUI, CatalogController, CatalogService, ProductRepository, DB | Каталог до 2 с при заданому навантаженні — ціль |
| UC-02 | ShopUI, CustomerController, CustomerService, CustomerRepository, DB | Реєстрація та унікальний email |
| NFR-02, NFR-03 | ShopUI, Backend, DB | Оформлення до 3 с, до 50 одночасних користувачів — цілі |
| NFR-04, NFR-05 | ShopUI | Ширина 360–1920 px, українська мова — цілі |
| NFR-06 | OrderRepository, ProductRepository, DB | Спільний tx, commit тільки після запису всіх даних; rollback без часткових записів |
| UC-06 / NFR-07 | AuthMiddleware, Router, OrderController, OrderService, OrderRepository, DB | AuthMiddleware перевіряє серверну сесію лише для захищених операцій та отримує довірений customerId; Router і OrderController передають перевірений контекст; OrderService передає довірений customerId OrderRepository для оформлення й перегляду; репозиторій фільтрує список і деталі виключно за власником. customerId від ShopUI не є доказом права доступу |

Нефункціональні цілі швидкодії та поведінка майбутньої реалізації не підтверджуються самим SVG: тести застосунку не проводилися. Тут перевіряється архітектурне покриття.

## 4. Виправлення V2 → V3 за review-02.md

| Розбіжність | Коміт зміни spec | Виправлення у V3 та обґрунтування |
|---|---|---|
| №1 — SQL lollipop | 6b7ac80 | Видалено SQL-інтерфейс та дві половини SQL assembly. Збережено SQL out, від нього одна пряма пунктирна залежність до MiniShop DB. Єдина БД не потребує абстракції змінного провайдера (§11.4 лекції №11); HTTP assembly та делегування незмінні. |
| №2 — шар TemporaryOrder | 8d5e978 | TemporaryOrder перенесено до Services: calculateTotal() та операції з позиціями належать бізнес-логіці (task3/sc-01.puml, рядки 46, 69, 84; sc-05.puml, рядок 96). Залежність OrderService → TemporaryOrder лишилася, тепер у межах одного шару. Немає нової ER-сутності чи БД сесій. |
| №3 — передача перевіреного контексту | a16f23a | Підписано існуючі залежності Router → AuthMiddleware (перевірка сесії, повернення довіреного customerId), Router → OrderController та OrderController → OrderService (перевірений контекст), OrderService → OrderRepository (довірений customerId). Легенда явно показує шлях даних AuthMiddleware → Router → OrderController → OrderService → OrderRepository та NFR-07. Повернення результату перевірки Router не є новою зворотною структурною залежністю. |

Коміти наведено за наданим завданням та затвердженою специфікацією. Зміни до історії Git не виконувалися. Решта рішень, бізнес-правила завдань 1–4 і два порти Backend залишаються чинними.

## 5. Відповідність лекції №11 та критеріям актуальної spec

- §11.4, §11.7: HTTP — provided/required-контракт на межі ShopUI і Backend; внутрішні залежності від конкретних компонентів — пунктирні стрілки. SQL out → DB — пряма залежність, а не надлишковий інтерфейс.
- §11.5, §11.8, §11.10: пакети як горизонтальні шари; бізнес-логіка TemporaryOrder в Services; репозиторії в Data Access. Залежності вниз або в межах шару (OrderService → TemporaryOrder, OrderRepository → ProductRepository). Один Backend і одна DB всередині загальної межі, актор зовні.
- §11.6: HTTP in та SQL out — порти Backend. HTTP in делегує Router; три репозиторії звертаються до DB через SQL out.
- §11.14, §11.17: декларативний PlantUML, реальний SVG з нього, візуальна перевірка та трасування всіх компонентів і зв'язків. Поза обсягом зовнішні інтеграції, оплата, доставка, Redis, черги, нові бізнес-функції та ER-сутності.

Компонентний рівень не деталізує алгоритми SC-01–05 чи механізм отримання авторизованої сесії. Усі попередні бізнес-правила, вимоги та рішення залишаються чинними.

## 6. Фактична перевірка V3

- PlantUML 1.2025.10 (2025-11-04), Graphviz 2.42.4, OpenJDK. Команди виконано з робочого каталогу V3:
  - `java -jar ../plantuml.jar -checkonly task5/component.puml` — exit code 0.
  - `java -jar ../plantuml.jar -tsvg task5/component.puml` — exit code 0.
  - `java -jar ../plantuml.jar -tpng task5/component.puml` — exit code 0 (проміжна перевірка).
- SVG є результатом PlantUML, XML розібрано успішно. Розмір 1129 × 1998 px (viewBox 0 0 1129 1998). Растровий експорт саме фінального SVG — exit code 0; візуальний огляд: назви, шари, підписи контексту авторизації й залежності читабельні, ненавмисних перекриттів не виявлено.
- 13 функціональних компонентів: UI — 1, API — 5, Services — 4, Data Access — 3; окремі Backend і DB. Збережено два порти та HTTP provided/required. SQL interface відсутній.
- 21 видимий сегмент, у тому числі 17 пунктирних залежностей (16 внутрішніх і 1 від SQL out до DB). Порівняння SVG XML з V2: видалено лише сутність SQL interface та її два сегменти, додано SQL out → DB; інші ідентифікатори видимих зв'язків, напрямки пунктирних залежностей та контейнери збережені.
- Перевірено наявність customerId у підписах чотирьох відповідних зв'язків у SVG, а також явний ланцюг передачі перевіреного контексту та NFR-07 у легенді. Router → AuthMiddleware — структурна залежність; довірений customerId повертається Router.
- OrderRepository → ProductRepository з'єднує бокові межі блоків на середині висоти (y=1298,2969), горизонтальний проміжок 64,7637 px, наконечник спрямований до ProductRepository. OrderService → TemporaryOrder також є залежністю в межах Services.
- Узгодженість із ER, Use Cases, вимогами, SC-01–05 та Activity Diagram підтверджено на рівні архітектурної моделі. Фактичні тести застосунку та NFR швидкодії не виконувалися; синтаксична перевірка й рендер не доводять виконання бізнес-логіки під час запуску.
