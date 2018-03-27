## API protocol
The API is based on [JSON RPC](http://www.jsonrpc.org/specification_v1) of Websocket protocol. Repeated subscription will be cancelled for the same data type.

**Request**

* method: method，String
* params: parameters，Array
* id: Request id, Integer

**Response**

* result: Json object，null for failure
* error: Json object，null for success, non-null for failure
1. code: error code
1. message: error message
* id: Request id, Integer

**Notify**

* method: method，String
* params: parameters，Array
* id: Null

**General error code:**

* 1: invalid argument
* 2: internal error
* 3: service unavailable
* 4: method not found
* 5: service timeout
* 6: require authenticationtication

## System API

**PING**

* method: `server.ping`
* params: None
* result: "pong"
* example: `{"error": null, "result": "pong", "id": 1000}`

**System time**

* method: `server.time`
* params: none
* result: timestamp，Integer
* example: `{"error": null, "result": 1493285895, "id": 1000}`

**ID verification Web**

* method: `server.auth`
* params:
1. token: String
1. source: String, source，e.g. "web", version number up to 30 bytes is required for applications

**ID verification Api**

* method: `server.sign`
* params:
1. access_id: String
1. authorization: String, sign data
1. tonce: timestamp，for milliseconds spent from Unix epoch to current time，and error between tonce and server time can not exceed plus or minus 60s

## Market API
**Market inquiry**

* method: `kline.query`
* params:
1. market: market name
1. start: start time，Integer
1. end: end time, Integer
1. interval: interval, Integer

* result:


``
 1ㅂㅈㅍㅂ
 2ㅈㅍㅂㅈㅍ
``
ㅈㄼㅈㄹ

`


\"result\": [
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
`

**Market subscription**

* method: `kline.subscrib`e
* params:
1. market
1. interval

**Market notification**

* method: `kline.update`
* params:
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

**Cancel subscription**

* method: `kline.unsubscribe`
* params: none