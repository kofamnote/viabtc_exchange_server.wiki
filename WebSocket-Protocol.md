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