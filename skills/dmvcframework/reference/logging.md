# DMVCFramework: Logging (LoggerPro)

The framework logs through LoggerPro (`lib/loggerpro` in the framework repository). `LogI`, `LogW`, `LogE`,
`LogD`, `LogF` (`MVCFramework.Logger`) write to the **default logger**. A wizard project installs it in
`ConfigLogger` in `BootConfigU.pas`: that procedure is where sinks are added or tuned.

## The builder

`LoggerProBuilder` (`LoggerPro.Builder`) is fluent: each `WriteTo...` adds one sink (appender), its `With...`
calls configure it, `.Done` returns to the builder. `Build` produces the `ILogWriter`.

```delphi
uses LoggerPro, LoggerPro.Builder, MVCFramework.Logger, MVCFramework.Logger.ColorConsoleRenderer;

lBuilder := LoggerProBuilder
  .WithDefaultMinimumLevel(TLogType.Debug)        // per sink: .WithMinimumLevel(...)
  .WriteToConsole
    .WithUTF8Output
    .WithRenderer(TMVCColorConsoleRenderer.Create)
    .Done
  .WriteToFile
    .WithLogsFolder(dotEnv.Env('logger.file.folder', 'logs'))
    .WithFileBaseName(dotEnv.Env('logger.file.basename', 'MyServer'))
    .WithMaxFileSizeInKB(dotEnv.Env('logger.file.max_kb', 10000))
    .WithMaxBackupFiles(dotEnv.Env('logger.file.max_backups', 5))
    .WithEncoding(TEncoding.UTF8)                 // the default is the ANSI code page
    .Done
  .WriteToFilteredAppender(TMyDBAppender.Create)  // any ILogAppender, behind a predicate (*)
    .WithFilter(
      function(ALogItem: TLogItem): Boolean
      begin
        Result := ALogItem.LogType >= TLogType.Warning;
      end)
    .Done;
SetDefaultLogger(lBuilder.Build);

// (*) an appender of yours: TMyDBAppender = class(TLoggerProAppenderBase), unit LoggerPro
```

Other sinks on the builder: `WriteToJSONLFile` (one JSON object per line, for log shippers), `WriteToHTMLFile`,
`WriteToOutputDebugString`, `WriteToWindowsEventLog`, `WriteToUDPSyslog`, `WriteToFireDAC` (rows through a
stored procedure: `WithConnectionDefName`, `WithStoredProcName`), `WriteToCallback`, `WriteToAppender(an
ILogAppender of yours)`. `LoggerPro.Builder` links the appender units itself; add one to your `uses` only when
your code names a type from it. Read the configurator interface in `LoggerPro.Builder.pas` before writing a
`With...` you have not seen in a wizard project.

The wizard's JSON logging profile builds the same thing from a file:
`TLoggerProConfig.BuilderFromJSONFile(lConfigFile)` (`LoggerPro.Config`), the path from `logger.config.file` in `.env`.

## Rules

- **Install once, early.** `SetDefaultLogger` is ignored when a default logger already exists, and any `LogX` call
  creates a default one. So `Boot` configures dotEnv (without `.UseLogger`) and the logger before the first log
  line, and `ConfigLogger` calls `SetDefaultLogger` exactly once.
- **Values from `.env`**, as the wizard does (`logger.file.folder`, …): a deployment changes the folder or the
  sizes without a rebuild.
- **No secrets in a log line**: no passwords, tokens or full `Authorization` headers.
- An ISAPI or Apache module must call `ReleaseGlobalLogger` before it is unloaded (see the comment on it in
  `MVCFramework.Logger`).
- ExeWatch is a LoggerPro appender too: see the `exewatch-delphi` skill.
