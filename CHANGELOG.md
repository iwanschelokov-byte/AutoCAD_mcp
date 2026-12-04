# Changelog

All notable changes to the AutoCAD MCP plugin.

## [2.0.4]

### Fixed

- AutoCAD 2027 could return `MissingMethodException` over both TCP and HTTP.
  The plugin now calls the Newtonsoft.Json overload available in AutoCAD
  2027 for JSON-RPC responses, settings and the activity log. CI uses
  Newtonsoft.Json 13.0.3 as the compile-time fallback for this target.
- The installer build now requires all three plugin binaries. AutoCAD selects
  the correct binary for releases 2021–2024, 2025–2026 and 2027. The 2027
  target uses AutoCAD's own Newtonsoft.Json.

## [2.0.3] — 2026-09-30

### Fixed

- **The 2025/2026 leg stopped restoring.** The AutoCAD reference packages were
  declared as floating ranges, and Autodesk published `AutoCAD.NET 25.0.2` into
  the 2025 series built for `net10.0` only. NuGet duly picked it as the newest
  `25.0.*`, and `dotnet restore` failed with NU1202 on every push — nothing to
  do with the commit that happened to trigger it. All three legs now pin exact
  versions: 24.0.0 for net48, 25.0.1 / 25.0.0 / 25.0.0 for net8.0-windows (the
  newest in that series still built for net8), and 26.0.0 for net10.0-windows.

- **A machine-wide install could leave AutoCAD without the plugin, silently.**
  The installer only ever wrote the bundle to `%ProgramData%\Autodesk\ApplicationPlugins`.
  That folder is a documented plugin location, but not every machine reads it —
  a group policy or a locked-down profile can leave it unscanned, and nothing
  says so: the files are in place, `APPAUTOLOAD` is 14, and `MCPSTART` still
  comes back as an unknown command. Observed on a corporate AutoCAD 2027; the
  same bundle loaded immediately from the per-user folder.

  The installer now asks who the installation is for and **defaults to the
  current user**, writing to `%APPDATA%\Autodesk\ApplicationPlugins`, which has
  worked in every configuration seen so far and needs no administrator rights.
  Choosing "all users" still installs machine-wide. The closing dialog names the
  folder the bundle went to and says what to do if `MCPSTART` is not found.

## [2.0.2] — 2026-09-01

### Fixed

- **The installer ignored the version it was told to build.**
  `installer/AutoCADMCP.iss` defined `AppVersion` unconditionally, so the
  `iscc /DAppVersion=` the release workflow passes was overwritten by the
  script's own value. 2.0.1 therefore shipped `AutoCADMCP-Setup-2.0.0.exe`,
  which also registered itself as 2.0.0 in Programs and Features, next to a
  correctly named `AutoCADMCPPlugin-bundle-2.0.1.zip`. The define is guarded
  with `#ifndef` now: the command line wins, and a local `iscc` with no
  arguments still builds.

## [2.0.1] — 2026-08-18

Maintenance release in this fork, built and exercised against AutoCAD 2027
(R26.0) on the `net10.0-windows` leg. Everything here was offered upstream; the
upstream repository became unavailable before the pull request could be opened.

### Fixed

- **Four destructive tools could not be executed at all.** The safety gate
  refuses `erase_entity`, `bulk_erase`, `delete_layer` and `purge_drawing` until
  `"__confirm": true` arrives, but their `tools.json` entries declared no such
  parameter, so a client that sends only declared parameters had no way to
  confirm and every call returned `NeedsConfirm`. All ten destructive tools now
  declare `confirm` consistently.
- **A connection failure could not be told apart from a crash.** `PluginClient`
  now combines the socket error with a look at the process list and names which
  of four situations it is: AutoCAD not running, AutoCAD running with the plugin
  not up, the port denied by a firewall or another owner, or a connection that
  died mid-call because AutoCAD terminated. Where the bridge had answered
  earlier, the message says when. `--check` reports the same sentence.
- **A timeout said nothing about its cause.** It now names the method, the age
  of the last `Application.Idle` tick (a gap over two seconds is the signature of
  a modal dialog), the last command the plugin saw, and the number of calls
  queued behind it.
- **Timed-out work still ran later.** An action abandoned by `IdleActionRunner`
  stayed queued and could execute minutes afterwards, potentially against a
  different document. Abandoned items are now skipped when the queue drains.
- **`bulk_create` could return `count: 0` with no explanation.** Elements
  written flat rather than nested under `params` produced an empty parameter
  bag and were swallowed by a bare `catch`; an unknown type fell through
  silently. Both shapes are accepted now, common alternative parameter names are
  resolved, and every element that does not become an entity is returned in
  `skipped` with its index, type and reason. Elements and entities are counted
  separately, because a hatch contributes its boundary as well.
- **`plot_to_pdf` ignored `trim: false`** and cropped anyway; it now reports
  `trim_reason` instead. It also names the drawing that was plotted
  (`document`, `document_path`, `unsaved_changes`, `documents_open`), since it
  always plots `MdiActiveDocument`.
- **`tools.json` described the retired Python server.** `execute_command` no
  longer advertises `check` / `wait` / `"outcome"`, which nothing implements, and
  does advertise `auto_prefix`, which it reads. `plot_to_pdf` no longer promises
  pikepdf (the crop is PdfSharp inside the server), no longer claims the crop
  depends on `offset`, and declares `offset` as the string-or-array it accepts.
- Two build commands in the README carried stray control bytes where
  backslashes had been interpreted as escapes (`build\build-all.ps1` rendered as
  "builduild-all.ps1").

### Added

- **`cancel_command`** — sends ESC to abort a command waiting at a prompt,
  `repeat` 1..5 for commands that re-arm themselves. It refuses when a modal
  dialog is up and says so, and it is classified read-only on purpose: sending
  ESC modifies nothing, and read-only mode is exactly when a prompt still needs
  unsticking. Tool count 183 in the registry, 184 advertised.
- **Command-line state in `system_status`** — `command_active`,
  `command_active_flags`, `command_names`, `command_state`
  (`idle` / `command` / `dialog` / `script`), `dialog_active`, `script_active`,
  `command_hint` and `last_command`, read from `CMDACTIVE` / `CMDNAMES`.
- **`execute_command` guards** — refuses to send while the command line is busy,
  and refuses about fifty commands that raise a modal dialog before they are
  sent, naming a dialog-free alternative where one exists; `force: true`
  overrides both. The command name is prefixed with `_` rather than `_.`, which
  would force the built-in definition and break a command redefined by LISP or
  ARX.
- **`select_by_properties`** gained `fields` and `handles_only`, so a caller can
  ask for a flat list of handles instead of a record per entity.
- **`capture_screenshot`** gained `area: "drawing"`, `max_width`,
  `format: "jpeg"` and `quality` — the difference between a 1.5 MB screenshot and
  a 200 KB one — and reports the format actually written, which falls back to
  PNG where the runtime has no JPEG encoder.
- **Russian documentation** — `README.ru.md`, a full translation of the README
  for this version.

## [2.0.0] — 2026-08-17

The upgrade pass described in `UPGRADE_PLAN.md`: tool coverage more than doubled,
a real safety layer, typed errors, and AutoCAD 2021→2027 version coverage.

### Added — safety and introspection foundation

- **Typed error codes.** Every failure now carries `error.data.errorCode`
  (`NotFound`, `InvalidParam`, `ReadOnly`, `NoDocument`, `NeedsConfirm`,
  `Unsupported`, `TxnFailed`, `Timeout`, `Internal`) so clients can branch on the
  failure kind instead of matching error text.
- **Read-only mode.** `set_server_options({"read_only": true})` refuses every
  drawing-modifying tool — safe inspection of a live drawing.
- **Destructive confirmation, on by default.** The 10 destructive tools
  (`erase_entity`, `bulk_erase`, `delete_layer`, `delete_layout`,
  `delete_layer_state`, `delete_block_definition`, `purge_drawing`,
  `detach_xref`, `overkill`, `ungroup`) require `"__confirm": true`.
- **`DirectCommand` split.** `list_methods`, `get_capabilities`,
  `get_server_options` and `set_server_options` execute on the socket thread
  instead of being marshaled, so tool discovery still answers while AutoCAD is
  busy or showing a modal dialog. Previously a modal dialog blocked *everything*
  until the 30 s timeout.
- **`CommandClassifier`.** Read/write/destructive is inferred from the method
  name, with per-command override — no annotation needed on 179 classes.
- **Audit log.** Append-only JSONL at `%APPDATA%\AutoCADMCP\activity.jsonl`,
  carrying user / machine / drawing / duration / errorCode on every call.
- **Persisted settings** at `%APPDATA%\AutoCADMCP\settings.json`.
- **`get_capabilities`** reports build target, supported AutoCAD range, tool
  counts and the live destructive-tool list.
- **Forgiving parameter aliases.** `EntityHelper.Arg()` accepts
  `id | entity_id | handle | object_id`, `position | point | location`, etc.
- **Hex handle support.** `EntityHelper.ResolveHandle()` accepts both the decimal
  handles this plugin emits and the hexadecimal form AutoCAD's own UI displays.

### Added — C# MCP server (Phase 2)

- **`AutoCADMCP.Server`** — a hand-rolled MCP server over stdio, published as a
  single self-contained ~67 MB exe. Nothing to install on the end user's machine.
- **The Python MCP server is retired; the repository is now entirely C#.**
  `src/mcp_server/` is gone, along with the Python schema generator and the two
  Python verification scripts. This removes the dual-implementation drift risk
  and the Python runtime dependency in one step.
- **Two tools are served by the server process rather than the plugin**, because
  they need libraries that must not be loaded into `acad.exe` — AutoCAD ships its
  own copies of common assemblies and a version clash there is unrecoverable:
  - `create_table_from_excel` — `XlsxReader`, a dependency-free `.xlsx` reader
    (shared and inline strings, number formats, date styles). The plugin receives
    finished geometry through `bulk_create`.
  - `plot_to_pdf` — the plugin plots; the server crops the `MediaBox` with
    PdfSharp. Ported from pikepdf.
  The port was verified against the Python original as an oracle: on a shared
  fixture, 36 of 39 emitted entities were byte-identical. The 3 that differed
  were dates, which now render as `2026-07-14` rather than `str(datetime)`'s
  `2026-07-14 00:00:00` — an improvement, now asserted in the tests.
- **`tools.json` is now committed source of truth** rather than generated output.
  `build/verify-assembly.ps1` cross-checks it against the live command registry
  and the server's own tool set, so it can neither omit a registered command nor
  advertise one that nothing can serve. `autocad-mcp-server --list-tools` reports
  that surface as JSON.
- Graceful degradation: with AutoCAD down, `tools/call` returns an MCP tool error
  with an actionable message instead of failing the protocol.

### Added — 102 new tools (73 → 186 after merging PR #4)

- **Layouts & paper space (15)** — layout CRUD, page setup (device, media, plot
  type, scale, rotation, CTB), plot device/media discovery, paper-space viewport
  creation with scale and lock, plot to PDF per layout.
- **External references (9)** — attach/overlay, reload, unload, detach, bind,
  repath, plus `read_external_dwg` and `batch_query_dwgs` which inspect DWG files
  through a **side database without opening them** (folder-wide audits).
- **Block attributes & dynamic blocks (10)** — read/write attributes by tag,
  ATTSYNC-equivalent, dynamic block parameters with allowed values, WBLOCK
  export, per-block insert counts.
- **Modify operations (11)** — break, fillet (real tangent-arc geometry),
  polyline editing, draw order, flatten, divide/measure marker placement,
  region and boundary creation, duplicate removal.
- **2D entities & 3D solids (16)** — point, xline, ray, polygon, donut, 3D
  polyline; box, sphere, cylinder, cone, wedge, torus; extrude, revolve, boolean
  operations and mass properties.
- **Groups, layer states, views, UCS (13)**.
- **Drawing data & audit (6)** — XData read/write, drawing properties, entity
  count report, and a drawing health audit.
- **Annotation completion (18)** — multileaders and styles, ordinate and
  arc-length dimensions, GD&T tolerance frames, dimension text override,
  dimension regeneration, annotation scaling (CANNOSCALE + per-entity
  representations), table read/write/merge, in-place text editing, wipeouts and
  revision clouds.
- **Sheet sets (4, read-only)** — `get_sheet_set_status`, `open_sheet_set`,
  `list_sheets`, `close_sheet_set`. Sheet sets have no managed .NET API, so these
  use the `AcSmComponents` COM library via late binding and degrade to
  `Unsupported` when it is unavailable. **Not verified against a live Sheet Set
  Manager.**
- **`measure_text` / `measure_texts`** — these existed in the plugin but had
  never been exposed as MCP tools, so no AI client could reach them.

### Changed — version coverage

- **AutoCAD 2021 support added.** The `net48` leg now compiles against AutoCAD
  2021 (`AutoCAD.NET 24.0.x`) reference assemblies — the oldest in its ABI family
  — so one binary covers 2021–2024. Bundle `SeriesMin` lowered `R24.1` → `R24.0`.
- **AutoCAD 2027 support added.** New opt-in `net10.0-windows` target
  (`AutoCAD.NET 26.0.x`, .NET 10) with its own `ComponentEntry` at `R26.0`.
  Build with `-p:IncludeNet10=true`; requires the .NET 10 SDK.
- Bundle range is now `R24.0`–`R26.0` (AutoCAD 2021 through 2027).
- **`Core/AcadCompat.cs`** added as the single place version drift is isolated,
  so the other ~100 source files stay identical across all three targets.
- All command classes migrated from `ICommand` to the `AcadCommand` base class.

### Fixed

- `measure_entity` was classified read-only by its `measure_` prefix but places
  markers in the drawing; now correctly flagged as a write.
- `README.md` claimed commands were auto-discovered by reflection. They are not —
  registration in `CommandRegistry` is explicit and required.
- `autocad-plugin/README.md` was stale (claimed 33 tools, referenced a
  `SearchCommands.cs` that does not exist).
- Solution file was named `revit_mcp.sln` — renamed to `autocad_mcp.sln`.
- `install.bat` / `install-prebuilt.bat` did not copy
  `Microsoft.Win32.SystemEvents.dll` for the .NET 8 leg.

### Added — build, CI and packaging

- `build/build-all.ps1` — builds every leg, regenerates schemas, publishes the
  server, stages an installable bundle. Auto-detects the .NET 10 SDK, and drops
  unbuilt legs from the **staged** manifest so a partial build never ships a
  manifest promising a missing DLL.
- `build/sign.ps1` / `build/setup-signing.ps1` — Authenticode signing, CI-secret
  aware, with a local dev-certificate path.
- `installer/AutoCADMCP.iss` — Inno Setup installer; refuses to run while AutoCAD
  is open, reports which AutoCAD releases were detected, supports silent IT push.
- `.github/workflows/build.yml` and `release.yml` — build/verify on every push;
  tag-triggered signed release with installer and portable bundle.

### Testing

Four automated gates, none of which need AutoCAD installed:

- `build/verify-assembly.ps1` (14 checks) — loads the built DLL with AutoCAD refs
  resolved and actually exercises the registry, classification, JSON-RPC framing,
  error codes and both safety gates. This caught 18 annotation command classes
  that had been written but never registered.
- `build/verify-mcp-server.ps1` (11 checks) — drives the C# server over real
  stdio: protocol negotiation, notification handling, tool schemas, and graceful
  degradation when the plugin is down.
- `tests/ServerToolTests` (47 checks) — covers everything the plugin does not do
  itself: the `.xlsx` reader, the PDF crop, the generated table geometry, and the
  agent's code runner. Fixtures (a real workbook, a real PDF) are generated at
  run time and a fake plugin answers on a real TCP socket, so nothing is checked
  in and no AutoCAD is needed.
- `tests/RuntimeVerify` — integration harness for a **live** AutoCAD; chains
  real entity handles through create → query → modify across every category and
  asserts the destructive gate both blocks and then permits a confirmed erase.
  Ported from Python to C#.

### Not done (deliberately)

- `trim_entity` / `extend_entity` to a cutting edge: the .NET API has no
  equivalent and a command-driven wrapper would be unreliable. Use
  `execute_command`.
- `fillet_entities` handles two `Line` entities; other geometry returns
  `Unsupported` rather than shipping wrong geometry.
- `create_center_mark` / `create_centerline`: those classes do not exist in the
  AutoCAD 2021 managed API this build targets.
- Sheet set **write** operations: the COM API is stateful and easy to corrupt.

### Merged with PR #4

Rebased onto PR #4 (AutoCAD 2027 support, reworked `plot_to_pdf`, hex handles,
document control, command diagnostics). Its 6 new commands were converted to the
`AcadCommand` base class. Where the two overlapped, the better implementation
won in each case — see STATUS.md for the full table. Notably PR #4 was right
about AutoCAD 2027's bundled `Newtonsoft.Json`: referencing our own NuGet copy
for the net10 leg causes a runtime `MissingMethodException`, so the build now
references AutoCAD 2027's assembly when present.

`list_plot_devices`, `list_paper_sizes` and `plot_layout` were **removed** as
superseded by PR #4's `plot_devices` and `plot_to_pdf`, which do strictly more
(printable areas and margins; waiting for the file and trimming the page).
`plot_layout` in particular reported success before the PDF existed.

### Fixed — issue #5 (tool-behaviour pitfalls and parameter aliases)

- **Parameter aliases**, so the MCP tool schema and the direct JSON-RPC contract
  no longer diverge and agents need no translation table:
  `move_entity`/`copy_entity` accept `from`/`to` **and** `from_point`/`to_point`;
  `zoom_window` and `select_by_window` accept `min`/`max` **and**
  `min_point`/`max_point`.
- **`measure_between` no longer throws** when an entity has no geometric extents
  (an empty block reference, a degenerate curve). `center_distance`, `dx` and `dy`
  become null with a `center_distance_note`, and `closest_distance` is still
  computed for curve pairs. It now also uses each entity's *true* centre for
  circles, arcs, ellipses and points, flagging bounding-box fallbacks with
  `center_approximate` rather than silently passing them off as centres.
- **`search_text`** returns `first_text` for the common "did it find anything,
  and what?" case.
- **`drawing_info`** returns `path: null` (not `""`) for an unsaved drawing, plus
  an explicit `is_saved` flag.
- **`create_table`** distinguishes `rows` (data rows, as requested) from
  `total_rows` (including a title row), and echoes `title` when one was set.
- **`.gitattributes` added** so line endings normalise to LF in the repository
  (CRLF for `.bat`/`.cmd`/`.ps1`/`.iss`, which Windows needs) — the noisy-diff
  problem the issue reported.

Already covered by PR #4 and therefore not reimplemented: the `get_entity`
detail fields for Arc/Polyline/Spline/Ellipse/MText/BlockReference, and the
`plot_to_pdf` rewrite onto `-PLOT`.

### Added — code execution and the AutoCode Agent (issue #5, parts 3 and 4)

Initially deferred as a security-posture decision rather than a fix; now ships
**gated off by default**.

- **AutoCode Agent** (`src/AutoCADMCP.Agent/`) — a separate MCP server that turns
  a plain-language drawing request into generated AutoCAD code, for multi-step
  geometry that would otherwise cost dozens of round-trips.
  `generate_drawing_code` returns a plan and the code without running it and
  needs no permission; `draw` also executes and requires
  `AUTOCAD_AGENT_ALLOW_EXEC=1`. Generated code is not sandboxed, but it reaches
  AutoCAD only through the plugin's JSON-RPC port, so read-only mode and
  destructive confirmation still apply to what it draws. Its tool catalogue is
  the same embedded `tools.json` the server uses, so a new plugin tool reaches
  the agent with no edit — and the issue's hardcoded-relative-path concern does
  not apply. Host and port are environment-configurable.

  The generated language is **C#, executed through Roslyn scripting**. The
  earlier standalone `execute_python` tool is gone: it existed only because the
  MCP server was Python, and a C# server has no interpreter to offer. The agent
  covers the same need, and shows the code before anything runs.

  `CodeRunner` and the prompt builder are covered by `tests/ServerToolTests`,
  which executes real generated-style C# against a fake plugin and asserts the
  compile-error, plugin-error and runtime-exception paths.

  **Not verified against the live Claude API** — built without credentials on
  the development machine. The request shape compiles against the SDK and every
  parameter is accepted, but no real generation has been run.

### Known gaps

- The AutoCAD 2027 (`net10.0-windows`) leg is wired but **was not compiled
  locally** — installing the .NET 10 SDK failed with MSI `0x80070641` due to a
  pending file-rename operation (queued reboot). CI builds it. See STATUS.md 4.3.
- Command bodies that call the AutoCAD API are **compile-verified only**. Run
  `tests/RuntimeVerify` against a live AutoCAD to validate runtime behaviour.
- The sheet set COM path is unverified against a real Sheet Set Manager.

## [1.0.0]

Initial release — 73 MCP tools, TCP + HTTP JSON-RPC transports, AutoCAD
2022–2026 support.
