매매 전략은 다음과 같습니다.
# 상태다이어그램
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
# 설명
## 1. 메서드 진입(분석 요청)
* 상태: INIT
* 설명: 메서드가 호출되어 매개변수(market, count)가 넘어온 상태입니다.
## 2. 캔들 데이터 조회
* 상태: FETCH_CANDLE_DATA
* 설명:
    1. candleService.getCandle(market, extendedCount)를 통해 과거 가격 데이터를 조회합니다.
    2. RSI, 볼린저 밴드 등을 계산하기 위해 count + 35만큼(추가 여유) 요청합니다.
* 결과:
    1. 캔들 데이터가 정상적으로 조회됨 -> 다음 상태로 이동
    2. 캔들 데이터가 비정상적이거나 예외 발생 -> 예외 처리 후 메서드 종료
## 3. 가격 배열 추출 및 최소 개수 확인
* 상태: EXTRACT_PRICES_AND_VALIDATE
* 설명:
    1. extractPrices(candles) 메서드를 통해 (최신 → 가장 오래된 순)으로 된 캔들 데이터를 (가장 오래된 캔들부터 → 최신 순)으로 재배열하여 prices 리스트를 생성합니다.
    2. prices.size()가 20보다 작은지 확인합니다(볼린저 밴드 계산 최소 Period 20).
* 결과:
    1. 데이터 개수가 충분함 -> 다음 상태로 이동
    2. 데이터 개수가 부족함 -> 예외(IllegalStateException) 발생 후 메서드 종료
## 4. 기술 지표(MACD, RSI, 볼린저 밴드) 계산
* 상태: CALCULATE_INDICATORS
* 설명:
    1. MACD 계산: technicalIndicator.calculateMACD(prices, 12, 26, 9)
    2. RSI 계산: technicalIndicator.calculateRSI(prices, 14)
    3. 볼린저 밴드 계산: technicalIndicator.calculateBollingerBands(prices, 20, 2.0)
* 결과:
    1. 기술 지표가 정상적으로 계산됨 -> 다음 상태로 이동
    2. 계산 중 예외 발생 -> 예외 처리 후 메서드 종료
## 5. 데이터(가격, 지표) 최신화 및 필요한 분량만 SubList 처리
* 상태: TRIM_DATA
* 설명:
    1. 원래 요청한 count만큼만 최신 데이터를 사용하기 위해, prices, macd, rsi, bollingerBands 등을 뒤에서부터 잘라냅니다.
    2. OrderBookDTO orderChance = orderService.getOrderChance(market); 호출을 통해 주문 가능 정보를 가져옵니다.
* 결과: 
    1. 필요한 길이만큼 데이터가 정상적으로 잘려짐 -> 다음 상태로 이동
    2. 예외 발생 시 -> 예외 처리 후 메서드 종료
## 6. 매매 시그널 생성
* 상태: GENERATE_SIGNALS
* 설명:
    1. technicalIndicator.generateSignals(...)를 통해 RSI, 볼린저 밴드 등의 값을 종합해 매도(음수) / 매수(양수) / 대기(0) 시그널을 생성합니다.
    2. 생성된 시그널 리스트를 받아옵니다.
* 결과:
    1. 정상적으로 시그널이 생성됨 -> 다음 상태로 이동
    2. 예외 발생 시 -> 예외 처리 후 메서드 종료
## 7. 미체결 주문(대기 주문) 확인 및 오래된 주문 취소
* 상태: CHECK_AND_CANCEL_WAIT_ORDERS
* 설명:
    1. orderService.getOrders(market, ..., "wait")로 미체결 주문 목록을 조회합니다.
    2. 각 미체결 주문에 대해, 주문 UUID로 TradingSignalHistory를 찾고, 생성 시각과 현재 시각을 비교합니다.
    3. 3분 이상 경과한 주문이 있으면 주문 취소(orderService.cancelOrder(uuid))를 수행하고, 시그널 이력에 실패 사유를 기록합니다.
* 결과:
    1. 오래된 대기 주문 취소 완료 -> 다음 상태로 이동
    2. 주문 취소 중 예외 발생 -> 로그만 남기고 다음 상태로 이동(로직 상 에러로 인해 중단되지는 않음)
## 8. 체결 완료 주문(최근 매수 체결)에 대한 가격 변동 모니터링 → 필요 시 매도
* 상태: CHECK_PRICE_CHANGE_AND_SELL
* 설명:
    1. orderService.getOrders(market, ..., "done")을 통해 체결 완료된 주문(특히 side = "bid")의 체결 가격을 확인합니다.
    2. 현재 가격(currentPrice)과의 변화율(priceChange)을 계산합니다.
    3. 변화율이 일정 기준(±5%)을 넘으면 손절/익절 로직으로 매도(executeSellOrder)를 시도합니다.
* 결과:
    1. 5% 이상 가격 변동 시 -> 매도 주문 실행 시도. 성공 시 orderExecuted = true 설정
    2. 변동 조건 미충족 시 -> 다음 상태로 이동
    3. 매도 중 예외 발생 시 -> 로그에 남기고 다음 상태로 이동
## 9. 가장 최근 분봉 시그널 확인 및 실제 주문(매수/매도) 실행
* 상태: EXECUTE_ORDER_FOR_LATEST_SIGNAL
* 설명:
    1. 가장 최근 시그널(signals.get(signals.size() - 1))이 매수(>0) 혹은 **매도(<0)**이면 주문 실행 로직으로 넘어갑니다.
    2. 주문 실행(executeBuyOrder 혹은 executeSellOrder)을 하며, 이 과정에서 시그널 이력 테이블에 UUID, 실패 사유, 주문 성공 여부 등을 저장/갱신합니다.
* 결과:
    1. 주문 실행 성공 시 -> orderExecuted = true로 마킹, 주문 상태(orderStatus) 업데이트
    2. 매수/매도 시그널이 0(대기)인 경우 -> 별다른 주문 수행 없이 다음 상태로 이동
    3. 주문 실행 중 예외 발생 시 -> 로그 남기고 예외 재발생(→ 상위에서 처리)
## 10. 결과 반환
* 상태: RETURN_RESULT
* 설명:
    1. Map 형태로 prices, macd, rsi, bollingerBands, signals, orderExecuted, orderStatus 등을 담아서 리턴합니다.
    2. 최종적으로 메서드가 종료됩니다.

