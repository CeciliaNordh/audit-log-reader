# Architecture review: audit-log-reader against CLAUDE.md

Date: 2026-12-13

## Scope and status of the codebase

The repo is at milestone 1 (skeleton) of PLAN.md. It has 46 lines of C# in total. Core, Infrastructure and UI contain no .cs files, so most CLAUDE.md principles cannot be broken yet. The review checks project structure, dependencies, and whether PLAN.md agrees with CLAUDE.md. The files were read, but `dotnet build` was not run.

## Where the code matches CLAUDE.md

- **Project layout and dependency direction.** `AuditLog.Core.csproj` has no ProjectReference. `AuditLog.UI.csproj` and `AuditLog.Infrastructure.FileSystem.csproj` reference only Core. `AuditLog.Desktop.csproj` references UI and Infrastructure.FileSystem, making it the composition root. `AuditLog.Core.Tests.csproj` references Core, and `AuditLog.Infrastructure.Tests.csproj` references Core and Infrastructure. This matches the projects table in CLAUDE.md.
- **Target frameworks.** Core and UI target `net10.0`, not `-windows`. Only `AuditLog.Desktop.csproj` sets `UseWPF`.
- **No WPF or browser code in shared projects.** Nothing in Core or UI references WPF.
- **Desktop is wiring only.** `MainWindow.xaml.cs` and `App.xaml.cs` contain no logic.
- **Test packages.** NUnit, NUnit3TestAdapter and Microsoft.NET.Test.Sdk appear only in the test projects, as CLAUDE.md allows.
- **Real logs stay out of git.** `.gitignore` anchors `/logs/` and `/audit/` to the repo root. The repo contains no log files.
- **No network or server code** exists yet, so nothing violates that rule.

## Where the code breaks or conflicts with CLAUDE.md

1. **Unapproved dependency (needs your decision).** `src/AuditLog.UI/AuditLog.UI.csproj` references `Microsoft.AspNetCore.Components.Web` 10.0.16. CLAUDE.md approves only `WebView.Wpf` and says no other dependencies beyond what ships with .NET. implementation.md says the agent removed the template's unapproved extras but kept this one because it is part of Blazor. If it ships with the shared framework, the package reference may be unnecessary. Either way, it needs confirming.
2. **Elevation: CLAUDE.md and PLAN.md disagree (needs your decision).** CLAUDE.md says the app requests elevation at startup through `app.manifest`. PLAN.md makes the manifest Release-only. No manifest exists, and `AuditLog.Desktop.csproj` has no `ApplicationManifest`. This is planned for milestone 6, but the two documents must agree first.
3. **The planned file-source abstraction reads synchronously (fix before milestone 3).** PLAN.md defines `LogFile(string Name, Func<Stream> OpenRead)`. CLAUDE.md requires async, cancellable file reading that takes a `CancellationToken`. `Func<Stream>` breaks both rules. A signature such as `Func<CancellationToken, Task<Stream>>` would fit.
4. **Planned immutability is only partial.** PLAN.md types `AuditEvent.Details` as `IReadOnlyDictionary<string,string>`. That is a read-only view over a dictionary the creator can still mutate. `FrozenDictionary` or `ImmutableDictionary` would be stricter.
5. **Version mismatch to check at first build.** `AuditLog.Desktop.csproj` pins `WebView.Wpf` 10.0.130, while `AuditLog.UI.csproj` pins `Components.Web` 10.0.16. Mismatched Blazor packages can cause runtime problems. This is low risk, but worth verifying.

## Not yet built, so not yet broken

- **Core abstractions and models.** `ILogFileSource`, `AuditEvent`, the parser and the filters are absent. The immutability, pure-function and streaming rules cannot be tested yet.
- **WebView restrictions.** There is no `wwwroot`, no content security policy and no `BlazorWebView`. CLAUDE.md forbids remote content in the WebView, so milestone 6 must enforce this.

## Smaller points

`App.xaml.cs` imports `System.Configuration` and `System.Data`, and `MainWindow.xaml.cs` has several unused template usings. This breaks no principle, but it is clutter.

## Decisions needed and next steps

- Confirm whether `Microsoft.AspNetCore.Components.Web` is acceptable, or whether it ships with the framework and can go.
- Say whether elevation should be Release-only (PLAN.md) or unconditional (CLAUDE.md).
- Change the `Func<Stream>` signature in PLAN.md before milestone 3.
