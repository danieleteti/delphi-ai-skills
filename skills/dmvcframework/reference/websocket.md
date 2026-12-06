# DMVCFramework: WebSocket server and client

`TMVCWebSocketServer` (`MVCFramework.WebSocket.Server`) is **not** part of `TMVCEngine` and does not run on the
HTTP port: it descends from Indy's `TIdTCPServer` and is a second, independent listener. No controller, no route,
no filter reaches it. A typical process runs both: the engine (Indy Direct) serves the page and the REST API, the
WebSocket server the live channel.

Samples: `samples/websocket_primer` (echo), `samples/websocket_groups` (rooms), `samples/websocket_chat`,
`samples/websocket_client_sample` and `samples/websocket_javascript_client_sample`.

## Server

```delphi
uses MVCFramework.WebSocket, MVCFramework.WebSocket.Server;

lWSServer := TMVCWebSocketServer.Create(9092);   // its own port
try
  lWSServer.MaxPayloadLength := 64 * 1024;       // the largest frame your protocol sends (default 16 MB)
  lWSServer.OnClientConnect :=
    procedure(AClient: TWebSocketClient)
    begin
      AClient.Data := TMySession.Create;         // freed on disconnect while OwnsData is True
      AClient.JoinGroup('lobby');
    end;
  lWSServer.OnMessage :=
    procedure(AClient: TWebSocketClient; const AMessage: string)
    begin
      AClient.SendToGroup('lobby', AClient.Username + ': ' + AMessage);
    end;
  lWSServer.Active := True;

  lServer := TMVCServerFactory.CreateIndyDirect(lEngine);   // the HTTP side, as usual
  lServer.RunAndWait(APort);                                 // blocks: the WS server lives as long
finally
  lWSServer.Free;
end;
```

- Events (all anonymous methods): `OnClientConnect`, `OnClientDisconnect` (`Data` still available), `OnMessage`,
  `OnBinaryData`, `OnError`, `OnLog`, and `OnPeriodicMessage` with `PeriodicMessageInterval` (ms, 0 = off;
  per client: `AClient.PeriodicInterval`).
- `TWebSocketClient`: `SendText`, `SendBinary`, `Broadcast` (everyone, self included), `BroadcastToPeers`,
  `SendTo(Username, Msg)`, `SendToGroup`, `JoinGroup`/`LeaveGroup`/`IsInGroup`, `Disconnect(Reason)`, `Username`
  (defaults to the client id), `Data`/`OwnsData`, `HandshakeHeaders` (the upgrade request; values keep a leading
  space, `Trim` them), `RealClientIP`.
- Server side: `BroadcastText`, `BroadcastBinary`, `SendTextToClient`, `FindClientByUsername`, `GetClientsByGroup`,
  `GetConnectedUsernames`, `ClientCount`.
- Raise `EMVCWebSocketDisconnect` in a handler to close that connection.

## Limits and threads

- Each connection has its own thread, so handlers run concurrently. The server guards its own client list;
  **your** shared state (history, counters, caches) needs a lock (`TCriticalSection`, `TMonitor`).
- On by default: `HandshakeTimeoutMs` (5000), `MaxHandshakeHeaders` (64), `MaxPayloadLength` (16 MB, checked
  before the buffer is allocated), `FrameReadTimeoutMs` (30000, only once a frame has started: idle clients are not
  dropped). 0 switches each off.
- **Inbound rate limit, on by default.** `TMVCWebSocketServer.MaxMessagesPerSecond` (30) and `MaxBytesPerSecond`
  (102400) set a per-connection token bucket on what the client sends (bursts up to twice that; every frame but
  Close counts). Read when the client connects; 0 in either, before `Active := True`, turns it off. Over the limit
  the server sends Close 1008 (Policy Violation) and drops the client; `OnClientDisconnect` still runs. Raise the
  limits for clients that stream; do not add a second throttle in `OnMessage`.
- No authentication is built in. Check in `OnClientConnect`: the `Origin` and the credentials of the upgrade request
  are in `HandshakeHeaders` (a browser cannot set custom headers on a WebSocket: use a cookie or a short-lived token
  in the query string, never a long-lived one). Refuse with `AClient.Disconnect` or `EMVCWebSocketDisconnect`.
- `RealClientIP` honours `X-Forwarded-For`/`X-Real-IP` only when `MVCTrustProxyForwardedHeaders` is `True` (see
  `dmvcframework-security`, *Client IP behind a proxy*).
- TLS: the server has no HTTPS configurator or certificate properties, and every sample uses plain `ws://`. For
  `wss://` put a reverse proxy that terminates TLS in front of the WebSocket port.

## Delphi client

`TMVCWebSocketClient` (`MVCFramework.WebSocket.Client`): `Create(URL)` or `Create(URL, SubProtocol)`, `Connect`,
`Disconnect`, `SendText`, `SendBinary`, `SendPing`, `wss://` URLs (it has its own TLS handler), `AutoReconnect` + `ReconnectInterval`, events `OnConnect`,
`OnDisconnect`, `OnTextMessage`, `OnBinaryMessage`, `OnError`, `OnPong`. The events are **methods of an object**
(`procedure(...) of object`), not anonymous methods, unlike the server's.
