All messages will be in the form of
```
{"op":"CODE", "payload":"some data"}
```
Where CODE is uppercased.

For simplicity, payloads from client to server should be simple flat primitive data.
payloads from server to client can be of any type, including stringified json.

## Server Interface

Client can send any of these ops to server.

| op          | payload | response                                     | notes                     |
|-------------|---------|----------------------------------------------|---------------------------|
| ECHO        | string  | { op : "ECHO_RESPONSE", payload : string }   | only used for development |
| CREATE_ROOM | none    | { op : "ROOM_CREATED", payload : room code } |                           |
| JOIN_ROOM   | string  | { op : "ROOM_JOINED" }                       |                           |
| START_GAME  | string  | { op : "GAME_STARTED", { "health" : 1000, "money" : 0, "income" : 5 } }                      | broadcasted to both players |
| ATTACK      | none    | { op : "ATTACK" }                            |                           |
| PURCHASE_UPGRADE | integer | { op : "PURCHASE_UPGRADE", id }         | id is the Upgrade.id      |
| RGE_PAID | int | { op : "RGE_PAID", payload : "{ \"id\" : 1 } | as a response to RGE_TRIGGERED |
| RGE_DECLINED | int | { op : "RGE_DECLINED", payload : "{ \"id\" : 1 } | as a response to RGE_TRIGGERED |

## Client Interface

Server can send any of these ops to client.

| op            | payload | example                                    | notes                                     |
|---------------|---------|--------------------------------------------|-------------------------------------------|
| ECHO_RESPONSE | string  | { op : "ECHO_RESPONSE", payload : string } | only used for development                 |
| ROOM_CREATED  | none    | { op : "ROOM_CREATED", payload : "XLRT" }  | store room code and switch to LobbyScreen |
| JOIN_ROOM_ERROR| string    | { op : "JOIN_ROOM_ERROR", payload error message } |                                           |
| PLAYER_JOINED   | none    | { op : "PLAYER_JOINED" }                     |                                           |
| GAME_STARTED    | { health, money, income } | { op : "GAME_STARTED", { "health" : 1000, "money" : 0, "income" : 5 } } }                      | transitions players to GameScreen      |
| RECEIVE_ATTACK  | int    | { op : "RECEIVE_ATTACK", payload : "{ \"health\" : \"980\" }" }                    |  |
| SENT_ATTACK  | int    | { op : "sent_ATTACK", payload : "{ \"health\" : \"380\" }" }                    |  other player's new health|
| OBTAIN_UPGRADE  | { id, money, health } | { op : "OBTAIN_UPGRADE", payload : "{ \"id\" : 1, \"health\" : \"880\", \"money\" : \"20\" }" }                    |  |
| SET_MONEY  | int | { op : "SET_MONEY", payload : 320 }                    |  |
| DISCONNECT | none | { op : "DISCONNECT" } | Opponent disconnected |
| RGE_TRIGGERED | int | { op : "RGE_TRIGGERED", payload : "{ \"id\" : 1 } | Server side event, notifying UI of triggered RGE |
| RGE | int | { op : "RGE", payload : "{ \"id\" : 1 } | as a response to **declining** payment, RGE is enacted |
| RGE_PAYMENT_CONFIRMED | int | { op : "RGE_PAYMENT_CONFIRMED", payload : "{ \"money\" : -200 } | as a response to **declining** payment, RGE modal is closed, money is updated |