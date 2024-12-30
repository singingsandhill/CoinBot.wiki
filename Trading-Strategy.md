매매 전략은 다음과 같습니다.

```mermaid
stateDiagram-v2
[*] --> AnalyzingSignals: Start Trading

    AnalyzingSignals --> WaitingForSignal: No Signal
    AnalyzingSignals --> SignalGenerated: Signal Detected

    SignalGenerated --> OrderCreated: Create Buy/Sell Order
    SignalGenerated --> WaitingForSignal: Signal Failed

    OrderCreated --> WaitingForExecution: Order Created (Wait)
    WaitingForExecution --> OrderExecuted: Order Filled (Done)
    WaitingForExecution --> OrderCanceled: 3min Timeout

    OrderExecuted --> PriceMonitoring: Monitor Price
    PriceMonitoring --> SellOrderCreated: Price Change >= 5%
    PriceMonitoring --> WaitingForSignal: Price Change < 5%

    SellOrderCreated --> WaitingForExecution: New Sell Order

    OrderCanceled --> WaitingForSignal: Wait for Next Signal
    WaitingForSignal --> AnalyzingSignals: Next Analysis

    state WaitingForExecution {
        [*] --> Waiting
        Waiting --> CheckTimeout: Every Minute
        CheckTimeout --> Waiting: Under 3min
        CheckTimeout --> CancelOrder: Over 3min
        CancelOrder --> [*]
    }

    state PriceMonitoring {
        [*] --> CheckPrice
        CheckPrice --> CalcPriceChange: Get Current Price
        CalcPriceChange --> CheckThreshold: Calculate Change
        CheckThreshold --> [*]: Make Decision
    }

    note right of AnalyzingSignals
        RSI, MACD, Bollinger Bands
        calculation and signal generation
    end note

    note right of WaitingForExecution
        Order stays in 'wait' state
        for maximum 3 minutes
    end note

    note right of PriceMonitoring
        Monitor executed buy orders
        for 5% price movement
    end note
```
