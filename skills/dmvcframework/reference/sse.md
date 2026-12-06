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

## 3. `StreamItems` / `StreamEach`: a `function` that streams

Declared on `TMVCController` in `MVCFramework` (no extra unit unless you name the type
`TMVCStreamedResponse` elsewhere). The engine asks for the next item only after the previous one is on the
socket, so the whole list never exists in memory. The format follows the request's `Accept`: a JSON array by
default, `application/x-ndjson`, or `text/event-stream` (one `data:` event per item).

```delphi
// PULL: return True with AItem filled, False at the end
function TPeopleController.GetAll: TMVCStreamedResponse;
var
  lQry: TFDQuery;
begin
  lQry := OpenPeopleCursor;                     // your forward-only query
  Result := StreamItems<TPerson>(
    function(out AItem: TPerson): Boolean
    begin
      Result := not lQry.Eof;
      if Result then
      begin
        AItem := PersonFromRow(lQry);
        lQry.Next;
      end;
    end,
    True,                                       // AOwnsItems: each item freed after it is written
    procedure begin lQry.Free; end);            // AOnDone: runs once, also on disconnect or error
end;

// PUSH: a loop that yields; AYield returns False once the client is gone
function TPeopleController.GetEach: TMVCStreamedResponse;
begin
  Result := StreamEach<TPerson>(
    procedure(const AYield: TMVCYield<TPerson>)
    var
      I: Integer;
    begin
      for I := 1 to 100 do
        if not AYield(TPerson.Create(I, 'Person ' + IntToStr(I))) then
          Exit;
    end);
end;
```

- Signatures: `StreamItems<T: class>(ANext: TMVCItemSource<T>; AOwnsItems = True; AOnDone: TProc = nil)`, an
  overload taking an `IEnumerable<T>` in place of `ANext`, and `StreamEach<T: class>(AProducer:
  TMVCItemProducer<T>; AOwnsItems = True; AOnDone = nil)`. Pass `AOwnsItems = False` when the source owns the items.
- `StreamDataSet(ADataSet, ANameCase = ncLowerCase, AOwnsDataSet = True)` is the dataset form (JSON array, or
  NDJSON on `Accept: application/x-ndjson`). Iteration is forward-only, so a unidirectional cursor works
  (`TMVCActiveRecord.SelectUnidirectionalDataSet`).
- Never return a `TMVCStreamedResponse` on a WebBroker project: it answers 501 before any byte.
- Errors: before the first item, a normal error response. After it, the body is truncated, the error is logged
  and the connection closes.
- `TMVCRESTClient` buffers the whole response, so a Delphi client sees no benefit from it; `THTTPClient.Get(url,
  stream)` reads as it arrives (`samples/streamed_array_client`).

---

## CSV from a dataset: `AsCSV`

Not streaming, but the usual companion of the export endpoints above. `MVCFramework.DataSet.Utils` adds to every
`TDataSet` `AsCSV(Settings): string`, `AsCSVStream(Settings, Stream)` and `AsCSVFile(Settings, FileName)`. The
settings record `TMVCCSVExportSettings` has three presets: `Default` (comma, dot decimal), `Excel` (semicolon,
comma decimal, strings quoted) and `RFC4180` (CRLF line endings).

```delphi
uses MVCFramework.DataSet.Utils;

[MVCPath('/people.csv')]
[MVCHTTPMethod([httpGET])]
[MVCProduces(TMVCMediaType.TEXT_CSV)]
function GetPeopleCSV: string;

function TPeopleController.GetPeopleCSV: string;
begin
  // not returned, so ToFree; the explicit <TDataSet> picks the function overload
  var lQry := ToFree<TDataSet>(TMVCActiveRecord.SelectDataSet('SELECT * FROM people ORDER BY id', []));
  Result := lQry.AsCSV(TMVCCSVExportSettings.Default);
end;
```

The string is built in memory: for a large export use `TMVCCSVWriter` (section 1) instead. Sample:
`samples/renders` (`GetPeopleAsCSV_AsFunction`).
