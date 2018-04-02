## API protocol(규약)
The API is based on HTTP protocol [JSON RPC](http://json-rpc.org/), whose request method must be POST. Its URL is：/ and the Content-Type is：application/json
(API는 HTTP protocol JSON RPC를 기반으로 하며, POST로 요청해야 한다. URL은 / 이며 Content-Type은 application/json이다.)

**Request(요청)**
* method: method(함수명)，String
* params: parameters(파라미터)，Array
* id: Request id(요청 아이디), Integer

**Response(응답)**
* result: Json object(Json 객체)，null for failure(실패하면 null)
* error: Json object(Json 객체)，null for success(성공하면 null)，non-null for failure(실패하면 non-null)
1. code: error code(에러 코드)
2. message: error message(에러 메시지)
* id: Request id(요청할 때 보낸 아이디), Integer

General error code(일반적인 에러 코드):
* 1: invalid argument(옳바르지 않은 파라미터)
* 2: internal error(내부 에러)
* 3: service unavailable(서비스가 유효하지 않음)
* 4: method not found(없는 함수명)
* 5: service timeout(서비스 시간초과)

## Asset(계좌) API
**Asset inquiry(계좌 조회)**
* method(함수명): `balance.query`
* params(파라미터): unfixed parameters(유동적인 파라미터), 
first parameter is user ID(첫번째 파라미터는 유저 아이디), 
followed by list of asset names(그 뒤로는 계좌의 이름 목록). Return to user's overall asset if the list is blank.(계좌의 이름 목록을 안보내는 경우 모든 계좌 목록을 반환한다.)
1. user_id: user ID(유저 아이디)，Integer
* result(결과): 
```
{"asset": {"available(거래가능)": "amount(금액)", "freeze(거래중)": "amount(금액)"}}
```
* example(예제): 

```
"params": [1, "BTC"]
"result": {"BTC": {"available(거래가능)": "1.10000000","freeze(거래중)": "9.90000000"}}
```

**Asset change(계좌 변경)**
* method(함수명): `balance.update`
* params(파라미터): 
1. user_id: user ID(유저 아이디)，Integer
2. asset: asset name(계좌 이름)，String
3. business: business type(비지니스 타입??)，String
4. business_id: business ID(비지니스 아이디??)，Integer, 
but it will only succeed once with multiple operations of the same user_id, asset, business or business_id
(같은 user_id, business, business_id로 여러 처리중 한개만 성공합니다.)
5. change: balance change(잔액 변경)，String, negative numbers for deduction(음수는 감소시킴)
6. detail: Json object(json 객체)，attached information(추가 정보)
* result(결과): "success"
* error code(에러코드):
10. repeat update
11. balance not enough
* example: 

```
"params": [1, "BTC", "deposit", 100, "1.2345"]
"result": "success"
```

**Asset history(계좌 내역)**
* method(함수명): `balance.history`
* params(파라미터): 
1. user_id: user ID(유저 아이디), Integer
2. asset: asset name(계좌 이름)，which can be null(null 가능)
3. business: business(비지니스??)，which can be null(null 가능)，use ',' to separate types(,로 이어 붙일 수 있음)
3. start_time: start time(시작 시간)，0 for unlimited(0이면 제한 없음)，Integer
4. end_time: end time(마지막 시간)，0 for unlimited(0이면 제한 없음), Integer
5. offset: offset position(조회 페이지)，Integer
6. limit: count limit(조회 개수)，Integer
* result:
```
{
    "offset":
    "limit":
    "records": [
        {
            "time": timestamp,
            "asset": asset,
            "business": business,
            "change": change,
            "balance"：balance,
            "detail": detail
        }
        ...
    ]
```

**Asset list(계좌 목록)**
* method(함수명): `asset.list`
* params(파라미터): none(없음)

**Asset summary(계좌 요약)**
* method(함수명)：`asset.summary`
* params(파라미터): asset list(계좌목록)，return to overall asset if null
(만약 null이면 모든 계좌 목록)

## Trade(거래) API

**Place limit order**(예약거래 등록)
* method(함수명): `order.put_limit`
* params(파라미터):
1. user_id: user ID(유저 아이디)，Integer
2. market: market name(마켓 이름)，String
3. side: 1: sell(판매), 2: buy(구매)，Integer
4. amount: count(수량)，String
5. pride: price(가격)，String 
6. taker_fee_rate: String, taker fee(즉시거래 수수료)
7. maker_fee_rate: String, maker fee(예약거래 수수료)
8. source: String, source(출처)，up to 30 bytes(30바이트 이하)
* result(결과): order detail(주문 상세정보)
* error(에러):
10. balance not enough(잔액이 충분하지 않음)
* example(예제): 

```
params: [1, "BTCCNY", 1, "10", "8000", "0.002", "0.001"]
```

**Place market order(즉시거래 등록)**
* method(함수명): `order.put_market`
* params(파라미터):
1. user_id: user ID(유저 아이디)，Integer
2. market: market name(마켓 이름)，String
3. side: 1: sell(판매), 2: buy(구매)，Integer
4. amount: count or amount(수량)，String
5. taker_fee_rate: taker fee(즉시거래 수수료)
6. source: String, source(출처)，up to 30 bytes(30바이트 이하)
* result(결과): order detail(주문 상세 정보)
* error(에러):
10. balance not enough(잔액이 충분하지 않음)
* example(예제):

```
params: '[1, "BTCCNY", 1, "10","0.002"]'
```

**Cancel order(주문 취소)**
* method(함수명): `order.cancel`
* params(파라미터):
1. user_id: user ID(유저 아이디)
2. market：market(마켓 이름)
3. order_id： order ID(주문 아이디)
* result(결과): order detail(주문 상세정보)
* error(에러):
10. order not found(주문을 찾을 수 없음)
11. user not match(유저가 맞지 않음)

**Order details(거래 상세정보)**
* method(메소드명): `order.deals`
* params(파라미터):
1. order_id: order ID(거래 아이디), Integer
2. offset (??)
3. limit (??)
* result(결과):
* example(예제):

```
"result": {
    "offset":
    "limit":
    "records": [
        {
            "id": Executed ID
            "time": timestamp
            "user": user ID
            "role": role，1：Maker, 2: Taker
            "amount": count
            "price": price
            "deal": order amount
            "fee": fee
            "deal_order_id": Counterpart transaction ID
        }
    ...
    ]
```

**Order list(거래 목록)**
* method(메소드명): `order.book`
* params(파라미터):
1. market: (마켓 이름)
2. side: side(거래 타입)，1：sell(판매)，2：buy(구매)
3. offset: (조회 페이지)
4. limit: (조회 숫자)
* result(결과):

**Order depth(미체결 목록)**
* method(함수명): `order.depth`
* params(파라미터):
1. market：market name(마켓 이름)
2. limit: count limit(조회 개수)，Integer
3. interval: interval(조회 주기)，String, e.g. "1" for 1 unit interval, "0" for no interval(예로 1이면 1유닛, 0이면 없음)
* result(결과):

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

**Inquire unexecuted orders(미체결 목록)**
* method(함수명): `order.pending`
* params(파라미터):
1. user_id: user ID(유저 아이디)，Integer
2. market: market name(마켓 이름)，String
3. offset: offset(조회 페이지)，Integer
4. limit: limit(조회 개수)，Integer
* result(결과):
* example(예제):

```
"params": [1, "BTCCNY", 0, 100]"
"result": {
    "offset": 0,
    "limit": 100,
    "total": 1,
    "records": [
        {
            "id": 2,
            "ctime": 1492616173.355293,
            "mtime": 1492697636.238869,
            "market": "BTCCNY",
            "user": 2,
            "type": 1, // 1: limit order，2：market order
            "side": 2, // 1：sell，2：buy
            "amount": "1.0000".
            "price": "7000.00",
            "taker_fee": "0.0020",
            "maker_fee": "0.0010",
            "source": "web",
            "deal_money": "6300.0000000000",
            "deal_stock": "0.9000000000",
            "deal_fee": "0.0009000000"
        }
    ]
}
```

**Unexecuted order details(미체결 거래 상세 정보)**
* method(함수명): `order.pending_detail`
* params(파라미터):
1. market: (마켓 이름)
2. order_id: order ID(거래 아이디)，Integer
* result(결과):

**Inquire executed orders(체결 거래 목록 조회)**
* method(함수명): `order.finished`
* params(파라미터):
1. user_id: user ID(유저 아이디)，Integer
2. market: market name(마켓이름)，String
3. start_time: start time(조회 시작 시간)，0 for unlimited(0이면 무제한)，Integer
4. end_time: end time(조회 끝 시간)，0 for unlimited(0이면 무제한), Integer
5. offset: offset(조회 페이지)，Integer
6. limit: limit(조회 개수)，Integer
7. side: side(조회 타입)，0 for no limit(0 모두)，1 for sell(1 판매)，2 for buy(1 구매)
* result(결과):

**Executed order details(체결된 거래 상세 정보)**
* method(함수명): `order.finished_detail`
* params(파라미터):
1. order_id: order ID(결제 아이디)，Integer
* result:

## Market API

**Market price(마켓 가격)**
* method(메소드명): `market.last`
* params(파라미터):
1. market : (마켓이름)
* result: "price" // 가격

**Executed history(거래 완료 내역)**
* method(함수명): `market.deals`
* params(파라미터):
1. market: (마켓이름)
2. limit: count(조회 개수)，no more than 10000(10000 이하)
3. last_id: id limit(마지막으로 조회한 거래 아이디)
* result(결과):

```
"result": [
    {
        "id": 5, // 거래아이디
        "time": 1492697636.238869, // 거래시간
        "type": "sell", // 거래 타입
        "amount": "0.1000", //  거래 개수
        "price": "7000.00" // 거래 가격
    },
    {
        "id": 4,
        "time": 1492697467.1411841,
        "type": "sell",
        "amount": "0.1000"
        "price": "7000.00",
    }
}
```

**User Executed history(유저의 거래 완료 내역)**
* method(함수명): `market.user_deals`
* params(파라미터):
1. user_id: user ID(유저 아이디)，Integer
2. market: market name(마켓 이름)，String
3. offset: offset(조회 페이지)，Integer
4. limit: limit(조회 개수)，Integer
* result(결과):

```
"result": [
    "offset": // 조회 페이지
    "limit": // 조회 개수
    "records": [
        {
            "id": Executed ID // 거래 아이디
            "time": timestamp // 거래 시간
            "user": user ID //거래한 유저 아이디
            "side": side(판매 혹은 구매)，1：sell(판매)，2：buy(구매)
            "role": role，1：Maker(예약거래), 2: Taker(즉시거래)
            "amount": count // 거래 개수
            "price": price // 거래 가격
            "deal": amount // 거래 대금
            "fee": fee // 수수료
            "deal_order_id": Counterpart Transaction ID // 상대 거래 아이디
        }
    ...
    ]
}
```

**KLine(K라이느 아마 차트?)**
* method(함수명): `market.kline`
* params(파라미터):
1. market: market(마켓 이름)
2. start: start(시작시간, 초)，Integer
3. end: end(끝 시간, 초), Integer
4. interval: interval(조회 주기, 초), Integer
* result(결과):

```
"result": [
    [
        1492358400, time // 시간
        "7000.00",  open // 시작가격
        "8000.0",   close // 마지막 가격
        "8100.00",  highest // 가장 높은 가격
        "6800.00",  lowest // 가장 낮은 가격
        "1000.00"   volume // 거래량
        "123456.78" amount // 거래대금
        "BTCCNY"    market name // 마켓이름
    ]
]
```

**Market status(마켓 상태)**
* method(함수명): `market.status`
* params(파라미터):
1. market: market name(마켓 이름)
2. period: cycle period(주기, 초)，Integer, e.g. 86400 for last 24 hours(예로 24시간은 86400)
* result:

```
"result": {
    "period": 86400, // 주기
    "last": "7000.00", // 마지막 가격
    "open": "0", // 시작가격
    "close": "0", // 마지막 가격
    "high": "0", // 가장 높은 가격
    "low": "0", // 가장 낮은 가격
    "volume": "0" // 거래량
}
```

**Market status today(마켓 오늘 상태)**
* method(함수명) : `market.status_today`
* params(파라미터) :
1. market: market name(마켓 이름)
* result(결과):

```
{
    "open": Open today // 시작 가격
    "last": Latest price // 마지막 가격
    "high": Highest price // 가장 높은 가격
    "low":  Lowest price // 가장 낮은 가격
    "deal": 24H amount // 거래 대금
    "volume": 24H volume // 거래량
}
```

**Market list(마켓 목록)**
* method(함수명): `market.list`
* params(파라미터) : none(없음)

**Market summary(마켓 개요)**
* method(함수명)：`market.summary`
* params(파라미터) : market list(마켓이름 목록), return to market if null(null이면 모든 마켓을 반환)