# Аудит компонентної діаграми

*Вихід AI. Перевірено [components.md](components.md) за [spec.md](spec.md) і моделями ЛР1-4.*

## 1. Критерії spec п. 7

| Що перевірено | Результат |
|---|---|
| Компоненти | 13 (ліміт 15), склад і шари - як у spec п. 2 |
| Інтерфейси | 10, кожен має, хто надає і хто потребує, за таблицею spec п. 3 |
| Залежності | 17: 14 до інтерфейсів і 3 від згорнутих блоків до Data Access; зайвих немає |
| Межа системи | Рамка; за нею лише BackupStorage <<external>>. Оплата - примітка без залежностей |
| Читабельність | Перетинів стрілок немає; сходяться лише біля спільного кінця |

## 2. Операції інтерфейсів

Без позначки - виклик з ЛР3; * - доповнення зі spec п. 3-4.

| Інтерфейс | Операції |
|---|---|
| ITradeInController | `findClientByPhone(phone)`*, `getClientGuitars(client)`, `getAvailableGuitars()`, `calculateDifference(buyback_price, listed_price)`, `confirmTradeIn(deal)` |
| ITradeInService | ті самі, але `confirmTradeIn(deal, teacher)`* |
| IClientRepository | `findClientByPhone(phone)`*, `findStudentByPhone(phone)`*, `saveClientIfNew(client, student)` |
| IGuitarRepository | `findWithListedPrice()`, `getListedPrice(guitar)`, `saveGuitarIfNew(guitar)`, `clearListedPrice(guitar)` |
| IBuybackRepository | `findBuybacksByGuitars(guitars)`, `findLastBuybacks(guitars)`, `saveBuyback(client, oldGuitar, teacher)` |
| ISaleRepository | `findSalesByClient(client)`, `saveSale(client, newGuitar, buyback)` |
| ITransaction | `commit()`, `rollback()` |
| IAuthService | `getCurrentTeacher()`*, `checkRole(role)`* |
| IDatabase, IBackupStorage | Назв немає ні в лабах, ні в spec. За змістом: читання й запис даних; збереження копії |

Усі 14 викликів ЛР3 (4 до сервісу, 10 до репозиторіїв) мають місце в таблиці. `validateDeal()` - внутрішній виклик TradeInService, `cancelTradeIn()` і `clearDeal()` не виходять за TradeInPage, тому їх тут немає.

## 3. Трасування

| Елемент | ЛР1 (дані) | ЛР2 (вимоги) | ЛР3 (взаємодія) | ЛР4 (процес) |
|---|---|---|---|---|
| **Компоненти** | | | | |
| TradeInPage | - | UC "Оформити trade-in"; FR-16, FR-17 | TradeInPage | дії доріжки "Викладач гітари" |
| TradeInController | - | FR-01, FR-12 | немає (Р1); виклики TradeInPage -> TradeInService | - |
| TradeInService | - | UC "Оцінити гітару"; FR-02...FR-15 | TradeInService | доріжка "Система" |
| AuthService | немає (Р2) | FR-01, FR-12, NFR-05...07 | лише Note "роль перевірено" | таймер 30 хв (NFR-07) |
| ClientRepository | Клієнт, зв'язок з Учнем | UC "Знайти або зареєструвати клієнта", "Зв'язати клієнта з учнем"; FR-12 | ClientRepository | "Знайти або зареєструвати клієнта" |
| GuitarRepository | Гітара | FR-05, FR-13, FR-14 | GuitarRepository | "Показати доступні гітари", "Перевірити, чи гітара ще в продажу" |
| BuybackRepository | Викуп | FR-03, FR-11, FR-12, FR-15 | BuybackRepository | "Зберегти угоду" |
| SaleRepository | Продаж | FR-03, FR-11...FR-13, FR-15 | SaleRepository | "Зберегти угоду" |
| Database | усі 9 сутностей | spec п. 4 (зміни моделі) | немає: БД поза обсягом ЛР3 | - |
| LearningModule | Учень, Викладач, Інструмент, Навчання, Урок | 10 UC про навчання, уроки, розклад, оплату уроку, контакти | - | - |
| CatalogModule | Гітара | UC "Переглянути каталог гітар", "Виставити гітару в каталог" | - | - |
| DealsModule | Клієнт, Гітара, Викуп, Продаж | UC "Оформити викуп", "Оформити продаж" | - | - |
| BackupStorage | - | NFR-11 | - | - |
| **Залежності** | | | | |
| TradeInPage -> ITradeInController, TradeInController -> ITradeInService | - | FR-03, FR-05...FR-10 | 4 виклики TradeInPage -> TradeInService | перехід між доріжками |
| TradeInController -> IAuthService | - | FR-01, FR-12 | Note; "викладач з поточного входу" (spec п. 2) | - |
| TradeInService -> 4 репозиторії | зв'язки Клієнта, Гітари, Викупу, Продажу | FR-03, FR-05, FR-10...FR-15 | 10 викликів до репозиторіїв (S1) | "Показати доступні гітари", транзакція |
| TradeInService -> ITransaction | Викуп - Продаж "trade-in" | FR-10 | `critical`, `commit()`, `rollback()` | "Підтвердження угоди (транзакція)" |
| 4 репозиторії -> IDatabase | сутності репозиторіїв | - | немає: БД поза обсягом ЛР3 | - |
| AuthService -> IDatabase | немає (Р2) | NFR-05, NFR-06 | - | - |
| Database -> IBackupStorage | - | NFR-11 | - | - |
| 3 згорнуті блоки -> Data Access | сутності блоків | UC блоків | - | - |

Елементів без жодного джерела немає.

## 4. Розбіжності

| № | Розбіжність | Статус |
|---|---|---|
| Р1 | Діаграма має більше, ніж ЛР3: TradeInController, AuthService, `findClientByPhone()`, `findStudentByPhone()`, `teacher` у `confirmTradeIn` | Свідомо, spec п. 4 |
| Р2 | AuthService потребує облікових записів, а в ER немає ні логіна, ні пароля, ні ролі, ні Адміністратора | Свідомо, spec п. 2, 4; ER не змінено |
| Р3 | TradeInService і AuthService звертаються до Database повз Data Access, хоча решта йде через репозиторії | Свідомо, spec п. 4 |
| Р4 | `listed_price` і зв'язок Викладач - Викуп, на яких тримаються IGuitarRepository та `saveBuyback()`, описані у spec ЛР2 п. 4, але в `er.md` ЛР1 їх немає | Відкрито: модель даних розкидана по двох лабах |
| Р5 | Пошук клієнта й оцінка гітари в ЛР2 - спільні UC (include) для trade-in, викупу й продажу. На діаграмі пошук надає TradeInService, тож DealsModule мусить повторити цю логіку | Свідомо, spec п. 4: окремого ClientService немає, щоб лишитися ближче до ЛР3 |
| Р6 | LearningModule веде до Data Access, але репозиторіїв для Навчання, Уроку, Викладача, Інструмента там немає | Свідомо, spec п. 3, 8; є примітка |
| Р7 | NFR-11 задає щоденні копії, зберігання 30 днів і відновлення за 4 год, а на діаграмі видно лише місце копій | Свідомо, spec п. 5: копії робить сама СУБД; строки записано там, на діаграмі їх немає |
| Р8 | Роль (FR-01) перевіряє лише TradeInController, сам ITradeInService її не перевіряє | Свідомо, spec п. 3: сервіс викликається тільки через контролер |