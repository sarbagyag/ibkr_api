# IBKR 101 — Complete Reference Diagrams

  

---

  

## 1. IBKR Ecosystem Overview

  

```mermaid

flowchart TD

    Trader["👤 Trader / Developer"]

  

    subgraph IBKR_Interfaces["IBKR Access Interfaces"]

        TWS["TWS\n(Trader Workstation)\nDesktop App"]

        IBG["IB Gateway\nHeadless process\n(no UI)"]

        CPW["Client Portal\nWeb UI"]

    end

  

    subgraph IBKR_APIs["API Layer"]

        TWSAPI["TWS API\nSocket-based\n(ib_insync / ibapi)"]

        CPAPI["Client Portal API\nREST / WebSocket\nHTTPS :5000"]

    end

  

    subgraph IBKR_Backend["IBKR Backend"]

        OMS["Order Management\nSystem (OMS)"]

        MKT["Market Data\nFeeds"]

        ACC["Account / Position\nManagement"]

        RISK["Risk Engine"]

    end

  

    subgraph Markets["Exchanges / ECNs"]

        NYSE["NYSE"]

        NASDAQ["NASDAQ"]

        CBOE["CBOE (Options)"]

        CME["CME (Futures)"]

        FOREX["Forex / IDEALPRO"]

    end

  

    Trader -->|"manual trading"| TWS

    Trader -->|"manual trading"| CPW

    Trader -->|"algo / automated"| TWSAPI

    Trader -->|"REST calls"| CPAPI

  

    TWS <-->|"socket 7496 live\n7497 paper"| TWSAPI

    IBG <-->|"socket 4001 live\n4002 paper"| TWSAPI

    CPW --> CPAPI

  

    TWSAPI --> OMS

    CPAPI --> OMS

    OMS --> MKT

    OMS --> ACC

    OMS --> RISK

    OMS -->|"smart order routing"| Markets

```

  

---

  

## 2. TWS API — Connection & Client Architecture

  

```mermaid

flowchart LR

    subgraph YourProcess["Your Python Process"]

        APP["EClient\n(sends requests)"]

        CB["EWrapper\n(receives callbacks)"]

        APP <-->|"same object\n(ib_insync App)"| CB

    end

  

    subgraph Socket["TCP Socket"]

        direction TB

        OUT["→ Outbound messages\n(placeOrder, reqMktData…)"]

        IN["← Inbound messages\n(tickPrice, orderStatus…)"]

    end

  

    subgraph TWS_IBG["TWS / IB Gateway"]

        RECV["Message Parser"]

        SEND["Event Emitter"]

    end

  

    APP -->|"EClient methods"| OUT

    OUT --> RECV

    SEND --> IN

    IN -->|"EWrapper callbacks"| CB

  

    note1["Connection params:\nhost = 127.0.0.1\nport = 7497 (TWS paper)\nport = 7496 (TWS live)\nport = 4002 (IBG paper)\nport = 4001 (IBG live)\nclientId = unique int"]

```

  

---

  

## 3. IBKR API Contract Object

  

```mermaid

classDiagram

    class Contract {

        +int conId

        +str symbol          %% e.g. "AAPL"

        +str secType         %% STK | OPT | FUT | CASH | IND | CFD

        +str lastTradeDateOrContractMonth  %% "20251219"

        +float strike        %% e.g. 150.0

        +str right           %% "C" | "P" | "" for non-options

        +str multiplier      %% "100" for standard equity options

        +str exchange        %% "SMART" | "CBOE" | "NASDAQ"

        +str primaryExch     %% "NASDAQ" (hint for SMART)

        +str currency        %% "USD"

        +str localSymbol     %% "AAPL  251219C00150000"

        +str tradingClass    %% "AAPL"

    }

  

    class Order {

        +int orderId         %% from nextValidId()

        +str action          %% "BUY" | "SELL"

        +float totalQuantity %% number of contracts

        +str orderType       %% "MKT"|"LMT"|"STP"|"STP LMT"|"TRAIL"

        +float lmtPrice

        +float auxPrice      %% stop price for STP orders

        +str tif             %% "DAY"|"GTC"|"IOC"|"GTD"

        +bool outsideRth     %% trade outside regular hours

        +str account         %% "U1234567"

        +str transmit        %% True = send immediately

        +int parentId        %% bracket/OCA group

        +str ocaGroup        %% one-cancels-all group name

        +str ocaType         %% 1=cancel remaining, 2=reduce

    }

  

    class ComboLeg {

        +int conId

        +int ratio

        +str action          %% "BUY" | "SELL"

        +str exchange

    }

  

    Contract "1" --> "0..*" ComboLeg : comboLegs (for spreads)

    Order --> Contract : placed against

```

  

---

  

## 4. Key TWS API Methods & Callbacks

  

```mermaid

flowchart LR

    subgraph Requests["EClient → TWS (Requests)"]

        R1["reqMktData(reqId, contract,\n genericTickList, snapshot)"]

        R2["reqHistoricalData(reqId, contract,\n endDateTime, duration,\n barSize, whatToShow)"]

        R3["placeOrder(orderId, contract, order)"]

        R4["cancelOrder(orderId)"]

        R5["reqPositions()"]

        R6["reqAccountUpdates(subscribe, acct)"]

        R7["reqContractDetails(reqId, contract)"]

        R8["reqOptionChain / reqSecDefOptParams\n(reqId, symbol, futFopExchange,\n  secType, conId)"]

        R9["nextValidId() — auto-called on connect"]

    end

  

    subgraph Callbacks["TWS → EWrapper (Callbacks)"]

        C1["tickPrice(reqId, tickType, price, attrib)"]

        C2["historicalData(reqId, bar)"]

        C3["orderStatus(orderId, status,\n filled, remaining, avgFillPrice…)"]

        C4["execDetails(reqId, contract, execution)"]

        C5["position(account, contract,\n position, avgCost)"]

        C6["accountSummary / updateAccountValue"]

        C7["contractDetails(reqId, contractDetails)"]

        C8["securityDefinitionOptionParameter\n(reqId, exchange, undConId,\n tradingClass, multiplier,\n expirations, strikes)"]

        C9["error(reqId, errorCode, errorString)"]

    end

  

    R1 -.->|"streams"| C1

    R2 -.->|"streams bars"| C2

    R3 -.->|"triggers"| C3

    R3 -.->|"on fill"| C4

    R5 -.->|"streams"| C5

    R6 -.->|"streams"| C6

    R7 -.->|"returns"| C7

    R8 -.->|"returns"| C8

```

  

---

  

## 5. Order Lifecycle (State Machine)

  

```mermaid

stateDiagram-v2

    [*] --> PreSubmitted : placeOrder() called\ntransmit=False

    [*] --> Submitted : placeOrder() called\ntransmit=True

    PreSubmitted --> Submitted : transmit activated

  

    Submitted --> PartiallyFilled : partial fill received

    PartiallyFilled --> PartiallyFilled : more partial fills

    PartiallyFilled --> Filled : fully filled

  

    Submitted --> Filled : fully filled immediately

    Submitted --> Cancelled : cancelOrder() called

    Submitted --> Inactive : rejected / expired

  

    PartiallyFilled --> Cancelled : cancelOrder() on remainder

  

    Filled --> [*]

    Cancelled --> [*]

    Inactive --> [*]

  

    note right of Submitted

        errorCode 201 = Order rejected

        errorCode 202 = Order cancelled

        errorCode 110 = Price outside allowed range

    end note

```

  

---

  

## 6. Straddle Strategy — Concept Map

  

```mermaid

mindmap

  root((Straddle))

    Long Straddle

      Buy ATM Call + Buy ATM Put

      Same Strike

      Same Expiry

      Net Debit position

      Profit when

        Big move UP

        Big move DOWN

      Max Loss

        Total Premium Paid

        Occurs at expiry = Strike

      Breakeven

        Upper: Strike + Net Premium

        Lower: Strike - Net Premium

      Best used when

        Earnings announcement

        FDA decision

        FOMC / macro event

        Implied Vol expected to spike

      Risk

        IV Crush after event

        Time decay θ hurts both legs

    Short Straddle

      Sell ATM Call + Sell ATM Put

      Net Credit position

      Profit when

        Price stays near Strike

        Low volatility

      Max Profit

        Total Premium Received

        Occurs at expiry = Strike

      Max Loss

        Theoretically unlimited

      Best used when

        Overpriced IV expected to fall

        Range-bound market

      Risk

        Unlimited loss if big move

        Margin intensive

    Key Greeks

      Delta Δ

        Long Straddle near 0 initially

        Delta neutral at inception

      Gamma Γ

        Long Straddle high gamma

        Profits from big moves

      Theta θ

        Long Straddle negative θ

        Loses value every day

        Short Straddle positive θ

      Vega ν

        Long Straddle positive vega

        Profits from IV increase

        Short Straddle negative vega

```

  

---

  

## 7. Straddle P&L at Expiry

  

```mermaid

xychart-beta

    title "Long Straddle P&L at Expiry (Strike=150, Premium=10)"

    x-axis "Underlying Price" [120, 125, 130, 135, 140, 145, 150, 155, 160, 165, 170, 175, 180]

    y-axis "P&L ($)" -1200 --> 2000

    line [2000, 1500, 1000, 500, 0, -500, -1000, -500, 0, 500, 1000, 1500, 2000]

```

  

---

  

## 8. Placing a Straddle via TWS API

  

```mermaid

sequenceDiagram

    participant App as Your App

    participant TWS as TWS / IB Gateway

    participant CBOE as CBOE Exchange

  

    App->>TWS: connect(127.0.0.1, 7497, clientId=1)

    TWS-->>App: nextValidId(orderId=101)

  

    App->>TWS: reqContractDetails(10, call_contract)

    TWS-->>App: contractDetails(10, call_details)

  

    App->>TWS: reqContractDetails(11, put_contract)

    TWS-->>App: contractDetails(11, put_details)

  

    Note over App: Build CALL leg

    App->>TWS: placeOrder(101, call_contract, buy_order)

    TWS-->>App: orderStatus(101, "Submitted", 0, 1, 0)

  

    Note over App: Build PUT leg

    App->>TWS: placeOrder(102, put_contract, buy_order)

    TWS-->>App: orderStatus(102, "Submitted", 0, 1, 0)

  

    TWS->>CBOE: Route CALL order

    CBOE-->>TWS: Fill @ ask

    TWS-->>App: orderStatus(101, "Filled", 1, 0, 3.50)

    TWS-->>App: execDetails(101, contract, execution)

  

    TWS->>CBOE: Route PUT order

    CBOE-->>TWS: Fill @ ask

    TWS-->>App: orderStatus(102, "Filled", 1, 0, 6.50)

    TWS-->>App: execDetails(102, contract, execution)

  

    Note over App: Total cost = 3.50 + 6.50 = $10.00/share\n= $1000 per contract pair

```

  

---

  

## 9. ib_insync Quick Reference

  

```mermaid

flowchart TD

    subgraph Setup["Setup"]

        A["pip install ib_insync"]

        B["from ib_insync import *\nib = IB()\nib.connect('127.0.0.1', 7497, clientId=1)"]

    end

  

    subgraph Define["Define Contracts"]

        C["stock = Stock('AAPL', 'SMART', 'USD')"]

        D["call = Option('AAPL', '20251219', 150, 'C', 'SMART')"]

        E["put  = Option('AAPL', '20251219', 150, 'P', 'SMART')"]

    end

  

    subgraph Qualify["Qualify (get conId)"]

        F["ib.qualifyContracts(call, put)"]

    end

  

    subgraph MarketData["Market Data"]

        G["ticker = ib.reqMktData(call)\nib.sleep(2)\nprint(ticker.ask)"]

        H["chains = ib.reqSecDefOptParams\n('AAPL','','STK', stock.conId)\n→ gives all strikes & expiries"]

    end

  

    subgraph PlaceOrders["Place Straddle Orders"]

        I["call_order = MarketOrder('BUY', 1)\nput_order  = MarketOrder('BUY', 1)"]

        J["trade1 = ib.placeOrder(call, call_order)\ntrade2 = ib.placeOrder(put, put_order)"]

        K["ib.waitOnUpdate()\nprint(trade1.orderStatus.status)"]

    end

  

    subgraph Monitor["Monitor Positions"]

        L["positions = ib.positions()\npnl = ib.reqPnL(account)"]

    end

  

    Setup --> Define --> Qualify --> MarketData

    Qualify --> PlaceOrders --> Monitor

```

  

---

  

## 10. Account Types & Paper Trading

  

```mermaid

flowchart LR

    subgraph AccountTypes["IBKR Account Types"]

        CASH["Cash Account\n- No margin\n- No short selling\n- Options: long only"]

        REG_T["Reg-T Margin\n- 2:1 overnight\n- 4:1 intraday\n- Standard US margin rules"]

        PORT["Portfolio Margin\n- Risk-based margin\n- Requires $110k min\n- Lower margin for hedged positions"]

        LLCORP["LLC / Corporate\n- Same margin tiers\n- Entity-level reporting"]

    end

  

    subgraph PaperVsLive["Paper vs Live"]

        PAPER["Paper Trading\nTWS port 7497\nIBG port 4002\nSimulated fills\nReal market data"]

        LIVE["Live Trading\nTWS port 7496\nIBG port 4001\nReal fills\nReal money"]

    end

  

    subgraph StraddleReqs["Straddle Margin Requirements"]

        LONG_S["Long Straddle\n= Premium paid (debit)\nNo margin required\nMax loss = cost basis"]

        SHORT_S["Short Straddle\n= Max of (Call margin, Put margin)\nTypically 20% of underlying\nHigh margin requirement"]

    end

  

    REG_T --> LONG_S

    PORT --> LONG_S

    REG_T --> SHORT_S

    PORT --> SHORT_S

    CASH --> LONG_S

```