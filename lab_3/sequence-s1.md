# S1 - успішний trade-in з розрахунком різниці

```mermaid
sequenceDiagram
    autonumber
    actor T as Викладач гітари
    participant P as TradeInPage
    participant S as TradeInService
    participant CR as ClientRepository
    participant GR as GuitarRepository
    participant BR as BuybackRepository
    participant SR as SaleRepository

    Note over T,SR: Background: викладач гітари увійшов у систему (роль перевірено), клієнта знайдено або зареєстровано (ще не збережено)
    activate P

    alt стара гітара з історії продажів клієнта
        T->>P: openClientHistory()
        P->>+S: getClientGuitars(client)
        S->>+SR: findSalesByClient(client)
        SR-->>-S: гітари, продані клієнту
        S->>+BR: findBuybacksByGuitars(guitars)
        BR-->>-S: викупи цих гітар
        S-->>-P: гітари, не викуплені після продажу
        T->>P: selectOldGuitar(guitar)
    else ввести вручну
        T->>P: enterOldGuitar(model, manufacture_year)
    end

    T->>P: evaluateOldGuitar(buyback_condition, buyback_price)
    P-->>T: дані та оцінку прийнято

    T->>P: openGuitarList()
    P->>+S: getAvailableGuitars()
    S->>+GR: findWithListedPrice()
    GR-->>-S: гітари із заданим listed_price
    S->>+BR: findLastBuybacks(guitars)
    BR-->>-S: останній buyback_condition (без викупу - new)
    S-->>-P: доступні гітари, їх стан і listed_price
    P-->>T: список гітар

    T->>P: selectNewGuitar(guitar)
    P->>+S: calculateDifference(buyback_price, listed_price)
    alt клієнт доплачує (sale_price > buyback_price)
        S-->>P: різниця = sale_price - buyback_price
    else школа доплачує (buyback_price > sale_price)
        S-->>P: різниця = buyback_price - sale_price
    else ніхто не доплачує (ціни рівні)
        S-->>P: різниця = 0
    end
    deactivate S
    P-->>T: buyback_price, sale_price, різниця, хто доплачує

    Note over T,P: Клієнт погоджується
    T->>P: confirmTradeIn()
    P->>+S: confirmTradeIn(deal)
    S->>S: validateDeal()
    critical Транзакція: зберігається все або нічого
        S->>+GR: getListedPrice(newGuitar)
        GR-->>-S: listed_price або не задано
        alt ще в продажу (listed_price задано)
            S->>+CR: saveClientIfNew(client, student)
            CR-->>-S: клієнта і зв'язок з учнем збережено
            S->>+GR: saveGuitarIfNew(oldGuitar)
            GR-->>-S: стару гітару збережено
            S->>+BR: saveBuyback(client, oldGuitar, teacher)
            BR-->>-S: Викуп збережено
            S->>+SR: saveSale(client, newGuitar, buyback)
            SR-->>-S: Продаж збережено
            S->>+GR: clearListedPrice(newGuitar)
            GR-->>-S: listed_price очищено
            S->>S: commit()
            S-->>P: угоду збережено
        else вже продано
            S->>S: rollback()
            S-->>P: гітару вже продано
        end
    end
    deactivate S
    P-->>T: результат угоди
    deactivate P
```

- **Збереження разом:** усі записи йдуть у рамці `critical` і фіксуються одним `commit()`. Значення полів Викупу й Продажу - за FR-11...FR-15.
- **Нове відносно ЛР №2:** гілка «вже продано» - перевірка нової гітари в момент підтвердження (spec §4).
- **Незавершена угода (FR-16, FR-17):** до `confirmTradeIn()` дані є лише в TradeInPage, тому після закриття вкладки або тайм-ауту нічого не збережено.
