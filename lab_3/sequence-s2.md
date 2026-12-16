# S2 - гітари, яку клієнт бачив у каталозі, вже немає

```mermaid
sequenceDiagram
    autonumber
    actor T as Викладач гітари
    participant P as TradeInPage
    participant S as TradeInService
    participant GR as GuitarRepository

    Note over T,GR: Background - як у S1. Гітару "Fender CD-60" уже продано іншому клієнту
    activate P
    T->>P: enterOldGuitar(model, manufacture_year)
    T->>P: evaluateOldGuitar(buyback_condition, buyback_price)

    T->>P: openGuitarList()
    P->>+S: getAvailableGuitars()
    S->>+GR: findWithListedPrice()
    GR-->>-S: гітари із заданим listed_price
    S-->>-P: доступні гітари
    P-->>T: список без "Fender CD-60"

    T->>P: selectNewGuitar(guitar) - пропозиція іншої гітари
    alt клієнт відмовився
        T->>P: cancelTradeIn()
        P->>P: clearDeal()
        P-->>T: угоду скасовано
    else клієнт погодився
        Note over T,GR: Далі як у S1 після вибору нової гітари
    end
    deactivate P
```

- **Чому гітари немає у списку:** при продажу її `listed_price` очищено, а список містить лише гітари із заданим `listed_price` (FR-05).
- **Скасування (FR-16):** `clearDeal()` очищає дані в браузері без виклику сервера, тому Викуп, Продаж, новий клієнт, його зв'язок з учнем і стара гітара не збережені, а `listed_price` запропонованої гітари не змінився. Репозиторіїв Клієнта, Викупу й Продажу на діаграмі немає, бо до них немає звернень.
