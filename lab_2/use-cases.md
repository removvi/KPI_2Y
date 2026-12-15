# UC-діаграма — вебсистема обліку музичної школи
![UC-діаграма](use-cases.png)

```plantuml
@startuml
left to right direction
skinparam actorStyle awesome
skinparam usecaseBorderColor #444444
skinparam usecaseBackgroundColor #FDFDFD
skinparam ArrowColor #555555
skinparam defaultFontSize 13
skinparam nodesep 25
skinparam ranksep 70

' ---------- Актори ----------
actor "Відвідувач сайту" as Visitor
actor "Учень" as Student
actor "Працівник школи" as Employee <<abstract>>
actor "Адміністратор" as Admin
actor "Викладач" as Teacher
actor "Викладач гітари" as GuitarTeacher

' узагальнення (лівий операнд стоїть вище)
Visitor <|- Student
Employee <|- Teacher
Teacher <|- GuitarTeacher
Employee <|- Admin

' фіксований порядок колонки акторів
Student -[hidden]> Employee
GuitarTeacher -[hidden]> Admin

rectangle "Вебсистема обліку музичної школи" {
  usecase "Переглянути каталог гітар" as UC_Catalog
  usecase "Переглянути історію уроків\nі статус оплати" as UC_History
  usecase "Переглянути розклад" as UC_Schedule
  usecase "Переглянути контакти учня" as UC_Contacts
  usecase "Позначити урок проведеним\nабо пропущеним учнем" as UC_Mark
  usecase "Скасувати урок" as UC_Cancel
  usecase "Оформити продаж" as UC_Sale
  usecase "Оформити trade-in" as UC_TradeIn #FFF3CD
  usecase "Оцінити гітару" as UC_Evaluate
  usecase "Оформити викуп" as UC_Buyback
  usecase "Виставити гітару в каталог" as UC_List
  usecase "Знайти або зареєструвати клієнта\n--\nextension points:\nзбіг phone" as UC_Client
  usecase "Зв'язати клієнта з учнем" as UC_Link
  usecase "Записати учня на навчання" as UC_Enroll
  usecase "Замінити закріпленого викладача" as UC_Replace
  usecase "Змінити статус навчання" as UC_Status
  usecase "Позначити оплату уроку" as UC_Pay
  usecase "Призначити уроки" as UC_Assign
}

' ---------- Асоціації ----------
Visitor --> UC_Catalog
Student --> UC_History
Student --> UC_Schedule
Employee --> UC_Contacts
Teacher --> UC_Schedule
Teacher --> UC_Mark
Teacher --> UC_Cancel
GuitarTeacher --> UC_Sale
GuitarTeacher --> UC_TradeIn
GuitarTeacher --> UC_Buyback
GuitarTeacher --> UC_List
Admin --> UC_Enroll
Admin --> UC_Replace
Admin --> UC_Status
Admin --> UC_Pay

' ---------- include / extend ----------
' «Знайти або зареєструвати клієнта» — на колонку правіше, щоб include-стрілки не перетиналися
UC_Sale ...> UC_Client : <<include>>
UC_TradeIn ...> UC_Client : <<include>>
UC_Buyback ...> UC_Client : <<include>>
UC_TradeIn ..> UC_Evaluate : <<include>>
UC_Buyback ..> UC_Evaluate : <<include>>
UC_Client <.. UC_Link : <<extend>>\nумова: збіг phone,\nвикладач підтверджує
UC_Enroll ..> UC_Assign : <<include>>
@enduml
```

## Пояснення до діаграми
- **Узагальнення акторів:** Учень → Відвідувач сайту; Адміністратор → Працівник школи; Викладач → Працівник школи; Викладач гітари → Викладач. Працівник школи — абстрактний актор.
- **Include:** «Оформити trade-in», «Оформити викуп», «Оформити продаж» → «Знайти або зареєструвати клієнта»; «Оформити trade-in», «Оформити викуп» → «Оцінити гітару»; «Записати учня на навчання» → «Призначити уроки».
- **Extend:** «Зв'язати клієнта з учнем» → «Знайти або зареєструвати клієнта» (умова: збіг `phone`, викладач підтверджує).
- «Оцінити гітару» — не окрема ціль викладача гітари, а частина викупу й trade-in через include, тому прямої асоціації з актором немає.
- «Оформити trade-in» **не** включає «Оформити викуп» і «Оформити продаж» цілком: має власні правила (один день, розрахунок різниці, збереження обох угод разом).
- «Переглянути розклад» — один спільний UC для Учня й Викладача; біля нього — єдине допустиме перетинання ліній (spec §6).
- Клієнт — не актор: за нього все вносить викладач гітари.
- Обраний для деталізації UC — «Оформити trade-in» (виділено кольором).