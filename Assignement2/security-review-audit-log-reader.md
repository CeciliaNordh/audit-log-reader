# Security review: audit-log-reader

Date: 2026-12-13
Scope: all files in the working folder (tracked and untracked, excluding nothing but build output, which was scanned separately).
Method: manual read of every source, config and documentation file, grep for secrets and risky patterns, and a `strings` scan of compiled binaries.

## Scope note

The repository is at milestone 1 (skeleton). `AuditLog.Core`, `AuditLog.UI` and `AuditLog.Infrastructure.FileSystem` contain no `.cs` files. The Desktop project has 46 lines of WPF wiring in total. Most findings below therefore concern configuration, the planned design in `PLAN.md`, and repository hygiene. Not run: `dotnet build`, `dotnet list package --vulnerable`.

---

## 1. Hardcoded secrets and notes

**Result: no secrets found.**

- No passwords, tokens, API keys, private keys or connection strings in any tracked file.
- No TODO, FIXME, HACK or XXX comments in source.
- `.git/config:11`: remote URL `https://github.com/CeciliaNordh/audit-log-reader`. Public URL, no embedded credentials.
- Untracked build output contains local Windows paths including the user name (`C:\Users\famno\...`):
  - `src/AuditLog.Core/obj/project.assets.json`
  - `src/AuditLog.Core/obj/project.nuget.cache`
  - `src/AuditLog.Core/obj/Debug/net10.0/AuditLog.Core.sourcelink.json`
  - `src/AuditLog.Desktop/bin/Debug/net10.0-windows/AuditLog.Core.pdb` (and other `.pdb` files)
  - Severity: low. `bin/` and `obj/` are gitignored (`.gitignore:17-18`), so they are not committed.

## 2. Missing input validation (mostly planned, not yet implemented)

- **`PLAN.md:83`**: `FileSystemLogFileSource(folderPath)` does not specify validation of `folderPath`. Missing: null and empty checks, relative-path handling, existence check, and treatment of symlinks and junctions inside the folder.
- **`PLAN.md:101`, `PLAN.md:115`**: no maximum line length or maximum file size is defined for the desktop file source. A single very large line or file can exhaust memory. The planned 1 MB test only checks that the import is not broken, not that a limit exists.
- **`PLAN.md:46`, `PLAN.md:65`**: the planned mapping definitions (stretch goal) need validation of dot paths (depth, allowed characters) and of the number of keys a `Details` object may hold.

## 3. Injection risks

- **`CLAUDE.md:25`, `PLAN.md:101`**: the WebView must never load remote content. The content security policy and `wwwroot` do not exist yet. `App.xaml:5` has `StartupUri` but no `BlazorWebView`. The rule is currently unenforced.
- No SQL, shell command or `Process.Start` code exists.
- **Future risk**: when the UI renders log values, Razor HTML escaping must stay on. Using `MarkupString` on `Details` values would allow script injection from log content.
- **Future risk**: if CSV export is added later (currently out of scope), cells starting with `=`, `+`, `-` or `@` need neutralising to prevent spreadsheet formula injection.

## 4. Sensitive data in logs, storage and repository

- **No logging calls exist** in the code.
- **`PLAN.md:65`**: `ParseError` keeps up to 200 characters of each bad line. Bad lines can contain personal data. Acceptable only while the data stays in memory and in the UI. It must never be written to a log file, temp file or export (`CLAUDE.md:24` and `CLAUDE.md:72`).
- **`.gitignore:1-4`**: only `/logs/` and `/audit/` are ignored. A real `.jsonl` file placed elsewhere in the repository would be committed. Recommended: add `*.jsonl` with an exception for `tests/TestData/**`.
- **`.gitignore:39-40`**: `/implementation.md` and `/PLAN.md` are gitignored and are not tracked. The approved plan and the progress log are therefore not under version control. This is a traceability issue, not a data leak.
- **`.vs/`** (`.gitignore:6`): contains a Copilot code index (`.vs/audit-log-reader/CopilotIndices/...`) with code chunks. Gitignored, but local.
- **`Claude outputs/architecture-review.md`**: untracked and not gitignored. It contains no secrets.

## 5. Privilege and elevation

- **`CLAUDE.md:22`** says the app always requests administrator rights through `app.manifest`.
- **`PLAN.md:101`** says the manifest is used only in Release builds.
- The two documents conflict. `AuditLog.Desktop.csproj` has no `ApplicationManifest` element, so no elevation is requested at present.
- **Action**: decide before milestone 6, and align `CLAUDE.md` and `PLAN.md`.

## 6. Uncertain or inconsistent standard values

| Location | Value | Issue |
|---|---|---|
| `src/AuditLog.UI/AuditLog.UI.csproj:15` | `Microsoft.AspNetCore.Components.Web` 10.0.16 | Not on the approved list (`CLAUDE.md:33`). May be unnecessary with the Razor SDK. Not verified. |
| `src/AuditLog.Desktop/AuditLog.Desktop.csproj:12` | `Microsoft.AspNetCore.Components.WebView.Wpf` 10.0.130 | Version differs from the UI project (10.0.16). Mixed Blazor package versions can cause runtime problems. |
| `src/AuditLog.Desktop/bin/Debug/net10.0-windows/AuditLog.Desktop.staticwebassets.runtime.json` | references `microsoft.aspnetcore.components.webview\10.0.0` | Build output is stale or mixed with the 10.0.130 reference. |
| `tests/AuditLog.Core.Tests/AuditLog.Core.Tests.csproj:12-14` | NUnit 4.3.2, NUnit3TestAdapter 5.0.0, Microsoft.NET.Test.Sdk 17.14.0 | Not verified offline for existence or known advisories. |
| `tests/AuditLog.Infrastructure.Tests/AuditLog.Infrastructure.Tests.csproj:12-14` | same three packages | As above. |
| `global.json:3` | SDK `10.0.100`, `rollForward: latestFeature` | Acceptable. Confirm it matches the installed SDK (10.0.405 per `implementation.md`). |
| `PLAN.md:66` | `LogFile(string Name, Func<Stream> OpenRead)` | Synchronous. Contradicts `CLAUDE.md:55` (async, cancellable reads). Change before milestone 3. |
| `PLAN.md:42` | `Details` as `IReadOnlyDictionary<string,string>` | A read-only view over a mutable dictionary. `FrozenDictionary` or `ImmutableDictionary` would meet `CLAUDE.md:59`. |

## 7. Code hygiene

- `src/AuditLog.Desktop/App.xaml.cs:1-2`: unused `System.Configuration` and `System.Data` usings.
- `src/AuditLog.Desktop/MainWindow.xaml.cs:1-10`: several unused usings.
- `src/AuditLog.Desktop/MainWindow.xaml:8`: window title is the template default (`MainWindow`).

---

## Recommended actions, in priority order

1. Change the `Func<Stream>` signature in `PLAN.md:66` to an async, cancellable form before milestone 3.
2. Add `*.jsonl` to `.gitignore` with an exception for `tests/TestData/**`.
3. Specify in `PLAN.md`: a maximum line length, a maximum file size, and validation of `folderPath`.
4. Resolve the elevation conflict (`CLAUDE.md:22` vs `PLAN.md:101`) and add `app.manifest`.
5. Confirm or remove `Microsoft.AspNetCore.Components.Web` (`AuditLog.UI.csproj:15`), and align the Blazor package versions.
6. Run `dotnet list package --vulnerable --include-transitive` once the solution builds.
7. Enforce the no-remote-content rule with a content security policy when `wwwroot` is added (milestone 6).
8. Keep `ParseError` text in memory and UI only, and never log it.
