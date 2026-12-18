---
name: jumo-model-understanding
description: How to understand current Jumo 2.0 language and model concepts when drafting models, reviewing jumo-studio views, or implementing generated code. Covers static domains, runtime subsystems/services, use cases, layout regions, topology, bindings, generation stacks, validation, and common pitfalls.
triggers:
  - drafting Jumo models
  - interpreting Jumo model files
  - understanding jumo/model
  - understanding domain.mju
  - understanding behavior.mju
  - understanding architecture.mju
  - understanding binding.mju
  - understanding usecase.mju
  - understanding layout.mju
  - understanding topology.mju
  - understanding profile.mju
  - reading Jumo model files
  - implementing generated Jumo skeleton
  - reading AI_TASKS.md
---

# Jumo Model Understanding

Use this skill before drafting Jumo models, editing `jumo/model`, reviewing jumo-studio views, or implementing generated code from a Jumo model.

## Current Model Layout

The current canonical model root is `jumo/model/`. New projects use the Jumo 2.0 split between static design facts and runtime deployable boundaries.

Recommended 2.0 layout (see `project-organization.md` for full reference):

```text
jumo/model/
  architecture.mju              # root-level: layer + dependency_rule (cross-domain)
  profile.mju                   # generation strategy, not a domain fact
  static/
    <domain>/
      domain.mju                # struct, state, variant, event, message<command>, actor, interface
      module.mju                # module definitions with layer, owns, meta summary
      architecture.mju          # layer, dependency_rule (cross-domain only)
      module/                   # one directory per module (recommended)
        <module-a>/
          _mod.mju              # module header (meta, layer, depends, provides)
          items.mju             # items owned by the module (owns inferred from the dir)
        <module-b>/
          _mod.mju
          items.mju
      behavior.mju              # flow, scenario, lifecycle
      verify.mju                # verify cases for flows
      binding.mju               # implementation bindings (route, storage, config)
      rules.md                  # optional: natural language rules for codegen
    runtime/global/<file>.mju    # cross-subsystem orchestration flows; declare `domain <Name>` to override the Global path domain
  runtime/
    subsystem/
      <subsystem>/
        subsystem.mju           # uses service + uses module
        usecase.mju             # subsystem-level use cases
        layout.mju              # UI regions/windows/sections
    service/
      <service>/
        service.mju             # kind service<http> + uses module
        target.mju              # target + kind bin<http> + uses service
        assembly.mju            # optional: kind, scale, run
    topology.mju                # node, resource, network, bind, link
  jumo-layout.json
```

Key principles:
- `static/<domain>/module.mju` defines module ownership and layer — NOT `architecture.mju`
- `runtime/service/<service>/service.mju` declares the service (kind + uses module)
- `runtime/service/<service>/target.mju` declares the build target (`target <name> { kind bin<http> ... uses service <service> }`)
- A `service` can combine modules from multiple domains; `target` and `subsystem` inherit modules through `uses service` / `uses subsystem`
- `subsystem uses service` and `subsystem uses module` for composition
- Root `architecture.mju` only contains cross-domain `layer` and `dependency_rule`
- `binding.mju` is for implementation bindings (`bind interface|storage|config|view|deploy ...`); `target` goes in `runtime/service/`

## Model Concepts

All elements may carry a `meta` block for display labels, summaries, and tags.

### Core Syntax (verified with current CLI)

- `struct` is a domain concept. Fields use PascalCase types: `unique id: String`, `name: String`, `count: Int`, `created_at: DateTime`, `active: Boolean`. Use `unique` prefix for primary key fields. For lists: `tags: List<String>`.
- `message<command> Name { ... }` is the triggering message contract (legacy top-level `command` is rejected). Command messages commonly trigger flows. Field syntax: `name: String`, `task_id: String`.
- `event` is a domain fact emitted or consumed by flows. Fields use the same typed syntax as struct. Example: `event BackupCompleted { record_id: String snapshot_id: String }`.
- `actor` declares an actor and which commands it can trigger. Supports `meta` for labels. Example: `actor Admin { can CreateBackupTask can StartBackup }`. For system actors, add `access protocol<http>`.
- `interface` is the stable external entry contract. Protocol exposure is declared by `bind interface I by protocol<http> { ... }`; module `provides I` does not repeat the protocol. Supports `meta` for labels and summaries. An `entry`'s `output` may reference a `message<response>`, a plain `struct`, `List<Struct>`, or `Projection<...>` (`Projection<Struct>` / `Projection<List<Struct>>`) — `output SomeStruct` is a direct response, so wrapper response messages can be dropped. An `entry`'s `calls` is optional and defaults to `<entry>Flow`. **DTO/View principle**: query/aggregate views (counts summaries, status cards, `Returned` wrappers) are NOT strictly modeled — they live at the implementation layer; the model uses `List<Struct>` or `Projection<T>` to express "read shape of the domain", and code carries the concrete DTO fields. `Projection<T>` is only for non-trivial read shapes; plain lists use `List<Struct>`.
- `message<command> Name = BaseStruct { ... }` (and `message<response> Name = BaseStruct { ... }`) inherit all fields of `BaseStruct` and may add more. This shares request context (e.g. `requested_by`) across commands instead of repeating the field.
- `state` declares a state space with typed fields. Example: `state BackupRecordState { unique id: String status: String started_at: DateTime }`.
- `variant` declares tagged alternatives. Example: `variant BackupType { Full Incremental }`. Variants may have `meta`.
- `flow` describes orchestration using actors, responsibility lanes, entry triggers, signal triggers, and steps. Prefer binding the external command to the entry step: `flow BackupFlow { actor Admin step Start in Admin by StartBackup { ... next Persist } step<stop> Persist in Worker by BackupRequested { ... } }`. `in` may reference a declared lane or a flow participant directly. The first `by Command` is projected to `Flow.trigger`; a later `by Event` step starts an independent signal-driven sequence, and a later `by Command` step is a linear driver reached through an explicit `next` edge — never through source order. **Control flow is fully explicit: every normal step must terminate with `next <step>` / `match { }`, or be declared `step<stop>` / `step<exit>`; source order is layout only and `jumo verify` rejects a step with no explicit exit.** Flow-level `trigger` and `goto` are rejected; declare `step <Name> ... by <Trigger>` on the entry step and use `next`. React steps cannot declare `by`. Step data flow: `input X` reads an in-world dependency; `receive X from <source>` is retained for non-input producers (`from <Flow>` / `from <Op>` / `from <Step>`, e.g. `receive GatewayInitialConfig from GetGatewayInitialConfigFlow`); `receive X from input` is rejected. `create X` produces X locally; `emit E` sends E out. A step-level guard is `when <condition>` inside the step body; `on <Event>` is always an event handler (bare `on <Event>` is an empty handler, never an inferred guard). Flow `when <condition>` guards and `match` arm conditions use the same full condition syntax as `verify expect`, `invariant`, `region when`, step guards, and handler `when`: `==`, `!=`, `<`, `<=`, `>`, `>=`, `in [...]`, `is <Arm>`, `includes`, `matches`, `not_empty(x)`, `emitted`, `not_created`, `!`, `&&`, `||`, and parentheses. Handler conditions use `on <Event> when <condition> { ... }` (for example `when status is Paid && amount > 100`; bare lowercase paths resolve to event fields and qualified world paths resolve against the model).
- Concept convergence: all top-level model items carry `domain` + local `name` + `id()` and map collections are keyed by `id()` (usecases use `Subsystem.Usecase`); commands are `message<command>` (there is no separate top-level `command` item); data structs use `Struct` / `DesignModel.structs` (not `Concept` / `concepts`); `interface` is an inbound contract and `cap` is an outbound contract (both are contracts, but the two concrete concepts and keywords are intentionally kept separate); `Flow.trigger` is derived from the entry step's `by`; region view data uses one `bind view <Struct> to <Region>` concept (`ViewBinding`); `module provides Interface` carries no protocol (protocol lives only on `bind interface ... by protocol<...>`); network membership is derived from `Network.contains`; `Flow.actor()` is derived from `Flow.actors`; usecase grouping uses `Usecase.group`; usecase `on`/`trigger` are stored separately as `on_events` / `trigger_commands`; all `bind` forms live in `DesignModel.bindings: Vec<Binding>` with per-kind accessors; `service` uses `ServiceKind` / `ServiceSurface` (logical runtime entity shape) while `target` (physical artifact target) and `stack` (generation stack preset) use `TargetKind` / `TargetSurface`. `dataflow`, `topology`, `assembly`, `scenario`, `decision`, and `lexicon` are optional extension layers, not required for basic modeling.
- `module` describes ownership, responsibility, and layer assignment. Syntax: `module Name { layer Application meta { summary zh "..." } }`. In the directory-per-module layout, `owns` is inferred from file placement and can be omitted; `responsible_for` / `not_responsible_for` are rejected — express responsibility in `meta { summary ... }`.
- `layer` and `dependency_rule` in root `architecture.mju` define the system's layered architecture. Validation rules: `dependency_rule` layer references must be declared, and when the model declares a layer vocabulary `module.layer` must match a declared layer; `module.depends` on an item resolves to its owner module before layer checks; same-layer dependencies are allowed; cross-layer dependencies follow rule direction transitively; `X -> none_external` forbids cross-layer dependencies from X and conflicts with an explicit outgoing `X -> Y` edge.
- Capability semantics have four layers: `cap` is the outbound contract; `struct implements cap` and `module implements cap` declare model implementations (the validator checks cap/interface existence); `target cap_adapter.<cap> = <Adapter>` is the target-level concrete adapter binding stored in `TargetSettings.cap_adapters` (validator checks the cap exists and value is non-empty; adapter value may be an external adapter name and is not required to resolve to a module). Readiness treats a declared adapter as Ready and blocks called caps without an adapter unless a concrete adapter binding is present.
- `scenario` is an optional display sample, not part of the execution chain. Validator checks participants, step source/target, step event (declared event, command, or query) and `alt` condition syntax; it does not require a `communicate` declaration on structs.
- `dataflow` is explicit when declared. When the model declares no explicit `dataflow`, `DesignModel::effective_dataflows()` derives `Derived<Flow>Dataflow` from flows (trigger, storage write/read, cap call, emit) and readiness / verify / observe consume this effective entry; explicit dataflow declarations take precedence.
- `usecase` uses `on <UiEvent>` (responses to events) and `trigger <Command|Query>` (active backend calls). `screen` and `group` are canonical (`page`/`diagram` rejected). Region interactions only use `on <op> emit <UiEvent>`.
- `verify` blocks assert flow correctness. Syntax: `verify Name for flow FlowName { given { ... } when Command expect { ... } }`. In `given`, only `=` assignments are accepted; verify assertions use `emitted Event` (not `event Event`); `ensure_no_violation lifecycle|invariants|permissions` is checked by the runner. Mock outcomes support `-> Event { ... }`, `-> timeout`, `-> failure Identity`, and `-> retry N -> Event { ... }` (must fit the call retry policy). For `op<async>` calls the runner dispatches the declared `ack` event before the result event.

## File Responsibilities

| File | Primary content |
|------|-----------------|
| `static/<domain>/domain.mju` | `struct`, `state`, `variant`, `message<command>`, `event`, `actor`, `interface` |
| `static/<domain>/module.mju` | `module` declarations with `layer`, `owns`, `meta { summary ... }` |
| `static/<domain>/behavior.mju` | `flow`, `scenario`, `lifecycle` |
| `static/<domain>/verify.mju` | `verify` cases for flows |
| `static/<domain>/binding.mju` | implementation bindings (route, storage, config) |
| `architecture.mju` (root) | `layer`, `dependency_rule` (cross-domain) |
| `runtime/subsystem/<name>/subsystem.mju` | `subsystem` with `uses service` + `uses module` |
| `runtime/subsystem/<name>/usecase.mju` | `usecase` blocks for the subsystem |
| `runtime/service/<name>/service.mju` | `service` with runtime kind `service<http>` / `worker<queue>` / `web` / `client<desktop>` + `uses module` |
| `runtime/service/<name>/target.mju` | `target <name> { kind bin<http> ... uses service <service> }` build target |
| `runtime/topology.mju` | `node`, `resource`, `network`, `link`, `bind` |
| `profile.mju` | generation stacks (`stack <Name> for <Domain> { ... }`) |

**Critical distinction**: `module.mju` (static) declares logical module ownership. `service.mju` (runtime) declares deployable process boundary. `target.mju` declares build/compile target for that service and inherits modules with `uses service <service>` (or `uses subsystem <subsystem>` for UI targets). Do NOT put `target` in `binding.mju`.

## Domain Package Split

For small domains, keep core facts in `static/<domain>/domain.mju`. When the domain grows, split by module owner, provider, or responsibility while keeping every file in the same static domain directory:

```text
jumo/model/static/control/
  domain.mju                    # domain overview or index
  module.mju                    # layer, module declarations (owns inferred or explicit)
  user-facing-interface.mju     # user/admin interfaces, entries, messages, entry flows
  agent-facing-interface.mju    # agent/daemon interfaces, entries, messages
  enrollment.mju                # Enrollment-owned facts and flows
  identity.mju                  # Identity-owned facts
  session.mju                   # session/lease/heartbeat facts
  actors.mju                    # actors crossing several modules
```

In the directory-per-module layout, file placement **does** define ownership: a non-package module declared in `module/<name>/_mod.mju` (the only module in its directory) owns every ownable item in sibling files under that directory, so `owns` lists can be omitted. A `module<interface>` is a provider module and may `provides` multiple `interface` contracts; the provided interfaces and their entry messages can live in the matching interface directory.

For file-style modules (module header plus items in one file, or several modules sharing a package directory), explicit `owns StructName` remains the ownership source of truth.

## Use Cases

Runtime subsystem use cases belong beside the subsystem declaration, for example `jumo/model/runtime/subsystem/backup/usecase.mju`. Root/platform use cases can live in `runtime/usecase.mju` only when they are explicitly cross-subsystem.

```mju
usecase ViewDailyAuditReport {
  meta {
    label zh "查看每日审计报告"
    label en "View Daily Audit Report"
    summary zh "监管者查看每日访问审计统计和异常明细。"
  }

  actor DataSec.Regulator
  trigger DataSec.ViewDailyAuditReport
  outcome DataSec.DailyAuditReport
  flow DataSec.DailyAuditReportViewing
  scenario DataSec.DailyAuditReportReview
  verify DataSec.DailyAuditReportViewed
}
```

Use cases are traceability nodes, not containers for architecture. Do not put use cases under `Architecture`; put them in `usecase.mju` at the correct system or subsystem scope.

## Subsystems

Runtime subsystem declarations compose services and may also use static modules directly. They do not own modules, services, or concepts.

```mju
subsystem Backup {
  meta {
    label zh "备份子系统"
    label en "Backup Subsystem"
  }

  uses module Foundation.BackupService, Foundation.RestoreService
  uses service backup-api
  uses module Foundation.BackupInspection
}
```

In `jumo-studio`, `runtime/subsystem/<name>/usecase.mju` and `layout.mju` are loaded as the subsystem's `System.<Name>` scope. `service` entries are runtime composition facts; they should make the subsystem visible, but a service-only subsystem must not open an empty static layer diagram unless it also uses modules.

## Static Module Kinds

Use specialized module kinds to make static responsibility explicit:

- `module<entity>` owns domain entities, states, aggregates, and value objects.
- `module<logic>` owns business rules, policies, calculations, and domain logic.
- `module<service>` owns static application/service orchestration. It is not a runnable process.
- `module<interface>`, `module<repository>`, `module<adapter>`, `module<worker>`, `module<pipeline>`, and `module<ui>` keep their protocol, persistence, integration, async, dataflow, and UI meanings.

Studio layer diagrams group by `layer` first and use `module<kind>` only as a secondary visual bucket inside the same layer. UI/interface buckets sit higher, logic sits above entity, and entity/service buckets sit lower. Do not move modules across layers just to group them by kind.

## Runtime Services

Use `service` for runnable entities such as HTTP APIs, web sites, daemons, workers, and BFFs. Do not use `module<service>` to mean a process; `module<service>` is a static logical module and must still be interpreted through its layer.

```mju
service warp-insight-admin {
  kind service<http>
  exposes Control.AgentControlInterface
  uses module Control.AdminApplication
}

subsystem WarpInsightAdmin {
  uses service warp-insight-admin
}
```

## Layout Regions

Layout views use `region` elements. Plain `region Name` is the default generic region and remains valid for compatibility. Prefer typed regions when the UI intent is known:

```mju
region<page> ViewDailyAuditReportScreen {
  meta {
    label zh "查看每日审计报告"
    label en "View Daily Audit Report"
  }
  orientation grid
  contains DailyAuditReportFilterBar { area: filter, row: 1, col: 1, col_span: 2, width: fill }
  contains DailyAuditFindingList { area: findings, row: 2, col: 1, width: fill, height: fill }
  layout fill_remaining
}

region<section> DailyAuditFindingList {
  orientation vertical
  repeat DailyAuditFindingRow for finding in DailyAuditFindingView
  layout scrollable
}

bind view System.AccessAudit.DailyAuditFindingView to DailyAuditFindingRow
```

Supported region kinds are `region`, `page`, `window`, and `section`. Supported orientation values are `vertical`, `horizontal`, and `grid`. `contains` may carry placement attributes such as `area`, `row`, `col`, `row_span`, `col_span`, `width`, `height`, and `align`. Nested region placement can be expressed in `.mju`; studio may also store manual view coordinates in `jumo-layout.json`.

## Dataflows

`dataflow` is valid current syntax. It belongs most often in `architecture.mju`. Explicit dataflow declarations take precedence; when a model has no explicit dataflow, `DesignModel::effective_dataflows()` derives flow-based dataflows for readiness, design verify, and runtime observation (`Derived<Flow>Dataflow`).

```mju
dataflow CheckoutDataFlow {
  stage<message> SubmitOrder
  stage<flow> Checkout
  stage<storage> OrderStore
  stage<cap> PaymentGateway

  edge<trigger> SubmitOrder -> Checkout {
    data SubmitOrder
  }

  edge<write> Checkout -> OrderStore {
    data Order
  }

  edge<call> Checkout -> PaymentGateway {
    data PaymentIntent
  }
}
```

Stage kinds include `actor`, `message`, `event`, `struct`, `storage`, `flow`, `cap`, `module`, `transform`, `gateway`, `external`, and `resource`. Edge modes include `read`, `write`, `transform`, `call`, `return`, `emit`, `trigger`, `publish`, and `consume`.

## Topology And Targets

Topology models logical nodes, resources, network zones, and links:

```mju
node CustomerDataVault

resource PrimaryPostgres {
  kind sqldb<postgres>
}

network AppServiceNetwork {
  ingress internal_only
  trust_level internal
  contains CustomerDataVault
}

bind Backup.CustomerDataVault to CustomerDataVault with topology

link<network> AppServiceNetwork -> AuditNetwork
```

Named service targets belong under `runtime/service/<name>/target.mju`. Platform/root targets belong under `runtime/target.mju`:

```mju
target custody-api {
  kind bin<http>
  crate = custody-api
  uses service custody-service
}
```

Generation stacks match a domain and target kind explicitly: `stack HttpRust for Global { target kind bin<http> language = rust ... }`.

## Metadata

Most top-level elements can carry `meta` with `label zh`, `label en`, `summary zh`, and tags. Tags use the `tags "a","b","c"` form (single tag can be `tags "platform"`; `tag` is rejected):

```mju
actor PlatformOperator {
  meta {
    label zh "平台运营"
    label en "Platform Operator"
    summary zh "平台方负责日常运营的人员。"
    tags "platform"
  }

  can ViewDashboard
}

struct BackupTask {
  meta {
    label zh "备份任务"
    label en "Backup Task"
    summary zh "定义一个文件备份任务的配置。"
    tags "backup", "scheduled"
  }

  unique id: String
  name: String
  source_paths: List<String>
  schedule: String
  status: String
}
```

All top-level model items carry an explicit `domain: String` + local `name: String` and expose `id()` (`domain.name`); all top-level map collections (including `lifecycles`, `verifies`, `decisions`, `generation_stacks`, and topology `nodes` / `resources` / `networks`) are keyed uniformly by that `id()`. Subsystem usecases use `Subsystem.Usecase` (the `System.` prefix is stripped from the usecase domain). `Target` separately uses the `TargetId` type (`<domain>:<name>` or `<domain>:<kind>:<surface>`) as its key because it belongs to the physical artifact layer.

Each model item carries `source: SourceInfo` (line number, optional source path, and leading `//` comment) instead of scattered `line_no` fields or a `DesignModel.comments` map. UI role is represented by `ItemRole` and read through `is_ui()`; `module` derives it from `ModuleKind::Ui`, while `struct` / `message` / `state` / `flow` / `interface` / `failure_policy` store `item_role`.

Use metadata for display labels, summaries, aliases, and tags. Keep model identity stable in English/PascalCase names and put localized text in `meta { ... }`. Metadata belongs to each item itself (`item.meta`), including nested entries such as interface entries, dataflow nodes, and capability operations — there is no separate `DesignModel.metadata` map keyed by names. Field types use PascalCase: `String`, `Int`, `DateTime`, `Boolean`, `List<Type>`.

A canonical-naming lexicon lives in the model root `dictionary.mju` and unifies spelling across the model. `term` names the canonical spelling; `aliases` list historical/alternative spellings. Validation scans identifiers and meta display text, emitting non-fatal warnings for any alias usage:

```mju
lexicon {
  term Gateway { aliases "GateWay", "WarpGateway", "WarpGateWay" }
  term Agentd  { aliases "WarpAgentd" }
}
```

Convenience defaults (omit to get the default, keep to override):
- `label en` — omitted English label falls back to the humanized item name (`AgentControlCommand` -> `Agent Control Command`).
- module responsibility — express it in `meta { summary zh "..." }`; `responsible_for` / `not_responsible_for` are rejected.
- `entry calls` — defaults to `<entry>Flow`.
- `entry input` — defaults to the entry name.
- flow entry trigger — always declared on the entry step: `step <Name> ... by <Trigger>` (flow-level `trigger` is rejected).
- `config` owner — always typed: `config Name for service <service> { ... }` (`for <bare>` is rejected).

## Validation Loop

```bash
jumo init /tmp/example
jumo verify jumo/model
jumo verify --allow-empty-verify jumo/model
jumo-code diff <project>
jumo-code align <project> --check
```

Use `jumo init` as the current syntax reference when uncertain. Verify small edits frequently. For early design models that have no `verify` block yet, run `jumo verify --allow-empty-verify <path>` (design-only parse/validation).

## Old → New Syntax Conversion (removed syntax)

The parser rejects removed syntax directly with `SYNTAX-REMOVED:<rule>` and a canonical example. `jumo migrate <project>` performs deterministic rewrites for the auto-convertible rows; items marked manual need a human edit.

| Old | Canonical | Rule ID | Auto |
|---|---|---|---|
| `bind X by ...` / `bind X to sqldb<...>` / `bind Cfg to file<...>` / `bind A.B to Region` / `bind target to Node` | `bind interface|storage|config|view|deploy ...` | `DEP-BIND-SUBTYPE` | yes |
| `impl Struct for Region` | `bind view Domain.Struct to Region` | `DEP-VIEW-IMPL` | yes |
| region `on <op> call <X>` | `on <op> emit <UiEvent>` + usecase binding | `DEP-REGION-CALL` | manual |
| dataflow `node<kind> X` | `stage<kind> X` | `DEP-DATAFLOW-NODE` | yes |
| `key value` settings / `contains X { area: header }` | `key = value` / `area = header` | `DEP-SETTING-EQUALS` | yes |
| `command Name { ... }` | `message<command> Name { ... }` | `DEP-COMMAND-MESSAGE` | yes |
| usecase `page X` / `diagram G` | `screen X` / `group G` | `DEP-USECASE-SCREEN` / `DEP-USECASE-GROUP` | yes |
| usecase `trigger X` where X is an event | `on X` (commands/queries stay `trigger X`) | `DEP-USECASE-TRIGGER-KIND` | infer by symbol |
| flow-level `trigger X` | entry `step <Name> ... by X` | `DEP-FLOW-TRIGGER` | yes |
| `goto Step` | `next Step` | `DEP-FLOW-GOTO` | yes |
| `receive X from input` | `input X` | `DEP-STEP-INPUT` | yes |
| step body `lane L` | `step Name in L` | `DEP-STEP-LANE` | yes |
| `call X with { ... }` | `call X { ... }` | `DEP-CALL-WITH` | yes |
| `responsible_for` / `not_responsible_for` | `meta { summary zh "..." }` | `DEP-MODULE-RESPONSIBILITY` | yes (first summary) |
| `meta tag "x"` | `tags "x"` | `DEP-META-TAG` | yes |
| `equals/gt/gte/lt/lte/contains/matches(...)` conditions | infix `==`, `>`, `>=`, `<`, `<=`, `includes`, `matches` | `DEP-CONDITION-PREDICATE` | yes |
| verify `event X` | `emitted X` | `DEP-VERIFY-EVENT` | yes |
| `target<bin,http> name { ... }` | `target name { kind bin<http> ... }` | `DEP-TARGET-HEADER` | yes |
| `storage Name<kind> for Target { ... }` | `storage Name for Target { kind <kind> ... }` | `DEP-STORAGE-HEADER` | yes |
| `profile P for D { ... }` (old keyword) | `stack P for D { ... }` | `DEP-STACK-KEYWORD` | yes |
| `stack P for D.target<k,s> { ... }` | `stack P for D { target kind k<s> ... }` | `DEP-STACK-MATCH` | yes |
| `provides I by protocol<p>` | `provides I` (protocol on `bind interface I by protocol<p>`) | `DEP-PROVIDES-PROTOCOL` | yes |
| `target { modules ... }` duplicating a service | `uses service <service>` (remove `modules`) | `DEP-TARGET-MODULES` | when sets match |
| `config C for svc { ... }` | `config C for service svc { ... }` | `DEP-CONFIG-OWNER` | yes |

Notes:
- `given` only supports `=` (`given { X.field = value }`); comparisons belong in `expect`/`ensure`. `given X >= 1` is rejected (`GIVEN-ASSIGN-ONLY`) and must be rewritten manually with a concrete value.
- `ensure_no_violation lifecycle|invariants|permissions` is executed by `jumo verify` (formerly parsed as an opaque predicate).
- Usecase identity is `Subsystem.Usecase` for files under `runtime/subsystem/<subsystem>/` (short name allowed inside that subsystem; cross-subsystem references use the qualified `Subsystem.Usecase`). Duplicate short names across subsystems are allowed.
- Settings and attributes use `key = value` everywhere (target/stack/config/storage/region/interface `actor_identity`).

## Common Pitfalls

| Mistake | Why It Fails | Fix |
|---------|--------------|-----|
| `struct<domain> Name { id: str }` | `struct<domain>` is supported, but lowercase types (`str`, `int`) are not | Use `struct Name { id: String }` or `struct<domain> Name { id: String }` with PascalCase types |
| `message<command> Name { }` | `message<command>` is the canonical form | Keep `message<command>`; legacy `command` is rejected |
| `interface Name { entry X }` | Interface entries are declared inside interface bindings (`bind interface Name by protocol<http> { entry X { ... } }`) | Check `binding.mju` entry syntax |
| `handler on X { call Y }` in flow | Handler-level flow constructs are not in current CLI | Use `actor`/`trigger`/`creates`/`step`/`create` in flows |
| `meta { ... }` inside `struct<domain> { id: str }` | `meta` works inside `struct` (including annotated forms), while lowercase types are rejected | Use `struct` or `struct<domain>` with `meta` and PascalCase types |
| `service kind bin<http>` / `site<web>` / `app<desktop>` | runtime kind `service<http>` / `web` / `client<desktop>` (`worker<queue>` for workers) | `DEP-SERVICE-KIND` | yes |
| `target<bin,http> name { modules X }` | header angle params and `modules` duplication were removed | Use `target name { kind bin<http> ... uses service <service> }` |
| `list<str>` or `list: List<str>` | Lowercase generic types not supported | Use `List<String>` |
| Force all domain facts into a large `domain.mju` | Navigation and module ownership become hard to review | Split files inside the same domain package |
| Put new models under `static/domain/<domain>` or `runtime/system/<name>` | These are invalid 2.0 draft paths | Use `static/<domain>` and `runtime/subsystem/<name>` |
| Use lowercase field types like `str`, `int` | Current CLI expects PascalCase | Use `String`, `Int`, `DateTime`, `Boolean` |
| Omit `unique` on primary key fields | ID fields need `unique` prefix for identity tracking | Write `unique id: String` instead of `id: String` |

## Do

- Treat source `.mju` files as authoritative; generated summaries are navigation aids.
- Use `struct` (or `struct<domain>` / `struct<config>` / `struct<ui>`) with PascalCase field types (`String`, `Int`, `DateTime`, `Boolean`, `List<Type>`).
- Use `unique` prefix for primary key fields.
- Use `meta` blocks for Chinese/English display labels, summaries, and tags; prefer the `tags "a","b","c"` list form for multiple tags.
- Prefer one module per directory (`module/<name>/_mod.mju` + `items.mju`) so `owns` can be inferred instead of declared.
- Prefer `output SomeStruct` over one-field `message<response> XReturned { field: SomeStruct }` wrapper messages.
- Use `message<command> Name = BaseStruct { ... }` to share repeated request fields (e.g. `requested_by`).
- Run `jumo verify` after every model edit — verify incrementally, one concept at a time.
- Use `jumo init` as the current syntax reference when uncertain about supported syntax.
- To install a lightweight CLI without GUI dependencies: `cargo install --path jumo-studio --no-default-features --bin jumo` (or run `jumo-studio/scripts/install-jumo-cli.sh`).
- Put module definitions in `static/<domain>/module.mju` — NOT `architecture.mju`.
- Put build targets in `runtime/service/<name>/target.mju` — NOT `binding.mju`.
- Put service declarations in `runtime/service/<name>/service.mju` with runtime kind (`kind service<http>`, `kind worker<queue>`, `kind web`, `kind client<desktop>`) + `uses module`.
- Put subsystem declarations in `runtime/subsystem/<name>/subsystem.mju` with `uses service` + `uses module`.
- Put flows in `behavior.mju`, verify cases in `verify.mju`, domain concepts in `domain.mju`.
- Keep root `architecture.mju` only for cross-domain `layer` and `dependency_rule`.
- Use `module Name { layer X meta { summary zh "..." } }` syntax; in the directory-per-module layout omit `owns` (inferred).
- `actor can Name` accepts command messages and `message<query>`; `usecase trigger` only accepts command/query (events use `usecase on`).
- `usecase` supports `screen <Region>` and `group <Name>` for UI association and diagram grouping (use `on <UiEvent>` for responses, `trigger <Command|Query>` for backend calls).
- Region interactions only use `on <op> emit <UiEvent>`; `on <op> call ...` is rejected.
- `verify` supports list literals (`["a", "b"]`), `emitted Event.field == value`, condition operators `==`, `!=`, `&&`, `||`, `<=`, `<`, `>=`, `>`, `includes`, `matches`, `not_empty(x)`, and `ensure_no_violation lifecycle|invariants|permissions`.
- `profile.mju` is parsed and validated by `jumo verify`/`readiness` as a model source; syntax: `stack <Name> for <Domain> { target kind <kind><surface> language = rust ... }` (top-level `profile` is rejected).

## Do Not

- Do not use lowercase field types (`str`, `int`, `datetime`) — use PascalCase (`String`, `Int`, `DateTime`).
- Do not assume `message<command>`, `actor<human>`, `struct<domain>`, `region<page>` are unsupported — current CLI supports them; keep angle-bracket forms consistent with the parser.
- Do not put `target` in `binding.mju` — put it in `runtime/service/<name>/target.mju`.
- Do not name the static module file `architecture.mju` — use `module.mju`.
- Do not put `layer` inside modules in `module.mju` — use `module Name { layer X }` syntax.
- Do not use `handler on`, `call`, `match`, `ensures` inside flows — use `actor`/`trigger`/`creates`/`step`/`create`.
