# DMVCFramework: OpenAPI documentation and the `MVCSwag*` attributes

A wizard project with *API documentation* ticked already registers one of the two document filters, published
only when `.env` has `dmvc.openapi.enabled=true`, plus Swagger UI at `/swagger`:

| Filter | Unit | Notes |
|--------|------|-------|
| `OpenAPIHTTPFilter(Engine, Info, URL)` | `MVCFramework.Filters.OpenAPI` (emitter `MVCFramework.OpenAPI3`) | Native OpenAPI 3 emitter, no external library. Has a source for controllers and one for Minimal API routes |
| `SwaggerHTTPFilter(Engine, Info, URL, JWTDescription, Authentications, ...)` | `MVCFramework.Filters.Swagger` | Built on SwagDoc (`lib/swagdoc`); Swagger 2.0 by default, OpenAPI 3 with `ssvOpenAPI3`. Reads `MVCSwagAuthentication` and builds the docs of `TMVCActiveRecordController` |

Register one of them, not both. `SwaggerHTTPFilter` finds a `JWTAuthenticationBundle` on its own and declares the
bearer scheme; the native emitter declares no security scheme (none in `MVCFramework.OpenAPI3.pas`), so pick
`SwaggerHTTPFilter` when Swagger UI must send a token. Route parameter kinds (`($id:int)`) become `{id}`.

## Describing an action

Without attributes the document still lists every route. The attributes (`MVCFramework.Swagger.Commons`) add
what RTTI cannot know: `samples/swagger_doc` (`MyController1U.pas`, `MyController2U.pas`).

```delphi
uses MVCFramework.Swagger.Commons;

[MVCPath('/people')]
[MVCSwagAuthentication(atJsonWebToken)]                     // whole controller needs a token (SwaggerHTTPFilter only)
TPeopleController = class(TMVCController)
public
  [MVCPath]
  [MVCHTTPMethod([httpGET])]
  [MVCSwagSummary('People', 'List all persons', 'getPeople')]   // tags, description, operationId
  [MVCSwagParam(plQuery, 'per_page', 'Items per page', ptInteger, False, '50')]
  [MVCSwagResponses(200, 'Success', TPerson, True)]           // True: an array of TPerson
  [MVCSwagResponses(500, 'Internal Server Error')]
  function GetPeople: TObjectList<TPerson>;

  [MVCPath]
  [MVCHTTPMethod([httpPOST])]
  [MVCSwagSummary('People', 'Insert Person', 'createPerson')]
  [MVCSwagParam(plBody, 'entity', 'Person object', TPerson)]
  [MVCSwagResponses(201, 'Created')]
  function CreatePerson(const [MVCFromBody] Person: TPerson): IMVCResponse;

  [MVCSwagIgnorePath]                                         // not in the document (also on a class)
  [MVCPath('/internal')]
  [MVCHTTPMethod([httpGET])]
  function Internal: string;
end;
```

- `MVCSwagSummary(Tags, Description, OperationId = '', Deprecated = False)`; tags are comma-separated.
- `MVCSwagParam(Location, Name, Description, Type, Required = True, Default = '', EnumValues = '', JsonSchema = '')`,
  or with a class in place of the type for a body. Locations `plQuery`, `plHeader`, `plPath`, `plFormData`,
  `plBody`; types `ptString`, `ptNumber`, `ptInteger`, `ptBoolean`, `ptArray`, `ptFile`.
- `MVCSwagResponses(Code, Description, JsonSchema = '')` or `(Code, Description, Class, IsArray = False,
  DataEnvelope = False)`; `DataEnvelope = True` when the body is `{"data": ...}`, as `OKResponse(ObjectDict...)`
  renders it.

## Describing a model's properties

On the properties of a class used as body or response:

```delphi
[MVCSwagJSONSchemaField(stInteger, 'code', 'person id', True, False)]   // type, name, description, required, nullable
property Code: Integer read FCode write FCode;
[MVCSwagJSONSchemaField('name', 'person name', True, False, 5, 100)]   // min and max length
property Name: string read FName write FName;
```

Single facets: `MVCSwagFormat('email')`, `MVCSwagMaxLength(100)`, `MVCSwagMinimum(0)`, `MVCSwagMaximum(150)`,
`MVCSwagPattern('^[A-Z]{2}$')`, `MVCSwagExample('"Bruce"')` (a JSON value). They document; they do not validate.
Validation is the job of the validator attributes (`reference/validation.md`).
