# Специфікація - Завдання 5(власноруч)

## 1. Намір
компонентна діаграма вебсистеми обліку музичної школи. trade-in детально (компоненти з ЛР3), решта системи - згорнутими блоками. Видно, що кожен компонент дає і що йому треба, де межа системи і чого в ній немає.

## 2. Компоненти (13 з 15)
| Шар | Компоненти | Джерело |
|---|---|---|
| UI | TradeInPage | ЛР3 |
| API | TradeInController | доповнення до ЛР3 (завдання вимагає API-шар) |
| Сервіси | TradeInService, AuthService | ЛР3, доріжка "Система" ЛР4; AuthService - FR-01, FR-12, NFR-05...07 |
| Data Access | ClientRepository, GuitarRepository, BuybackRepository, SaleRepository | ЛР3 |
| БД | Database (сутності ER + "облікові записи (немає в ER)") | ЛР1, lab_2/ai/05-audit.md, розділ 6, п. 2 |
| Згорнуті | LearningModule, CatalogModule, DealsModule | UC ЛР2 |
| Зовні | BackupStorage | NFR-11, моє рішення для ЛР5 |

Склад згорнутих блоків: LearningModule - навчання, уроки, розклад, оплата уроку, контакти учня; CatalogModule - перегляд каталогу, виставити гітару; DealsModule - звичайний викуп і продаж.

Згорнуті блоки - у пакеті "Решта системи (згорнуто)".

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

ITradeInController і ITradeInService мають однакові операції: getClientGuitars, getAvailableGuitars, calculateDifference, findClientByPhone (повертає клієнта і учня з тим самим phone) і confirmTradeIn - крім teacher: у контролері confirmTradeIn(deal), у сервісі confirmTradeIn(deal, teacher). Викладача контролер бере в AuthService (поточний вхід), тож браузер його не передає і підмінити не може (FR-12). Згорнуті блоки - однією стрілкою кожен до пакета Data Access; примітка: їхні репозиторії не деталізовано. Операції всіх інтерфейсів - таблицею в audit.md. IAuthService: getCurrentTeacher(), checkRole(role). Роль перевіряє лише TradeInController (FR-01); TradeInService довіряє контролеру, бо викликається тільки через нього.

## 4. Свідомі відхилення від ЛР3
- TradeInController - API-шар, якого в ЛР3 немає;
- AuthService - у ЛР3 вхід був лише приміткою;
- findClientByPhone(), findStudentByPhone() у ClientRepository - пошук клієнта і збіг phone з учнем (ЛР2);
- TradeInService -> ITransaction напряму, бо одна транзакція охоплює чотири репозиторії (FR-10);
- AuthService -> IDatabase напряму, бо облікових записів немає в ER, тому окремого репозиторію для них немає;
- confirmTradeIn(deal) з ЛР3 у сервісі стає confirmTradeIn(deal, teacher): викладача додає контролер;
- окремого ClientService немає, хоча пошук клієнта і оцінка гітари в ЛР2 спільні для трьох угод: DealsModule згорнутий, а для trade-in лишаюсь ближче до ЛР3.

## 5. Межа системи і інтеграції
- зовні - лише BackupStorage: копії робить сама СУБД (Database -> IBackupStorage) щодня, зберігання 30 днів, відновлення <= 4 год (NFR-11); зовнішнє сховище - моє рішення для ЛР5;
- оплата різниці - поза системою (каса), лише примітка, без залежностей;
- SMS/Email немає: пропозицію і результат клієнту кажуть усно, домовленість - телефоном;
- OAuth немає: NFR-05...07 задають довжину пароля, блокування і сесію, тож вхід свій, без зовнішнього провайдера.

## 6. Трасування
Кожен компонент і залежність - до ЛР1-4 таблицею в audit.md. Виняток (цих елементів немає в ЛР3): AuthService - FR-01, FR-12, NFR-05...07; BackupStorage - NFR-11; TradeInController - виклики TradeInPage -> TradeInService з ЛР3; ITransaction - FR-10; IDatabase - репозиторії ЛР3.

## 7. Критерії прийняття
- PlantUML component + SVG;
- до 15 компонентів;
- інтерфейси - кружечок (lollipop) у того, хто надає, пунктирна стрілка від того, хто потребує;
- стрілки не налазять одна на одну;
- кожен інтерфейс має, хто надає і хто потребує (таблиця п. 3);
- межа системи показана рамкою, BackupStorage - за нею;
- BackupStorage позначено <<external>>;
- назви компонентів та інтерфейсів англійською в PascalCase, як у ЛР3; сутності в Database - українською, як в ER.

## 8. Поза обсягом
- сторінка входу і актори;
- внутрішня будова згорнутих блоків, зокрема репозиторії уроків;
- операції інтерфейсів на діаграмі - вони в audit.md;
- усе з "Поза обсягом" ЛР2-4.