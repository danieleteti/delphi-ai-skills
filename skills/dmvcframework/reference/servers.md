# DMVCFramework — Hosting the engine

**For a new project the default is Indy Direct.** Use it unless the deployment target forces something else.

**Never rewrite the host of an existing project.** Read its `.dpr` and work with whatever host it already
has — a WebBroker project (ISAPI, Apache) is a deliberate deployment choice, not a defect. Everything above
the host is identical anyway.

| Host | Use it when |
|------|-------------|
| **Indy Direct** — `TMVCServerFactory.CreateIndyDirect` | **The default for a new project.** Self-contained console/service executable. No WebModule, no WebBroker. |
| HTTP.sys — `CreateHttpSys` | You need the Windows kernel-mode HTTP stack (port sharing with IIS, kernel TLS). Requires admin rights or a `netsh http add urlacl` reservation. |
| WebBroker — `CreateWebBroker` / `TMVCEngine.CreateForWebBroker` | You deploy **inside** a WebBroker host: ISAPI DLL (IIS), Apache module, or an existing WebBroker app. Fully supported — just not the default for a new standalone server. |

The engine and the controllers are identical in all three — only the host differs. Keep the engine
configuration in one shared `ConfigureEngine(AEngine: TMVCEngine)` and let the `.dpr` pick the host.

---

## Indy Direct — the default

```delphi
uses
  MVCFramework,
  MVCFramework.Server.Intf,      // IMVCServer
  MVCFramework.Server.Factory,   // TMVCServerFactory
  MVCFramework.Signal;           // WaitForTerminationSignal
                                 // (EnterInShutdownState / IsShuttingDown live in MVCFramework)

procedure RunServer(APort: Integer);
var
  lEngine: TMVCEngine;
  lServer: IMVCServer;
begin
  lEngine := TMVCEngine.Create(
    procedure(Config: TMVCConfig)
    begin
      Config[TMVCConfigKey.DefaultContentType] := TMVCMediaType.APPLICATION_JSON;
    end);
  try
    ConfigureEngine(lEngine);   // controllers + filters — shared with every host
    lServer := TMVCServerFactory.CreateIndyDirect(lEngine);
    lServer.RunAndWait(APort);  // Listen + wait for the termination signal + Stop
  finally
    lEngine.Free;
  end;
end;
```

`RunAndWait` is the short form. Spell it out when something must happen between start and stop:

```delphi
lServer := TMVCServerFactory.CreateIndyDirect(lEngine);
lServer.Listen(8080);
WaitForTerminationSignal;
EnterInShutdownState;
lServer.Stop;
```

`IMVCServer` also exposes `IsRunning`, and HTTPS through its own certificate properties and an
`HTTPSConfigurator` (see *HTTPS* below). Configure TLS through the configurator, not by creating an IOHandler on
the Indy component somewhere else in the code.

**For a new standalone server: no WebModule, no `.dfm`, no `Web.HTTPApp`.** Introducing a `TWebModule` there
means you have taken a wrong turn.

This says nothing about an **existing** WebBroker project — see below.

---

## HTTP.sys

```delphi
lServer := TMVCServerFactory.CreateHttpSys(lEngine);
lServer.Listen(8080, 'localhost');
```

Needs admin rights, or a URL reservation made once:

```
netsh http add urlacl url=http://+:8080/ user=DOMAIN\myuser
```

---

## HTTPS on Indy Direct (TaurusTLS)

The framework's TLS stack for Indy is **TaurusTLS**, an external library: it is not shipped with
DelphiMVCFramework. Get it from https://github.com/TaurusTLS-Developers/TaurusTLS (or GetIt), add its `Source`
folder to the search path, and put the OpenSSL **3.x** DLLs (libcrypto and libssl, for the platform you build)
next to the executable or in the `PATH`. TaurusTLS 1.1 dropped OpenSSL 1.1.1.

The wizard writes this when you pick HTTPS; by hand it is the same four lines plus the unit:

```delphi
uses MVCFramework.Server.HTTPS.TaurusTLS;   // only in projects that serve HTTPS

lServer := TMVCServerFactory.CreateIndyDirect(lEngine);
lServer.HTTPSConfigurator := TaurusTLSIndyConfigurator();
lServer.UseHTTPS := True;
lServer.CertFile := dotEnv.Env('https.cert.cacert', 'certificates\localhost.crt');
lServer.KeyFile := dotEnv.Env('https.cert.privkey', 'certificates\localhost.key');
lServer.CertPassword := dotEnv.Env('https.cert.password', '');
lServer.RunAndWait(APort);
```

`TaurusTLSIndyConfigurator` loads OpenSSL (it raises at startup when the DLLs are missing), builds a
`TTaurusTLSServerIOHandler` from `CertFile`/`KeyFile`/`RootCertFile`/`CertPassword` and installs it on the Indy
server. `TaurusTLSWebBrokerConfigurator` does the same for a server from `CreateWebBroker`. On HTTP.sys the
certificate is bound with `netsh http add sslcert` and `UseHTTPS` only changes the URL prefix.

**A TLS policy of your own** (TLS 1.3 only, a custom cipher list): use the configurator by default; when you need
other settings, write your own `TMVCHTTPSConfigurator` and assign it to `HTTPSConfigurator`. It receives the
`IMVCServer`, so it reads the same certificate properties. With TaurusTLS 1.1 it must load OpenSSL itself:

```delphi
uses System.SysUtils, TaurusTLS, TaurusTLSLoader, MVCFramework.Server.Intf, MVCFramework.Server.Indy;

function Tls13IndyConfigurator: TMVCHTTPSConfigurator;
begin
  Result :=
    procedure(AServer: IMVCServer)
    var
      lIndy: TMVCIndyServer;
      lHandler: TTaurusTLSServerIOHandler;
    begin
      if not GetOpenSSLLoader.Load then
        raise Exception.Create('Cannot load OpenSSL 3.x (libcrypto/libssl)');
      lIndy := AServer as TMVCIndyServer;
      lHandler := TTaurusTLSServerIOHandler.Create(lIndy.HTTPServer);   // owned by the Indy server
      lHandler.SSLOptions.Mode := sslmServer;
      lHandler.SSLOptions.MinTLSVersion := TLSv1_3;
      lHandler.DefaultCert.PublicKey := AServer.CertFile;
      lHandler.DefaultCert.PrivateKey := AServer.KeyFile;
      lIndy.HTTPServer.IOHandler := lHandler;
    end;
end;

// lServer.HTTPSConfigurator := Tls13IndyConfigurator();   // in place of TaurusTLSIndyConfigurator()
```

The server calls the configurator when it starts listening with `UseHTTPS = True` (it raises if `CertFile` or
`KeyFile` is empty, or no configurator is assigned) and then negotiates TLS on whatever port it listens on. A self-signed certificate for development: `tools/certificatesgenerator` in the
framework repository.

---

## WebBroker — for ISAPI, Apache, and existing WebBroker apps

A WebBroker project is **not a mistake to be corrected**. ISAPI (behind IIS) and Apache modules are real
deployment requirements, and an older app may simply predate Indy Direct.

**If the project you are working in is WebBroker-hosted, keep it.** Add controllers and configure the engine
exactly as you would anywhere else — everything above the host (controllers, actions, routing, `IMVCResponse`,
ActiveRecord, validation, DI, filters, JWT, serialization) is **identical**. Do not migrate it, and do not
suggest migrating it unless the user asks.

The engine is built **per WebModule**, hence the configuration callback:

```delphi
// class function CreateWebBroker(AConfigAction: TProc<TMVCConfig>;
//                                AEngineConfig: TMVCEngineConfigProc = nil): IMVCServer;
// The FIRST callback sets TMVCConfig values; the engine callback is the SECOND one.
lServer := TMVCServerFactory.CreateWebBroker(
  procedure(Config: TMVCConfig)
  begin
    Config[TMVCConfigKey.DefaultContentType] := TMVCMediaType.APPLICATION_JSON;
  end,
  procedure(AEngine: TMVCEngine)
  begin
    ConfigureEngine(AEngine);
  end);
```

The classic form, when you own the `TWebModule`:

```delphi
procedure TMyWebModule.WebModuleCreate(Sender: TObject);
begin
  FEngine := TMVCEngine.CreateForWebBroker(Self,
    procedure(Config: TMVCConfig)
    begin
      Config[TMVCConfigKey.DefaultContentType] := TMVCMediaType.APPLICATION_JSON;
    end);
  ConfigureEngine(FEngine);
end;
```

`CreateForWebBroker` is the speaking constructor — it makes the host explicit at the call site.

The DMVCFramework repository carries a sample per host under `samples/` — one shared `ConfigureEngine`,
several hosts (Indy Direct, HTTP.sys, WebBroker standalone, WebBroker behind `IMVCServer`, ISAPI, Apache).

---

## Database Connection (FireDAC)

**File: `FDConnectionConfigU.pas`**

```delphi
unit FDConnectionConfigU;

interface

const
  CON_DEF_NAME = 'MyAppConn';

procedure SetupDatabaseConnection(AIsPooled: Boolean = True);

implementation

uses System.Classes, FireDAC.Comp.Client;

procedure SetupDatabaseConnection(AIsPooled: Boolean);
var
  LParams: TStringList;
begin
  LParams := TStringList.Create;
  try
    // PostgreSQL — swap DriverID for MySQL / FB / IB / MSSQL / SQLite
    LParams.Add('DriverID=PG');
    LParams.Add('Database=myapp');
    LParams.Add('Server=localhost');
    LParams.Add('User_Name=myuser');
    LParams.Add('Password=mypassword');
    LParams.Add('CharacterSet=UTF8');
    if AIsPooled then
    begin
      LParams.Add('Pooled=True');
      LParams.Add('POOL_MaximumItems=50');
    end;
    FDManager.AddConnectionDef(CON_DEF_NAME, 'PG', LParams);
  finally
    LParams.Free;
  end;
end;

end.
```

Supported FireDAC DriverIDs: `PG` (PostgreSQL), `MySQL`, `FB` (Firebird), `IB` (Interbase), `MSSQL`, `SQLite`.

Call `SetupDatabaseConnection` once at startup, before the engine registers `ActiveRecordHTTPFilter` (`TMVCActiveRecordMiddleware` in projects from a 3.4 wizard).

---
