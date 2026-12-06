# DMVCFramework: calling a REST API from Delphi

Two layers, both in the framework: `TMVCRESTClient` (`MVCFramework.RESTClient`, interface `IMVCRESTClient`) for
one-off calls, and `TRESTAdapter<T>` (`MVCFramework.RESTAdapter`) when the same API is called from many places and
should look like a Delphi interface. Samples: `samples/RESTClient`,
`samples/wine_cellar_sample/winecellarclient_mobile_withrestadapter`.

## `IMVCRESTClient`: fluent, one call at a time

```delphi
uses MVCFramework.RESTClient.Intf, MVCFramework.RESTClient;

var lClient := TMVCRESTClient.New.BaseURL('localhost', 8080).SetBearerAuthorization(lToken);
var lResp := lClient.AddPathParam('id', 42).Get('/api/people/($id)');
if not lResp.Success then
  raise Exception.CreateFmt('HTTP %d: %s', [lResp.StatusCode, lResp.Content]);
var lPerson := TPerson.Create;
try
  lResp.BodyFor(lPerson);                      // deserialize the JSON body into an object you own
  ...
finally
  lPerson.Free;
end;
```

`IMVCRESTClient` is reference counted: never `Free` it. It does not raise on a 4xx/5xx; test `Success` or
`StatusCode` yourself.

## `TRESTAdapter<T>`: the API as an interface

```delphi
uses MVCFramework.Commons, MVCFramework.Serializer.Commons, MVCFramework.RESTAdapter;

type
  [Headers('User-Agent', 'MyClient')]                    // applies to every method
  IPeopleService = interface(IInvokable)
    ['{2F5A9E51-3C64-4C58-9D6E-7B0A2E4E9C11}']           // a GUID is required
    [RESTResource(httpGET, '/api/people')]
    [MVCListOf(TPerson)]                                  // the item class of the list
    function GetPeople: TObjectList<TPerson>;

    [RESTResource(httpGET, '/api/people/{id}')]          // {id} is matched to [Param('id')]
    function GetPerson([Param('id')] const ID: Integer): TPerson;

    [RESTResource(httpPOST, '/api/people')]
    function CreatePerson([Body] const Person: TPerson): IMVCRESTResponse;
  end;

var lService := TRESTAdapter<IPeopleService>.Create.Build('localhost', 8080);
var lPeople := lService.GetPeople;                        // yours: Free it
```

- `TRESTAdapter<T>` is a `TVirtualInterface`, reference counted: the interface `Build` returns keeps it alive.
  **Never `Free` it.** `Build(lClient)` takes an `IMVCRESTClient` you configured (base URL, bearer token,
  timeouts).
- Return types: an object or `TObjectList<T>` (with `[MVCListOf]`) is created for you and is **yours to free**;
  `string` gives the raw body; `IMVCRESTResponse` gives status, headers and body. A procedure discards the response.
- `[Body]` frees the object you pass by default (`[Body(False)]` keeps it yours). Do not touch the object after
  the call.
- **The adapter does not check the status code.** On a 404 or 500 an object-returning method deserializes the error
  body into a new instance (`MapResult` reads `Content` whatever the status). Where the status matters, return
  `IMVCRESTResponse` and test `Success`.
- Verbs: `httpGET`, `httpPOST`, `httpPUT`, `httpPATCH`, `httpDELETE`, `httpHEAD`, `httpOPTIONS`.
