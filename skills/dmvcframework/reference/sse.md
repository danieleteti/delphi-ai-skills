# DMVCFramework: Server-Sent Events and streamed responses

Three ways to push data to a client over one long response. Pick by the shape of the problem:

| You need | Use | Action | Backends |
|----------|-----|--------|----------|
| One client, one stream: AI tokens, progress of a long job, a log tail | `TMVCSSEWriter` (`MVCFramework.SSE.Writer`) | `procedure` | Indy-based only (Indy Direct, WebBroker on `TIdHTTPWebBrokerBridge`) |
| Many clients on a channel, pushed from elsewhere: chat, live dashboard, notifications | `TMVCSSEController` + `SSEBroker` (`MVCFramework.SSEController`, `MVCFramework.SSE`) | the base class owns the action | Indy-based only |
| A lazy sequence of objects, format chosen by `Accept` (JSON array, NDJSON, or SSE) | `StreamItems` / `StreamEach` returning `TMVCStreamedResponse` | `function` | Indy Direct and HTTP.sys (WebBroker answers 501) |

Both SSE classes read the Indy socket directly and raise `EMVCException` (HTTP 500) on any other backend.
On an ISAPI or Apache project neither works: there, the only option is a normal buffered response.

Writing `text/event-stream` lines into `ResponseStream` and calling `RenderResponseStream` is not streaming: the
body is buffered and every event leaves at the end of the action. It is acceptable for a fixed batch, never for a
live feed.

Samples: `samples/http_streaming/` (`TMVCSSEWriter`, `TMVCJSONLWriter`, `TMVCCSVWriter` with a browser page),
`samples/streamed_array_writer/` (every streaming mechanism side by side), `samples/sse/`, `samples/sse_chat/`
(`TMVCSSEController` + `SSEBroker`). The framework guide `docs/incremental-streaming.md` covers them all.

---

## 1. `TMVCSSEWriter`: one stream per request

The writer takes over the socket: it writes the status line and the headers (`Connection: close`, no
`Content-Length`) in its constructor and sets `Context.Response.StreamingHandled`, so the engine adds nothing after
the action. This is one of the two places where an action is a `procedure`.

```delphi
uses MVCFramework.SSE.Writer;

[MVCPath('/progress')]
[MVCHTTPMethod([httpGET])]
[MVCProduces('text/event-stream')]
procedure Progress;

procedure TJobsController.Progress;
var
  lSSE: TMVCSSEWriter;
  I: Integer;
begin
  lSSE := TMVCSSEWriter.Create(Context);   // optional: (Context, charset, retryMS)
  try
    for I := 1 to 10 do
    begin
      if not lSSE.Connected then
        Break;                              // the client went away
      lSSE.Send('progress', IntToStr(I * 10), IntToStr(I));   // event, data, id
      Sleep(500);
    end;
    lSSE.Send('done', '');
  finally
    lSSE.Free;                              // closes the socket: the client sees a clean EOF
  end;
end;
```

`Send(AEvent, AData, AId = '')`, `Send(AData)` (an unnamed `message` event), `SendComment(AText)` (a heartbeat the
browser ignores). Multi-line data is split for you. The same unit has `TMVCJSONLWriter` (`application/x-ndjson`,
`Send(AJSONLine)`), `TMVCJSONArrayWriter` (one JSON array, `Send(AJSONValue)`, `Close`) and `TMVCCSVWriter`
(`Send(AObject)`, header row from the class RTTI). Same rules: `Connected` in the loop, `Free` in a `finally`.

The action holds its thread for the life of the stream. A browser `EventSource` reconnects when the stream ends;
if the stream is finite, send a final event (`done` above) and let the page close the `EventSource`.

---

## 2. `TMVCSSEController` + `SSEBroker`: channels, many clients

Do not hand-roll a broadcast loop. Inherit `TMVCSSEController` and override its hooks: the base class owns the
connection, the heartbeat and the `text/event-stream` framing.

```delphi
uses MVCFramework, MVCFramework.Commons, MVCFramework.SSEController, MVCFramework.SSE;

type
  [MVCPath('/stocks')]
  TMySSEController = class(TMVCSSEController)
  protected
    procedure OnClientConnected(const AConnection: TSSEConnection); override;
    procedure OnClientDisconnected(const AConnection: TSSEConnection); override;
    procedure OnInterval(const AConnection: TSSEConnection; var ANextIntervalMS: Integer); override;
    function Interval: Integer; override;   // default tick, in ms
  end;

procedure TMySSEController.OnInterval(const AConnection: TSSEConnection;
  var ANextIntervalMS: Integer);
begin
  AConnection.Send(TSSEMessage.Create('stockupdate', lJSON.ToJSON, lEventID.ToString));
  ANextIntervalMS := 500;   // optional: adapt the next tick for this connection only
end;
```

- Register it like any other controller: `AEngine.AddController(TMySSEController)`.
- Other overridable defaults: `HeartbeatInterval` (15000 ms), `RetryTimeout` (10000 ms, sent once to the client).
- `TSSEConnection`: `Send(TSSEMessage)`, `SendComment(text)`, `ClientId`, `LastEventId`,
  `CustomData: TObject` for per-connection state — not freed unless you also set
  `OwnsCustomData := True` (default `False`). (`ChannelName` is a method of `TMVCSSEController`,
  not of the connection.)
- **Push from outside the controller** (e.g. from a POST action, any thread) via the global broker:
  `SSEBroker.Broadcast('/chat', TSSEMessage.Create(...))`, `SSEBroker.BroadcastToGroup(channel, group, msg)`, or
  `SSEBroker.SendTo(channel, clientId, msg)`.

---

Samples: `samples/sse/`, `samples/sse_chat/`.

---
