# 03. Sections

This document defines the 19 content sections of an `McpBundle`. Each
is **optional** at the bundle root. Their JSON shapes are listed here;
the five newest knowledge / tool sections (`tools`, `facts`,
`workflows`, `pipelines`, `runbooks`) get their own documents — see
[`04_Tools.md`](04_Tools.md) and
[`05_Knowledge_Sections.md`](05_Knowledge_Sections.md). The portability
contract (`requires`) is defined in [`02_Manifest.md`](02_Manifest.md)
§2.7 and surfaces here as a typed top-level section accessor.

Reference, in the `mcp_bundle` package: `lib/src/models/`.

## 3.1 Section Roster

| # | Section | Detailed in | Inline key |
|---|---------|-------------|-----------|
| 1 | `ui` | [§3.3](#33-uisection) + [`mcp_ui_dsl 1.3`](../../ui_dsl/1.3/) | `ui` |
| 2 | `flow` | [§3.4](#34-flowsection) + the MCP Flow DSL spec | `flow` |
| 3 | `skills` | [§3.5](#35-skillsection) | `skills` |
| 4 | `assets` | [§3.6](#36-assetsection) | `assets` |
| 5 | `knowledge` | [§3.7](#37-knowledgesection) | `knowledge` |
| 6 | `bindings` | [§3.11](#311-bindingsection) | `bindings` |
| 7 | `tests` | [§3.12](#312-testsection) | `tests` |
| 8 | `policies` | [§3.13](#313-policysection) | `policies` |
| 9 | `profiles` | [§3.8](#38-profilessection) | `profiles` |
| 10 | `philosophy` | [§3.9](#39-philosophysection) | `philosophy` |
| 11 | `agents` | [§3.10](#310-agentssection) | `agents` |
| 12 | `facts` | [`05_Knowledge_Sections.md`](05_Knowledge_Sections.md) §5.1 | `facts` |
| 13 | `workflows` | [`05_Knowledge_Sections.md`](05_Knowledge_Sections.md) §5.2 | `workflows` |
| 14 | `pipelines` | [`05_Knowledge_Sections.md`](05_Knowledge_Sections.md) §5.3 | `pipelines` |
| 15 | `runbooks` | [`05_Knowledge_Sections.md`](05_Knowledge_Sections.md) §5.4 | `runbooks` |
| 16 | `tools` | [`04_Tools.md`](04_Tools.md) | `tools` |
| 17 | `requires` | [`02_Manifest.md`](02_Manifest.md) §2.7 + [§3.14](#314-requiressection) | `requires` |
| 18 | `factGraphSchema` | [§3.15](#315-factgraphschema) | `factGraphSchema` |
| 19 | `factGraphSection` | [§3.16](#316-factgraphsection) | `factGraphSection` |
| 20 | `behavior` | [§3.18](#318-behaviorsection) | `behavior` |
| 21 | `organization` | [§3.19](#319-organizationsection) | `organization` |

(Note: `requires` is also documented as a manifest field in §2.7 of
the manifest doc — both views describe the same shape.)

(Numbering is for navigation; section presence order in
`presentSections` is fixed by the bundle root — see
[§1.3](01_Bundle_Schema.md#13-presentsections-walk).)

## 3.2 Common Section Pattern

Every typed section MUST:

- expose a `schemaVersion` field defaulting to `"1.0.0"`;
- be safe to omit entirely from the bundle root (absent = "no
  declarations of this kind");
- round-trip through `fromJson(json).toJson() == json` for every key
  the spec defines.

A section SHOULD:

- expose an `isEmpty` / `isNotEmpty` accessor in its model class;
- expose `findById(id)` / `findByName(name)` lookups when its entries
  carry stable identifiers.

## 3.3 `UiSection`

Reference: `models/ui_section.dart`.

The canonical UI representation is the on-disk `ui/` reserved folder
(see [`07_Resources.md`](07_Resources.md)). Each `ui/<rel>.json` file
maps to a `ui://<rel>` MCP resource URI.

The typed `pages` / `widgets` / `theme` / `navigation` / `state` fields
on `UiSection` are **deprecated** (round-trip-only forward-compat for
legacy bundles) and slated for removal in a future spec patch.
Authoring tools MUST write under `ui/` instead of inline. The
`UiSection.raw` field (in the `mcp_bundle` package) preserves the raw
inline map so unknown keys survive a load-save cycle.

```json
"ui": {
  "schemaVersion": "1.0.0",
  "pages": [...],         // deprecated
  "theme": { ... },       // deprecated
  "navigation": { ... }   // deprecated
}
```

The matching folder layout:

```
<bundle>.mbd/
├── manifest.json
└── ui/
    └── app.json    ← mcp_ui_dsl 1.3 ApplicationDefinition
```

## 3.4 `FlowSection`

Reference: `models/flow_section.dart`.

Carries flow definitions that follow the MCP Flow DSL contract.

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | string | Default `"1.0.0"`. |
| `flows` | `FlowDefinition[]` | Flow definitions (id, name, trigger, steps, inputs, output, retry). |
| `sharedState` | object | Variables accessible across flows. |
| `errorHandlers` | `ErrorHandler[]` | Pattern-matched error handlers. |

Flow execution semantics belong to the flow DSL spec; the bundle only
carries the definitions.

## 3.5 `SkillSection`

Reference: `models/skill_section.dart`.

Skill module definitions for `mcp_skill`. Each module is a procedure
graph with rubrics.

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | string | Default `"1.0.0"`. |
| `modules` | `SkillModule[]` | Skill modules. |
| `config` | `SkillConfig?` | Shared LLM defaults / timeout / retry. |

`SkillModule` exposes 12 fields:

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | **MUST** be unique within the section. |
| `name` | string | Display name. |
| `version` | string | Default `"1.0.0"`. |
| `description` | string? | — |
| `provider` | string? | — |
| `inputs` | `SkillParameter[]` | Typed input parameters. |
| `output` | `SkillOutput?` | Output schema + optional `claims[]`. |
| `procedures` | `SkillProcedure[]` | Procedure graph (steps, conditions, error handlers). |
| `triggers` | `SkillTrigger[]` | Activation triggers (`explicit` / `intent` / `pattern` / `event`). |
| `capabilities` | string[] | Required capabilities. |
| `mcpTools` | `McpToolRef[]` | Required external MCP tools. |
| `knowledgeSources` | `KnowledgeSourceRef[]` | RAG source references. |
| `rubric` | `SkillRubric?` | Evaluation criteria. |
| `scales` | `Scale[]` | The scales of the skill's domain: which words name which value ranges on a dimension. Omitted when empty. |

A **scale** says, for one dimension, which words name which value ranges,
so a qualitative word ("sky blue", "serious") is read, compared and spoken
as a value whatever model wrote it. A skill defines the scales of its
domain; a profile sets the resolution its agent speaks them at (§3.8); a
workspace may add words and examples as facts of type `scale` in the same
shape.

| `Scale` field | Type | Description |
|-------|------|-------------|
| `scaleId` | string | **MUST** be non-empty and unique within the skill. |
| `dimension` | string | What is measured (`color`, `severity`); the key of a fact's measured value. |
| `unit` | string | The unit of every value on the scale (`deg`, `level`). Values in different units are not compared. |
| `bands` | `ScaleBand[]` | The named ranges. |

| `ScaleBand` field | Type | Description |
|-------|------|-------------|
| `label` | string | The band's name (`sky blue`); counts as an English word. **MUST** be non-empty. |
| `min`, `max` | number | The closed range in the scale's unit. `min` **MUST NOT** exceed `max`. |
| `level` | int? | Resolution, `0` (coarsest, default) upward. |
| `words` | `{lang: string[]}`? | The words naming the band by language code (`en`, `ko`, `ja`, `zh`; `*` for any). |

```json
"scales": [
  {
    "scaleId": "severity", "dimension": "severity", "unit": "level",
    "bands": [
      { "label": "minor", "min": 1, "max": 1, "words": { "ko": ["경미"] } },
      { "label": "serious", "min": 3, "max": 3, "words": { "en": ["major"] } }
    ]
  }
]
```

```json
"skills": {
  "modules": [
    {
      "id": "summarize",
      "name": "Summarize Document",
      "inputs": [
        { "name": "text", "type": "string", "required": true }
      ],
      "procedures": [
        {
          "id": "main",
          "name": "summarize",
          "steps": [
            { "id": "p", "action": { "type": "prompt", "prompt": "Summarize: ${inputs.text}" } }
          ]
        }
      ]
    }
  ]
}
```

### 3.5.1 Skill procedure steps

A `SkillProcedure` runs as **one forward pass** over `steps[]`.

**Order and flow**

- Steps run in array order. A step `id` MUST be non-empty and unique within
  the procedure.
- `entryPoint`, when present, MUST be the `id` of the first step. Execution
  always starts at the first step.
- `next[]` has at most one entry. With one entry the step continues at that
  step instead of the following one; the target MUST be a **later** step in
  the array. A step with no `next` continues at the following step, or ends
  the procedure if it is the last.
- `onError`, when present, is the `id` of a later step that runs when this
  step fails; the steps between are skipped. Without `onError`, a failed step
  fails the procedure.
- A `next`, `onError` or `goto` that names an unknown step, the step itself or
  an earlier step makes the procedure invalid. A host MUST refuse it at
  registration and MUST NOT run it in a different order.

**Guards.** `condition` is one expression ([11 §11.8](11_Expression.md)).
When it is falsy the step is skipped: it produces no result and flow continues
at the following step (not at `next`).

**Failure.** A step fails when its action raises an error, when a `tool` step's
result has `isError: true`, or when a `loop` exceeds its limit. `validate`
fails as the claims port reports.

**Results and templates.** A step that runs stores its result; later steps
read it as `steps.<id>.result` ([11 §11.6](11_Expression.md)). Text fields
marked "templated" use the `${...}` interpolation of
[11 §11.7](11_Expression.md). In `args` and `filters`, which hold maps and
lists to any depth, a string that is **exactly one** `${...}` takes the value
of that expression with its type (a number stays a number, a list a list);
every other string is rendered as text. An expression that fails renders as
the empty string. A model's JSON reply is read with `parseJson`
([11 §11.5](11_Expression.md)).

**Choosing a procedure.** A module may hold several procedures. A run names
the one it wants by `id`; without a name the first runs. A name that no
procedure carries is an error, not a fallback to the first.

**Step types.** `action.type` is one of the following. Keys not listed for a
type are ignored. A host that does not execute a type MUST refuse the
procedure at registration.

| type | keys | meaning |
|------|------|---------|
| `prompt` | `prompt` (templated; `template` is accepted as a synonym), `systemPrompt`, `model`, `temperature`, `maxTokens`, `tools` (names), `extractClaims` (`none`, `rules`, `llm` or `hybrid`) | One LLM call; the reply is the result. `extractClaims` chooses how claims are drawn from the reply: `none` draws none and makes no further LLM call, `rules` uses patterns only, `llm` and `hybrid` may call the model again. Without the key the host's setting applies (default `hybrid`); any other value makes the procedure invalid. |
| `tool` | `toolRef` (`tool` is accepted as a synonym), `args` (templated) | One tool call; the content is the result; `isError: true` fails the step. |
| `retrieve` | `query` (templated), `retrieverRef`, `filters`, `maxResults` | One retrieval. |
| `validate` | none | Checks the claims produced so far. |
| `transform` | `expression` | Evaluates one expression; the value is the result. |
| `branch` | `cases[]` of `{when, goto}`, `default` | Evaluates the `when` expression of each case in order. The first truthy case continues at its `goto` step (a later step); when none is truthy flow continues at `default` if given, otherwise at the following step. The result is `{"taken": <step id or null>}`. |
| `loop` | `over` (expression yielding a list) **or** `while` (expression), `as` (name, default `item`), `maxIterations` (integer; required with `while`), `steps[]` (the nested body) | Runs the nested steps once per element (`over`) or while the expression is truthy (`while`). In the body the element is `loop.<as>` and the index is `loop.index`. The result is the list of the body's last result per iteration. Each iteration, and each nested step, counts against the run budget. More iterations than `maxIterations`, or than the host limit when that is lower, fails the step. |
| `output` | `value` (expression or templated text) | Ends the procedure. The evaluated `value` is the procedure's returned value. |

The nested `steps[]` of a `loop` follow the same rules as a top-level
procedure (forward flow, `condition`, `onError`) and may not contain a `loop`.

**Returned value.** The returned value is delivered as `SkillResult.output`.
When the module declares `output.schema`, a host MAY validate it; a value that
does not conform fails the `output` step. Claims named in `output.claims` are
produced as before. A procedure without an `output` step returns no value;
claims, actions and the rest are unchanged.

**Conformance.** A host MUST execute `prompt`, `tool`, `retrieve`, `validate`,
`transform`, `branch`, `loop` and `output` and the flow rules above, or refuse
the procedure at registration with a message naming the step.

## 3.6 `AssetSection`

Reference: `models/asset.dart`.

Static asset declarations (images, fonts, files). Distinct from the
`assets/` reserved folder which carries the binary data. The section
declares **what** assets exist; the folder carries the bytes.

| Field | Type | Description |
|-------|------|-------------|
| `assets` | `Asset[]` | Individual asset declarations. |
| `directories` | `AssetDirectory[]` | Glob-pattern directory inclusions. |
| `bundles` | `AssetBundle[]` | Grouped asset bundles with load strategies. |

Each `Asset`:

| Field | Type | Description |
|-------|------|-------------|
| `id` | string? | Optional stable identifier. |
| `path` | string | **MUST** — relative path under `assets/`. |
| `type` | enum [`AssetType`](#361-assettype) | Asset kind. |
| `mimeType`, `encoding`, `content`, `contentRef`, `hash`, `size`, `metadata` | various | Descriptive fields. |

### 3.6.1 `AssetType`

```
image | icon | font | audio | video | json | text | binary |
template | style | file | unknown
```

Each variant has a `commonMimeTypes` accessor in the reference
implementation.

### 3.6.2 `LoadStrategy`

```
eager | lazy | preload | unknown
```

For `AssetBundle.loadStrategy`. Defaults to `lazy`.

## 3.7 `KnowledgeSection`

Reference: `models/knowledge.dart`.

RAG sources + retriever + index configuration.

| Field | Type | Description |
|-------|------|-------------|
| `sources` | `KnowledgeSource[]` | Document collections / web / API / DB / directory / git sources. |
| `retriever` | `RetrieverConfig?` | Retrieval mode (`similarity` / `keyword` / `hybrid` / `mmr`), topK, min score, rerank, hybrid weights. |
| `index` | `IndexConfig?` | Index type (`memory` / `faiss` / `pinecone` / `qdrant` / `weaviate` / `chroma`). |

Each `KnowledgeSource` carries `chunking` (`fixedSize` / `sentence` /
`paragraph` / `semantic` / `recursive`) and `embedding` configuration.

```json
"knowledge": {
  "sources": [
    {
      "id": "docs",
      "name": "Product Docs",
      "type": "documents",
      "documents": [
        { "id": "intro", "title": "Intro", "content": "...", "format": "markdown" }
      ],
      "chunking": { "strategy": "paragraph", "chunkSize": 512 },
      "embedding": { "model": "text-embedding-3-small" }
    }
  ],
  "retriever": { "mode": "hybrid", "topK": 5 },
  "index": { "type": "faiss" }
}
```

## 3.8 `ProfilesSection`

Reference: `models/profile_section.dart`.

System-prompt building blocks. A `ProfileDefinition` collects
`ProfileContentSection[]` — named content blocks with priority and
optional condition expressions.

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | string | Default `"1.0.0"`. Per common pattern (§3.2). |
| `profiles` | `ProfileDefinition[]` | Profile definitions. |

A `ProfileDefinition` carries `id`, `name`, `description?`, `version`,
`sections`, `capabilities`, `variables`, `metadata`, and `scales`:

| Field | Type | Description |
|-------|------|-------------|
| `scales` | `{scaleId: int}` | The resolution this profile's agent speaks each scale at: the highest band `level` it uses (`{"color.hue": 1}`: "sky blue", not "cerulean"). A value is spoken in the finest band at or below it. Levels **MUST** be `>= 0`. Omitted when empty; a scale not listed is spoken at every level. |

```json
"profiles": {
  "schemaVersion": "1.0.0",
  "profiles": [
    {
      "id": "engineer",
      "name": "Engineer",
      "version": "1.0.0",
      "sections": [
        { "name": "role", "content": "You are a careful engineer.", "priority": 100 },
        { "name": "style", "content": "Prefer terse answers.", "priority": 50 }
      ]
    }
  ]
}
```

## 3.9 `PhilosophySection`

Reference: `models/philosophy_section.dart`.

Guiding principles paired with applied examples and counter-examples.
**Distinct from `policies`** — philosophy captures *why* and *what to
learn from*, policy captures *what to enforce*.

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | string | Default `"1.0.0"`. Per common pattern (§3.2). |
| `philosophies` | `Philosophy[]` | Philosophy definitions. |

| Field on `Philosophy` | Description |
|-----------------------|-------------|
| `id`, `name`, `statement` | **Required** identity + the one-or-two-sentence principle. |
| `rationale` | Optional — *why* the principle exists. |
| `examples`, `counterexamples` | `PhilosophyExample[]` — `description / context? / source?`. |
| `school` | Optional category (`engineering`, `design`, ...). |
| `confidence` | 0.0-1.0 confidence in the principle. |
| `metadata` | Free-form. |

```json
"philosophy": {
  "schemaVersion": "1.0.0",
  "philosophies": [
    {
      "id": "no-magic-numbers",
      "name": "No Magic Numbers",
      "statement": "Every numeric constant deserves a name.",
      "examples": [{ "description": "RETRY_LIMIT = 3" }],
      "counterexamples": [{ "description": "for (i = 0; i < 3; i++) {...}" }]
    }
  ]
}
```

## 3.10 `AgentsSection`

Reference: `models/agent_section.dart`.

Agent **definitions** — static descriptions of agents the host runtime
can instantiate. Each agent binds a role to four-axis knowledge assets
(profiles / skills / facts / philosophies) plus runtime config (model,
tools, behavior).

The bundle carries the definition only; the host owns instantiation.

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | string | Default `"1.0.0"`. Per common pattern (§3.2). |
| `agents` | `AgentDefinition[]` | Agent definitions. |

| Field on `AgentDefinition` | Description |
|----------------------------|-------------|
| `id`, `name`, `role` | **Required**. |
| `description` | Optional. |
| `profileIds`, `skillIds`, `factSourceIds`, `philosophyIds` | The four axes — string id arrays referencing the corresponding sections. Unresolved ids produce validator warnings, not errors. |
| `systemPrompt` | Additional fragment appended after profile content. |
| `model` | `AgentModelConfig` — `provider`, `model`, `temperature`, `topP`, `maxTokens`, `options`. |
| `tools` | string[]? — tool names this agent may invoke. `null` = host default. |
| `behavior` | `AgentBehaviorConfig` — `turnLimit`, `timeoutMs`, `maxRetries`, `parallelTools`, `options`. |
| `metadata` | Free-form. |

```json
"agents": {
  "schemaVersion": "1.0.0",
  "agents": [
    {
      "id": "reviewer",
      "name": "Code Reviewer",
      "role": "reviewer",
      "profileIds": ["engineer"],
      "skillIds": ["review-pr"],
      "philosophyIds": ["no-magic-numbers"],
      "model": { "provider": "anthropic", "model": "claude-opus-4-7" },
      "behavior": { "turnLimit": 10, "timeoutMs": 30000 }
    }
  ]
}
```

## 3.11 `BindingSection`

Reference: `models/binding.dart`.

Cross-section data binding declarations.

| Field | Type | Description |
|-------|------|-------------|
| `bindings` | `DataBinding[]` | `{ id, source, target, direction, transform?, condition?, debounceMs? }`. |
| `sources` | `DataSource[]` | Source descriptors. |
| `computed` | `{[name]: ComputedValue}` | Computed value definitions. |

`BindingDirection`: `oneWay` (default) / `twoWay` / `oneTime` / `unknown`.

## 3.12 `TestSection`

Reference: `models/test_section.dart`.

Bundled test suites + fixtures + global test config. Authoring-time
QA — hosts MAY ignore at install. Used by editors / CI integrations
that want to run bundled tests against the host's tool surface.

## 3.13 `PolicySection`

Reference: `models/policy.dart`.

Decision / validation policy rules. Each `Policy` carries `rules[]`
plus a `priority` (0-100, higher first) and `enabled` flag.

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | string | Default `"1.0.0"`. Per common pattern (§3.2). |
| `policies` | `Policy[]` | Policy definitions. |

## 3.14 `RequiresSection`

Reference: `models/requires_section.dart`.

Portability contract — the host capabilities the bundle needs to
function. Two parallel lists. The complete authoring guidance lives in
[`02_Manifest.md`](02_Manifest.md) §2.7; this section is the typed
top-level mirror reachable through `bundle.requires`.

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | string | Default `"1.0.0"`. Per common pattern (§3.2). |
| `builtinAtoms` | string[] | Coarse atom-category requirements (`mcp`, `fs`, `ui`, `workspace`, `kb`, `agent`, `bus`, `bundle`, ...). |
| `builtinTools` | string[] | Specific host-tool name requirements (`studio.workspace.save`, ...). |

Both lists are **strict gates** — see
[`02_Manifest.md`](02_Manifest.md) §2.7 for activation refusal rules.

```json
"requires": {
  "schemaVersion": "1.0.0",
  "builtinAtoms": ["mcp", "fs", "ui"],
  "builtinTools": ["studio.workspace.save"]
}
```

## 3.15 `factGraphSchema`

Reference: `models/fact_graph_schema.dart`.

Type definitions for entities / relations / facts. Used by validators
when bundle data references typed graph elements.

| Field | Type | Description |
|-------|------|-------------|
| `entityTypes` | `EntityTypeDefinition[]` | `{ name, properties[], requiredProperties[], extendsType?, isAbstract }`. |
| `relationTypes` | `RelationTypeDefinition[]` | Relation type defs. |
| `factTypes` | `FactTypeDefinition[]` | Fact type defs. |

Distinct from `factGraphSection` (instance data) and from the
top-level `facts` section (atomic SPO triples — see
[`05_Knowledge_Sections.md`](05_Knowledge_Sections.md) §5.1).

## 3.16 `factGraphSection`

Reference: `models/fact_graph_section.dart`.

Instance data for the fact graph — entities, facts, relations,
summaries, policies — embedded inline or referenced externally.

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | string | Default `"1.0.0"`. Per common pattern (§3.2). Additive to the legacy `version` field — both round-trip independently. |
| `version` | string | Default `"1.0.0"`. Legacy version field preserved for backward compatibility with bundles authored before `schemaVersion` was added. |
| `mode` | enum `FactGraphMode` | `embedded` / `referenced` / `hybrid`. |
| `embedded` | `EmbeddedFactGraphData?` | `entities[]`, `facts[]`, `relations[]`, `summaries[]`, `policies[]`. |
| `external` | `ExternalFactGraphRef?` | Reference to an external fact graph. |
| `extraction` | `ExtractionConfig?` | Configuration for extracting facts from documents. |

## 3.17 Cross-Section References

A section MAY reference ids declared in another section:

| Reference | From | To |
|-----------|------|-----|
| `AgentDefinition.profileIds[]` | `agents` | `profiles[*].id` |
| `AgentDefinition.skillIds[]` | `agents` | `skills.modules[*].id` |
| `AgentDefinition.factSourceIds[]` | `agents` | `knowledge.sources[*].id` (or `facts[*].id`, host-defined) |
| `AgentDefinition.philosophyIds[]` | `agents` | `philosophy.philosophies[*].id` |
| `SkillModule.knowledgeSources[*].sourceId` | `skills` | `knowledge.sources[*].id` |
| `OrgMember.agentId` | `organization` | `agents[*].id` |
| `OrgTask.skillIds[]` | `organization` | `skills.modules[*].id` |
| `OrgTrigger.start` (`process`) | `organization` | `behavior.definitions[*].id` |
| `BehaviorStepDef.assignee` | `behavior` | `organization.members[*].id` |
| `BehaviorStepDef.gate.approvers[]` | `behavior` | `organization.members[*].id` or `organization.workspaces[*].id` |
| `wiring.*[*].tool` | `manifest.wiring` | `tools.tools[*].name` (or host builtin) |
| `chat.slashCommands[*].tool` | `manifest.chat` | `tools.tools[*].name` (or host builtin) |

Unresolved references produce **warnings** at validation time. The
host MAY refuse activation when a wiring slot references a missing
tool — see [`06_Wiring.md`](06_Wiring.md) §6.7.


## 3.18 `BehaviorSection`

Reference: `models/behavior_section.dart`.

Declarative **behavior definitions** — an ordered list of guarded steps the host
execution engine runs. Distinct from `agents[*].behavior` (`AgentBehaviorConfig`
— an agent's runtime knobs: turn limit, timeout); a `BehaviorSection` is a
serializable step graph, not runtime config.

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | string | Default `"1.0.0"`. |
| `definitions` | `BehaviorDefinition[]` | The behavior definitions. |

| Field on `BehaviorDefinition` | Description |
|-------------------------------|-------------|
| `id`, `name` | **Required** identity. |
| `description` | Optional. |
| `steps` | `BehaviorStepDef[]` — the ordered steps. |
| `metadata` | Free-form. |

| Field on `BehaviorStepDef` | Description |
|----------------------------|-------------|
| `id` | **Required** — unique within the definition. |
| `do` | Optional action invocation map (`{tool, args}` \| `{skill, inputs}` \| `{kind, ref, args}`); the host engine interprets it. Absent = a guard-only step. |
| `when` | Optional guard expression over run state. Absent → always proceed. |
| `then` | Map of the stringified guard result → outcome (`proceed`, `skip`, `wait`, `stop`, `goto:<id>`, or a host-registered outcome). `""` is the default route. |
| `dependsOn` | Step ids that must complete before this one. |
| `onFailure` | Step id to jump to when the action fails. Absent → the run fails. |
| `assignee` | Optional member id (`organization.members[*].id`) responsible for the step. An id that does not resolve in this bundle produces a warning. |
| `gate` | Optional `{kind, approvers?}` — `kind` is `approval` \| `philosophy` \| `quality`; `approvers` is a string[] of member or workspace ids who may approve (empty or absent = an open gate). The gate is data about who decides, not an expression, so it is not folded into `when`/`then`. Steps without the two fields keep today's contract. |

The host kernel maps these to its execution engine; this section is the
**serializable carrier only**, omitted when null so existing bundles round-trip
byte-identical.

```json
"behavior": {
  "schemaVersion": "1.0.0",
  "definitions": [
    {
      "id": "deploy-flow",
      "name": "Deploy Flow",
      "steps": [
        { "id": "build", "do": { "tool": "ci.build", "args": {} }, "then": { "": "proceed" } },
        { "id": "test", "do": { "skill": "run-tests" }, "dependsOn": ["build"], "onFailure": "rollback" },
        { "id": "ship", "when": "test.passed", "do": { "tool": "ci.deploy" }, "dependsOn": ["test"] }
      ]
    }
  ]
}
```

## 3.19 `OrganizationSection`

Reference: `models/organization_section.dart`.

The **organization configuration** a bundle carries so any host opens the same
organization: workspaces (a tree), their members, task definitions and
triggers. Processes are not repeated here — a process is a
[`behavior`](#318-behaviorsection) definition and an agent member points at an
[`agents`](#310-agentssection) definition. The section holds **definitions
only**; task state and run history live in the host's store.

| Field | Type | Description |
|-------|------|-------------|
| `schemaVersion` | string | Default `"1.0.0"`. Per common pattern (§3.2). |
| `workspaces` | `OrgWorkspace[]` | Workspace properties. |
| `members` | `OrgMember[]` | People and agent members. |
| `tasks` | `OrgTask[]` | Task definitions. |
| `triggers` | `OrgTrigger[]` | Event-to-start rules. |

| Field on `OrgWorkspace` | Description |
|-------------------------|-------------|
| `id`, `kind`, `title` | **Required**. `kind` is a host-chosen classification string; the format gives it no meaning. |
| `locale`, `timezone` | Optional strings (BCP 47 / IANA names; not checked). |
| `parentId` | Optional id of the parent workspace — builds the organization tree. The parent may live in **another bundle**, so it is not required to resolve here. |
| `leadMemberId` | Optional. The unit's lead; MUST be a `members[*].id` of this section. |
| `memberIds` | string[] — `members[*].id` that belong to this workspace. |
| `shares` | `OrgShare[]` — `{to, kinds?}`: what this workspace opens read-only to `to` (a workspace id, possibly in another bundle). `kinds` is a string[] of host-defined statement kinds; **absent means every kind** (there is no wildcard value, and an empty array is invalid). Not transitive. |
| `archivedAt` | Optional ISO-8601 UTC time. Present = archived (inactive, everything kept). |
| `createdAt` | Optional ISO-8601 UTC time. |
| `presentation` | Free-form map of display hints (chart layout, sort order). No rule reads it. |

| Field on `OrgMember` | Description |
|----------------------|-------------|
| `kind` | **Required**: `person` \| `agent`. |
| `id`, `displayName` | **Required**. |
| `tags` | string[]. |
| `email`, `roleLabels` | Person only. Informational — authority comes from approval designation, not labels. |
| `accounts` | Person only. `OrgAccount[]` — `{source, uid}`: the outside accounts a person signs in with to be this member (`source` names the identity source, for example `hub`; `uid` is the subject that source names the person by). Both are **required** non-empty strings. An account is login proof, not identity — the member `id` is the identity — and one `{source, uid}` belongs to at most one member of the section. Absent or empty: the member is reached only through an invitation the host issues. |
| `agentId` | Agent only. The `agents[*].id` this member runs as. The definition is not copied. |
| `credentialRef` | Agent only. An opaque reference to a credential held by the host; never the secret itself. |

| Field on `OrgTask` | Description |
|--------------------|-------------|
| `id`, `workspaceId`, `kind`, `title` | **Required**. `kind`: `oneOff` \| `recurring` \| `sustained`. |
| `assignees` | string[] — `members[*].id`. |
| `skillIds` | string[] — `skills.modules[*].id`. |
| `inputs` | Free-form map. |
| `schedule` | `{cron, timezone?}`. Required when `kind` is `recurring`. |
| `dueAt` | Optional ISO-8601 UTC time. |

| Field on `OrgTrigger` | Description |
|-----------------------|-------------|
| `id`, `workspaceId` | **Required**. |
| `on` | **Required** `{event, when?}` — the event kind and an optional condition expression. |
| `start` | **Required** `{kind, ref}` — `kind` is `process` (a `behavior.definitions[*].id`) or `task` (a `tasks[*].id`). |

Validation: ids are unique within each list; `workspaceId`, `leadMemberId`,
`memberIds`, `assignees` and a `task` start target MUST resolve inside the
section; a `parentId` cycle among the section's own workspaces is an error;
an account with an empty `source` or `uid`, the same `{source, uid}` on two
members, or `accounts` on an `agent` member is an error;
`agentId`, `skillIds` and a `process` start target that do not resolve produce
**warnings** (the definition may live in a shared pool bundle, §3.17).

Omitted when null, so bundles without the section round-trip unchanged.

```json
"organization": {
  "schemaVersion": "1.0.0",
  "workspaces": [
    { "id": "sales", "kind": "org", "title": "Sales", "parentId": "company",
      "leadMemberId": "kim", "memberIds": ["kim", "helper"],
      "shares": [{ "to": "support" }, { "to": "legal", "kinds": ["decision"] }] }
  ],
  "members": [
    { "kind": "person", "id": "kim", "displayName": "Kim", "email": "kim@example.com",
      "accounts": [{ "source": "hub", "uid": "u_8f3a" }] },
    { "kind": "agent", "id": "helper", "displayName": "Helper", "agentId": "reviewer" }
  ],
  "tasks": [
    { "id": "weekly-report", "workspaceId": "sales", "kind": "recurring", "title": "Weekly report",
      "assignees": ["helper"], "schedule": { "cron": "0 9 * * 1", "timezone": "Asia/Seoul" } }
  ],
  "triggers": [
    { "id": "on-deal", "workspaceId": "sales", "on": { "event": "deal.closed" },
      "start": { "kind": "process", "ref": "deal-flow" } }
  ]
}
```
