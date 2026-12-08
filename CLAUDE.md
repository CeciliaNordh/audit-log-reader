# CLAUDE.md

## What this project does and what problem it solves

A web app for reading, sorting and filtering audit logs stored as JSONL files (one JSON object per line). The user selects a folder of log files in the browser and gets a searchable, filterable table of all events across the files.

It solves the problem of reviewing large volumes of audit log entries without opening raw files by hand and without sending sensitive data to a third-party service.

The app runs entirely in the browser and is deployed as static files to GitHub Pages. No log data ever leaves the user's computer.

Optional, stretch goal: different JSONL files may use different field names and structures for the same kind of event. A mapping layer lets the user map each source structure to a common internal schema, so that events from different sources can be compared and viewed side by side in one table. This feature is optional and must not block the core features.

## Chosen stack and why

- **C# / .NET 8 (or the latest LTS)**: the language and tooling the project owner knows well.
- **Blazor WebAssembly**: lets us write the app in C#, running in the browser, published as static files for GitHub Pages with no server.
- **System.Text.Json**: built into .NET; reads JSONL line by line (streaming).
- **xUnit**: unit tests for the parser, filters, sorting and mapping.
- **No external runtime dependencies** beyond what ships with .NET and Blazor.

## Architecture principles

- **The core is plain C#**: models, parsing, filtering, sorting and mapping live in a separate project (`AuditLog.Core`) with no dependency on Blazor or browser APIs. It must be testable without any UI.
- **All I/O happens in one layer**: reading files from the user's folder happens only in `AuditLog.Infrastructure` (or the equivalent project), and nowhere else.
- **Streaming reads**: JSONL files are read line by line. Do not load a whole file into memory unless there is a clear reason.
- **Bad lines are skipped and reported**: a malformed line must never stop the import. Count it, keep its line number and the error, and show these to the user.
- **Models are immutable** (`record` types or readonly structs).
- **No global mutable state** and no static mutable fields.
- **Each function does one thing**. Parsing, mapping, filtering and sorting are separate steps.
- **UI components contain no business logic**. They call the core.
- **Filtering, sorting and mapping are pure functions** over sequences of log events, so they are easy to test.
- **The mapping layer is optional and separate**. The app must work fully with a single native schema when mapping is not used. Mappings are declarative data (for example, field-to-field definitions), not code executed from user input.

## Things the agent must NOT do

- Do not replace JSONL with another format without asking first.
- Do not add external dependencies without asking first.
- Do not add a server, database or API endpoint. The app must remain static.
- Never send log data to any service, not even for analytics or telemetry.
- Do not store log data in localStorage, IndexedDB or similar without asking first.
- Do not change tests to make them pass. If a test looks wrong, ask first.
- Do not commit or push unless the user asks for it.
- Do not rewrite the whole project when a small change is enough.
- Do not build the optional mapping feature before the core import, filter and table work is done and tested, unless the user explicitly asks for it.
