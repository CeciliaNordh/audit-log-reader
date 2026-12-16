# Code Review: audit-log-reader

Reviewed: branch history up to commit `5ba4359` ("Milestone 1: solution skeleton on .NET 10").
Scope: all `.cs`, `.xaml`, `.razor` and `.csproj` files outside `bin/` and `obj/`.

## Summary

The repository is a solution skeleton. It has three C# files, all template boilerplate, and no application logic. The usual code-quality checks cannot be applied yet:

- No method does more than one thing, because the only methods are empty constructors.
- Naming is only the default template naming.
- No external calls exist, so there is no error handling to review.

The most severe problems are therefore structural and configuration issues. They are ranked below by severity.

## Five most severe problems

### 1. The core layer is missing

- **Where:** `src/AuditLog.Core/` (contains only `AuditLog.Core.csproj`); `tests/AuditLog.Core.Tests/` and `tests/AuditLog.Infrastructure.Tests/` (contain only `.csproj` files); `tests/TestData/` does not exist.
- **Problem:** `CLAUDE.md` defines models, the JSONL parser, filtering, sorting, mapping and the `ILogFileSource` abstraction as the core of the app. None of them exist. The app cannot read a log line, and no tests run.
- **Fix:** Add the first Core types: an immutable `record` for a log event, and a streaming JSONL parser that returns `IAsyncEnumerable` with a `CancellationToken`. Skipped lines should be counted and recorded with line number and error. Add NUnit tests with synthetic data, and put shared test state in `[SetUp]`.

### 2. The desktop host has no elevation manifest

- **Where:** `src/AuditLog.Desktop/AuditLog.Desktop.csproj`. No `app.manifest` file exists anywhere in the repository.
- **Problem:** `CLAUDE.md` requires `app.manifest` with `requireAdministrator` so the app can read the admin-protected log folder. Without it, the app runs unelevated and fails on that folder, and the user gets no clear error.
- **Fix:** Add `app.manifest` with `requestedExecutionLevel level="requireAdministrator"` and reference it from the csproj with `<ApplicationManifest>app.manifest</ApplicationManifest>`.

### 3. The UI is not wired to the host

- **Where:** `src/AuditLog.Desktop/MainWindow.xaml` (empty `<Grid>`), `src/AuditLog.Desktop/App.xaml.cs` (no dependency injection), `src/AuditLog.UI/` (only `_Imports.razor`, no components).
- **Problem:** No `BlazorWebView` is present, so the window is blank. No DI registrations exist, so the architecture rule that UI components receive the file source through DI cannot be met yet.
- **Fix:** Add a `BlazorWebView` to `MainWindow.xaml` with a root component in `AuditLog.UI`. Register services in `App.xaml.cs` or a `ServiceCollection` in the host.

### 4. The Core test project depends on the file-system infrastructure

- **Where:** `tests/AuditLog.Core.Tests/AuditLog.Core.Tests.csproj` contains `<ProjectReference>` to `AuditLog.Infrastructure.FileSystem`.
- **Problem:** `CLAUDE.md` lists the Core tests as depending only on `AuditLog.Core`. This reference lets core tests use file I/O, which undermines the rule that Core is pure and testable without I/O.
- **Fix:** Remove the `AuditLog.Infrastructure.FileSystem` reference from the Core test project. Do this now, before tests are written against it.

### 5. Template leftovers obscure intent

- **Where:**
  - `src/AuditLog.Desktop/App.xaml.cs`: unused `using System.Configuration;` and `using System.Data;`; a generic doc comment.
  - `src/AuditLog.Desktop/MainWindow.xaml.cs`: about nine unused `using` directives; a generic doc comment.
  - `src/AuditLog.Desktop/MainWindow.xaml`: `Title="MainWindow"`, placeholder window size.
  - `src/AuditLog.Desktop/App.xaml`: empty resources block.
- **Problem:** These do not break the build, but they hide the real code and make the first real changes harder to review.
- **Fix:** Remove unused usings and empty template blocks. Replace the default title with the app name. Remove the generic comments or replace them with comments that describe the class.

## Notes

- The Core, UI and Infrastructure projects target `net10.0`, matching the cross-platform rule. `AuditLog.Desktop` targets `net10.0-windows`, as expected.
- `AuditLog.UI` references `Microsoft.AspNetCore.Components.Web` and `SupportedPlatform browser`. This is in line with the phase 2 plan. It does not block phase 1.
- No build output (`bin/`, `obj/`) is tracked in git.
- The `Claude outputs/` folder is untracked and was not reviewed here.

## Suggested order

1. Fix item 4 (test project reference) and item 5 (template cleanup). Both are small.
2. Add item 2 (`app.manifest`).
3. Add the first Core types and tests (item 1).
4. Wire the BlazorWebView and DI (item 3).
