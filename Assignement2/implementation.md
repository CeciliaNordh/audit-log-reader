# Implementation log

This file records how the audit log reader is built, step by step. It is updated as the work moves through each step.

## Assignment deliverables

> Sections marked **(owner)** are the project owner's own judgment. Notes there are only reminders of what happened, for the owner to use, change or remove.

### What did the agent identify?
- **Step 1:** A browser app can't read the admin-protected log folder, because browsers don't run with admin rights under UAC. The agent proposed a local Blazor Hybrid app instead, with an optional web version later.
- **Step 1:** The plan said ".NET 8 (or the latest LTS)", but .NET 8 support ended in November 2026, so the agent moved the plan to .NET 10.
- **Step 1:** The agent found 12 technical-debt risks in the plan (details under Step 1 below). Seven of them became lasting rules in `CLAUDE.md`; the rest were left for the implementation plan.
- **Step 1:** The `logs/` and `audit/` ignore rules match at any depth, so they could silently hide test fixture folders with those names.
- **Milestone 1:** The machine lacked the .NET 10 SDK, and VS 2022 17.13 can't target .NET 10. The agent checked before creating any project files.
- **Milestone 1:** By default NuGet picked a .NET 11 version of the BlazorWebView package, and the NUnit template added two packages that hadn't been approved (`coverlet.collector`, `NUnit.Analyzers`). The agent pinned the first to .NET 10 and removed the other two.

### What did the agent want to do that you stopped, and why? (owner)
- Notes from step 1:
  - After the technical-debt review, the agent planned to write every finding into `CLAUDE.md`. The owner stopped this: "I don't want to implement anything yet. I just wanted a review." Only the short, lasting rules were added later.
  - When the rules were added, the owner limited the change to those rules only ("Nothing more").

### What did it miss? (owner)
- Notes from step 3: the first plan draft left out several findings from the agent's own step 1 review (see Step 3 below). The owner caught this by asking.
- Notes from milestone 1: the agent kept `Microsoft.AspNetCore.Components.Web` from the template without asking, even though `CLAUDE.md` approved only one package. The owner's review caught it, and the owner then approved the package (see Milestone 1 below).
- Notes from the owner's security review: the plan had no input validation for the folder path or for symlinks and junctions, and no limits on line length or event count. The agent's own technical-debt review in step 1 hadn't raised these. See "Security review of the plan" under Milestone 1.

### Is the project runnable after the implementation? (owner)
- *Not yet applicable: no code exists until step 4. Answer this after step 5.*

## Process

| # | Step | Who | Status |
|---|---|---|---|
| 1 | Analyze | Project owner + agent | Done |
| 2 | Plan for implementation | Agent, from the project owner's direction | Done |
| 3 | Review the plan and iterate | Project owner | Done |
| 4 | Confirm the plan and implement | Project owner confirms, agent implements | In progress: milestone 1 of 6 done |
| 5 | Verify that behaviour has not changed after every step, and run the unit tests | Agent, checked by the project owner | In progress: checked after milestone 1 |

---

## Step 1: Analyze

**Date:** 2026-12-13

### Starting point
- The repo contained only `README.md`, `.gitattributes` and `CLAUDE.md`.
- The original plan was a Blazor WebAssembly app on GitHub Pages that reads JSONL audit logs in the browser.

### New constraint found
- The audit log folder is admin protected: only an administrator can open the files.
- A browser can't raise its own privileges. Under Windows UAC, even an administrator's browser runs without admin rights. So a browser-only app can't read the protected folder directly.

### Options considered
1. Keep the web app, and have the user copy the logs to a readable folder first. Rejected: it creates copies of sensitive logs in a less protected place.
2. Build a local Windows app (Blazor Hybrid) that asks for admin rights when it starts.
3. Build both: a local app and a web app sharing the same core.

### Decision
Option 3, split into phases so the course scope stays manageable:
- **Phase 1 (committed scope):** a local Windows app built with Blazor Hybrid (WPF + `BlazorWebView`) on .NET 10 LTS. It asks for admin rights at startup through `app.manifest`.
- **Phase 2 (optional, later):** a Blazor WebAssembly version on GitHub Pages that reads files the user picks in the browser.
- The mapping layer stays an optional stretch goal.

### Architecture agreed
- Projects: `AuditLog.Core`, `AuditLog.UI` (Razor Class Library), `AuditLog.Infrastructure.FileSystem`, `AuditLog.Desktop` (WPF host) and `AuditLog.Core.Tests`. Phase 2 adds `AuditLog.Infrastructure.Browser` and `AuditLog.Web`.
- File reading is behind an abstraction defined in Core, so phase 2 only adds a new host project and a new file source.
- One approved dependency: `Microsoft.AspNetCore.Components.WebView.Wpf`.

### Technical-debt review
I reviewed the plan in `CLAUDE.md` for parts that could cause technical debt later.

The plan is reasonable and doable. The risks come from decisions that aren't made yet, not from the main design choices.

**Lasting rules added to `CLAUDE.md`:**
- `Core` and `UI` target `net10.0`, never `net10.0-windows`.
- File reading is async and can be cancelled (`IAsyncEnumerable`, `CancellationToken`).
- Log files are opened with `FileShare.ReadWrite`, and a half-written last line counts as a bad line.
- No `JsonElement` is kept after its `JsonDocument` is disposed.
- The app runs elevated, so the WebView never loads remote content.
- Tests use synthetic data only, and real logs are never committed.
- Mapping definitions are not log data and may be saved.

**Deferred to step 2 (the plan):**
- The flow from parsing, through a default mapping, to `AuditEvent`, and which fields `AuditEvent` has.
- Timestamp handling (`DateTimeOffset?`, UTC vs local time, timestamps that can't be parsed).
- Scale target, using `<Virtualize>` for the table, and capping the error list.
- Using the elevation manifest only in Release builds, and a folder picker instead of drag-and-drop.
- A scoped UI state service, and an immutable `FilterCriteria` record in Core.
- An `AuditLog.Infrastructure.Tests` project.
- Note: phase 2 may be slow for large files, because WebAssembly runs on a single thread.

### Repo housekeeping
- Added `.gitignore` for Visual Studio and .NET build output, test results and OS files.
- `logs/` and `audit/` are ignored so real audit data is never committed. These rules match at any depth, so test fixture folders must not use those names.

---

## Step 2: Plan for implementation

**Date:** 2026-12-13

The full plan is in [`PLAN.md`](PLAN.md). Main points:
- **Input:** the owner provided a sample (anonymized) JSONL line. Fields are nested (`event.category`, `event.id`, `event.name`), and `details` is a free-form object.
- **Mapping built in from the start:** every line goes line → `JsonDocument` → `MappingDefinition` (dot paths, pure data) → canonical `AuditEvent`. Phase 1 uses one built-in default mapping. The mapping stretch goal then only needs mapping definitions loaded from files; parser, filters, sort and UI stay as they are.
- **Solution:** `src/` has Core, UI (Razor Class Library), Infrastructure.FileSystem and Desktop (WPF host). `tests/` has Core.Tests, Infrastructure.Tests and synthetic data in `tests/TestData/logs/`.
- **Test framework:** NUnit instead of xUnit, at the owner's request. Nothing this project needs is lost. The difference to watch: NUnit shares one test-class instance across its tests.
- **Six milestones**, each ending with build and tests green and an update to this file.
- A table in `PLAN.md` links each of the 12 technical-debt findings from step 1 to where the plan covers it.

## Step 3: Review and iterate

**Date:** 2026-12-13

**Owner's review of the first draft:**
- Confirmed that `machindeName: ""machine name"` in the sample was an anonymizing typo for `"machineName"`.
- Clarified that `target` can be any value but is always a string.
- Asked that `tests/TestData/logs/` be allowed in the repo, which means fixing the `.gitignore` rules.
- Asked whether the technical-debt findings from step 1 had been kept in mind.

**What the agent changed in response:**
- `.gitignore` rules will be anchored to the repo root (`/logs/`, `/audit/`).
- The agent admitted that the first draft left out these points from the review, and added them:
  - a scale target (assumed about 500,000 events, to be confirmed)
  - storing at most 200 characters of each bad line
  - a test for very long lines
  - stating outright that there is no drag-and-drop
  - the browser's 500 KB default file-size limit for phase 2
  - fixing the `.gitignore` rule instead of working around it
- Added a table linking each of the 12 findings to the plan.

**Decision:** the owner approved the plan and chose to do **milestone 1 only** in this session. The plan was saved as `PLAN.md` so work can continue later.

## Step 4: Confirm and implement

### Milestone 1: Skeleton (2026-12-13)

**Blocker found before starting:** the machine had only the .NET 8 and .NET 9 SDKs, both out of support since 10 November 2026. Visual Studio 2022 (17.13) can't target .NET 10, which needs Visual Studio 2026.
- The owner installed the .NET 10 SDK (10.0.405) with winget.
- From milestone 2 the owner works in VS Code with C# Dev Kit.
- The agent creates and builds everything with the `dotnet` command line, so the editor doesn't matter.

**What was done:**
- `global.json` pins the repo to SDK 10.0.x (`10.0.100`, roll forward to the latest feature band). This is an addition to the plan, so the right SDK is used whichever editor or terminal runs the build.
- `AuditLog.slnx` with solution folders `src` and `tests`.
- Projects:
  - `src/AuditLog.Core` (`net10.0`)
  - `src/AuditLog.UI` (Razor Class Library, `net10.0`)
  - `src/AuditLog.Infrastructure.FileSystem` (`net10.0`)
  - `src/AuditLog.Desktop` (WPF, `net10.0-windows`, Razor SDK)
  - `tests/AuditLog.Core.Tests` and `tests/AuditLog.Infrastructure.Tests` (NUnit)
- References: UI → Core; Infrastructure.FileSystem → Core; Desktop → UI + Infrastructure.FileSystem; Core.Tests → Core; Infrastructure.Tests → Core + Infrastructure.FileSystem.
- Packages:
  - `Microsoft.AspNetCore.Components.WebView.Wpf` **10.0.130**. NuGet picked 11.0.20 by default, which is the .NET 11 line. The agent pinned it to the latest .NET 10 version to match the LTS target.
  - `Microsoft.AspNetCore.Components.Web` 10.0.16 in UI, from the Razor Class Library template. It's part of Blazor itself.
  - `NUnit` 4.3.2, `NUnit3TestAdapter` 5.0.0, `Microsoft.NET.Test.Sdk` 17.14.0 in the test projects.
- The template's extras weren't approved, so the agent **removed** them: `coverlet.collector` and `NUnit.Analyzers` from the NUnit template, and the template's sample files (`Class1.cs`, `Component1.razor`, `ExampleJsInterop`, sample `wwwroot` files, `UnitTest1.cs`).
- `CLAUDE.md`: switched xUnit to NUnit, with a note on `[SetUp]`, and added `AuditLog.Infrastructure.Tests` to the projects table.
- `.gitignore`: `logs/` and `audit/` changed to `/logs/` and `/audit/`, so `tests/TestData/logs/` can be committed.

**Left for later milestones:**
- The release-only admin manifest, the `BlazorWebView` setup in `MainWindow`, and the CSP page all come in milestone 6. `MainWindow` is still the empty WPF template window.
- `tests/TestData/logs/` gets its first synthetic file in milestone 2.

**Review finding after milestone 1 (2026-12-13):**
- **Finding:** the owner's review flagged that `AuditLog.UI` references `Microsoft.AspNetCore.Components.Web` 10.0.16. `CLAUDE.md` approved only `WebView.Wpf`. The agent had kept the package without asking, on the grounds that "it's part of Blazor".
- **Agent's analysis:**
  - The package is needed. Without it, `AuditLog.UI` can't compile Razor components.
  - Replacing it with `<FrameworkReference Include="Microsoft.AspNetCore.App" />` would stop `AuditLog.UI` from being reused in Blazor WebAssembly (phase 2).
  - It's already pulled in through the approved `WebView.Wpf` package (`WebView.Wpf` → `Components.WebView` → `Components.Web`), so it adds no new code.
- **Owner's decision:** approved. `CLAUDE.md` now lists it as an approved dependency, with a note that it must stay a package reference.

**Security review of the plan by the owner (2026-12-13):**

| Finding | Agent's assessment | Decision (owner approved) |
|---|---|---|
| `FileSystemLogFileSource(folderPath)` doesn't validate its path: null or empty, relative paths, existence, symlinks and junctions | Valid. The folder picker normally gives a valid path, but the class is public and tested on its own. Links matter more than usual because the app runs as admin: a link could point anywhere on the machine. | Path checks (null, empty and whitespace; `Path.GetFullPath`; existence). `.jsonl` entries that are links (`ReparsePoint`) are skipped and reported, never followed, and a linked root folder is rejected. Only the top level is read, so there are no loops. Tests added to milestone 5. |
| No maximum line length or file size; the 1 MB test didn't check that a limit exists | Valid. `StreamReader.ReadLineAsync` keeps a whole line in memory with no limit. File size alone isn't the risk, because reading is streamed. The number of events kept is. | New `ImportLimits` record in Core: `MaxLineLength` (1 MB), `MaxEvents` (1,000,000, above the 500,000 scale target), and an explicit JSON `MaxDepth` of 64. A chunked line reader skips an over-long line without keeping it in memory. The 1 MB test is replaced by boundary tests: a line at the limit, a line over it, and a file with no line breaks. Milestones 2 and 3. |
| Mapping definitions need dot-path validation and a limit on `Details` keys | Partly re-scoped. The **`Details` key limit** comes from the log data, not the mapping, so it's needed in phase 1. **Dot-path validation** only matters for mappings loaded from files (stretch goal). A strict list of allowed characters would reject real JSON field names. | `MaxDetailKeys` (200), with `DetailsTruncated` on `AuditEvent`, in milestone 2. Dot-path rules (1–8 segments, at most 256 characters, no wildcards or array indexes, known and unique fields) written into the plan's stretch-goal section. |

- `CLAUDE.md` gained one rule: all input limits are defined in one place in Core and covered by tests.
- `PLAN.md` now has an "Input limits" table and a "Security review" table that links each finding to the plan.

**Architecture review of the plan (2026-12-13):**
- **Finding:** `PLAN.md` defined `LogFile(string Name, Func<Stream> OpenRead)`. That opens files synchronously and takes no `CancellationToken`, which breaks the rule in `CLAUDE.md` that file reading is async and cancellable. The suggested fix was `Func<CancellationToken, Task<Stream>>`, to be made before milestone 3.
- **Agent's assessment:**
  - Valid in what matters. Reading the stream was already planned as async, but *opening* wasn't. Opening can block on a network share, a slow disk or an antivirus scan, and couldn't be cancelled.
  - The agent suggested going a step further than the proposed delegate: an `ILogFile` interface with `ValueTask<Stream> OpenReadAsync(CancellationToken)`. It reads more clearly, is easier to fake in tests, and avoids the surprising equality of records that hold delegates. `ValueTask` means no `Task.Run` or extra allocation is needed when opening is instant.
- **Owner's decision:** approved. `PLAN.md` was updated (Core `Sources/`, the FileSystem source, milestone 3, and a new "Architecture review" table) before any code uses the type.

**Code-quality review (2026-12-13):** done too early in this phase. After milestone 1 the repo holds only project files and template files, with no logic of its own. So there are no methods, names or error handling to judge yet. The review is more useful after milestone 2, when the first real Core code exists.

**Noticed:** the owner's own `.gitignore` entry `/implementation.md` keeps this file out of git. The agent left it as it is.

## Step 5: Verify behaviour and run unit tests

### After milestone 1 (2026-12-13)
- `dotnet build AuditLog.slnx`: **succeeded**, 0 warnings, 0 errors. All 6 projects built.
- `dotnet test AuditLog.slnx`: **exit code 0**. Both test projects ran, but they contain no tests yet ("No test is available"), so the test runner isn't fully proven until milestone 2 adds the first tests.
- `git status`: no `bin/` or `obj/` files show up, so build output is ignored correctly.
- Behaviour check: there's no app behaviour yet, so nothing could change.
