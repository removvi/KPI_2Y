# UC-діаграма — вебсистема обліку музичної школи

```plantuml
@startuml
left to right direction
skinparam actorStyle awesome
skinparam packageStyle rectangle
skinparam usecaseBorderColor #444444
skinparam usecaseBackgroundColor #FDFDFD
skinparam ArrowColor #555555
skinparam defaultFontSize 13

actor "Відвідувач сайту" as Visitor
actor "Учень" as Student
actor "Працівник школи" as Employee <<abstract>>
actor "Адміністратор" as Admin
actor "Викладач" as Teacher
actor "Викладач гітари" as GuitarTeacher

Student -|> Visitor
Admin -|> Employee
Teacher -|> Employee
GuitarTeacher -|> Teacher

rectangle "Вебсистема обліку музичної школи" {

  rectangle "Каталог і контакти" {
    usecase "Переглянути каталог гітар" as UC_Catalog
    usecase "Переглянути контакти учня" as UC_Contacts
  }

  rectangle "Навчання" {
    usecase "Переглянути свій розклад" as UC_StudentSchedule
    usecase "Переглянути історію уроків\nі статус оплати" as UC_History
    usecase "Записати учня на навчання" as UC_Enroll
    usecase "Призначити уроки" as UC_Assign
    usecase "Замінити закріпленого викладача" as UC_Replace
    usecase "Змінити статус навчання" as UC_Status
    usecase "Позначити оплату уроку" as UC_Pay
    usecase "Переглянути свій розклад" as UC_TeacherSchedule
    usecase "Позначити урок проведеним\nабо пропущеним учнем" as UC_Mark
    usecase "Скасувати урок" as UC_Cancel
  }

  rectangle "Угоди з гітарами" {
    usecase "Оформити trade-in" as UC_TradeIn #FFF3CD
    usecase "Оформити викуп" as UC_Buyback
    usecase "Оформити продаж" as UC_Sale
    usecase "Оцінити гітару" as UC_Evaluate
    usecase "Знайти або зареєструвати клієнта\n--\nextension points:\nзбіг phone" as UC_Client
    usecase "Зв'язати клієнта з учнем" as UC_Link
    usecase "Виставити гітару в каталог" as UC_List
  }
}

Visitor --> UC_Catalog
Student --> UC_StudentSchedule
Student --> UC_History
Employee --> UC_Contacts

Admin --> UC_Enroll
Admin --> UC_Replace
Admin --> UC_Status
Admin --> UC_Pay

Teacher --> UC_TeacherSchedule
Teacher --> UC_Mark
Teacher --> UC_Cancel

GuitarTeacher --> UC_TradeIn
GuitarTeacher --> UC_Buyback
GuitarTeacher --> UC_Sale
GuitarTeacher --> UC_Evaluate
GuitarTeacher --> UC_List

UC_Enroll ..> UC_Assign : <<include>>

UC_TradeIn ..> UC_Client : <<include>>
UC_Buyback ..> UC_Client : <<include>>
UC_Sale ..> UC_Client : <<include>>

UC_TradeIn ..> UC_Evaluate : <<include>>
UC_Buyback ..> UC_Evaluate : <<include>>

UC_Link ..> UC_Client : <<extend>>
note right of UC_Link
  умова: збіг phone
  клієнта й учня,
  викладач підтверджує
end note
@enduml
```

## Пояснення до діаграми
- **Узагальнення акторів:** Учень → Відвідувач сайту; Адміністратор → Працівник школи; Викладач → Працівник школи; Викладач гітари → Викладач. Працівник школи — абстрактний актор.
- **Include:** «Оформити trade-in», «Оформити викуп», «Оформити продаж» → «Знайти або зареєструвати клієнта»; «Оформити trade-in», «Оформити викуп» → «Оцінити гітару»; «Записати учня на навчання» → «Призначити уроки».
- **Extend:** «Зв'язати клієнта з учнем» → «Знайти або зареєструвати клієнта» (умова: збіг `phone`, викладач підтверджує).
- «Оформити trade-in» **не** включає «Оформити викуп» і «Оформити продаж» цілком: має власні правила (один день, розрахунок різниці, збереження обох угод разом).
- Клієнт — не актор: за нього все вносить викладач гітари.
- Обраний для деталізації UC — «Оформити trade-in» (виділено кольором).