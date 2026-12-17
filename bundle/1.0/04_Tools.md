# 04. Tools Section

The `tools` section is the bundle's declaration of **host-callable
units of behavior**. Every UI button, every chat command, every
wiring slot ultimately resolves to a tool name.

A tool's `name` is its name **inside the bundle** — the bundle id is never
written into it. The host registers each declared tool as
`<bundleId>.<name>`, so two bundles may declare the same `name` without
colliding. The bundle's own screens, JS and wiring call the tool by its
`name`, and the host resolves that in the bundle's own namespace first.
External MCP clients, other bundles and the chat LLM reach it by the full
`<bundleId>.<name>`. (Platform: [`04-ui-host.md`](../../platform/1.0/04-ui-host.md) «name
isolation», [`06-tool-registry.md`](../../platform/1.0/06-tool-registry.md).)

Reference, in the `mcp_bundle` package: `lib/src/models/tools_section.dart`.

## 4.1 `ToolsSection`

```json
"tools": {
  "schemaVersion": "1.0.0",
  "tools": [ ToolEntry, ToolEntry, ... ]
}
```

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `schemaVersion` | string | no (default `"1.0.0"`) | Section schema version. |
| `tools` | `ToolEntry[]` | no (default `[]`) | Tool declarations. |

The section may carry tool entries inline under `tools.tools[]` and /
or split them across files inside the `tools/` reserved folder (see
[`07_Resources.md`](07_Resources.md) §7.1). Folder content takes
precedence on id conflict. The `tools/` folder also carries the
bundled JS source files referenced by `kind: js` tools — see §4.7.

## 4.2 `ToolEntry`

```json
{
  "id": "newProject",
  "name": "newProject",
  "description": "Create a new package project.",
  "kind": "js",
  "target": { "entry": "tools/newProject.js", "fn": "newProject" },
  "inputSchema": {
    "type": "object",
    "properties": {
      "name":   { "type": "string" },
      "parent": { "type": "string" }
    },
    "required": ["name"]
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "ok":   { "type": "boolean" },
      "path": { "type": "string" }
    },
    "required": ["ok"]
  },
  "agentScope": ["studio.manager", "studio.ui_implementer"],
  "metadata": {}
}
```

| Field | Type | Required | Description |
|-------|------|:--------:|-------------|
| `id` | string? | no | Optional cross-reference id. Distinct from `name` — `name` is the dispatch handle, `id` is a stable handle for cross-section reference. |
| `name` | string | **MUST** | Non-empty. The tool's name inside the bundle, without the bundle id; the host registers it as `<bundleId>.<name>`. |
| `description` | string? | no | Human-readable description. |
| `kind` | enum [`ToolKind`](#43-toolkind) | **MUST** | Dispatch discriminator — what runs the tool. Required: an omitted `kind` is rejected rather than read as `host`, so a tool cannot reach a host builtin by leaving it out. |
| `target` | object | no (default `{}`) | Kind-discriminated dispatch payload — see §4.4 — §4.7. |
| `inputSchema` | object? | no | JSON Schema (or MCP `inputSchema`) describing the tool's input. Free-form map — the validator does not enforce dialect. |
| `outputSchema` | object? | no | JSON Schema describing the tool's response shape. Free-form map (same dialect-agnostic policy as `inputSchema`). When present, hosts MAY use it to validate responses or to drive `mergeState` auto-merge integrity checks (see [`mcp_ui_dsl 1.3` §3.10](../../ui_dsl/1.3/03_Data_Binding.md)). |
| `agentScope` | string[]? | no | Agent ids / role names that may invoke this tool. `null` = unscoped (host-default access). |
| `accessRight` | string? | no | `id` of a [manifest access right](02_Manifest.md#231-access-rights) the caller must hold to invoke this tool. Absent = the implicit `use` right only. |
| `scoped` | boolean | no (default `false`) | `true` = the records this tool reads or writes belong to a unit. The host attaches the caller's current unit when the tool writes and returns only records the caller may see when it reads or lists; the tool neither assigns nor filters. |
| `annotations` | object? | no | MCP tool annotations — hints about the tool's behavior; see §4.2.1. Absent = the tool declares no hints. |
| `metadata` | object | no (default `{}`) | Host-specific extension. |

### 4.2.1 `annotations`

The MCP standard's tool annotations, declared by the bundle author and carried
through packing, installing and serving: a tool listed by a bundle's server
(`tools/list`) carries the same five fields its declaration has. A key outside
these five is not read and is not written back.

```json
"annotations": {
  "title": "Delete project",
  "readOnlyHint": false,
  "destructiveHint": true,
  "idempotentHint": false,
  "openWorldHint": false
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `title` | string? | Human-readable title of the tool. |
| `readOnlyHint` | boolean? | `true` = the tool does not change its environment. |
| `destructiveHint` | boolean? | `true` = the tool may perform destructive updates (not additive only). |
| `idempotentHint` | boolean? | `true` = calling again with the same arguments has no further effect. |
| `openWorldHint` | boolean? | `true` = the tool reaches entities outside the app's own closed set (the web, other systems). |

Every field is optional and an omitted field says nothing — it is not read as
`false`. The values are the author's **declaration**: a host MUST NOT take a
hint as proof of a tool's behavior, and a host that uses hints to decide
whether to ask a person before a call uses them only to ask **more**
(`destructiveHint: true` adds a confirmation; `readOnlyHint: true` or no hint
removes none). A field of the wrong type (`destructiveHint: "yes"`) is a
parse error, the same as for any other field.

The validator's checks for `tools[]` are intentionally **lenient**:

1. `name` MUST be non-empty.
2. `name` MUST be unique within the section.
3. `kind` MUST be present and one of `host` / `mcp` / `cloud` / `js` /
   `ts`. An omitted or unrecognized value parses as `unknown` (forward-compat
   discrimination only, not a valid input) and is rejected.
4. `accessRight`, when present, MUST be the `id` of an entry in
   `manifest.accessRights`.
5. In a `kind: mcp` tool's `target.args`, the only `${…}` form allowed is the
   bundle-file reference of §4.5, and it MUST stay inside the bundle.

It does **not** enforce any other kind-specific `target` shape — hosts get
the map as-is and decide how to dispatch.

## 4.3 `ToolKind`

```
host | mcp | cloud | js | ts | unknown
```

| Kind | Dispatched by | `target` shape | Typical use |
|------|---------------|----------------|-------------|
| `host` | Host runtime in-process | `{}` (empty) | Host builtin tools (`studio.*`). The host already knows the dispatch path. |
| `mcp` | External MCP server | `{ "transport": "http" \| "stdio", "url"?, "command"?, "args"? }` | Outbound MCP connections — remote HTTPS servers, local stdio binaries. |
| `cloud` | External HTTPS endpoint | `{ "url": "https://..." }` | SaaS / cloud APIs. |
| `js` | Bundled JavaScript executed in `flutter_js` | `{ "entry": "tools/foo.js", "fn": "foo" }` | The bundle's own scripts — most domain tools. |
| `ts` | Serving runtime (server-side) | `{ "entry": "tools/foo.ts", "fn": "foo" }` | Compiled real-code tools of a `type: server` bundle — built and executed by the serving runtime (e.g. the marketplace server build). Hosts have no executor: the entry is declaration-only. |
| `unknown` | — | — | Forward-compat round-trip slot for unrecognized `kind` strings. Validator rejects. |

`kind` is parsed case-insensitively (`HOST` → `host`).
`wireValue` round-trips the canonical lowercase string.

Most domain bundles populate `tools[]` with `js` entries plus a few
`mcp` references. `host` is reserved for host-builtin declarations
(domain bundles do not declare those — the host registers them
itself). `cloud` is a thin wrapper over an HTTPS call.

## 4.4 `kind: host` — Host Builtin

```json
{ "name": "studio.workspace.save", "kind": "host", "target": {} }
```

The host already knows how to dispatch built-in names. The bundle MAY
re-declare a host builtin to put it in its `tools[]` for documentation
or to feed `wiring`/`chat` references — most bundles do not, and the
host SHOULD accept references to undeclared host tools as long as they
appear in the host's tool registry.

## 4.5 `kind: mcp` — External MCP Server

```json
{
  "name": "github.create_issue",
  "kind": "mcp",
  "target": {
    "transport": "stdio",
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-github"]
  }
}
```

```json
{
  "name": "remote.search",
  "kind": "mcp",
  "target": {
    "transport": "http",
    "url": "https://mcp.example.com"
  }
}
```

| `target` field | Type | Description |
|----------------|------|-------------|
| `transport` | string | `"http"` (Streamable HTTP) or `"stdio"`. |
| `url` | string? | Required for `transport: http`. |
| `command` | string? | Required for `transport: stdio` — executable path. |
| `args` | string[]? | Optional argv. An element may point at a file the bundle carries — §4.5.1. |
| `tool` | string? | Name of the tool on the remote server. Absent = the entry's own `name`. |

The MCP wire protocol (initialize / tools/list / tools/call) is
unchanged by this spec — the bundle only declares the connection.

The host calls the remote tool named `target.tool`, or the entry's own
`name` when `target.tool` is absent, and returns the remote
`CallToolResult` as the tool's value. `transport: stdio` starts a local
process, so a host that cannot or will not run one (a phone, a browser)
refuses the call with that reason rather than skipping the tool.

The connection is the host's, not the bundle's. The host opens it
through its outbound MCP client host — the same registry its other
programmatic connections live in — reuses it for every call to that
server, and closes it when the bundle is closed. A host that opened a
private connection per call would hold a second connection registry,
and a server that serves one peer at a time would reset the host's
other link to it.

### 4.5.1 Files the bundle carries — `${__dirname}`

A bundle may carry the server it starts: a script in `assets/` that an
interpreter named by `command` runs. An element of `target.args` points at
that file with `${__dirname}`, the directory the bundle is installed in (the
directory holding `manifest.json`). The same name is used by `.mcpb`
manifests.

```json
{
  "name": "kicad.check",
  "kind": "mcp",
  "target": {
    "transport": "stdio",
    "command": "python3",
    "args": ["${__dirname}/assets/server.py", "--config=${__dirname}/assets/rules.json"]
  }
}
```

An element that uses it has the form `<option>${__dirname}/<path>`:

- `<option>` is empty or a flag prefix such as `--config=`; it contains no `/`
  and no `\`.
- `<path>` is relative to the bundle root, written with `/` on every
  platform. It has at least one segment; no segment is empty, `.` or `..`;
  it contains no `\`, no NUL and no further `${`.
- The token appears once in an element. It is allowed in `args` only — not in
  `command`, `url` or any other field. No other `${…}` form is defined; any
  other `${` in `args` is reserved and rejected, so a literal is never read as
  a variable by one host and as text by another.

The path cannot leave the bundle: no accepted form reaches outside the
directory the token stands for. The host resolves an element by replacing the
token with the bundle's installed directory (without a trailing separator,
and with the platform's separators in the directory part); it hands the
result to the process as an argument, not through a shell. Before starting
the process it MUST find that the file exists and that its real path, with
links followed, is inside the installed directory; otherwise it refuses the
call with that reason. A host that holds the bundle without an installed
directory (in memory, in a browser) refuses the call too.

What this section does not settle: `command` stays an executable path — a
program the bundle carries is not named by `command`, and whether a host
may run one is a policy outside this spec. Whether a person is asked before
the process starts is the host's policy as well.

## 4.6 `kind: cloud` — HTTPS Endpoint

```json
{
  "name": "weather.lookup",
  "kind": "cloud",
  "target": { "url": "https://api.example.com/weather" }
}
```

| `target` field | Type | Description |
|----------------|------|-------------|
| `url` | string | HTTPS endpoint. The host POSTs the tool's input as JSON and consumes the response. |

The tool's value is the response body parsed as JSON; an empty body is
`{}`. A non-2xx status, or a body that is not JSON, fails the call with
that reason — a failure reported as an empty result is indistinguishable
from a tool that had nothing to say.

Authentication, retry, and request shaping are host-defined. A future
spec patch may standardize an `auth` sub-object.

## 4.7 `kind: js` — Bundled Script

```json
{
  "name": "notes.export",
  "kind": "js",
  "target": { "entry": "tools/export.js", "fn": "exportAll" }
}
```

| `target` field | Type | Description |
|----------------|------|-------------|
| `entry` | string | Bundle-root-relative path. Conventionally inside the `tools/` reserved folder (e.g. `tools/<name>.js`). Authors MAY use any in-bundle path; the host resolves the string against the bundle root. |
| `fn` | string | The exported function name within `entry`. The host calls `fn(args)`. |

The host loads `entry` from the bundle filesystem and invokes `fn`
with the validated `args` object.

### 4.7.1 JS Function Contract

```js
// tools/export.js
async function exportAll(args) {
  args = args || {};
  const format = args.format || 'json';

  // Read from bundle filesystem
  const data = await host.fs.read('data/notes.json');

  // Call another MCP tool
  const path = await host.mcp.callTool('studio.fs.write', {
    path: 'export.' + format,
    content: data,
  });

  // Notify the user
  await host.ui.notify('Exported.', 'success');

  return { ok: true, path: path.body };
}
```

Inputs:

- `args` is the JSON object the caller passed, validated against
  `inputSchema` when present. Missing required fields cause the host
  to refuse the call before `fn` runs.

Outputs:

- Any JSON-serializable value. Conventionally `{ok: true|false,
  ...payload}`. `undefined` is `null`. The host MUST hand the caller the
  value itself — an object as an object, a string as a string — on every
  JS engine it runs; a host that returned an engine's textual rendering
  of an object instead of the object breaks every binding that reads a
  field. A value JSON cannot represent is an error.
- The host's MCP layer wraps the return value as the standard MCP
  `CallToolResult` (`{ body, isError }`).
- When the caller is `mcp_ui_runtime`, the [§3.10 auto-merge in
  `mcp_ui_dsl 1.3`](../../ui_dsl/1.3/03_Data_Binding.md)
  may merge top-level keys of the return value into runtime state —
  authors design return shapes accordingly.

Errors:

- `throw` propagates to the host as a tool error. The MCP `isError`
  flag is set on the wrapped result.

### 4.7.2 Execution Isolation

JS runs inside `flutter_js` (in-process JS interpreter). Each bundle
gets an **isolated context** — globals from one bundle do not leak
into another. The only host-provided global is `host` (next section).

## 4.8 JS Host Bridge — `host.<atom>.<verb>`

The `host` global is the JS tool's only path back to host capabilities.
It is structured by **atom** (coarse capability category) and
**verb** (the operation).

```
host.<atom>.<verb>(args) -> Promise<value>
```

Arguments cross as JSON. `undefined` crosses as `null`, and an object
property holding `undefined` is omitted. An argument — or any part of one —
that JSON cannot carry (a function, a symbol, a bigint, `NaN`, `±Infinity`,
a structure that contains itself) is never replaced by `null`: the host
refuses the call without running the verb, and the Promise rejects naming
where it sat. An atom may name the error itself — `kb` answers
`KB_INVALID_KEY` for the key and `KB_INVALID_VALUE` for anything else.

### 4.8.1 Atom Roster

The reference Studio host advertises:

| atom | Primary verbs | Use |
|------|--------------|-----|
| `mcp` | `callTool(name, args)` | **Most important.** Call any other MCP tool — host builtin, this bundle's own tools, other active bundles' tools. The single funnel. |
| `fs` | `read`, `write`, `list`, `mkdir`, `exists`, `delete` | Bundle-scope file I/O. Paths are relative to the bundle root. |
| `workspace` | `save`, `undo`, `redo`, `revert`, `history` | Workspace-level controls. |
| `ui` | `notify(text, severity)`, `dialog(spec)`, `prompt(question)` | Host UI interactions. |
| `agent` | `dispatch(target, message)`, `set_model(...)` | Multi-agent routing. |
| `bundle` | `current()` → `{id, name, version, shortId?, directory?}` | The bundle this tool runs inside. `id` · `name` · `version` are the manifest's; the rest are host extras. |
| `kb` | `get(key)` → value \| `null` · `put(key, value, {force?})` → `{ok: true}` \| `{ok: false, conflict: {value}}` · `list(prefix?)` → `[{key, value}]` · `delete(key, {force?})` → `{removed: bool}` \| `{ok: false, conflict: {value}}` · `conflicts()` → `[{key, mine, theirs}]` · `query(text, {topK?})` → hits | Durable key/value state **isolated per app** (see Isolation below), plus knowledge query where the host has a knowledge engine; a host without one refuses `query` by name. |
| `bus` | `emit(topic, data)`, `subscribe(topic, fn)` | Domain event bus. |

The atom catalog is **host-defined**, not spec-defined. This spec
fixes the bridge shape (`host.<atom>.<verb>(args) -> Promise<value>`)
and the gating mechanism (`requires.builtinAtoms`); the host
advertises which atoms it implements.

**Two atoms are fixed across hosts: `bundle` and `kb`.** A bundle runs on
more than one host — the marketplace cloud runner, AppPlayer, Studio —
and the person picks which. A host that offers either atom MUST offer the
verbs and return shapes in the table above; a bundle whose state or
identity read back in a different shape on another host would change
what the app does with that choice. `kb` state is the bundle's own app
data: it lives in the account-storage `app/<appId>` scope
([`20-account-storage.md`](../../platform/1.0/20-account-storage.md) §2)
where the host is signed in to one, and on the device where it is not.

`kb` rules every host follows:

- **Keys.** A key is a non-empty string. It MUST NOT start with `/`,
  contain `\` or NUL, or contain an empty, `.` or `..` segment when split
  on `/`. A host refuses such a key with an error and stores nothing. `/`
  is otherwise free for a bundle's own hierarchy. A host keeping state in
  account storage stores each key in the layout of
  [`20-account-storage.md`](../../platform/1.0/20-account-storage.md) §2.1.2,
  and refuses with `KB_INVALID_KEY` a key whose stored form is longer than
  the account holds — on every host, whether or not it is reachable.
- **Isolation.** The host keeps a bundle's keys under its `appId`
  ([`20-account-storage.md`](../../platform/1.0/20-account-storage.md)
  §2.1.2): `listing:<listingId>` when the bundle was installed from a
  marketplace listing, `bundle:<manifest.id>` otherwise. The host chooses
  it; the bundle never sees it and cannot address another app's keys.
- **`list(prefix?)`.** `prefix` is a string prefix, not a path segment.
  Entries come back in ascending key order, with the keys the bundle
  wrote.
- **Values.** Anything JSON can carry. A value it cannot is an error.
- **`query`.** A host without a knowledge engine refuses by name; it
  does not answer an empty result.
- **Lifetime.** State survives restarts. Uninstalling a bundle on a
  device clears that device's copy and does not delete the account's —
  the same app data belongs to the person's other devices and products.
- **Conflicts.** Each key is its own record. The host remembers the
  version it last read for each key and writes on that version. That
  memory lasts for the bundle's session on that host; a host whose calls
  share no session keeps it for one tool call. A key not read in that span
  is written without a check. When the stored value changed since, `put`
  and `delete` do not write and answer `{ok: false, conflict: {value}}`
  with the current value — the
  bundle knows what the value means, merges, and writes again.
  `put(key, value, {force: true})` overwrites deliberately. Writes made
  while offline that meet a conflict on reconnect are listed by
  `conflicts()` as `[{key, mine, theirs}]`; a host never picks one side
  on its own. A host with no other writer (no account storage) never
  produces a conflict, and answers the same shapes.
- **No store.** A host with neither account storage for the caller nor a
  device copy — an anonymous visitor on a cloud runner — refuses every
  verb with `KB_UNAVAILABLE` and the reason. It never writes to a shared
  bucket.
- **Errors.** `KB_INVALID_KEY`, `KB_INVALID_VALUE`, `KB_QUOTA_EXCEEDED`,
  `KB_VALUE_TOO_LARGE`, `KB_QUERY_UNAVAILABLE`, `KB_UNAVAILABLE`. Size and
  quota limits are the host's; exceeding them is `KB_VALUE_TOO_LARGE` or
  `KB_QUOTA_EXCEEDED`. A conflict is a result, not an error.

### 4.8.2 Permission Gate

```json
"requires": { "builtinAtoms": ["mcp", "fs", "ui", "workspace"] }
```

Atoms that the bundle does NOT declare are **not exposed** to its JS.
Calling `host.kb.query(...)` from a bundle that did not declare `kb`
MUST produce a `host.kb is undefined` error at the JS level. This is
both a security gate and an explicit-intent declaration the user can
inspect before activation.

## 4.9 `host.mcp.callTool` — The Single Funnel

```js
// This bundle's own tool — by its name.
const r1 = await host.mcp.callTool('gotoPage', { pageId: 'tools' });
// A host builtin tool.
const r2 = await host.mcp.callTool('studio.project.info', {});
// Another bundle's tool — by its full name.
const r3 = await host.mcp.callTool('app_builder.exportProject', {});
```

`callTool(name, args)` returns a `CallToolResult`-shaped object:

```js
{ body: <tool's return value>, isError: false }
```

Same-bundle, host-builtin, and cross-bundle calls all use this single
verb. The chat LLM uses the same MCP surface — JS tools and LLMs
share one tool table.

## 4.10 Wiring Reference

Tool **declarations** live in `tools[]`. Tool **invocation bindings**
(which UI slot calls which tool) live in `manifest.wiring.*` and
`manifest.chat.slashCommands[]`. See [`06_Wiring.md`](06_Wiring.md).

A wiring slot's `tool` field MAY name:

- a tool declared in this bundle's `tools[]`, by its `name`, or
- a host builtin tool name, or
- a tool declared in another active bundle, by its full
  `<bundleId>.<name>`.

The host resolves the name through its MCP tool registry at call
time. A wiring slot referencing an unresolved tool MUST fail at
activation (host error) or, less strictly, render the UI element in
a disabled state — host policy.

## 4.11 Conformance

A bundle MUST:

1. Declare `name` non-empty for every entry in `tools[]`.
2. Use unique `name` values within a single `tools[]`.
3. Declare `kind` on every entry, with a known value (`host` / `mcp` / `cloud` / `js` / `ts`).
4. For `kind: js`, ensure `target.entry` resolves to a file inside the
   bundle and `target.fn` exports a function.
5. For `kind: mcp` with `transport: stdio`, write a bundle file in `args` only
   as `${__dirname}/<path>` (§4.5.1) and ensure it names a file the bundle
   carries.
6. Give each `annotations` field the type of §4.2.1.

A host MUST:

1. Refuse to activate a bundle with duplicate `name` or `kind:
   unknown` entries.
2. Reject JS host-bridge calls to atoms not declared in
   `manifest.requires.builtinAtoms[]`.
3. Surface tool errors (`throw` in JS / non-2xx in cloud / non-zero
   stdio in mcp) as MCP `isError: true` results.
4. Resolve `${__dirname}` only as §4.5.1 says, and refuse the call when the
   file is missing or its real path leaves the installed directory.
5. Carry a tool's `annotations` unchanged to `tools/list` when it serves the
   tool, and never use a hint to remove a confirmation (§4.2.1).

A host MAY:

- Cache `kind: js` script compilation across calls within an
  activation.
- Coalesce identical `kind: cloud` requests.
- Apply a per-tool timeout from a host policy.
