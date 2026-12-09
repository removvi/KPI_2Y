# ER-діаграма

```mermaid
erDiagram
    Інструмент ||--o{ Викладач : "викладається"
    Учень ||--|{ Навчання : "має"
    Інструмент ||--o{ Навчання : "вивчається в"
    Викладач ||--o{ Навчання : "веде"
    Навчання ||--o{ Урок : "включає"
    Викладач ||--o{ Урок : "проводить"
    Учень |o--o| Клієнт : "є також"
    Клієнт ||--o{ Викуп : "здає гітару"
    Гітара ||--o{ Викуп : "викуповується"
    Клієнт ||--o{ Продаж : "купує гітару"
    Гітара ||--o{ Продаж : "продається"
    Викуп |o--o| Продаж : "trade-in"

    Інструмент {
        string name
    }
    Викладач {
        string full_name
        string phone
    }
    Учень {
        string full_name
        string phone
        string email
    }
    Навчання {
        date start_date
        enum enrollment_status "active, completed, paused"
        enum day_of_week
        time lesson_time
    }
    Урок {
        date lesson_date
        time start_time
        enum lesson_status "scheduled, conducted, missed_by_student, canceled_by_teacher"
        enum payment_status "paid, unpaid, not_applicable"
    }
    Клієнт {
        string full_name
        string phone
    }
    Гітара {
        string model
        int manufacture_year
    }
    Викуп {
        date buyback_date
        decimal buyback_price
        enum buyback_condition "good, fair, poor"
    }
    Продаж {
        date sale_date
        decimal sale_price
        enum sale_condition "new, good, fair, poor"
    }
```
