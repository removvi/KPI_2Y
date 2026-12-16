# Специфікація - Завдання 5(власноруч)

## 1. Намір
компонентна діаграма веб системи обліку музичної школи. trade-in детально (компоненти з ЛР3), решта системи - згорнутими блоками. Видно, що кожен компонент дає і що йому треба, де межа системи і чого в ній немає.

## 2. Компоненти (13 з 15)
| Шар | Компоненти | Джерело |
|---|---|---|
| UI | TradeInPage | ЛР3 |
| API | TradeInController | доповнення до ЛР3 (завдання вимагає API-шар) |
| Сервіси | TradeInService, AuthService | ЛР3; AuthService - NFR-05...07 |
| Data Access | ClientRepository, GuitarRepository, BuybackRepository, SaleRepository | ЛР3 |
| БД | Database (сутності ER + "облікові записи (немає в ER)") | ЛР1, lab_2/ai/05-audit.md §6 п.2 |
| Згорнуті | LearningModule, CatalogModule, DealsModule | UC ЛР2 |
| Зовні | BackupStorage | NFR-11, моє рішення для ЛР5 |

Склад згорнутих блоків: LearningModule - навчання, уроки, розклад, оплата уроку, контакти учня; CatalogModule - перегляд каталогу, виставити гітару; DealsModule - звичайний викуп і продаж.

## 3. Інтерфейси
| Інтерфейс | Надає | Потребує |
|---|---|---|
| ITradeInController | TradeInController | TradeInPage |
| ITradeInService | TradeInService | TradeInController |
| IAuthService | AuthService | TradeInController (згорнуті блоки - приміткою) |
| IClientRepository, IGuitarRepository, IBuybackRepository, ISaleRepository | відповідний репозиторій | TradeInService |
| ITransaction | Database | TradeInService |
| IDatabase | Database | 4 репозиторії, AuthService |
| IBackupStorage | BackupStorage | Database |

Згорнуті блоки - однією стрілкою кожен до пакета Data Access. Операції інтерфейсів - таблицею в audit.md.

## 4. Свідомі відхилення від ЛР3
- TradeInController - API-шар, якого в ЛР3 немає;
- AuthService - у ЛР3 вхід був лише приміткою;
- findClientByPhone(), findStudentByPhone() у ClientRepository - пошук клієнта і збіг phone з учнем (ЛР2);
- TradeInService -> ITransaction напряму, бо одна транзакція охоплює чотири репозиторії (FR-10);
- AuthService -> IDatabase напряму, бо облікових записів немає в ER, тому окремого репозиторію для них немає.

## 5. Межа системи і інтеграції
- зовні - лише BackupStorage (копії щодня, NFR-11; зовнішнє сховище - моє рішення для ЛР5);
- оплата різниці - поза системою (каса), лише примітка, без залежностей;
- SMS/Email немає: пропозицію і результат клієнту кажуть усно, домовленість - телефоном;
- OAuth немає: NFR-05...07 вимагають, щоб система сама керувала паролями і блокуванням.

## 6. Трасування
Кожен компонент і залежність - до ЛР1-4 таблицею в audit.md. Виняток: AuthService трасується до NFR-05, NFR-06, NFR-07, BackupStorage - до NFR-11 (у ЛР2 NFR не трасувалися).

## 7. Критерії прийняття
- PlantUML component + SVG;
- до 15 компонентів;
- стрілки не налазять одна на одну;
- кожен інтерфейс має, хто надає і хто потребує (таблиця §3);
- межа системи показана рамкою, BackupStorage - за нею;
- назви англійською в PascalCase, як у ЛР3.

## 8. Поза обсягом
- сторінка входу і актори;
- внутрішня будова згорнутих блоків, зокрема репозиторії уроків;
- операції інтерфейсів на діаграмі - вони в audit.md;
- усе з "Поза обсягом" ЛР2-4.