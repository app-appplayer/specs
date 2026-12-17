# 09. Port Catalog

The `mcp_bundle` package ships a catalog of **capability-named
contracts** ("ports") that other packages and hosts implement. The
catalog is part of the package surface — bundle declarations indirectly
depend on these contracts because hosts back the JS host-bridge atoms
(see [`04_Tools.md`](04_Tools.md) §4.8) with port implementations.

This document is a **reference** — it lists every port the `mcp_bundle` package defines
under `lib/src/ports/`. The detailed Dart API
lives in source; this section anchors the names so they appear once
in the spec and so adopters know which contracts are stable.

References, in the `mcp_bundle` package:
- `lib/src/ports/ports.dart` (barrel export)
- `lib/ports.dart` (top-level barrel)

## 9.1 Catalog Layout

Ports are grouped by capability domain. The grouping mirrors the
barrel file's section headers.

### 9.1.1 Core Capability Ports

| Port | File | Role |
|------|------|------|
| `LlmPort` | `llm_port.dart` | LLM inference. Used by skills, agents. |
| `StoragePort` | `storage_port.dart` | KV-style host storage. |
| `MetricPort` / `MetricsPort` | `metric_port.dart` / `metrics_port.dart` | Metric emission + structured aggregation. |
| `EventPort` | `event_port.dart` | Domain event bus. |
| `ChannelPort` | `channel_port.dart` | Bidirectional messaging (Slack / Telegram / Discord / HTTP / WS / ...). |
| `ApprovalPort` | `approval_port.dart` | Human-in-the-loop approval. |
| `NotificationPort` | `notification_port.dart` | User-facing notifications. |
| `IngestPorts` | `ingest_ports.dart` | Document ingestion pipeline. |

`ChannelPort` carries `ChannelIdentity`, `ConversationKey`,
`ChannelEvent`, `ChannelResponse`, `ChannelCapabilities` — see
`channel_port.dart` for the full type set.

### 9.1.2 Knowledge / Data Ports

| Port | File | Role |
|------|------|------|
| `FactsPort` | `facts_port.dart` | Read / write fact triples. |
| `EntitiesPort` | `entities_port.dart` | Typed entity store. |
| `ClaimsPort` | `claims_port.dart` | Claim assertions with confidence + provenance. |
| `EvidencePort` | `evidence_port.dart` | Source evidence backing claims. |
| `CandidatesPort` | `candidates_port.dart` | Candidate generation + ranking. |
| `PatternsPort` | `patterns_port.dart` | Reusable pattern matching. |
| `SummariesPort` | `summaries_port.dart` | Pre-computed summaries. |
| `IndexPort` | `index_port.dart` | Vector / keyword indices. |
| `RetrievalPort` | `retrieval_port.dart` | Query → top-k results. |
| `AssetPort` | `asset_port.dart` | Binary / large-blob storage. |
| `ContextBundlePort` | `context_bundle_port.dart` | Composing context bundles for LLM calls. |
| `CollectionStoragePort` | `knowledge_ports.dart` | Generic typed collection store. |
| `DatasourceAdapter` (+ `FsAdapter` / `DbAdapter`) | `datastore_port.dart` | `fs.*` / `db.*` data-interface adapter contracts (datastore capability — platform spec `13-datastores`; impls in the `mcp_datastore*` packages). |

#### 9.1.2.1 Knowledge statement fields

A fact that puts a decision, task, question, state, fact or insight into
words carries three optional keys in `FactRecord.content`:

| Key | Type | Meaning |
|-----|------|---------|
| `statementKind` | string | One of `decision`, `task`, `question`, `state`, `fact`, `insight`. |
| `verbatim` | boolean | `true` when the statement text is the source's exact words (a quotation). |
| `emphasis` | boolean | `true` when the source stressed the statement (repetition, an intensifier, a correction). |

- All three are optional. A record without them is an ordinary fact; a
  reader MUST NOT infer a kind from its absence.
- A reader treats a `statementKind` outside the six values, and a `verbatim`
  or `emphasis` that is not boolean `true`, as absent.
- The key `kind` is not part of this convention: other facts use
  `content.kind` for their own meaning and a reader MUST NOT read it as a
  statement kind.
- `verbatim: true` is a claim about the source. A writer that extracts
  statements from a source SHOULD set it only after confirming the text occurs
  in the source.
- `EvidenceFragment` (the `EvidencePort` result) carries the same notions as
  fields: `type` takes one of the six kinds, with `verbatim`, `emphasis` and
  `entityHints` alongside, and `values`: the fragment's measured values by
  dimension (`{"severity": {"min": 3, "max": 3, "unit": "level",
  "scaleId": "severity", "label": "serious"}}`), read through the host's
  scales (§3.5 `Scale`).
- `ScaleAwareEvidencePort` (optional, beside `EvidencePort`):
  `extractFragmentsOnScales(content, mimeType, scales)` takes the host's
  scales as JSON. The words of the scales are read first, deterministically;
  only a fragment whose words name no band and that speaks of a scale's
  dimension may get a value chosen by a model, and then only one of that
  scale's band labels — never a free value. A host checks for it with `is`;
  a port without it extracts as before.

### 9.1.3 Profile / Decision Ports

| Port | File | Role |
|------|------|------|
| `AppraisalPort` | `appraisal_port.dart` | Score / evaluate candidates. |
| `DecisionPort` | `decision_port.dart` | Make a decision under policy. |
| `ExpressionPort` | `expression_port.dart` | Evaluate expression-language strings against a context. See [`11_Expression.md`](11_Expression.md). |
| `ProfileSummariesPort` | `profile_summaries_port.dart` | Per-profile metric aggregation. |

### 9.1.4 Skill Execution Ports

| Port | File | Role |
|------|------|------|
| `SkillRegistryPort` | `skill_registry_port.dart` | Register / look up skills. |
| `SkillRuntimePort` | `skill_runtime_port.dart` | Execute a skill's procedure graph. |

### 9.1.5 Operations Ports

| Port | File | Role |
|------|------|------|
| `WorkflowPort` | `workflow_port.dart` | Run a `WorkflowsSection` entry. |
| `PipelinePort` | `pipeline_port.dart` | Run a `PipelinesSection` entry. |
| `RunbookPort` | `runbook_port.dart` | Run a `RunbooksSection` entry. |
| `RunsPort` | `runs_port.dart` | Persist + query execution runs. |
| `ScheduleTriggerPort` | `schedule_trigger_port.dart` | Cron / interval triggers. |
| `AuditPort` | `audit_port.dart` | Audit log emission. |

### 9.1.6 Philosophy Ports

| Port | File | Role |
|------|------|------|
| `PhilosophyPort` | `philosophy_port.dart` | Read / apply philosophy entries. |
| `EthosStorePort` | `ethos_store_port.dart` | Persisted ethos records. `put`/`activate`/`getActiveEthosId` carry the scope-bound active pointer + provenance lifecycle (`payload.provenance{kind: anchor\|derived\|workaround, serves, validWhile}`, candidate→confirm) — governance contract in platform `07-knowledge-access.md` §ethos governance. |

### 9.1.7 IO Ports

| Port | File | Role |
|------|------|------|
| `IoDevicePort` | `io_device_port.dart` | Device I/O abstraction. |
| `IoPolicyPort` | `io_policy_port.dart` | Per-device policy enforcement. |
| `IoRegistryPort` | `io_registry_port.dart` | Device discovery / registration. |
| `IoAuditPort` | `io_audit_port.dart` | I/O-layer audit events. |
| `IoStreamPort` | `io_stream_port.dart` | Streamed I/O channels. |

### 9.1.8 Form Ports

| Port | File | Role |
|------|------|------|
| `FormPort` | `form_port.dart` | Generic form state. |
| `FormRendererPort` | `form_renderer_port.dart` | Render a form definition. |
| `FormTemplatePort` | `form_template_port.dart` | Reusable form templates. |

### 9.1.9 Analysis Ports

| Port | File | Role |
|------|------|------|
| `AnalysisPort` | `analysis_port.dart` | Analytical computation entry point. |
| `AnalysisDataSourcePort` | `analysis_datasource_port.dart` | Source for analytical inputs. |
| `AnalysisFunctionPort` | `analysis_function_port.dart` | Named analytical function. |

### 9.1.10 CeLM Ports

A guarded local execution loop over structured state: decide, act,
observe, verify, advance or stop. The contract exists to take planning
load off a language model, locally.

| Port | File | Role |
|------|------|------|
| `CelmPort` | `celm_port.dart` | Run a goal, observe, read progress, explain a conclusion. |
| `CelmPerceptionPort` | `celm_port.dart` | Read the world under a coverage declaration. |
| `CelmActuatorPort` | `celm_port.dart` | Perform a skill. |
| `CelmInterlockPort` | `celm_port.dart` | Gate an irreversible skill. |

A host supplies perception, actuators and — as soon as a loaded pack
contains an irreversible skill — an interlock. `CelmPort` itself is what
a caller holds.

The contract separates what was **measured** from what was **inferred**
in the type system (`ObservedConclusion` vs `JudgedConclusion`), and
seals the outcome into four cases so that "blocked" cannot be read as
"failed". Decoding refuses an unknown enum name rather than coercing it,
because a judged record arriving from a store as an observation is the
one corruption the separation exists to prevent.

### 9.1.11 UI / Flow / MCP Ports

| Port | File | Role |
|------|------|------|
| `UiPort` | `ui_port.dart` | UI activation entry point. |
| `FlowPort` | `flow_port.dart` | Flow execution entry point. |
| `McpPort` | `mcp_port.dart` | Bridge to the MCP wire protocol. |

### 9.1.12 Bundle Storage Ports

Where a bundle's own bytes live. Distinct from `StoragePort` (§9.1.1),
which is KV-style host storage for whatever a bundle wants to keep —
these are about the bundle itself.

| Port | File | Role |
|------|------|------|
| `BundleStoragePort` | `io/bundle_storage_port.dart` | URI-addressed bundle / asset I/O used by the loader and repository. |
| `BundleFileStore` | `io/bundle_file_store.dart` | One bundle's contents: `read` · `exists` · `write` · `delete` · `list`. Paths are bundle-root relative; absolute paths and `..` are rejected. |
| `BundleInstallStore` | `install/bundle_install_store.dart` | Where installed bundles live: enumerate · open · stage · promote · remove · lock (§10.5a). |
| `BundleStagingArea` | `install/bundle_install_store.dart` | A staged, not-yet-installed copy of one bundle. |

Reference implementations ship for both shapes — filesystem
(`FileBundleFileStore` / `FileBundleInstallStore`) and in-memory
(`MemoryBundleFileStore` / `MemoryBundleInstallStore`). The in-memory
pair is the reference for storage that has neither `rename` nor file
locks, which is every remote store.

**These ports are the reason a bundle is not tied to a filesystem.**
A host with no `dart:io` supplies its own implementations and the
install and read paths are unchanged.

A store MUST NOT assume a bundle path is a legal key in its own
namespace. Bundle paths are what the bundle format says they are —
including `.install.json`, which begins with a dot — and a store whose
keys are constrained (no leading dot, length caps, reserved prefixes)
has to **map** them, not reject them. Mapping is the store's business
and invisible above it.

An in-memory reference store accepts anything, so a store that only
tests against one will pass locally and fail against the real backend
on the first constrained key. Test the mapping against the backend's
actual rules.

## 9.2 Port-vs-Atom Relationship

Ports live in **Dart** — typed contracts implemented by host packages.
Atoms live in **JS** — runtime globals exposed to bundle scripts.

A typical host implements:

- one or more ports (e.g. `FactsPort`, `LlmPort`),
- a host MCP server registering builtin tools that delegate to those
  ports,
- a JS host-bridge that exposes the same surface under `host.<atom>`.

A bundle's JS does not import port classes — it talks to the atom
bridge. Hosts internally route atoms through ports. The two layers
share names by convention but are independently evolvable.

## 9.3 Port Stability

Ports under `dart/lib/src/ports/` are part of the **mcp_bundle public
surface**. Adding a port is additive; renaming or breaking a port's
method shape is a major-version event for the package.

This spec does not freeze each port's method signature — that is owned
by the Dart source. The spec freezes:

1. Port **names** as they appear in the catalog.
2. The package layout (`lib/src/ports/` within `mcp_bundle`).
3. The barrel file (`ports.dart`) as the single import surface.

Adopters may bind to ports by name knowing the catalog will grow but
not silently shed entries.

## 9.4 Where Ports Are Implemented

Ports are implemented by:

| Package | Implements |
|---------|------------|
| `mcp_llm` | `LlmPort`. |
| `mcp_knowledge` | `FactsPort`, `EntitiesPort`, `ClaimsPort`, `EvidencePort`, `CandidatesPort`, `SummariesPort`, `RetrievalPort`, `IndexPort`. |
| `mcp_knowledge_ops` | `WorkflowPort`, `PipelinePort`, `RunbookPort`, `RunsPort`, `ScheduleTriggerPort`. |
| `mcp_profile` | `AppraisalPort`, `DecisionPort`, `ExpressionPort`, `ProfileSummariesPort`. |
| `mcp_skill` | `SkillRegistryPort`, `SkillRuntimePort`. |
| `mcp_form` | `FormPort`, `FormRendererPort`, `FormTemplatePort`. |
| `mcp_analysis` | `AnalysisPort`, `AnalysisDataSourcePort`, `AnalysisFunctionPort`. |
| `mcp_celm` | `CelmPort`. Perception, actuator and interlock ports are supplied by the host. |
| `mcp_channel` | `ChannelPort`, `ExtendedChannelPort`. |
| `mcp_ingest` | `AsrPort`, `OcrPort`, `BinaryStoragePort`. |
| `mcp_io` | `IoDevicePort`, `IoRegistryPort`, `IoStreamPort`, `IoPolicyPort`, `IoAuditPort`. |
| `mcp_browser` | `BrowserEnginePort`, `BrowserContextPort`, `BrowserSearchPort`, `BrowserExtractionTemplatePort`, `BrowserDownloadPort`, `BrowserAuthProfilePort`, `BrowserPolicyPort`, `BrowserAuditPort`. |
| Host (AppPlayer / Studio) | `StoragePort`, `EventPort`, `NotificationPort`, `ApprovalPort`, `UiPort`, `FlowPort`, `McpPort`. |

This mapping is informational — implementers can re-shuffle ports
across packages as needed.

## 9.5 Conformance

A bundle MUST NOT depend on a specific port being implemented. The
correct dependency surface is `manifest.requires.builtinAtoms[]` and
`builtinTools[]` (see [`02_Manifest.md`](02_Manifest.md) §2.7). Ports
are an internal detail of how hosts back those declarations.

A host MAY implement any subset of the catalog; bundles that require
an atom whose backing port is missing MUST fail activation per
[`02_Manifest.md`](02_Manifest.md) §2.7 — regardless of whether the
port itself is "implemented" in some other sense.
