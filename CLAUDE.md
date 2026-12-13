# CLAUDE.md

## What this project does and what problem it solves

A local Windows app (Blazor Hybrid) for reading, sorting and filtering audit logs stored as JSONL files (one JSON object per line). The user selects a folder of log files and gets a searchable, filterable table of all events across the files.

It solves the problem of reviewing large volumes of audit log entries without opening raw files by hand and without sending sensitive data to a third-party service.

The app runs entirely on the user's own computer. There is no server and no network use, and no log data ever leaves the computer.

**Phased scope:**

- **Phase 1 (committed scope):** the local Windows app described above.
- **Phase 2 (optional, later):** a browser version deployed as static files to GitHub Pages, reusing the same core and UI. Work on it starts only after phase 1 is done and tested.

Optional, stretch goal: different JSONL files may use different field names and structures for the same kind of event. A mapping layer lets the user map each source structure to a common internal schema, so that events from different sources can be compared and viewed side by side in one table. This feature is optional and must not block the core features.

## Access to the log files

- The folder that holds the audit logs is admin protected: only an administrator can open the files.
- The app must never try to bypass, weaken or change these permissions (no changing ACLs, no copying files to a less protected place on the user's behalf, no storing credentials).
- The desktop app requests elevation at startup through `app.manifest` (`requireAdministrator`) and reads the protected folder directly.
- A browser cannot raise its own privileges, so the future web version (phase 2) only reads files the user picks in the browser, for example copies the user made themselves. The app never makes those copies.
- Never write log data to disk (temp files, caches, exports) without asking first.
- Because the app runs elevated, the WebView must never load remote content. Use local assets only.

## Chosen stack and why

- **C# / .NET 10 (current LTS)**: the language and tooling the project owner knows well.
- **Blazor Hybrid with a WPF host (`BlazorWebView`)**: lets us write the UI as Razor components in C#, run with administrator rights, and needs no server.
- **System.Text.Json**: built into .NET; reads JSONL line by line (streaming).
- **NUnit**: unit tests for the parser, filters, sorting, mapping and file reading (packages: `NUnit`, `NUnit3TestAdapter`, `Microsoft.NET.Test.Sdk`; test projects only). The project owner knows NUnit better than xUnit. NUnit shares one test-class instance across its tests, so set up state in `[SetUp]`, not in shared fields.
- **Approved dependencies:**
  - `Microsoft.AspNetCore.Components.WebView.Wpf` in `AuditLog.Desktop` (from Microsoft, required to host Blazor in WPF).
  - `Microsoft.AspNetCore.Components.Web` in `AuditLog.UI` (from Microsoft, the Blazor component library). It must stay a package reference, not `<FrameworkReference Include="Microsoft.AspNetCore.App" />`, because Blazor WebAssembly (phase 2) can't use that framework reference.

  No other external runtime dependencies beyond what ships with .NET.
- **Phase 2 only:** Blazor WebAssembly as the host for the browser version.

## Architecture principles

**Projects** (laid out so phase 2 only adds a new host and a new file source):

| Project | Contents | Depends on |
|---|---|---|
| `AuditLog.Core` | Models, parsing, filtering, sorting, mapping. Defines the file source abstraction (for example `ILogFileSource`, yielding a file name and a `Stream`). No I/O. | nothing |
| `AuditLog.UI` | Razor Class Library with all pages and components. No WPF or browser APIs. | Core |
| `AuditLog.Infrastructure.FileSystem` | `ILogFileSource` over a local folder (`System.IO`). | Core |
| `AuditLog.Desktop` | WPF host: `app.manifest`, `BlazorWebView`, DI wiring. No logic. | UI, Infrastructure.FileSystem |
| `AuditLog.Core.Tests` | NUnit tests. | Core |
| `AuditLog.Infrastructure.Tests` | NUnit tests for file reading, against temp folders and `tests/TestData/logs/`. | Core, Infrastructure.FileSystem |
| *(phase 2)* `AuditLog.Infrastructure.Browser`, `AuditLog.Web` | Browser file picker source and Blazor WebAssembly host. | Core, UI |

- **The core is plain C#**: `AuditLog.Core` has no dependency on Blazor, WPF or browser APIs. It must be testable without any UI.
- **All I/O happens in one layer**: reading log files happens only in `AuditLog.Infrastructure.*` projects, behind the abstraction defined in Core, and nowhere else.
- **UI is host-agnostic**: components get the file source through dependency injection and never know which host they run in. The folder picker is the only host-specific piece of UI; it sits behind a small interface each host implements.
- **Shared projects stay cross-platform**: `AuditLog.Core` and `AuditLog.UI` target `net10.0`, never `net10.0-windows`.
- **Streaming reads**: JSONL files are read line by line. Do not load a whole file into memory unless there is a clear reason.
- **File reading is async and cancellable**: the file source and parser use `IAsyncEnumerable` and async reads, and take a `CancellationToken`. Never read synchronously (Blazor WebAssembly does not support it).
- **Files may be in use**: open log files with `FileShare.ReadWrite`. A half-written last line counts as a bad line.
- **No dangling `JsonElement`s**: never keep a `JsonElement` after its `JsonDocument` is disposed. Copy the values out or call `Clone()`.
- **Input limits are explicit**: all input limits (line length, event count, detail keys, JSON depth) are defined in one place in `AuditLog.Core` and covered by tests. No unbounded reads and no limits hard-coded elsewhere.
- **Bad lines are skipped and reported**: a malformed line must never stop the import. Count it, keep its line number and the error, and show these to the user.
- **Models are immutable** (`record` types or readonly structs).
- **No global mutable state** and no static mutable fields.
- **Each function does one thing**. Parsing, mapping, filtering and sorting are separate steps.
- **UI components contain no business logic**. They call the core.
- **Filtering, sorting and mapping are pure functions** over sequences of log events, so they are easy to test.
- **The mapping layer is optional and separate**. The app must work fully with a single native schema when mapping is not used. Mappings are declarative data (for example, field-to-field definitions), not code executed from user input.

## Things the agent must NOT do

- Do not replace JSONL with another format without asking first.
- Do not add external dependencies without asking first (the approved packages above are the only exceptions).
- Do not add a server, database, API endpoint or any network calls.
- Never send log data to any service, not even for analytics or telemetry.
- Do not store log data in localStorage, IndexedDB, files on disk or similar without asking first. (Mapping definitions are not log data and may be saved.)
- Do not use real audit logs in tests or commit them to the repo. Tests use synthetic data only.
- Do not put WPF-specific or browser-specific code in `AuditLog.Core` or `AuditLog.UI`.
- Do not change tests to make them pass. If a test looks wrong, ask first.
- Do not commit or push unless the user asks for it.
- Do not rewrite the whole project when a small change is enough.
- Do not start phase 2 (web version) work before phase 1 is done and tested, unless the user explicitly asks for it.
- Do not build the optional mapping feature before the core import, filter and table work is done and tested, unless the user explicitly asks for it.
