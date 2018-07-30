Skylink is a generic RPC-style interface defined in [[Skylink Interface]].

On the Internet, Skylink is passed as JSON payloads
  in a request/response call pattern.

# Transports
There are two reference transports at this time: HTTP POST and Websocket.
In simpler cases, send a request and get a response.
There is no operation parallelism within one connection.
The Websocket transport adds connection state,
  allowing for channel-based streaming responses
  in order to support real-time applications.

## HTTP transport
POST your JSON to `/~~export`. Get JSON back.
Use `Accept` and `Content-Type` headers to declare as such.

All clients have the same view of the exported NS.
The server may allow modifying the NS,
  but all users will see the changed state.

Example URI: `http://localhost:9234/~~export`

## Websocket transport
Open a bare websocket against `/~~export/ws`.
Send a JSON text frame and get a JSON text frame back.
If you send multiple frames, they queue up on the server
  and get processed sequentially.

Command processing follows request, response, request cadence.
The exception is when a response signals the opening of a channel.
Once a channel is opened, request processing can proceed as normal.
The server may then transmit text frames for any open channel at any time.
Multiple channels can be ongoing in parallel over one connection.

Each Websocket client gets their own root NS and can store temporary
state on the server within that NS.
The public shared NS (e.g., what the HTTP transport exposes)
is mounted at `/pub` and should be useful in building state.

Example URI: `ws://localhost:9234/~~export/ws`
