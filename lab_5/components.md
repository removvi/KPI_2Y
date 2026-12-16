# Component Diagram - вебсистема обліку музичної школи

![Компонентна діаграма](components.svg)

- **Нотація:** кружечок на суцільній лінії - інтерфейс, який компонент надає; пунктирна стрілка до кружечка - інтерфейс, якого компонент потребує.
- **Trade-in:** TradeInPage -> TradeInController -> TradeInService -> чотири репозиторії -> Database. Викладача контролер бере в AuthService, браузер його не передає (FR-12).
- **Напряму до БД:** TradeInService потребує ITransaction, бо одна транзакція охоплює чотири репозиторії (FR-10); AuthService - IDatabase, бо облікових записів немає в ER.
- **Межа системи:** зовні лише BackupStorage (NFR-11). Оплата різниці - поза системою, тому лише примітка без залежностей.
- Операції інтерфейсів і трасування до ЛР1-4 - в [audit.md](audit.md).

```plantuml
@startuml
' підпис інтерфейсу збоку від лінії, щоб вона не йшла по тексту
!procedure $iface($name, $extra = 0)
  !$pad = ""
  !$i = 0
  !while $i < %strlen($name) * 2 + $extra
    !$pad = $pad + "<U+00A0>"
    !$i = $i + 1
  !endwhile
  !$label = $pad + $name
  () "$label" as $name
!endprocedure

top to bottom direction
skinparam componentStyle uml2
skinparam fixCircleLabelOverlapping true
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 13
skinparam nodesep 30
skinparam ranksep 35
skinparam ArrowColor #444444
skinparam componentBackgroundColor #FDFDFD
skinparam componentBorderColor #444444
skinparam interfaceBackgroundColor #FFFFFF
skinparam interfaceBorderColor #444444
skinparam noteBackgroundColor #FFF9DB
skinparam noteBorderColor #B8A95A

rectangle "Вебсистема обліку музичної школи" as System {
  package "UI" {
    [TradeInPage]
  }
  package "API" {
    $iface("ITradeInController")
    [TradeInController]
  }
  package "Сервіси" {
    $iface("ITradeInService", 8)
    $iface("IAuthService")
    [TradeInService]
    [AuthService]
  }
  package "Решта системи (згорнуто)" as Rest {
    [LearningModule]
    [CatalogModule]
    [DealsModule]
    note as RestNote
      Блоки теж потребують IAuthService.
      Їхні репозиторії не деталізовано.
    end note
  }
  package "Data Access" as DA {
    $iface("IClientRepository", 8)
    $iface("IGuitarRepository", 8)
    $iface("IBuybackRepository")
    $iface("ISaleRepository")
    [ClientRepository]
    [GuitarRepository]
    [BuybackRepository]
    [SaleRepository]
  }
  package "БД" {
    $iface("IDatabase", 18)
    $iface("ITransaction")
    component Database [
      **Database**
      <size:4> </size>
      ----
      Інструмент, Викладач, Учень,
      Навчання, Урок, Клієнт,
      Гітара, Викуп, Продаж
      ----
      облікові записи (немає в ER)
    ]
  }
}

$iface("IBackupStorage")
[BackupStorage] <<external>>

' ---------- надає (суцільна лінія до кружечка) ----------
ITradeInController -- [TradeInController]
ITradeInService -- [TradeInService]
IAuthService -- [AuthService]
IClientRepository -- [ClientRepository]
IGuitarRepository -- [GuitarRepository]
IBuybackRepository -- [BuybackRepository]
ISaleRepository -- [SaleRepository]
IDatabase -- Database
ITransaction -- Database
IBackupStorage -- [BackupStorage]

' ---------- потребує (пунктирна стрілка до кружечка) ----------
[TradeInPage] ..> ITradeInController
[TradeInController] ..> ITradeInService
[TradeInController] ..> IAuthService
[TradeInService] ..> IClientRepository
[TradeInService] ..> IGuitarRepository
[TradeInService] ..> IBuybackRepository
[TradeInService] ..> ISaleRepository
[TradeInService] ..> ITransaction
[ClientRepository] ..> IDatabase
[GuitarRepository] ..> IDatabase
[BuybackRepository] ..> IDatabase
[SaleRepository] ..> IDatabase
[AuthService] ..> IDatabase
Database ..> IBackupStorage

' ---------- згорнуті блоки ----------
[LearningModule] .....> DA
[CatalogModule] .....> DA
[DealsModule] .....> DA

note as PayNote
  Оплата різниці - поза системою (каса),
  залежностей немає.
end note

' ---------- лише розкладка ----------
IAuthService -[hidden]right- ITradeInService
[AuthService] -[hidden]right- [TradeInService]
[AuthService] -[hidden]-- RestNote
RestNote -[hidden]- [LearningModule]
RestNote -[hidden]- [CatalogModule]
RestNote -[hidden]- [DealsModule]
[LearningModule] -[hidden]right- [CatalogModule]
[CatalogModule] -[hidden]right- [DealsModule]
IClientRepository -[hidden]right- IGuitarRepository
IGuitarRepository -[hidden]right- IBuybackRepository
IBuybackRepository -[hidden]right- ISaleRepository
IDatabase -[hidden]right- ITransaction
Database -[hidden]-- PayNote
[BackupStorage] -[hidden]right- PayNote
@enduml
```