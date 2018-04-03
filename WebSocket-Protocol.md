## API protocol
## API 프로토콜

The API is based on [JSON RPC](http://json-rpc.org/wiki/specification) of Websocket protocol. Repeated subscription will be cancelled for the same data type.

API는 웹 소켓 프로토콜의 [JSON RPC]를 기반으로 합니다. 반복되는 subscription은 동일한 데이터 형식에 의해 취소됩니다.

**Request**

**요청**

* method: method，String
* params: parameters，Array
* id: Request id, Integer

**Response**

**응답**
* result: Json object，null for failure
* 결과: Json object，실패한 경우는 null 
* error: Json object，null for success, non-null for failure
* 에러: Json object，성공한 경우는 null, 실패한 경우는 non-null
1. code: error code
1. 코드: 에러 코드
2. message: error message
2. 메세지: 에러 메세지
* id: Request id, Integer

**Notify**

**알림**
* method: method，String
* params: parameters，Array
* id: Null

General error code:

일반적인 에러 코드:
* 1: invalid argument
* 1: 유효하지않은 argument
* 2: internal error
* 2: 내부 에러
* 3: service unavailable
* 3: 서비스를 사용할 수 없음
* 4: method not found
* 4: 메소드를 찾을 수 없음
* 5: service timeout
* 5: 서비스 제한시간
* 6: require authentication
* 6: 인증 필요

## System API
## 시스템 API

**PING**
* method: `server.ping`
* params: None
* result: "pong"
* example: `{"error": null, "result": "pong", "id": 1000}`

**System time**

**시스템 시간**
* method: `server.time`
* params: none
* result: timestamp，Integer
* 결과: timestamp，Integer
* example: `{"error": null, "result": 1493285895, "id": 1000}`
* 예: `{"error": null, "result": 1493285895, "id": 1000}`

**ID verification Web**

**ID 확인 웹**
* method: `server.auth`
* params:
1. token: String
2. source: String, source，e.g. "web", version number up to 30 bytes is required for applications
2. source: String, source，e.g. "web", applications에서는 최대 30 바이트의 버전이 필요합니다.

**ID verification Api**

**ID 확인 Api**
* method: `server.sign`
* params:
1. access_id: String
2. authorization: String, sign data
3. tonce: timestamp，for milliseconds spent from Unix epoch to current time，and error between tonce and server time can not exceed plus or minus 60s

## Market API
## 시장 API

**Market inquiry**

**시장 조사**
* method: `kline.query`
* params: 
1. market: market name
1. 시장: 시장 이름
2. start: start time，Integer
2. 시작: 시작 시간，Integer
3. end: end time, Integer
3. 끝: 끝 시간, Integer
4. interval: interval, Integer
4. 사이: 사이, Integer
* result:
* 결과:

```
"result": [
    [
        1492358400, time
        "7000.00",  open
        "8000.0",   close
        "8100.00",  highest
        "6800.00",  lowest
        "1000.00"   volume
        "123456.00" amount
        "BTCCNY"    market name
    ]
    ...
]
```

**Market subscription**

**시장 구독**
* method: `kline.subscribe`
* params:
1. market
2. interval

**Market notification**

**시장 알림**
* method: `kline.update`
* params:

```
[
    [
        1492358400, time
        "7000.00",  open
        "8000.0",   close
        "8100.00",  highest
        "6800.00",  lowest
        "1000.00"   volume
        "123456.00" amount
        "BTCCNY"    market name
    ]
    ...
]
```

**Cancel subscription**

**구독 취소**
* method: `kline.unsubscribe`
* params: none

## Price API
## 가격 API

**Acquire latest price**
* method: `price.query`
* params:
1. market: String, market name
* result: String, price

**Latest price subscription**

**최신 가격 구독**
* method: `price.subscribe`
* params: market list

**Latest market notification**

**최신 시장 알림**
* method: `price.update`
* params:
1. market: String
2. price: String

**Cancel subscription**

**구독 취소**
* method: `price.unsubscribe`
* params: none

## Market status API
## 시장 상태 API

**Acquire market status**
* method: `state.query`
* params:
1. market: market
1. 시장: 시장
2. period: cycle period，Integer, e.g. 86400 for last 24 hours
* result: 
* 결과: 

```
{
    "open": open price
    "last": latest price
    "high": highest price
    "low":  lowest price
    "deal": amount
    "volume": volume
}
```

**Market 24H status subscription**

**마켓 24H 상태 구독**
* method: `state.subscribe`
* params: market list

**Market 24H status notification**

**마켓 24H 상태 알림**
* method: `state.update`
* params:
1. market:
2. result: same as query 

**Cancel subscription**

**구독 취소**
* method: `state.unsubscribe`
* params: none

## Market status in Today API

## 오늘의 시장현황 API

**Acquire Market today status**

**오늘 시장 상태**
* method: `today.query`
* params:
1. market: market
* result: 
* 결과: 

```
{
    "open": Today open price
    "last": Today latest price
    "high": Today highest price
    "low":  Today lowest price
    "deal": 24H amount
    "volume": 24H volume
}
```

**Market today status subscription**

**시장 현황 구독**
* method: `today.subscribe`
* params: market list

**Market Today status notification**

**오늘 시장 상태 알림**
* method: `today.update`
* params:
1. market:
2. result: same as query 

**Cancel subscription**

**구독 취소**
* method: `today.unsubscribe`
* params: none

## Deal API
## 거래 API

**Acquire latest executed list**
* method: `deals.query`
* params:
1. market：market
2. limit：amount limit
3. last_id: largest ID of last returned result

**Latest order list subscription**

**최신 주문 목록 구독**
* method: `deals.subscribe`
* params: market list

**Latest order list update**

**최신 주문 목록 업데이트**
* method: `deals.update`
* params: 
1. market name
1. 시장 이름
2. order list
2. 주문 목록

**Cancel subscription**

** 구독 취소 **
* method: `deals.unsubscribe`
* params: none

## Depth API

**Acquire depth**
* method: `depth.query`
* params:
1. market：market name
2. limit: amount limit，Integer
3. interval: interval，String, e.g. "1" for 1 unit interval, "0" for no interval

```
"result": {
    "asks": [
        [
            "8000.00",
            "9.6250"
        ]
    ],
    "bids": [
        [
            "7000.00",
            "0.1000"
        ]
    ]
}
```

**Depth subscription**
* method: `depth.subscribe`
* params:
1. market
2. limit
3. interval

**Depth notification**
* method: `depth.update`
* params:
1. clean: Boolean, true: complete result，false: last returned updated result
1. clean: Boolean, true: 완료 결과，false: 마지막으로 반환 된 업데이트 결과
2. Same as depth.query，only return what's different from last result, asks 或 bids may not exist. amount == 0 for delete
3. market name

**Cancel subscription**
* method: `depth.unsubscribe`
* params: none

## Order API (Authentication required before connection)
## 주문 API (연결 전에 인증 필요)

**Unexecuted order inquiry**
* method: `order.query`
* params:
1. market: market name，String
2. offset: offset，Integer
3. limit: limit，Integer
* result: see HTTP protocol
* 결과: HTTP 프로토콜 참조

**Executed order inquiry**
* method: `order.history`
* params:
1. market: market name，String
2. start_time: start time，0 for unlimited，Integer
3. end_time: end time，0 for unlimited, Integer
4. offset: offset，Integer
5. limit: limit，Integer
6. side: side，0 for unlimited，1 for sell，2 for buy

**Order subscription**

**주문 구독**
* method: `order.subscribe`
* params: market list

**Order notification**

**주문 알림**
* method: `order.update`
* params:
1. event: event type，Integer, 1: PUT, 2: UPDATE, 3: FINISH
2. order: order detail，Object，see HTTP protocol
2. 주문: 주문 세부사항，Object，HTTP 프로토콜 참조

**Cancel subscription**

**구독 취소**
* method: `order.unsubscribe`
* params: none

## Asset API (Authentication required before connection)
## 자산 API (연결 전에 인증 필요)

**Asset inquiry**

**자산 문의**
* method: `asset.query`
* params: asset list, null for inquire all
* result:
* 결과:

```
{"BTC": {"available": "1.10000000","freeze": "9.90000000"}}
```

**Asset history**

**자산 내역**
* method: `asset.history`
* params:
1. asset: asset name, which can be null
1. 자산: 자산 이름, null일 수 있음
2. business: business，which can be null, use ',' to separate types
2. 비즈니스: 비즈니스，null일 수 있음, 유형을 구분하는데 ','사용
3. start_time: start time, 0 for unlimited，Integer
3. start_time: 시작 시작, 무제한의 경우 0, 정수
4. end_time: end time, 0 for unlimited, Integer
4. end_time: 끝 시간, 무제한의 경우 0, 정수
5. offset: offset，Integer
6. limit: amount limit，Integer

**Asset subscription**

**자산 구독**
* method: `asset.subscribe`
* params: asset list

**Asset notification**

**자산 알림**
* method: `asset.update`
* params: 
```
[{"BTC: {"available": "1.10000000","freeze": "9.90000000"}, "CNY": {}}]
```

**Cancel subscription**

**구독 취소**
* method: `asset.unsubscribe`
* params: none