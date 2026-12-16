# S3 - клієнт не згоден з оцінкою старої гітари

```mermaid
sequenceDiagram
    autonumber
    actor T as Викладач гітари
    participant P as TradeInPage
    participant S as TradeInService
    participant GR as GuitarRepository

    Note over T,GR: Background - як у S1
    activate P
    T->>P: enterOldGuitar(model, manufacture_year)
    T->>P: evaluateOldGuitar(buyback_condition, buyback_price = 2000)

    T->>P: openGuitarList()
    P->>+S: getAvailableGuitars()
    S->>+GR: findWithListedPrice()
    GR-->>-S: гітари із заданим listed_price
    S-->>-P: доступні гітари
    P-->>T: список гітар

    T->>P: selectNewGuitar(guitar), listed_price = 5000
    P->>+S: calculateDifference(2000, 5000)
    S-->>-P: клієнт доплачує школі, 3000
    P-->>T: buyback_price 2000, sale_price 5000, різниця 3000, клієнт доплачує школі

    alt клієнт не згоден з buyback_price
        T->>P: cancelTradeIn()
        P->>P: clearDeal()
        P-->>T: угоду скасовано
    else клієнт згоден
        Note over T,GR: Далі як у S1 з підтвердження угоди: confirmTradeIn(), крок 26
    end
    deactivate P
```

- **Розрахунок до збереження (FR-06, FR-07):** `calculateDifference()` лише рахує доплату й нічого не записує.
- **Скасування (FR-16):** `clearDeal()` очищає дані в браузері без виклику сервера, тому Викуп, Продаж, новий клієнт, його зв'язок з учнем і стара гітара не збережені, а нова гітара лишилася в каталозі з тим самим `listed_price`.
