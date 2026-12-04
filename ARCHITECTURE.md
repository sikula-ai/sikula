# Architecture

> **Keeping this document current:** every structural change (new agent, new tool, new state field,
> loop change) requires an update here. The document intentionally refers to class and file names
> rather than behaviour so that stale references are immediately obvious.

---

## Component map

| Component | File | Responsibility |
|---|---|---|
| `Orchestrator` | `core/orchestrator.py` | Drives the loop; owns the agent registry and tool instances |
| `AnalystAgent` | `agents/analyst_agent.py` | Reads task + project context, produces an implementation prompt |
| `PlannerAgent` | `agents/planner_agent.py` | Breaks the implementation prompt into ordered steps; populates `state.plan` |
| `ImplementerAgent` | `agents/implementer_agent.py` | Runs the configured LLM as an autonomous agent; the agent reads/writes files directly |
| `ReviewerAgent` | `agents/reviewer_agent.py` | Read-only review of implementation; checks completeness, logical correctness, semantic consistency, dead members, and shared function scope |
| `SecurityReviewerAgent` | `agents/security_reviewer_agent.py` | Read-only security review after the review phase; independent of `run_review`; blocking issues feed back to implementer; warnings logged non-blocking |
| `TestWriterAgent` | `agents/test_writer_agent.py` | Writes and updates unit tests after review/security phases complete; configured to target test source directories |
| `DeliveryPreparationAgent` | `agents/delivery_preparation_agent.py` | Read-only delivery-plan and split-proposal authoring assistant; returns structured drafts for deterministic parsing and never mutates delivery artifacts |
| `FixerAgent` | `agents/fixer_agent.py` | Runs the configured LLM as an autonomous agent to fix build or test errors |
| `FileTool` | `tools/file_tool.py` | Read / write files; enforces sandbox whitelist for direct file-tool calls |
| `GitTool` | `tools/git_tool.py` | `diff_head(paths=None)` — called by reviewer, security_reviewer, and test_writer agents to obtain the live diff when `state.review_diff` is not set; optional project-relative paths constrain the diff with literal Git pathspecs, while absolute and parent-traversing paths fail closed |
| `DeliveryQuarantineTool` | `tools/delivery_quarantine_tool.py` | POSIX-only, descriptor-relative move of one audited agent-created ordinary-untracked file into persistent private quarantine; physical removal is reserved for explicit cleanup/delete |
| `BuildTool` | `tools/base_tool.py` | **Abstract interface** for platform build systems — implement per platform |
| `GradleBaseTool` | `tools/gradle_tool.py` | Shared Gradle mechanics (`_run`, `run_check`, `is_build_config_file`); subclassed by Android and JVM variants |
| `AndroidGradleTool` | `tools/gradle_android_tool.py` | `BuildTool` implementation for Android / Gradle |
| `JvmGradleTool` | `tools/gradle_jvm_tool.py` | `BuildTool` implementation for JVM backends (Spring Boot, Quarkus, Micronaut, …) |
| `MavenTool` | `tools/maven_tool.py` | `BuildTool` implementation for Maven projects; auto-detects `mvnw` or `mvnw.cmd` |
| `NodeTool` | `tools/node_tool.py` | `BuildTool` implementation for Node.js / TypeScript / JavaScript projects; detects npm/pnpm/yarn/bun |
| `PythonTool` | `tools/python_tool.py` | `BuildTool` implementation for Python / pytest |
| `CargoTool` | `tools/cargo_tool.py` | `BuildTool` implementation for Rust / Cargo; failed `cargo test` output is reduced with Cargo-aware failure-block extraction before generic diagnostic truncation |
| `XcodeTool` | `tools/xcode_tool.py` | `BuildTool` implementation for iOS / Xcode |
| `InitAgent` | `agents/init_agent.py` | Generates `.sikula/guidelines.md` from codebase analysis; called by `cmd_init()` only — not part of the orchestrator loop |
| `LLMClient` | `core/llm_client.py` | Abstract interface: `generate()` for single-shot text; `run_readonly_agent()` for read-only autonomous agents; `run_agent()` for autonomous file-editing agents; built-in clients emit content-free invocation-attempt observations without changing provider execution |
| `LLMUsage` helpers | `core/llm_usage.py` | Provider-neutral validation and aggregation for bounded invocation counts, elapsed time, character counts, outcomes, and optional provider-reported token usage |
| `PRSummary` helpers | `core/pr_summary.py` | Side-effect-free, allowlist-only PR-ready Markdown projection for completed isolated task and review-fix state with a publishable commit; rejects non-publishable states and omits raw audit text, unsafe paths, and provider content |
| `ContractCheck` helpers | `core/contract_check.py` | Deterministic implementation-contract readiness checks for Markdown/plain-text task files; `sikula run` stores a warning-only state snapshot and `sikula contract check --write-report` explicitly writes report artifacts |
| `StructuredOutput` helpers | `core/structured_output.py` | Side-effect-free schema-aware extraction of one unambiguous top-level JSON object from LLM output while rejecting malformed, nested, or multiple response candidates |
| `DeliveryAuthoring` helpers | `core/delivery_authoring.py` | Side-effect-free parser and derived-path helpers for delivery prepare authoring drafts, including bounded inherited source-task constraints and source-asset assignments |
| `DeliveryObligations` helpers | `core/delivery_obligations.py`, `core/delivery_source_accounting.py` | Deterministic lossless source-fragment identities, exhaustive source accounting, and bounded source-bound obligation records |
| `DeliveryPrepareWriter` helpers | `core/delivery_prepare_writer.py` | Deterministic source-artifact writer for parsed delivery authoring drafts; binds generated plans to a source-task fingerprint, blocks unresolved constraints, preserves source-task asset declarations, and renders `plan.yaml` plus unit task files with readiness checks, plan validation, overwrite guards, and rollback |
| `DeliveryAssetAssignment` helpers | `core/delivery_asset_assignment.py` | Deterministic source-to-unit asset completeness, canonical alias matching, exact declaration rendering, and rendered-contract verification for prepare and amendment flows |
| `DeliveryConstraintContext` helpers | `core/delivery_constraint_context.py` | Strict validation, integrity fingerprinting, and deterministic agent-prompt projection for a delivery child's bounded inherited constraints and parent-plan correlation |
| `DeliveryAmendment` helpers | `core/delivery_amendment.py` | Fingerprinted split proposals, assembly-based dependency guards, no-write preview, transactional plan/unit and assembly publication, idempotent recovery, and append-only amendment events |
| `DeliveryHandoff` helpers | `core/delivery_handoff.py` | Versioned, fingerprinted, privacy-safe unit handoff artifacts consumed by later dependency units |
| `DeliveryAssembly` helpers | `core/delivery_assembly.py` | Dependency-ordered result integration plus bounded delivery-owned artifact commits, with ancestry-preserving outcomes, temporary-index tree construction, and compare-and-swap direct-ref updates |
| `TaskAsset` helpers | `core/task_assets.py` | Deterministic local task-asset parsing, path canonicalization, answer mapping, and asset-manifest line rendering used by contract preparation |
| `MarkdownDocument` helpers | `core/markdown_document.py` | Shared CommonMark structure and source-range projection used where task and contract boundaries must preserve exact Markdown blocks |
| `Worktree` helpers | `core/worktree.py` | Shared low-level git/worktree operations used by run, review, cleanup/delete, and init CLI surfaces; command-specific state mutation stays in the owning command layer |
| `TaskState` | `core/state.py` | Single source of truth; persisted as JSON after every agent operation |
| `JsonStateStore` | `core/state.py` | Stores each task as `<task_id>.json` in the configured state dir; serializes same-process access and writes via temp-file replacement so heartbeat updates and audit saves cannot interleave partial JSON writes |
| `sikula_cli` modules | `sikula_cli/*.py` | Focused CLI command wrappers, parser registration helpers, and CLI config discovery/path helpers; `sikula.py` remains the public entrypoint and compatibility surface |

---

## Runtime version (`sikula version`)

`sikula_cli/version.py` owns the read-only version command and its explicit JSON
projection. `sikula.py` dispatches it before project configuration loading or
pipeline setup. It uses `core.version.sikula_version()` for the invoked runtime,
including development metadata, and requires a valid SemVer string of 5–64 ASCII
characters. Invalid or unavailable metadata exits nonzero with a fixed stderr
diagnostic and no success object; it is never truncated or replaced with a fallback.

`--json` emits exactly `schema_version: "sikula.cli.v1"`, `sikula_version`,
`command: "sikula version"`, `status: "done"`, and `next_action: "none"`.
This is runtime metadata only, not project readiness or a capabilities assertion.
The existing `sikula --version` text flag retains its output and immediate parser
exit; metadata is resolved when requested rather than while constructing the parser.

## Run flow (`sikula run`)

`sikula run` parser registration and command flow live in `sikula_cli/run.py`.
`sikula.py` keeps a compatibility wrapper for existing imports and tests. The
handler wraps `Orchestrator.run()` with worktree setup, finalization, contract
preflight, asset audits, and resume logic.

**New task (`--task-file`):**

```
cmd_run()
   │
   ├─ guard: for isolated runs, loaded config, guidelines.context_files,
   │     and extra_rules for enabled planner/reviewer/security_reviewer/test_writer phases
   │     files must exist as file blobs at the worktree start ref, be tracked,
   │     and be clean relative to HEAD; otherwise
   │     fail before creating TaskState/worktree
   │
   ├─ read task file  →  TaskState created (state.task_id = uuid4().hex)
   │     + warning-only implementation contract snapshot stored in state
   │     + optional contract readiness gate may mark state failed before worktree
   │
   ├─ isolation (default on, skip with --no-isolate):
   │     git worktree add .sikula/worktrees/<task_id> -b sikula/<stem>-<task_id>
   │       <delivery assembled commit, otherwise HEAD>
   │     copy BuildTool.env_files() from original project root to worktree
   │     (e.g. local.properties for AndroidGradleTool)
   │     only after rejecting symlinked or escaping destination components
   │     state.worktree_path / worktree_base / worktree_branch set
   │
   ├─ Orchestrator.run(task_id)
   │
   ├─ state.done = True →
   │     _finalize_worktree(): auto-commit + remove worktree
   │
   └─ state.done = False →
         worktree preserved at .sikula/worktrees/<task_id>/
```

**Resume (`--task-id`):**

```
cmd_run()
   │
   ├─ load existing TaskState
   ├─ if state.worktree_path set: verify worktree exists, set cwd
   └─ Orchestrator.run(task_id)
         └─ idempotency guards in each phase skip already-completed phases
```

Each non-terminal `Orchestrator.run()` invocation appends its effective config
snapshot to `state.run_invocation_records` before pipeline work starts. The
first tracked invocation of a new state sets
`run_invocation_schema_version = 1` in the same persisted update, which proves
that the audit history is complete from that invocation. A fresh state blocked
before its first tracked invocation and legacy states both keep a null marker;
later resume records do not promote legacy partial history to complete
evidence. Report-only review records its equivalent effective snapshot before
its first agent starts. Terminal no-op `run --task-id` calls do not append
records.
Interrupted delivery-scope recovery records the resume invocation before loading or
comparing its pending evidence. If recovery passes and the same CLI invocation enters
the normal pipeline, `Orchestrator.run()` reuses that record instead of appending a
second one.

**`--reset-failed`** (requires `--task-id`): clears `state.failed`, resets iteration counters, clears error blobs, and auto-populates `state.files_changed` from `git diff` if empty (recovers from false-negative change detection).

**`--no-isolate`**: skips worktree creation; changes land as uncommitted working-tree modifications in the original project root. No branch is created. A git repository is still required — git is used to detect which files the agent changed.

**Cleanup/delete commands:** `sikula cleanup` and `sikula delete` parser
registration and handlers are implemented by `sikula_cli/cleanup.py` with
compatibility wrappers in `sikula.py`.

```
sikula cleanup <task_id>          # dry run
sikula cleanup <task_id> --force  # remove worktree, keep state JSON
sikula cleanup <task_id> --quarantine-only --force  # remove retained quarantine, preserve worktree
sikula delete <task_id>           # dry run
sikula delete <task_id> --force   # remove worktree and state JSON
```

Both commands refuse dirty worktrees unless `--discard` is passed. `cleanup` records a
`history` entry and clears `worktree_path` / `worktree_base`, preserving the state for
audit while making resume impossible; it also removes transient internal recovery snapshots.
`delete` removes the state JSON and internal snapshots after worktree cleanup. Forced
cleanup/delete also refuse to remove a worktree that contains the current process directory,
so a user's shell is not left inside a deleted tree. Shared git/worktree primitives such
as root detection, dirty checks, path containment, worktree removal, current-branch
inspection, and commit resolution live in `core/worktree.py`; `sikula.py` keeps
compatibility wrappers for existing tests and command contexts.
If a Fixer or an Implementer review repair retained files in the task quarantine, dry-run output reports their
bounded count and byte size. `--force` removes that exact task namespace and records the
cleanup before state is retained or deleted. Quarantine lives under
`<git-common-dir>/sikula/quarantine/<opaque-task-id>/`, so it is outside the assembled tree
and survives worktree finalization until this explicit cleanup.
An interrupted `moving` record uses `cleanup --quarantine-only --force`. When its exact
retained entry proves the rename completed, this removes only retained quarantine storage,
preserves the task worktree and state, marks semantic and validation gates stale,
and leaves the failed state available for an explicit `run --task-id ... --reset-failed`
resume. If the interruption preceded rename, the command fails closed and preserves the
worktree because it cannot safely remove the original file. If cleanup removed retained
storage before its state save, retry reconciles the `moving` record only when both the
retained entry and original worktree path are absent; an existing or replacement worktree
entry remains blocked. Completed post-rename cleanup also removes absent quarantined paths
from net change tracking before resume. Recovery of an Implementer review repair
preserves its consumed review, security and build counters through `--reset-failed`.
Interrupted Implementer moves retain a `recovery_pending` control flag on the cleaned
quarantine record until the orchestrator re-enters the pipeline; ordinary later failures
keep the existing explicit-reset behavior.

**Status/show/summary commands:** `sikula status`, `sikula show`, and
`sikula summary` parser registration
and handlers are implemented by `sikula_cli/status.py` with compatibility
wrappers in `sikula.py`. `sikula status`
derives a compact task overview from state JSON. It reports terminal states
(`DONE`, `FAILED`, `CLEANED`), interrupted runs whose recorded PID is no longer
alive, current pipeline phase, planner step progress, build/fix iteration count,
and last update age. `--verbose` adds the next useful command for each row,
`--json` emits the same derived rows for scripts, and `--active` / `--failed` /
`--cleaned` / `--done` filter the list. When invoked inside a preserved task worktree,
config auto-discovery maps back to the original project root so status reads the original
`.sikula/state` directory instead of the worktree copy. Fresh `sikula run TASK_FILE`
is refused from inside a task worktree to avoid accidentally starting a new task from
the original checkout while reading the task file from the preserved worktree. Resume
via `sikula run --task-id <task_id>` is supported from inside the worktree; before
finalization Sikula switches the process directory back to the original project so the
worktree can be removed safely.

`sikula show <task_id>` emits the complete local state audit and may contain
sensitive prompt, source, provider, and diagnostic content. `sikula summary
<task_id>` is a separate public projection built by `core/pr_summary.py`; it
reads state without mutating it and emits deterministic Markdown only for a
completed isolated task or review-fix delivery with a publishable commit. The projection
uses bounded allowlisted metadata and safe project-relative paths from the
cumulative `files_changed` audit. The output labels these as files touched
during the run and warns that reverted paths can remain; it does not claim that
they are the authoritative terminal diff.

Build, test, check, and review outcomes are interpreted against the last valid
run-invocation configuration so a resumed phase that was explicitly disabled
is reported as skipped even when older status or review records remain. The
residual-risk section uses the same implementation-asset warning classifier as
the terminal state summary and projects worktree cleanup failures as a bounded
count without exposing their local diagnostics. A PR-ready result must have a
safe recorded branch, a full result or isolated-fix commit, and no preserved worktree. Explicit
cleanup records are rejected because they cannot prove that automatic
finalization produced the published commit. No-change and `--no-isolate` runs
therefore do not produce PR-ready summaries. Legacy non-current-branch
review-fix state may retain stale absolute worktree fields after successful
cleanup; the projection accepts that shape only when every recorded filesystem
entry is verifiably absent. Existing, relative, symlink, or uninspectable
entries fail closed.
Non-current-branch review-fix summaries require a valid base branch and forbid
current-branch delivery identity. Current-branch summaries require
`review_delivery_status = "delivered"`, valid base and target branches, a full
target-start commit, and matching full isolated-fix/result commits. A recovered
`cleanup_failed` history record remains a residual-risk count after the
worktree paths are cleared; unresolved paths continue to block publication.
Failed or incomplete tasks, delivery-unit child states, report-only reviews,
unknown or inconsistent review discriminators, unsafe task identities,
absolute paths, and malformed legacy metadata fail closed or are omitted as
appropriate.

**Contract check and preparation commands:** `sikula contract check TASK_FILE` is a
read-only preflight whose CLI parser registration and handler logic live in
`sikula_cli/contract.py`; the contract scoring itself is implemented by
`core/contract_check.py`. It parses the task file, scores whether it is specific enough
to act as an implementation contract, reports gaps and stable clarifying question IDs,
and can emit the same result as JSON. By default it does not write files; with
`--write-report` it writes an explicit
`.sikula/contract-reports/*.check.json` report and matching `.answers.yaml` template for
follow-up answers. `sikula contract prepare TASK_FILE --answers ... --output ...`
uses the same `sikula_cli/contract.py` command module and turns the task
description into the delivery artifact by applying answers,
preserving product sections, adding project context plus validation commands from the
effective project config, and rechecking the returned Markdown. It refuses stale answer
hashes, accidental overwrites, and task-description input that already contains the
reserved `## Asset manifest` section. `--interactive` is a terminal convenience layer for
both refine and prepare: it creates or reuses an answers YAML, prompts for answers, saves
that file under `.sikula/contract-reports`, and then writes the clean Markdown output.
`sikula task refine TASK_FILE --output ...` and
`sikula task attach TASK_FILE ASSET_FILE` parser registration and handler logic live in
`sikula_cli/task.py`. `task refine` prepares the product brief side of the flow: it can
normalize a product request into task-description Markdown and ask product-level
clarifying questions, but it does not evaluate Sikula delivery readiness or return run
guidance. `task attach` copies local reference or delivery assets into the configured task
asset directory and optionally appends the generated Markdown snippet to the task file.
The core module also exposes side-effect-free in-memory helpers
(`prepare_task_description()`, `improve_contract_text()`, and
`prepare_implementation_contract()`) so chat/MCP adapters can reuse the same scoring,
question, answer-application, and recheck logic without temporary YAML files or duplicate
business rules. `prepare_implementation_contract()` returns the authoritative delivery
workflow state plus user-facing questions, safe `.sikula/contracts/*.contract.md` path
hints, resume arguments, revised-answer markers, and next-step guidance; adapters should
not infer readiness separately. Chat/MCP callers must provide effective project context,
especially validation commands, before the core result can report `ready_to_run=true`;
client-reported local config presence is guidance only and is not a readiness signal.
`core.contract_prepare_adapter` maps those core results into stable
`prepare_task_description` and `prepare_implementation_contract` response shapes for
future MCP transport without adding scoring or rewrite logic; task-description responses
do not expose implementation-contract readiness fields. Contract preparation helpers
capture local task assets in the prepared contract manifest as path/hash snapshots.
Asset detection treats structured `## Assets` declarations as authoritative for product
task descriptions; paths in prose or configured task-asset directories are reported only
as undeclared-path warnings unless a matching structured declaration exists. `## Asset
manifest` is reserved for prepared implementation contracts. Task-description validation
reports a blocking format gap for that section, while implementation-contract preflight
(`sikula contract check` and `sikula run`) reads it as the prepared manifest. Runtime hash
mismatch handling is warning-only: fresh runs and resumes record asset drift audit entries
instead of blocking delivery by default. These commands and helpers
do not create `TaskState`, start agents, create worktrees, or alter `review` flow. Fresh `sikula run
TASK_FILE` uses the same deterministic checks to store a compact warning-only snapshot in
`TaskState.implementation_contract` and print a one-line summary before agents start; it
does not write `.sikula/contract-reports` artifacts. Fresh task-file runs can opt into strict
pre-agent gating with `--require-contract-ready` or `--min-contract-score N`; the gate
runs only after the snapshot has been saved and before worktree creation or orchestrator
startup. A failed gate marks the task state failed, stores the effective run
`config_snapshot`, and records an audit history entry, but does not start agents. Because
no worktree or branch exists yet, that failed state is not resumable via `--reset-failed`;
prepare the implementation contract and start a fresh task-file run instead. `resume`, `review`,
and `review --fix` reuse existing task state instead of recomputing or re-gating the
check. Review mode uses the existing branch diff as the
primary review artifact; review-context readiness is a separate concern and should not
reuse the delivery contract-readiness gate. When a Sikula config is available, it reuses
`core.validation_coverage` to compare task-described validation commands with the
effective build/test/check phases that `sikula run TASK_FILE` would execute from the same
config. Disabled phases do not count as validation coverage; without config it still runs
the task-content checks and leaves validation coverage empty. Answers templates are
task-hash scoped: when the task content hash changes, existing filled answers are retained
only under `previous_answers`, while active `answers` are reset for the new hash so future
`contract prepare` or run preflight logic does not treat stale answers as authoritative.

**Delivery mode assessment command:** `sikula delivery assess TASK_FILE` is a
read-only advisory step between task refinement and the operator's workflow
choice. The CLI wrapper in `sikula_cli/delivery.py` validates the project-local
task path and `delivery_preparer` overrides, while
`DeliveryPreparationAgent` uses `LLMClient.generate()` with the source task,
effective project context, configured validation commands, and checked-in
guidelines. `core/delivery_authoring.py` strictly parses one of
`single_run`, `delivery_plan`, or `needs_clarification`, stable mode-compatible
reason codes, and an optional bounded dependency outline. Contract readiness
and delivery-mode suitability remain separate decisions; assessment does not
derive its recommendation primarily from task length.

Platform, component, stream, stack, and validation values are project metadata.
The assessment parser, prompt rules, and CLI flow do not branch on a specific
platform, language, build tool, or Sikula self-hosting. The ordinary text and
JSON projections are deterministic and allowlisted; human summaries are
derived from the parsed mode and reason codes rather than exposing free-form
model rationale. Raw prompts and provider output remain only in the local
`.sikula/contract-reports/<task-stem>[-<path-hash>].delivery-assess.auto-llm.jsonl`
audit; the path hash is added when same-named tasks would otherwise share an
artifact.
Assessment does not write source artifacts, create task or delivery state,
create worktrees, run nested commands, or modify Git. Its suggested next
command is advisory and relative to the invocation directory when that
directory is inside the project. The command is omitted for invocations from
outside the project rather than exposing an absolute local path. The operator
still explicitly chooses and starts contract preparation, delivery
preparation, or further task refinement.

**Delivery plan prepare command:** `sikula delivery prepare TASK_FILE` is an
authoring and deterministic source-artifact writing command. Ownership is split
between the CLI wrapper in `sikula_cli/delivery.py`, the assistant in
`agents/delivery_preparation_agent.py`, parser and path derivation helpers in
`core/delivery_authoring.py`, and writer, rollback, readiness, and generated-plan
validation helpers in `core/delivery_prepare_writer.py`. The CLI validates the
source task and output paths, derives the selected plan ID, validates
`delivery_preparer` model/provider/timeout overrides, then calls
`DeliveryPreparationAgent`, which uses `LLMClient.generate()` with a
command-free prompt assembled from the task and checked-in project context.
The assistant must return one strict structured draft. The parser tolerates
incidental prose around one schema-matching top-level JSON object while
rejecting malformed, nested, or multiple response candidates, then
`core/delivery_authoring.py` validates the draft without side effects. Public plan and unit
metadata is bounded, single-line, and rejects absolute local paths while
preserving explicit HTTP routes such as `GET /users`. Slash-prefixed values are
treated as routes only in HTTP method or `endpoint`/`route` context; otherwise
they remain private absolute-path candidates.

For work that cannot fit a complete contract draft and its review in one exchange,
the author can select hierarchical preparation instead of returning the flat draft.
`agents/delivery_hierarchical_preparation_agent.py` drives bounded local authoring
and independent checks; `core/delivery_preparation_tree.py` validates declarations
and assembles their checked result. This uses the existing `delivery prepare` command,
plan format, deterministic writer and readiness boundary. Small plans retain the
existing flat preparation path.

Each local proposal owns direct units and immediate child groups. It accounts for
every supplied exact source fragment, including context-only material and enclosing
headings. Private preparation exchanges use short host-assigned source references
that are stable across the tree and resolve only to the supplied local fragments.
The host translates reference fields exactly to canonical source IDs before validation
and assembly; it never guesses unknown references or rewrites contract/source text.
Independent reviews receive the same reference mapping and exact source text.
Published accounting and receipts retain canonical source identities and fingerprints.
Child delegation carries exact source references and a bounded promised
integration interface; shared prohibitions and cross-group requirements remain the
parent's responsibility and must also reach affected children. Author and reviewer
share the same instructions for host-expanded checkpoints, inherited dependencies and
local scope. An independent local review checks the proposal against the source and
incoming interface. It distinguishes missing authority or conflicting promises from
routine implementation choices a single owner can resolve using authorized context.
Child declarations are preparation assignments: review checks their selected exact
source together with the promised contribution, without requiring future child
contracts or repetition of that source in an interface summary. Direct units are
execution contracts and must themselves preserve requirements governing their work.
Shared choices require an accountable owner and consumers bound to its decision;
delegation cannot replace source-defined rules or waive external prerequisites.
After children pass their own checks, a separate parent completion review sees its own contracts and
accepted immediate-child references/interfaces. It never receives all descendant
contracts or review history. Approval of a child establishes preparation authority,
not successful implementation. Runtime checkpoint and final gates remain mandatory.

Local IDs are prefixed deterministically during assembly. Group ownership and dependency
references expand to the group's units. Preparation carries source fragments mapped
to ancestor obligations or constraints naming the whole group as inherited contribution
authority. Both author and independent reviewer receive these exact source references;
every immediate child must receive them, even if the local proposal assigns its own
outcomes only to direct units. Missing delegation is corrected within the existing
local semantic round before descendants are authored. Newly required authority changes
the review input fingerprint; an unchanged proposal cannot reuse approval under different
inherited authority. No checkpoint attribution or receipt is widened after review.
Parent-only integration ownership and context-only delegation do not, by themselves,
create inherited whole-group authority. The final assembled attribution check remains
mandatory. Child preparation receives both declared
local prerequisite interfaces and inherited prerequisite interfaces at every level,
within the same rendered-packet bounds. Private interface IDs include their declaring
node so equally named local owners cannot shadow inherited inputs. No descendant
contracts or review history are added to these interfaces.
An omitted local `depends_on` defaults to an empty list; explicit null
or unknown references remain invalid. Exact repeats of inherited prerequisite IDs in
local dependencies are normalized before review, since assembly already attaches
those prerequisites to every unit in the group. They cannot become local owners,
and unknown references still stop.
Checkpoints must have downstream consumers. Canonical Markdown headings
and exact assigned source assets are rendered before independent local review, so the
writer cannot turn an approval of different contract text into an attribution receipt.
The local authoring protocol includes `asset_paths`: direct units assign declared
source assets there, while child assignments receive the relevant exact declarations.
Authors do not handwrite asset sections or generated manifests in unit Markdown.
The existing writer still checks complete asset assignment, the complete assembled
dependency/checkpoint graph, unit readiness and publication safety. No whole-plan LLM
verification or repair is appended after the local checks.

`core/delivery_preparation_session.py` reserves provider exchanges before calling the
provider, under an exclusive preparation lock. Private control, responses and assessments
live in `.sikula/state/delivery-preparation/<plan-id>/`, separate from delivery execution
progress. A selected hierarchy resumes from these records on the same prepare command;
completed exchanges are reused only with exact source, policy (including author and
review instruction text), effective provider,
project context and output bindings. An audit append failure retries the audit append
without repeating the received provider response. Receipt is persisted before post-call
input validation, so temporarily unavailable repository context cannot turn a returned
rejection into another provider attempt. Interrupted response-storage writes block reuse
rather than reopen the reservation. Oversized responses remain unusable for preparation;
their full private output is retained in fingerprinted, individually bounded parts for
audit retry, without increasing the control-file size limit or inlining it in prompts.
Missing/corrupt evidence blocks reuse;
changed bindings require a new preparation identity, not a budget reset. The initial
flat authoring/routing exchange keeps its existing audit and retry behavior; once the
hierarchy is selected, re-entry skips that exchange.
An author may request a bounded set of local files once per node through the existing
sandboxed delivery context reader. Its exact private result is retained for that node's
authoring and independent review, with hashes rechecked before subsequent calls and
publication. Unavailable evidence blocks further provider calls; source, privacy and
read-scope guards are not bypassed to satisfy a context request.

Each node has bounded semantic correction, and a local reviewer can correct a protocol
error once with unchanged authoritative inputs. Readable authority mismatches and
prerequisite stops preempt correction even in malformed envelopes; malformed responses
with readable negative verdicts cannot be retried into approval. Semantic corrections
retain only the prior local proposal and bounded feedback. Review of a changed proposal
also receives the bounded findings that prompted that correction, without accumulating
review history. Findings identify the affected local record, governing authority and
concrete gap; previous feedback is not new authority. Review can still reject additional
defects. An unchanged proposal reuses its existing assessment only when its
authoritative inputs are also unchanged. Newly requested repository evidence requires
independent review with the prior correction feedback, within the existing budget.
Reservations, rejections and
terminal stops survive interruption, including read-only violations followed by audit
failure. Rendered request/response allowances are checked before calls where knowable.
Before independent review, an unapproved proposal can use its remaining semantic
correction round for incomplete contract sections/commands, missing enclosing source
context, inconsistent accounting among known references, source excerpts in public
summaries, or a child integration interface exceeding its UTF-8 byte limit.
One missing quote escape inside a `task_markdown` JSON string can also make a
proposal readable for this review/correction path: the strict decoder must locate
that prematurely closed string, and adding only its missing escape must yield one
strictly decodable object. All other bytes, metadata and references stay unchanged;
the complete local authority checks and prerequisite-stop checks still run before
review. This is not a general malformed-JSON retry or acceptance rule. The original
provider output remains in audit, the candidate receives private format feedback,
and the author must return strict JSON within the existing semantic correction
budget. Other malformed envelopes remain blocking. A serialization-only correction
reuses the verdict on the identical reviewed proposal and authority, including a rejection;
fixing JSON syntax cannot obtain a fresh approval for unchanged content.
Interface feedback names the local child and measured/allowed sizes privately;
the host retains the complete interface for review and never truncates it. The author
must preserve promised behavior, consumer agreements and exact source delegation.
Repeated oversize reports `delivery_prepare.hierarchy_interface_too_large` publicly
without private identifiers or interface text. Empty or malformed interfaces remain
invalid rather than eligible for size correction. Deterministic checks collect these
defects and return bounded private feedback only after checking the entire local
proposal. When a correction remains,
independent local review also assesses that readable draft before the author corrects
it, so deterministic and semantic findings share the same correction exchange. Each
feedback remains bounded; neither an approving review nor resume clears deterministic
defects. A last-round deterministic failure stops before another review. Unknown
source/owner references, changed authoritative inputs and prerequisite stops still
preempt review and correction, including mixed-error responses. A corrected proposal
must pass all deterministic and independent checks; correction does not add another
semantic round or refill reservations on resume.
Fan-in, depth, node and call ceilings are owned by the preparation modules and tested
there. Whole-plan obligation capacity is separate from local provider capacity:
checked hierarchy assembly, plan loading and source-accounting references use the
total bound, while flat authoring, each local proposal, correction and amendment
output retain the smaller local bound. Both are owned by `core/delivery_obligations.py`.
The host never truncates coverage into a usable plan. Existing global source, plan-byte
and active-unit limits remain in force; this removes descendant-contract prompt growth
within those limits, not all capacity limits or the need for later large-source preparation.

The authoring schema requires an explicit `constraints` list. Each inherited
hard constraint has a stable ID, one supported kind, a bounded paraphrased
summary, exact generated-unit references, and a disposition. Deterministic
authoring validation rejects a substantive summary copied from a source-task
line before the independent verifier runs. That specific parse failure receives
one fresh authoring attempt with explicit paraphrasing feedback; the rejected
draft remains local audit evidence and is never published. Plan checking repeats
the comparison against the fingerprinted authoritative source and omits a rejected
summary from public projections, including invalid-plan JSON. `needs_review`
and `conflict` dispositions block before filesystem mutation; only
`preserved` constraints can enter a published plan. Unless the parsed draft already
identifies a prerequisite stop, a
second command-free read-only generation call independently compares the full
source task, declared constraints, and complete candidate unit contracts. Its
strict result must echo the constraint identities and assignments exactly,
confirm completeness, and classify every disposition. An incomplete result must
identify bounded `omitted` or `incompletely_assigned` gaps with affected unit IDs;
a bare negative completeness claim is invalid. Where no new source mapping is needed,
Sikula gives metadata-only gaps to one
constraints-only repair call that cannot alter units, dependencies, task Markdown,
scope, assets, sizing, risk, or budgets. Deterministic validation permits only one
new constraint per omitted gap and only the missing assignments named for existing
constraints, while preserving all original constraint identities and dispositions.
The repaired list is independently verified once more. A second incomplete result,
malformed repair, uncertainty, or conflict blocks before filesystem mutation and
projects the remaining bounded gaps instead of a generic write failure.
Fresh authoring also requires an explicit `obligations` list. Deterministic code
partitions the exact source task at Markdown heading and top-level list-item
boundaries and supplies stable line-and-content-hash fragment IDs. Each obligation
has a path-safe identity, bounded paraphrased outcome, one or more exact source
fragment references, one or more owning units, and an authoring disposition.
The independent authority verifier must echo the list exactly and report concrete
`omitted` or `incompletely_assigned` gaps; one bounded obligation-only repair may
add only those omissions or assignments before a second verification. Only
`preserved` obligations are published. Published plans retain the obligation ID,
summary, provenance references, and active owners without copying source text.
Repair validation matches existing obligations and constraints by ID, not list
position. It requires unique identities and exact preservation of protected fields;
new items must match the verifier's omissions one for one. Before re-verification,
Sikula orders existing items as supplied in the original draft, followed by additions
in verifier-gap order (stable ID order breaks ties between identical omissions).
This applies to list-only repair and complete draft correction; normalization
never resolves dispositions or changes ownership, provenance, or source accounting.
Invalid repair results remain blocked without an additional repair call. Public
prepare errors retain the overall `delivery_prepare.authoring_invalid` or
`delivery_prepare.authoring_failed` classification and add the failing authoring,
verification, or repair phase and its allowlisted error code. Codes come from the
explicit vocabulary in `core/delivery_authoring_diagnostics.py`; unknown codes use
`delivery_prepare.output_invalid`. Exception details, identifiers, prompts and
model output remain in the private audit.
The verification prompt includes both gap variants and their exact allowed fields
from the parser's field definitions. Unknown fields are rejected, not discarded.
Structural JSON/envelope and unsupported-field errors are classified at their
parser origin as `DeliveryAuthoringProtocolError`, including unsupported source
accounting fields and extra fields in source-accounting or unit-contract gaps.
Gap identity and semantic validation remain non-retryable. Initial authoring may
correct protocol errors within its existing two attempts. Each authority
verification, including post-repair and amendment checks,
may make one additional command-free protocol correction using the same immutable
inputs and parser feedback. It cannot retry an identity, provenance, or accounting
echo mismatch, a provider/read-only failure, or a recognizable prerequisite stop.
Verification parsing defers unsupported-field errors until the same parser has
validated all readable constraints, obligations, gap records, source accounting,
and normalized authority echoes. Semantic failures take precedence even when an
unsupported field occurs in an earlier record or another part of the response.
The parser never returns a verification with deferred errors: if semantic checks
pass, it raises the first protocol error for bounded correction. It does not strip
fields or maintain a separate, partial copy of semantic validation rules.
Independent dispositions and normal parser normalization remain supported.
Constraint and obligation echoes and all gap groups are checked before parsing
the accounting envelope, so unreadable accounting cannot hide their failures.
Within an accounting list, malformed entries are recorded as deferred protocol
errors while every readable record is validated and compared to its immutable
source-fragment record. Changed content, duplicate identities, and reordered
readable records block without retry regardless of malformed siblings. Partial
results cannot be accepted; unresolved protocol errors still reject verification.
Recognizable structured stop fields anywhere in the response suppress retries,
including in separate partial objects ignored by schema extraction and in malformed
JSON with trailing commas or truncation. This conservative detection never makes
malformed output valid and ignores examples quoted inside JSON strings.
Stop-kind values use the same whitespace normalization as parsed constraints and
gaps, including JSON-escaped whitespace.
Successful parsing still requires all authority checks; uncertain or incomplete
semantic findings follow normal bounded recovery. This adds no semantic repair
round. Every verifier exchange retains its semantic `round_index` and a separate
`protocol_attempt` (1 or 2), with its actual prompt, output and failure or result.
Correction prompts do not accumulate previous output. A repeated protocol error
blocks publication and exposes its phase and code without replaying the audit.
Fresh authoring requires exhaustive `source_accounting`, including explicit
context-only decisions and private rationales.
Plan checking also requires source accounting whenever obligations are non-empty,
including hand-authored and edited plans; omitting it blocks verification and finalization.
`core/delivery_source_accounting.py` checks exact fragment membership, unique records,
bidirectional obligation references, and at least one source-fragment mapping for
every declared constraint; independent verification assesses meaning.
Published records retain rationale hashes, with text only in the preparation audit.
Rationales must encode as UTF-8 before hashing; malformed model text follows the
audited parser-failure path and the existing bounded authoring retry.
Current plans without obligations may omit source accounting; omission never implies coverage.
The exact parsed-plan fingerprint and final review context include the accounting.
Amendment authoring supplies a complete `obligation_assignments` mapping to applicable
replacement subsets. Its independently verified contracts must collectively preserve
the replaced unit's entire contribution to each outcome, while other owners retain
their unchanged contributions. A sole owner's replacements must cover the whole outcome.
Proposal fingerprints include that mapping; apply retains other owners
and original obligation/source identities. Missing assignments for applicable obligations
block proposal creation and application; ownership is never inferred as all replacements.
Hard constraints still bind every affected replacement.

Preparation can correct affected draft task Markdown and reported authority gaps once,
then independently reverify with the same source and retrieved context. Unrelated
contracts and all unit graph, scope, asset, and budget metadata remain immutable.
Author and verifier dispositions remain separate. A `needs_review` or `conflict`
from either assessment requires bounded correction even when the other says
`preserved`; publication requires both the corrected draft and its independent
verification to preserve every constraint and obligation.
When accounting is present, an omitted constraint uses this correction round to add
both the constraint and its source mappings. Unrelated existing mappings stay unchanged;
new constraint references and their private rationale are independently verified.
The command layer injects a bounded `tools/delivery_context_tool.py` reader, which
uses the configured Sandbox read scope and never invokes a shell or provider.
The verifier may request eight regular project files (16 KB each, 64 KB total);
private runtime/environment paths, links, binary data, and oversized files are excluded.
If any requested evidence cannot be read, preparation stops before correction or
another verification call. This runtime blocker cannot be cleared by provider approval;
preparation must be retried after the required evidence becomes accessible.
Requested evidence, failures, and correction attempts remain in local audit; no
context or free-form rationale enters ordinary public projections. Known prerequisite
stops preempt verification and correction calls. A verifier-discovered prerequisite
also stops before repair; source accounting cannot relabel it into executable work.
Because `preserved` is the only disposition accepted in a published plan, a
`stop_and_follow_up` constraint still represents an unresolved control-flow stop.
Delivery prepare adds its ID to every affected unit's blocking readiness gaps,
caps the displayed readiness score consistently with other blockers, reports the
bounded constraint summary, and writes no plan or unit artifacts. Resolving the
external decision or missing input requires updating the authoritative task input
and preparing a new plan; constraint repair cannot silently remove the stop.
Preparation guidance reserves this kind for prerequisites known to be unavailable
before execution. Conditional ownership, security, and fallback rules retain their
respective kinds, while an external blocker first discovered by a running child uses
the existing `external_dependency_gap` disposition.
The same verification call checks that each generated unit is self-contained for
source-defined exact identifiers and values because delivery children cannot read
the parent source task. It may report only bounded complete source-task lines that
are missing from a named unit. Deterministic code appends those verified lines to
that unit's task Markdown without changing any other unit field, then includes the
result in the same second verification round. Persistent gaps block publication;
ordinary CLI output exposes only the unit ID and missing-value count.
The agent adds
`source_task.path` and a SHA-256 fingerprint deterministically from the task
input rather than trusting model output. Plan checking rejects stale source
fingerprints and source paths under environment, VCS, or standard Sikula
runtime/report roots before reading them. The final gate also rejects configured
state/report roots and platform environment files before assembly or provider
invocation. Plan checking rejects malformed constraint metadata, unresolved
dispositions, unknown unit references, and constraints still assigned to
superseded units. Existing
plans without this additive metadata remain valid.
The same parsed authoring units carry bounded `asset_paths` assignments. Unlike
semantic constraints, asset continuity is verified deterministically: the writer
reads the authoritative source snapshot's canonical direct-list `## Assets`
declarations and requires every source asset to be assigned to at least one unit.
Unknown, duplicate, and repeated canonical source paths are rejected. The shared
task-asset parser owns declaration semantics and CommonMark source ranges; the
delivery boundary requires a one-to-one match with its canonical source blocks.
The writer copies each selected declaration and its direct child metadata without
rewriting their content or asking either authoring pass to reproduce it, then
reparses the rendered unit and verifies its path, classification, target,
provenance, hash, and retained source block. Assistant-authored asset declarations
and unterminated blocks that could hide appended declarations are rejected.
Delivery amendment authoring applies the same assignment and rendering boundary
to the selected unit before replacement tasks enter the persisted proposal, so
apply and recovery operate on the complete deterministic task bytes. Prepared
target contracts retain their `## Asset manifest`, and replacement readiness is
checked with the same implementation-contract semantics used by `sikula run`.
When the prepared contract also retains its original `## Assets` declaration,
compatible source-only child constraints are merged into the manifest-backed
replacement declaration; conflicting repeated constraints fail closed. Other
task asset syntax remains governed by the existing readiness checks rather than
this delivery-specific preservation boundary.
Automatically authored unit `scope_paths` are execution-boundary metadata and
normally represent coarse repository ownership bounds rather than predictions of
the concrete files an implementation will change. They may preserve repository
paths explicitly required by the technical source task or established by trusted
project context, but package, namespace, module, and import names are not filesystem
path authority. Before readiness checks or artifact writes, the writer requires each
generated non-empty path to name an existing entry or a new direct child of an
existing directory. An unresolved declaration blocks with its unit field and
project-relative value; Sikula neither guesses a replacement path nor broadens the
explicit boundary to the repository default. Concrete file selection remains the
responsibility of later repository-aware analysis within the pre-authorized upper
bound. This prepare-only validity check does not change the compatible plan parser
or runtime scope semantics for manually authored and existing plans.
`core/delivery_prepare_writer.py` then checks the completed unit tasks for
readiness in memory, writes `plan.yaml` and
`units/<unit-id>.md` transactionally, validates the generated plan, and rolls
back on asset preservation, readiness, metadata, validation, write, or
filesystem failure. The writer repeats the public-metadata check before any
filesystem mutation so typed drafts cannot bypass the parser boundary.
Existing artifacts are refused by default; `--force` may replace ordinary
plan/unit files inside the selected output directory, while absolute output
paths, parent traversal,
symlink artifacts, symlink escapes, path collisions, outside-project writes,
Git metadata, and Sikula runtime/debug artifact directories are rejected. `delivery prepare`
is source-artifact-only: it does not create `TaskState`, worktrees, child runs,
nested Sikula commands, command tools, delivery progress, branches, or progress
mutations. Raw prompts and provider output are stored only in local preparation
audit artifacts at
`.sikula/contract-reports/<task-stem>.delivery-prepare.auto-llm.jsonl`.
Each audit envelope includes the Sikula runtime version; constraint verification
records retain their actual round index and bounded parsed gaps.
Ordinary text and JSON output is an explicit allowlisted projection and must not
embed source task bodies, unit Markdown bodies, prompts, raw provider output,
diffs, logs, or task state.
Delivery authoring includes unit sizing metadata (`estimated_size`, `risk_tags`,
and `budget` fields). `max_planner_steps` defaults to one, permits two only as
an explicit tightly coupled exception, and rejects values of three or more as a
split signal. Other budget fields remain advisory. No budget may weaken review,
security, or validation gates.

**Delivery plan amendment commands:** `sikula delivery amend prepare PLAN_FILE
--split-unit UNIT_ID` reuses `DeliveryPreparationAgent` and the
`delivery_preparer` configuration to author only a replacement-unit graph. The
strict amendment parser accepts one unambiguous schema-matching object even
when incidental model prose surrounds it, and rejects malformed, nested,
multiple, whole-plan, and writer-path output. `core/delivery_amendment.py`
normalizes replacement paths and
root dependencies, snapshots the source plan, target task contract, sanitized
parent progress, eligible correlated child-failure evidence, and delivery assembly
head before model authoring, rejects drafts when those inputs change during
authoring, validates the resulting amended plan, and reassigns every constraint
applicable to the superseded target to all replacement units before that validation.
The CLI wiring creates the configured `StateStore` once and injects that same instance
through amendment evidence capture, budget-split preparation, dry-run inspection, and
child reconciliation; core amendment code never reconstructs a JSON-backed store from a
state-directory path.
Failure-evidence schema v2 keeps in-project scope violations project-relative and
reports sibling changes from nested projects in a separate bounded
`scope_violations.outside_project` object whose paths remain worktree-relative. Those
paths inform ownership recovery but can never be reinterpreted as authorizable project
scope.
Applicable constraints come from the validated source plan on every amendment
path, independently of optional failure evidence. A second read-only verification
call must confirm that every replacement preserves every applicable constraint,
and deterministic proposal creation rejects absent, incomplete, changed,
uncertain, or conflicting verification.
Before publication, correctable replacement contract gaps may receive one bounded
Markdown correction with authorized local evidence and a second independent check.
Replacement identities, graph, scopes, budgets, assets, and obligation assignments
remain fixed. Known prerequisite stops block amendment preparation before authoring;
a newly discovered external dependency stops without publishing a proposal.
The target reference is removed rather than leaving a constraint attached to a
superseded unit. Sikula then rechecks source fingerprints and replacement path
availability before and after
publication. A proposal made stale during publication is removed before prepare
reports failure. The immutable local proposal is bound to the project-relative
source plan path under the configured contract report directory. Replacement
task Markdown passes the same contract-readiness and configured
validation-coverage gate as ordinary delivery preparation. Proposal files use
atomic no-overwrite publication. Directory fsync is best effort, matching the
other Sikula state writers.
Amendment authoring receives the parsed source plan's exact components[].id
values as the component vocabulary: component-less plans require replacement
units to omit component, while component-bearing plans allow omission or an
exact declared ID; deterministic amended-plan validation remains the enforcement
boundary and still rejects unknown IDs with units.component_unknown.
Amendment destinations reject Git metadata and Sikula runtime, worktree, and
report roots at any depth below the project root, including configured task
state and contract-report roots. Derived replacement task paths are subject to
the same configured private-root boundary. Prepare also rejects target task
sources resolving into those private trees before reading content or
invoking the model. Completed dependency commits are validated against the
assembled delivery head instead of the operator checkout. The authoring read
validates location before and after the read and must match the captured task
fingerprint. It does not change the
tracked plan, unit task files, progress, events, child state, worktrees, or Git
refs.

The provider-facing child-failure projection is a bounded typed structure, not raw `TaskState`.
It may contain stable failure and recovery codes, inherited-constraint and
declared/effective-scope metadata, project-relative changed/violation paths and
counts, bounded review/security summaries and dispositions, and dependency
handoff identities. It excludes task bodies, prompts, provider output, diffs,
source contents, validation logs, and absolute paths. Raw local evidence retains
exact correlation identities; the authoring boundary maps unsafe plan, unit,
constraint, child-task, and handoff identities to stable public tokens.
Preparation fingerprints and recaptures the raw local evidence around authoring
just like the plan, target task,
and parent progress. A correlated `external_dependency_gap` child returns
`delivery_amend.external_dependency_follow_up_required` with
`external_dependency_follow_up` and no proposal without invoking the authoring
model. A scope-stop author may either return a corrected in-repository proposal
or the same explicit external-follow-up result.

`sikula delivery amend apply PLAN_FILE --proposal PROPOSAL_ID --dry-run` loads
that exact proposal, verifies its content-derived ID, checks plan/task/progress
freshness, target state, replacement graph, downstream pending state, completed
dependency commits, replacement contract readiness under the current project
configuration, deterministic task paths, and the full resulting plan in memory.
It has no authoring context or agent override flags and performs no writes.
Mutating apply repeats the same preflight under the delivery progress lock,
publishes new replacement task files atomically without overwrite, rechecks
source fingerprints, and replaces the plan with Sikula's standard
temporary-file plus `os.replace` pattern. It validates the written plan and
rechecks target-task, progress, and published replacement fingerprints before
creating a bounded amendment artifact commit directly on `final_branch` with a
temporary Git index and direct-ref compare-and-swap. The commit contains only
changes required to make the branch contain the updated plan and every contract
referenced by it. Artifact content uses clean conversion from the assembly
parent's `.gitattributes`, independent of the operator checkout. The proposal
retains the resulting canonical source-plan blob ID for interruption recovery,
and existing parent entries retain their Git file modes. Artifact validation loads
repository metadata, the immutable parent tree, and its isolated clean-filter context
once per artifact operation; it never caches branch refs, worktree state, or data across
the initial and locked amendment preflights. Named Git `filter`
attributes are rejected before any external filter command can run; built-in
`text` and `eol` conversion remains supported. Apply then advances
the parent assembly checkpoint and records the branch and commit in the
append-only `plan.amended` event without changing the operator checkout or index. Failed
apply restores progress, files, and the event suffix, and restores the ref when
its compare-and-swap guard still permits that update; otherwise it fails closed
without overwriting the competing ref. Proposal-bound commit and content
verification makes repeated apply idempotent, completes integration of exact
locally published artifacts after interruption, and repairs an interrupted
checkpoint or success-event write without duplicating the commit. Missing
progress is reconstructed only when the proposal originally had no progress and
the latest durable event is that proposal's `plan.amend_started`; later delivery
activity makes reconstruction fail closed.
Failed plan rollback
retains replacement tasks needed by the still-published plan. Lock filesystem
failures return a structured blocked result. External checkout mutation during
mutating apply is unsupported; the lock serializes Sikula operations. A
terminal event-write
failure is reported together with the original
amendment failure; all blocked paths replace any earlier ready message and
redact outside-project input paths. Interruptions append a terminal failed event
after rollback and then propagate. Completed units and their progress records
remain unchanged. The superseded target entry and task file remain as audit
artifacts; status projects it as `superseded`, so run-next and finalize operate
on the active replacement graph. Budget-stop-triggered proposal preparation is
available as an explicit `delivery run-next --prepare-budget-split` coordinator;
proposal apply and replacement execution remain separate operator actions.

**Delivery plan check command:** `sikula delivery check PLAN_FILE` is the first
delivery-plan MVP primitive. Its CLI wrapper lives in `sikula_cli/delivery.py`;
deterministic validation is implemented by `core/delivery_plan.py`. It validates
tracked `.sikula/delivery/<slug>/plan.yaml` files without creating
`TaskState`, starting agents, creating worktrees, preparing contracts, or
updating branches. The command also loads an available
runtime config without requiring one and applies the final-gate readiness checks;
absent settings use the same runtime defaults as execution. The validator checks
schema version, required plan metadata,
delivery unit IDs, unit task paths, dependency references/cycles, optional stream
references, optional monorepo component metadata, unit scope paths, optional
unit sizing/risk/budget metadata, and the MVP single-repository boundary.
Component, scope, sizing, risk, and budget fields are preserved for JSON
consumers and delivery-console grouping. The planner-step budget additionally
controls delivery child execution before implementation; other metadata does
not change provider access, validation command scope, review or security
coverage, or worktree creation. If `repositories` is omitted, the
plan is treated as one implicit repository with `id: main` and `root: .`;
multi-repo plans are rejected until cross-repo execution semantics are added.
The checker emits warnings, not errors, when risk tags indicate that one unit
combines several independent high-risk delivery surfaces and should likely be
split before execution. Public projections replace unsafe free-form delivery
metadata with `<redacted>`. Unsafe identity values and graph references use a
stable SHA-256-derived opaque token so dependency and amendment correlation
remains visible without changing the in-memory execution model.

**Delivery plan status command:** `sikula delivery status PLAN_FILE` is a
read-only parent-progress view. Its CLI wrapper lives in
`sikula_cli/delivery.py`; progress derivation is implemented by
`core/delivery_progress.py`. It reuses delivery plan validation, then reads
ignored progress from
`.sikula/state/delivery/<plan-id>/progress.json` when present. Missing progress
is normal before the first unit runs; status derives pending units and dependency
blockers from the tracked plan. The JSON result is allowlisted metadata only: it
does not embed unit task bodies, raw child `TaskState`, prompts, provider output,
logs, diffs, or validation output. Unit sizing/risk/budget metadata from the
tracked plan is preserved in status output for operator review.
Plan validation rejects scope paths containing parent-directory traversal before
`run-next` can create a child. Handoff filenames use a bounded readable prefix
plus a SHA-256 digest of the complete unit ID, preserving legacy unit identities
while preventing filesystem and case-folding collisions.

**Delivery progress mutation foundation:** `core/delivery_progress.py` also owns
the non-agent primitives that future delivery execution uses: atomic
`progress.json` writes, append-only `events.jsonl` records, mutation locks, unit
progress upserts, and deterministic next-unit selection from the status model.
These helpers are intentionally privacy-safe and allowlisted. They do not create
worktrees, prepare contracts, start agents, or update branches by themselves.
Progress stores additive assembly metadata (`assembly_base_commit`,
`assembled_commit`, `assembly_status`, `assembly_unit_id`,
`assembly_error_code`, and `assembly_updated_at`). Legacy progress without
these fields remains valid. Unit updates preserve assembly evidence while
clearing only stale finalization metadata.

**Delivery run-next dry run:** `sikula delivery run-next PLAN_FILE --dry-run`
loads project runtime config, validates delivery status, and reports the first
eligible unit that a future execution command would run. It also mirrors the
execution effective write-scope resolver, including malformed paths and an empty
intersection with configured production write paths, without creating child state.
It mirrors the dependency result-commit guard against the recorded assembly commit
when available and verifies that dependency result commits are resolvable. It also
validates any referenced dependency handoff schema, fingerprint, artifact, and
parent-progress correlation. It is
intentionally side-effect-free: it does not write parent progress, create child
task state, prepare contracts, create worktrees, start agents, or update
branches. Its JSON result is also allowlisted metadata only. With `--reset-failed`,
it selects the first failed unit with a linked child task id instead of pending work;
later pending work is never selected while retry selection is active.

**Delivery run-next execution:** `sikula delivery run-next PLAN_FILE` acquires
the delivery progress lock and refreshes status under that lock. If exactly one
unit is already `running`, `run-next` first treats that as a resume candidate. If
the running unit has a linked non-terminal child, it appends a
`unit.resume_intent` event and resumes the child through
`sikula run --task-id <child_task_id>` before selecting a new unit. The linked
child task must carry matching delivery metadata for the same parent plan, unit,
and project-relative plan path before it is trusted for resume. Resume and retry
paths also require the child task to have an isolated worktree path recorded;
delivery does not forward `sikula run --task-id` for pre-worktree child states
because that could resume in the parent checkout.
If the running unit has no linked child, the linked child state is missing, or the
child metadata does not match for the same parent delivery run, `run-next` blocks
and returns a targeted error without selecting pending work. If the linked child
is terminal and metadata matches, `run-next` appends `unit.reconcile_intent`
then records terminal completion through the shared child-completion classification
pipeline, producing `unit.done` or `unit.failed` while preserving the existing
finalization rules. With `--reset-failed`, a running unit whose linked child is
already failed is retried through `sikula run --task-id <child_task_id>
--reset-failed` instead of first requiring terminal reconciliation.
With `--reset-failed`, if no ambiguous running unit exists, it targets the first
failed unit with a linked child task id. It appends a `unit.retry_intent` event,
invokes `sikula run --task-id <child_task_id> --reset-failed`, preserves the same
parent unit and child task id after metadata validation, and records final status
through the shared child-completion classification path.
If multiple units are `running`, `run-next` also blocks until the parent progress
is manually reconciled.
Resume-path blocks return allowlisted metadata only and do not expose
`TaskState` contents or absolute local paths.
If no ambiguous/runnable running unit exists, `run-next` selects one eligible pending
unit. Before mutating parent progress, creating child state, or creating a worktree,
the new-child path resolves the unit's production write scope against
`sandbox.allowed_write_paths`. An absent or empty unit `scope_paths` list keeps the
repository-default mode and configured production scope. A non-empty unit
scope uses the canonical project-relative intersection; malformed paths or an empty
intersection block fail closed without progress or child side effects. The resolved
schema version, mode, declared paths, effective paths, and exact-file subsets are
forwarded to child creation and persisted as one stable typed audit snapshot.
Explicit unit scope paths must keep their lexical project identity: preflight rejects
symlinked roots or paths below symlinked prefixes, and assembled-worktree validation
rejects a dependency that replaces a declared path with an in-project alias.
After that preflight, `run-next` records the unit as `running`, creates one child
`TaskState`, and before any child
worktree, orchestrator, or agent execution starts updates parent progress with
the same `running` unit and `child_task_id` and appends a `unit.child_linked` event.
Before constructing the child Orchestrator on both fresh execution and direct resume,
Sikula validates every marked snapshot and intersects its persisted effective paths
with the current `sandbox.allowed_write_paths`. The persisted scope is therefore an
upper bound: a broader current configuration cannot expand the child, while a narrower
current configuration may restrict it further. A malformed snapshot or disjoint runtime
intersection marks the child failed and stops before Orchestrator, tool, or agent
construction. For isolated children this authoritative check runs after selecting the
worktree rooted at the assembled delivery commit, not only against the operator
checkout. Fresh execution and resume therefore reject a dependency-created symlink
that aliases an explicit unit scope path, even when its target remains inside the child
project. They also reject an
original exact-file root that an assembled dependency deleted or replaced with a
directory, rather than reinterpreting the saved path as a writable prefix. The first
successfully applied post-assembly intersection is persisted as one versioned runtime
binding whose typed roots contain both their lexical paths and resolved project-relative
identities. Resume validates this binding without replacing it, and current configuration
may only derive a narrower active scope from its roots. A broader current policy remains
capped by the binding; a changed symlink target, an exact-file root reinterpreted as a
prefix, or a disjoint current policy fails closed. A
failed initial post-assembly check persists an explicit denied binding and a terminal
`unit_scope_violation`, so parent status never recommends an unchanged reset. Amendment
failure evidence validates this binding in the preserved authoritative child tree and
uses the captured creation-time upper bound when the child stopped before runtime
binding was established. A correlated `unit_scope_violation` validates the creation
snapshot lexically.
A denied binding preserves that original upper bound as amendment evidence; a previously
bound root validates its persisted lexical and resolved identities structurally against the
same upper bound without requiring the current retargeted path to become valid again.
A linked delivery child without a captured scope marker is invalid. Standalone
tasks without delivery metadata continue to use their configured production policy.
Runtime scope application does not modify
`sandbox.allowed_test_write_paths`; TestWriter retains the independently configured test
write policy.
Before child creation or resume, `run-next` checks the selected unit for preserved
`stop_and_follow_up` constraints. Preview performs the same check, and execution
repeats it against status reloaded under the delivery progress lock. A match returns
`delivery.stop_and_follow_up_required` with bounded constraint identity and summary;
it does not create or resume a child, write progress or events, or permit
`--reset-failed` to bypass the stop. This protects older and manually authored valid
plans that did not pass through the current prepare readiness gate.
The status projection derives this plan-level boundary without mutating progress:
affected units are not eligible or retryable, expose the stable
`stop_and_follow_up_required` blocked reason, and omit resume/retry actions. The
selector may continue with another independent eligible unit; once none remain,
the plan next action points back to authoritative-input resolution and preparation,
so text and JSON automation do not recommend an action that `run-next` must reject.
At child creation, `run-next` also snapshots the plan's project-relative source-task
path and fingerprint plus only the bounded inherited constraints that explicitly
reference the selected unit. Every delivery child requires a context schema marker,
parent plan path and source binding, including when its inherited constraint list is
empty. A fingerprint over the schema, parent plan/unit/path correlation, source
binding, and constraints detects removed or modified state fields. `AnalystAgent`,
`ImplementerAgent`, `FixerAgent`, `ReviewerAgent`, and `SecurityReviewerAgent`
independently validate
this context before any LLM call. The Analyst includes the deterministic authoritative
block before lower-authority dependency handoff evidence; the Implementer includes the
same block directly before its task for initial, step, and review/security fix passes;
the Fixer includes it between the original task and implementation prompt for every
build- or test-error correction pass;
the Reviewer and Security Reviewer include it between the original task and implementation
prompt for every review scope. Both reviewers treat violations as blocking, and security
review keeps its existing fail-closed output contract. A missing or malformed delivery context fails
the agent without invoking the provider. Unit identity validation matches the delivery
plan's bounded, control-free compatibility rules; raw legacy-valid identities remain in
private state and its fingerprint, while provider prompt rendering applies the public
identity projection. Standalone state omits the block. These private state
and prompt fields are not added to ordinary delivery status or result projections.
Before a delivery Implementer or Fixer invocation, the Orchestrator asks the provider
through its generic write-workspace lifecycle hook to materialize stable provider-owned
workspace files. Tracked `.claude/settings.json` or `.gemini/settings.json` collisions
are rejected before mutation; ordinary setup exceptions become saved task failures while
interruptions still propagate. The provider-neutral call wrapper then opens an
Orchestrator-owned audit boundary around every physical write-capable provider attempt,
including internal retries and multiple Fixer calls. Each attempt is audited before the
provider client or agent can continue. The existing whole-agent comparison remains a
fallback for custom clients and agent-side writes. After every attempt or fallback
invocation, including recovery of an interrupted write-capable operation, the
Orchestrator compares a sparse, no-symlink-follow filesystem snapshot with the effective
production scope independently of provider-reported files. Git supplies tracked,
staged, and ordinary untracked candidates. Ignored files remain candidates unless the
active `BuildTool` classifies their path as a disposable dependency cache or build-output
tree; Git-visible candidates are never removed by that classification. The snapshot
covers the entire Git worktree, even when
`project.root_path` selects a nested project: paths under that root are evaluated as
project-relative paths, while changes elsewhere in the worktree are terminal
outside-project violations. It traverses non-ephemeral ignored roots and the ancestors
needed to reach sparse Git candidates instead of hashing every clean tracked file. The
entire project subtree is additionally traversed metadata-only for symlinks and special
files, including paths outside active production/test roots, so an existing link cannot
hide a write to a sibling or external checkout. The bound Git control directory is
validated separately and excluded from this filesystem traversal. The traversal excludes
configured Sikula state/runtime roots and prunes
regular content in platform-owned ephemeral ignored trees. Ephemeral branches related to
an active root still receive a metadata-only traversal that validates every symlink,
Windows reparse point, and special file without reading disposable regular files.
Traversal uses descriptor-relative,
no-follow recursion with directory identity checks where the host supports directory
descriptors. On hosts without that support, path-based traversal checks each directory
and regular-file identity through the same no-follow path API before and after access,
avoiding cross-API identity comparisons while still failing closed on observed replacement.
The snapshot is persisted privately before the provider or tool call so
interruption recovery compares against the real pre-call candidates. Git candidates and
traversed filesystem entries preserve separator-native names: on POSIX,
a backslash remains a literal filename character and never becomes a scope separator;
the amendment evidence projection preserves the same identity.
Before every pre-mutation snapshot, lexical production/test roots are resolved again and
must still match the policy's captured resolved identities, including roots reached
through symlink ancestors. Sparse Git candidates are always computed against the immutable
pre-call commit rather than the mutable `HEAD`. The audit binds the pre-attempt absolute
Git directory, common Git directory, and worktree root, rejects later Git discovery that
resolves any location differently, and supplies those bound locations explicitly to every
security-sensitive Git command. Sikula exclusively owns Git commits and reference movement.
Before each mutation, the audit fingerprints the active `HEAD`, symbolic ref and reflogs,
packed refs, and reftable authority using content plus filesystem identity metadata. Any
provider or deterministic-tool ref mutation fails closed, including a commit followed by a
hard reset to the original commit; the audit does not trust a provider-restorable reflog or
final ancestry to reconstruct discarded commits. Security-sensitive Git queries disable
replace refs. Worktree candidates are discovered through a temporary trusted index
rebuilt from that commit, so provider changes to the live index, including
`assume-unchanged`, `skip-worktree`, and fsmonitor metadata, cannot hide an out-of-scope
change. The binding also fingerprints the effective `info/exclude` and `.gitignore`
inputs while audit Git commands override `core.excludesFile` with an empty source. Candidate
enumeration validates that fingerprint before and after its Git queries, so a provider
cannot reclassify an untracked path as disposable ignored output during the attempt.
History, endpoint-tree, live-index, and trusted-index/worktree comparisons retain
each distinct class of Git-visible change.
NUL-delimited Git path output remains bytes until each candidate is decoded with the
reversible filesystem codec, preserving non-UTF-8 POSIX filenames without lossy
replacement.
Before capturing that baseline, the Orchestrator persists the versioned
`delivery_scope_audit_pending` control field with the active write actor, project prefix,
the full pre-call Git commit ID, absolute Git/common-directory binding, Git-reference and
Git-ignore fingerprints, typed lexical production
roots, their resolved project identities, and the lexical and resolved test-write roots
authorized for that invocation. Each Fixer `_run_once` publishes its production and test
roots separately. Its physical provider boundary temporarily replaces the whole-agent
fallback marker after safely writing a separate private snapshot for that exact policy;
after a completed attempt audit it restores the fallback, while interruption leaves the
narrower marker and snapshot authoritative.
The same boundary wraps deterministic
workspace-mutation phases that may retain project changes: presync source generation,
dependency sync, and configured check autofix. Their output is audited before sync
adoption, artifact cleanup, revalidation, or another pipeline phase. It clears the field
and private baseline only after the post-mutation audit result is saved. Resume recovers
this immutable policy and baseline before current configuration can revalidate or persist
a different runtime scope. It consults the marker independently of heartbeat
configuration; `active_operation` remains visibility-only. Missing,
malformed, or orphaned pending/baseline state fails closed, including interruption by
`KeyboardInterrupt` or process termination.
Complete before/after content is retained only for bounded, non-binary files that the
active `BuildTool` identifies as plausible mixed source/test files; other files remain
digest-only. Missing, malformed, or unreadable audit evidence fails closed.
The same immutable per-invocation policy validates symlinks at and below active write
roots before and after the mutation call; a resolved target outside the active production
and Fixer test-write set fails closed. An internal symlink scope root retains its lexical
identity for assembled-worktree revalidation while its resolved identity authorizes the
same filesystem objects in full-worktree change classification for repository-default
configured scope aliases; explicit unit scope aliases are rejected before runtime construction.
Test artifacts remain governed by
`sandbox.allowed_test_write_paths`, and are exempted from production scope only when the
current Fixer invocation actually received the matching test-write root. An
out-of-scope production change records a sanitized `delivery_scope_audit`, sets
the terminal `unit_scope_violation`, preserves the worktree and state evidence,
and skips validation, review, security review, test writing, commit, handoff, and
assembly. Successful audit records also preserve bounded actual project-relative
changed paths for later amendment evidence, including non-ephemeral ignored files. Changes outside a
nested project root are retained separately as bounded worktree-relative audit evidence
and are never projected as authorizable project-relative scope.

Delivery child agents emit a validated structured disposition when a discovered
boundary controls execution. Reviewer and Security Reviewer also emit an explicit
`approved` disposition when no blocking issue exists. Standalone `APPROVED` remains
valid only for non-delivery review output; persisted delivery approvals do not need
their original provider output reparsed.
Approval records remain in review-cycle audit history but are excluded from terminal
stop and amendment failure evidence.
The Implementer may emit `already_satisfied` only when repository inspection shows
that the active delivery task or planner step is complete and its provider call has
a clean no-change result. Only an initial implementation call records this as the
no-change outcome for the active task or step. The same disposition from a later
review or security remediation call means that no additional correction is needed;
it does not replace production-change provenance already established for that scope.
Any later accepted production mutation, including retained Fixer output, adopted
Implementer output, or adopted build-sync output, invalidates the no-change outcome;
downstream test-only changes do not.
When a planned step resumes after an interrupted Implementer call, Sikula reconciles
the scope audit's exact changed paths into the active step before classifying a clean
provider return as a no-op. Re-edits of paths already changed by an earlier step are
therefore attributed to both relevant steps; a worktree scan remains a fallback for
previously unrecorded paths when no interrupted audit evidence is available.
The agent records the bounded positive outcome, and the
orchestrator continues through all configured review, security, test-writing, and
validation gates. With no diff, reviewers independently inspect the current repository
state against the active task or planner step, and the Test Writer inspects its existing
coverage and may add tests when required behavior is not meaningfully covered. Step-level
gates use the current step's file provenance rather than cumulative
files from earlier steps. The final full-task gate retains the cumulative view and keeps
the no-change verification context when every cumulative change is an explicitly recorded
Test Writer output; any production or unknown-provenance change disables that context. A
changed-file Implementer result carrying `already_satisfied`, or a delivery
no-op without this explicit outcome, fails closed. Standalone task no-change behavior
is unchanged.
`fix_in_scope` keeps the normal bounded fix path.
Reviewer and Security Reviewer prompts receive the current validated runtime
production scope before making that decision, including exact-file versus path-prefix
semantics. The prompt scope is re-derived after current-policy narrowing against the
immutable runtime binding rather than copied from the broader creation-time upper bound.
`requires_scope_amendment` is accepted from Reviewer or Security Reviewer and
maps to `scope_amendment_required`; `external_dependency_gap` is accepted from
Analyst, Implementer, Reviewer, or Security Reviewer and keeps that code. A
terminal disposition stops immediately and cannot be bypassed by inconsistent
done/failed state or a resumed run; malformed persisted disposition state fails
before provider execution. When Implementer output recognizably advertises the disposition
schema key but cannot be parsed—including single-quoted or unquoted key syntax—or combines
`already_satisfied` with changed files, the agent stores only bounded invalid-disposition
metadata rather than treating the output as ordinary prose or accepted implementation.
Orchestration maps it to terminal `implementer_disposition_invalid`; partial writes
remain inspectable but cannot pass into review or validation through either direct
reset or parent `run-next --reset-failed`.
Malformed Reviewer or Security Reviewer disposition output receives one bounded
read-only retry with the stable parser error included in review history. The retry
does not consume a fix iteration or invoke a write agent. A second malformed output
fails closed through the existing reviewer failure path, while both invocations and
outputs remain in their cycle records.
When more than one stop is observed, the persisted highest-priority terminal
`failure_code` alone selects recovery. Lower-priority dispositions remain audit
evidence but cannot reroute a winning scope violation to external follow-up.
If that link update fails, `delivery run-next` aborts before any child execution and
reports `delivery.child_link_failed`; parent progress is restored to its pre-start
state and an audit event records the failed link attempt.
`run-next` accepts the same per-agent `--agent-model`, `--agent-provider`, and
`--agent-timeout` overrides as `sikula run` and forwards them to the child run;
the parent delivery progress model does not store those prompt/provider settings.
With explicit `--prepare-budget-split`, those flags additionally accept a
`delivery_preparer` override. Runtime overrides are filtered into the child run
and preparer overrides are filtered into amendment authoring, so neither path
receives an unsupported agent setting.
When the child run continues (including resume), it keeps normal Sikula behavior: contract preflight,
worktree isolation, provider execution, validation, review, state persistence, and
task audit reporting. When the child run exits, delivery progress stores only
compact parent metadata: unit status, child task id, branch, result commit when
available, handoff schema/fingerprint reference, timestamps, and a failure code.
Terminal child boundary failures project without interpretation as
`unit_scope_violation`, `scope_amendment_required`, `external_dependency_gap`, or
`implementer_disposition_invalid`.
Status uses that exact value for both `failure_code` and
`run_next_blocked_reason`, makes `run_next_available` false, and omits a retry
action. `run-next` text/JSON use the corresponding
`delivery.unit_scope_violation`, `delivery.scope_amendment_required`, or
`delivery.external_dependency_gap`, with `delivery.implementer_disposition_invalid`
for malformed advertised Implementer output. Ordinary, dry-run, and
`--reset-failed` preflight are side-effect-free for such a persisted stop: they
do not resume the child, invoke agents, append events, or mutate progress.
Delivery children capture the current handoff schema when their state is
created. Every successfully completed child produces
`.sikula/state/delivery/<plan-id>/handoffs/<unit-key>.json` before its parent unit
becomes `done`. The fingerprinted artifact contains allowlisted unit identity,
branch/commit correlation, changed-file paths, validation counts/statuses, and
test file/gap counts. Unit title and component labels longer than the handoff
metadata bound are projected as a bounded prefix plus a SHA-256 suffix, so
otherwise-valid plan metadata cannot prevent terminal reconciliation and edits
remain detectable;
it does not copy task bodies, prompts, provider output, diffs, logs, validation
output, or raw child state. Later units receive validated handoffs from their
dependency closure in `TaskState.delivery_dependency_handoffs`, and
`AnalystAgent` includes that compact evidence in analysis without treating it
as scope authority. A completed unit linked to a child requires handoff evidence.
An explicitly completed unit without child execution may omit it.
If progress references a missing, malformed, stale, or mismatched handoff,
or the handoff file is a symlink or resolves outside the project root,
`run-next` blocks before creating another child. If a completed child handoff
cannot be written, the parent is durably persisted as `running` so a later
ordinary `run-next` can reconcile it without rerunning agents, including after
`--reset-failed`. Progress reconstruction preserves existing handoff schema and
fingerprint references. Full prompts, provider output, diffs, logs, validation
records, and task state remain in the child task state.
The parent delivery unit is `done` only when the child exits successfully, the
child `TaskState` is done, and the child result is finalized. Finalization means
either a `result_commit` exists or the child left no preserved worktree to
deliver. A done child task with a preserved worktree but no result commit is
recorded as `failed` with `child_run_unfinalized`. A resumed child that exits
non-terminal is recorded as `failed` in the same parent status shape.
After a fresh or already persisted `unit_budget_exceeded` stop,
`--prepare-budget-split` may coordinate the existing amendment proposal writer.
The coordinator runs only after the `delivery.run-next` progress lock is
released; if this invocation cannot acquire that lock, it does not start
amendment authoring. It requires exactly one failed budget-stopped unit, matching parent
and linked-child plan/unit identity, a failed child state, a planner-phase stop,
and matching allowlisted values across parent progress, the child budget stop,
the child budget snapshot, and the current unit budget. Deterministic code binds
`unit_budget_exceeded` and the verified limit/actual values into the proposal;
conflicting model output is rejected. `--prepare-budget-split` uses the same
component-constrained amendment authoring path. The nested
`budget_split_preparation` JSON/text projection contains
only allowlisted identifiers, project-relative local artifact paths, replacement
ids, sanitized issues, and budget values. It never includes child prompts,
planner output, task bodies, source excerpts, diffs, logs, provider output, or
raw state. Preparation leaves the unit failed and preserves the non-zero
`run-next` exit because it neither applies the proposal nor runs replacements.
Before starting a selected unit, execution walks the selected unit's dependency
closure and verifies that every completed prerequisite result commit is an
ancestor of the assembled delivery commit. Completed no-op prerequisites have
no commit to verify, but their own prerequisites are still checked.
Execution still runs one unit at a time. Before a new child starts,
`core/delivery_assembly.py` integrates completed results into `final_branch` in
dependency order. It fast-forwards when possible and otherwise creates a
two-parent merge commit through Git plumbing, preserving the original unit
commit as an ancestor without changing the operator checkout or index. The
child worktree is created from the assembled commit only when that commit's
config blob matches the committed config loaded by the parent process; config
drift fails before child state or worktree creation. Symbolic `final_branch`
refs are rejected, and ref updates use a non-dereferencing expected-old-value
compare-and-swap. Checked-out, missing, conflicting, or diverged refs fail
closed. Without a recorded assembled commit, an existing branch ahead of the
assembly base is untrusted and rejected rather than reset or reused. Merges
require Git 2.38+ with `git merge-tree --write-tree`; a capability preflight
returns `delivery.assembly_git_unsupported` before ref updates on older Git
versions, while fast-forward and no-op assembly remain available. Conflict
metadata and partial assembly progress are durable; after an operator resolves
the merge on `final_branch` and switches away, rerunning `run-next` resumes by
ancestry without duplicating integration. A recorded conflict also blocks
`run-next --dry-run` and `finalize --dry-run` until the branch contains both the
prior assembled commit and the blocked unit commit.
For plans with checkpoints, this deterministic recovery precedes checkpoint
handoff checks. Dry-run previews the same recovery without updating progress;
execution reconciles assembly under the delivery lock, then checks checkpoint
authority again before starting a child or invoking a reviewer.

**Delivery bounded run command:** `sikula delivery run PLAN_FILE` is a CLI
coordinator over the existing one-unit `run-next` path. The loop lives in
`sikula_cli/delivery.py`; `core/delivery_run.py` owns its typed, privacy-safe
aggregate result and text rendering. It does not introduce a second delivery
executor, loop-level lock, or parent progress schema. Before each attempt and
after each child returns, it reloads status from durable plan progress, while
each child retains the existing `delivery.run-next` lock and normal isolated
Sikula pipeline.

Each invocation has a finite unit-attempt bound. The default is the number of
active units present when the loop starts, plus one integration-repair slot for
source-bound plans with obligations and one slot per declared checkpoint. `--max-units` sets an explicit total that
includes repairs. `--max-elapsed-minutes` is a soft wall-clock bound
checked between child runs and before repair preparation; an active child is never interrupted. A bound
stop is resumable and successful. Before pausing for a bound at integration repair,
the coordinator checks recovery readiness without providers or writes. Persistent
repair exhaustion and terminal blockers remain failures even when a unit or time
limit has also been reached. A failed, waiting, budget-stopped, ambiguous,
scope-stopped, external-dependency-stopped, or assembly-blocked unit stops the
loop immediately without automatic reset,
amendment, split, or unit skipping. Explicit `--reset-failed` permits one
failed-child retry per `delivery run` command invocation: the first `run-next`
attempt may retry the current failed child, the permission is consumed after
success, and later units execute without reset semantics. A later failure
therefore stops the loop again; the operator can start another explicit
`delivery run --reset-failed` invocation.

When durable status becomes `done`, the coordinator calls the existing delivery
finalization engine. The engine owns finalization preflight and current-result
checks, including fresh validation under its lock; the coordinator invokes it
directly after the final gate and projects its result from fresh status.
An already current finalized plan returns idempotently
without duplicating its finalization event. Dry-run uses the existing run-next
and finalize previews and does not mutate state or Git. JSON output is one
compact aggregate projection rather than accumulated child state; child
machine-readable output is redirected to stderr. Completion requires a passing
final integration gate before deterministic finalization.

**Bounded integration repair:** `core/delivery_repair.py` coordinates one appended
unit for an eligible semantic `repair_required` result. The verification record's
additive `repair_input_fingerprint` binds an owner-only control snapshot containing
the typed assessment, exact gate identity and attempt, and captured repair policy.
This snapshot is separate from the append-only audit and is never projected as
public metadata. Repair requires current source obligations and accounting, a
completed assembly, unchanged authority and effective policy, and findings mapped
to unsatisfied obligations. Security-review rejection, missing required evidence,
and prerequisite stops cannot authorize repair.

`agents/delivery_repair_agent.py` uses the configured `delivery_preparer` provider
read-only in the exact candidate worktree. The coordinator fixes unit identity,
dependencies, scope, inherited constraints, obligation ownership additions, exact
asset declarations copied from affected owners, and a one-step budget. Completed
children retain their contracts and evidence. Contracts are compared with the
task text captured when each child ran; that text is also bound into prepared
repair evidence. Without linked child evidence, the unchanged contract must be
present in the reviewed candidate. Each child's persisted scope can only narrow
the current configured production boundary. The
author returns only task Markdown or a typed terminal blocker. Readiness includes
coverage by enabled validation commands; workspace mutation fails closed.
Provider-reported read-only violations are durable terminal stops even when the
coordinator's candidate itself is unchanged. Dry-run validates contracts,
destinations, inherited assets, dependency handoffs, and owner scope before
reporting readiness. It uses a temporary shared clone of the exact candidate without provider calls,
control-state writes, or changes to the original Git repository.
Repair and child execution share dependency-closure handoff validation in
`core/delivery_handoff.py`. Missing, invalid, or mismatched referenced handoffs
block readiness and authoring without consuming an attempt. The same check runs
before each retry and publication, including resumed publication, and before
publication is marked complete. Explicitly completed units without child execution
may omit handoff references.
Inherited asset availability and contract asset readiness use the reviewed
candidate, including when resuming partial publication; the operator checkout
does not determine whether those assets are available.
Readiness also bounds the exact rendered authoring prompt, including JSON
escaping and protocol instructions. Before reporting repair readiness or reserving
an authoring attempt, it constructs the enlarged plan in memory and checks its
active-unit, serialized-plan, and final-verification packet limits. Publication
repeats the same plan construction and checks. The prompt check runs before every
attempt reservation, including corrections. Preparer configuration and provider
workspace setup must succeed before the initial immutable repair snapshot is
persisted, so rejected configuration cannot leave a zero-attempt snapshot that
blocks a corrected invocation. Workspace preparation still persists a terminal
stop for candidate mutation or a provider-reported read-only violation, including
when preparation raises before any authoring call.
If repair policy changes while the gate identity remains current and preparation
has not started, `delivery run` refreshes verification and its typed repair input.
Missing or corrupt input and existing repair control state cannot trigger this
refresh; started attempts, publication state, and terminal stops remain binding.

The plan-scoped `integration-repair.json` control snapshot reserves at most two
authoring attempts before calls and permits one published repair unit. Its phases
are `authoring`, `prepared`, `published`, and `blocked`; separate owner-only
`integration-repair.jsonl` records retain prompts, outputs, usage, and transitions.
An audit-append failure blocks further authoring and preserves the unappended
invocation in a separate private `integration-repair-pending-audit.json` artifact
when storage remains writable. This fallback is diagnostic evidence, not control.
The delivery lock spans bounded preparation and publication. Prepared control
state retains exact source/contract bytes and completed progress, allowing resume
of partial publication without reading audit as control or consuming another
authoring attempt. Publication uses existing delivery artifact assembly and
compare-and-swap ref updates, preserving the operator index. Preparation and
publication reuse the validated canonical plan path, including on resume from a
relative path containing `..`. `run-next` refuses
unfinished repair publication. The bounded run admits only the coordinator's
repair ID beyond its initial snapshot, executes the normal child pipeline, and
requires new candidate-bound final verification. Additional repair rounds and
broader amendment/decision recovery remain separate work.

**Integration checkpoints:** ordinary delivery preparation asks the LLM to
select useful boundaries from source obligations, dependency structure, repository
context and integration risks. Small cohesive plans can remain root-only. The
model emits `checkpoints: [{id, unit_ids, obligation_ids}]`; the coordinator makes
no placement LLM calls during execution. A malformed declaration gets one audited
preparation correction. Independent requirement-gap recovery may adjust affected
checkpoint declarations while preserving unrelated boundaries and all unit graph,
scope and contract guardrails. Known prerequisite stops still preempt correction calls.

Schema version 3 prevents old runtimes from silently ignoring checkpoint barriers.
Each checkpoint has a unique safe ID (not `root`), a proper subset
of active units, and nonempty due obligations whose contributors are in that group.
The group must have downstream consumers. Flat groups retain dependency closure.
An optional `parent_id` declares the immediate verification parent (omitted means
`root`). In a hierarchy, `unit_ids` and `obligation_ids` cover the whole subtree;
direct ownership is the remainder after immediate children. Child coverage is
contained in the parent, siblings cannot duplicate owned units/outcomes, and all
parents must exist in an acyclic hierarchy. Unit `depends_on` edges stay separate:
an external prerequisite is evidence, not duplicate ownership by the consumer.
The validator includes both child-before-parent edges and consumer barriers in its
cycle check. A parent barrier excludes its own subtree; siblings cannot deadlock.
Amendments replace superseded members in every affected ancestor with their
replacement units, preserving boundaries and revalidating the combined graph.
The existing bounded root packet and every declared node packet must fit before
plan publication or unit execution; this slice does not remove large-plan limits.

`core/delivery_checkpoints.py` determines when a group is complete and whether its
historical handoff remains usable. `delivery run` verifies a due group before
starting more work; `run-next`, previews and execution under the delivery lock
cannot bypass a barrier. Shared preflight checks required handoffs, executed
contracts, source authority and child/prerequisite stops before provider calls.
Linked child task text is immutable contract evidence; explicitly completed units without child
state require the contract in their recorded commit. Before the initial review,
any contract present in a covered child's result commit or the assembled candidate
must match that execution evidence, with the same newline and surrounding-whitespace
normalization as checkout comparisons. Linked child evidence still supports absent,
uncommitted contracts. Absence from the assembled candidate is permitted only when
the contract was already absent from that child's result commit; deleting a committed
contract is an authority change and blocks review. The candidate is checked again
after assembly and before invoking reviewers. Checkpoints run the enabled
ordinary build/test/check phases; `delivery.verification.final_checks` remain
root-only. Semantic review checks the group's due outcomes while retaining full
source prohibitions, rather than treating future work as missing implementation.
Security review and physical read-only enforcement use the existing gate boundary.

Progress adds `checkpoint_verifications` (records keyed by logical node ID) and
`checkpoint_ids` (the fixed recovery-node set captured at first verification).
Root `verification` retains its exact-candidate semantics. Checkpoint policy
identity additionally binds the declaration, scoped requirement context and
completed contract bytes. A passed checkpoint becomes an `accepted_handoff`, not
approval of the current final tree: covered commits/handoffs, contracts, source,
applicable rules, effective review/validation policy and ancestry from its reviewed
candidate must still agree. Ordinary downstream commits and later repair ownership
additions do not alone reopen it. Changed covered inputs invalidate the handoff;
if downstream work already started, the coordinator stops for reconciliation.
Covered contract contents must match between the reviewed and current assembled
commits, even when the operator checkout retains the original contracts. A
contract's addition or deletion also invalidates the handoff. Contracts absent
from both commits retain their existing binding to immutable child task evidence
and the checkout policy fingerprint.
The source task must be a regular file in the initially reviewed candidate and
match its declared source hash. Historical handoffs recheck that hash in both the
reviewed and current assembled commits. Source hashing uses UTF-8 text with
universal newline normalization, matching plan validation, without stripping
whitespace. Missing, changed or symlinked candidate sources block checkpoint
approval or invalidate the handoff before consumers and the root gate proceed;
the operator checkout cannot substitute for committed source authority.
The delivery plan also binds checkout authority to Git: initial review requires
the candidate plan to match the captured plan, and handoff reuse checks the
reviewed plan against its receipt and the current assembled plan against the
current checkout. Coordinated amendments and repairs may change both current
copies without invalidating unrelated covered inputs. The private optional
`plan_content_fingerprint` records newline-normalized plan content alongside the
existing raw-byte `plan_fingerprint`; capture verifies both against the same
checkout bytes. Only newline conversion is tolerated, preserving Windows Git
compatibility without accepting changed YAML authority. Incomplete receipts
cannot release consumers; terminal stops remain binding.
Direct child resumes (including `--reset-failed`) consult the same parent barrier
before resetting state or constructing an orchestrator. A stale identity does not
clear a recorded security rejection or read-only boundary violation.
Failure to append review or terminal audit evidence must also preserve that
boundary verdict in control state; audit failure alone cannot make it retryable.
These terminal results persist against the matching running checkpoint gate and
attempt even if the assembly advances or fails during review. They retain the
captured candidate without rolling back the assembly or replacing a newer attempt;
ordinary results still require the current candidate. Final-gate boundary results
also retain their captured attempt, including boundaries from candidate child reviews.
Checkpoint records additionally retain private `review_rule_fingerprints` for
applicable reviewer and security-reviewer rule files. Their candidate contents
must match both the reviewed and current assembled commits; operator checkout
contents cannot substitute for this evidence. Checkpoint rule fingerprints do not
alter the root verification identity.
Checkpoint authority reads batch regular-file metadata and bounded blob payloads
from Git, deduplicating identical blobs and repeated commits within a check.
Plan and source fingerprints share one read per distinct commit under their
common regular-file and newline-normalization policy; raw contract and reviewer-rule
fingerprints retain their own policies. Checkout plan bytes are still checked
against the captured status before comparing candidate content.
Symlink and missing-path checks retain component-level validation. Within one
read-only evidence operation, checkpoint handoffs share authority-file fingerprints
for the same exact commit, project and repository context, paths and interpretation
policy. Repository context is read again on each request; symbolic refs and
abbreviated object IDs are not cached. Candidate refs, checkout plan/contracts and
effective policy are revalidated on every handoff decision. Neither handoff
verdicts nor Git fingerprints survive the operation.
Overlapping scopes and distinct exact commits can reuse individual regular-file
blob fingerprints in that same LRU. Each new commit/path request still checks
repository context and file metadata before reuse. Blob identity binds the object
ID, size, project/repository context and interpretation policy; only missing
payloads are requested, in bounded batches, and nothing from a batch is retained
until its full response validates. Read accounting charges each fingerprint request,
blob batch and actual Git exchange; individual in-memory blob lookups consume no
additional reads. Distinct blob keys and materialized results remain subject to
the shared artifact and memory limits. Link resolution keeps its component-level
checks without this blob reuse. Eviction or a new operation requires reading the
payload again. Candidate commit and tree identities use one fresh Git metadata
exchange, with both object types validated before constructing the snapshot.
Each historical handoff checks the live assembly branch and reviewed-commit
ancestry in one fresh ref query. Acceptance requires the exact local branch,
captured assembly commit and commit object type; a tag or similarly named child
ref cannot stand in for a missing branch. The query is never cached, ignores Git
replacement history and shares the evidence operation's read/output budgets.
Whole-plan handoff checks in status/readiness and finalization traverse checkpoints
children first, computing each node's historical handoff once per operation.
Commands that immediately need configured readiness load fresh plan/progress
authority and project checkpoint barriers directly with the effective policy,
without a preliminary configuration-free projection. The result retains the
complete public status and consumer barriers. Assembly reconciliation and later
reads across mutation or lock boundaries remain separate fresh operations.
The bounded run coordinator reads raw plan/progress for its invocation unit bound
and durable-progress comparison. After assembly reconciliation, configured
readiness and checkpoint selection share one short-lived evidence resolver;
selection still rechecks mutable authority and handoff decisions. Integrity is
checked before leaving this read phase, and failures preempt provider or child
work. No resolver survives into recovery, verification admission or finalization.
When the coordinator reaches finalization with that same status and no intervening
recovery, it uses the existing readiness projection only to choose verification
or finalization, without projecting the hierarchy again. Recovery invalidates
this routing shortcut. Verification and finalization still read and validate
their own current authority; a projected pass never authorizes publication.
Finalization's current-result checks load fresh raw authority before their own
configured handoff validation, including after acquiring the progress lock;
they do not first compute a public scheduling projection. Public result snapshots
after mutations retain their complete checkpoint projection.
Candidate-review updates and verification-result persistence read fresh plan/progress
authority without computing the whole-plan status projection. Under their existing
locks they still check validity, captured attempt, candidate identity and assembly
ref. Candidate updates validate required child handoffs and retained control;
successful completion validates accepted checkpoint or final-gate evidence before
writing the result. This internal read is not scheduling readiness: public status,
consumer selection and execution retain their checkpoint barrier projections and
preflight. Security/read-only boundary persistence keeps its independent path so
unavailable ordinary authority cannot erase a detected boundary.
Checkpoint selection uses the same children-first order and checks each visited
handoff once in a fresh evidence operation, stopping at the first due node.
Selection integrity or resource failures block both preview and execution before
provider work; a selected checkpoint still requires fresh preflight.
Consumer barrier checks retain declaration order and stop at the first blocker.
Their lazy subtree traversal checks each needed handoff at most once, including
unusable handoffs, within that one read operation. Unaccepted parents and failing
children retain short-circuit behavior; unrelated later subtrees are not inspected
before returning an earlier blocker. Global terminal boundaries still preempt the
traversal, and artifact integrity is checked even on an early return.
Verification admission combines that barrier traversal with the immediate-child
handoff requirement in one fresh evidence operation. A due node may enter review,
but its children must pass; visited subtrees are not validated a second time for
this requirement. Admission before locking, under the capture lock and after
assembly remain separate decisions. Public status projections are not reused as
admission authority.
Checkpoint recovery preflight shares immutable evidence reads between its barrier
traversal and later immediate-child checks. It rechecks mutable authority and
handoff decisions after the intervening configured readiness projection; that
projection and retained-result recovery checks keep their earlier error precedence.
The enclosing evidence operation checks integrity even when recovery returns early;
the next preflight starts with fresh reads and no retained fingerprints or decisions.
Recursive closure bindings and artifact integrity still require validation.
A failed child prevents
its ancestors from admitting consumers while independent siblings remain checkable.
The traversal retains no decisions between operations; evidence integrity is still
checked before returning, and later status captures, provider calls, publication
and lock reacquisition cannot reuse its handoff projection as authority.
Pending-repair discovery uses the caller's captured plan identity and declared
nodes, reading repair control afresh without constructing another checkpoint
status projection. Discovery does not authorize repair; recovery still reloads
and validates its inputs under the delivery lock.
Authority paths use literal Git pathspecs and blobs are read by object ID. Colons
inside repository-relative filenames are supported where the host filesystem
allows them; absolute paths, Windows drive prefixes, backslashes and parent
traversal remain rejected. A valid source filename must not become a blocker only
when a completed group reaches its checkpoint.
Later code changes are reviewed at subsequent checkpoints and by the final
gate. Candidate applicability is separate from the historical admission barrier;
it does not reopen consumers that already started.

**Structured checkpoint evidence:** `core/delivery_checkpoint_evidence.py` retains
the exact parsed successful obligation results outside audit replay. One private,
versioned `checkpoint-evidence-<gate-sha256>-<attempt>.json` artifact contains the
plan/node identity, captured completed-unit commits and handoff fingerprints,
constraint IDs, obligation IDs/outcomes, and the verification record binding.
That binding includes source/plan/policy identity, applicable rule-content hashes,
semantic/security outcomes, validation execution/reuse flags and config identity,
and the existing private audit reference for detailed phase provenance. It does
not copy source text, contract text, review summaries, diagnostics or child audit.

The artifact is written only after validation and required read-only reviews
succeed. Its SHA-256 is linked by private control field
`checkpoint_evidence_fingerprint`; the matching persisted `passed` attempt is the
sole acceptance authority. Completion rechecks the artifact and candidate under
the delivery lock before publishing the pass. A stale/interrupted attempt or an
unreferenced artifact cannot release a barrier. Recovery preserves the orphan
for local inspection and records a new attempt; it never promotes an orphan by
replaying audit. Conflicting content cannot overwrite an existing attempt artifact.
Checkpoint attempt numbers increase across candidate and policy changes within
the logical node, so returning to an earlier gate identity cannot reuse its
artifact. Root attempt numbering and persistent repair budgets are unchanged.
Writes reuse atomic, owner-only delivery control storage, with bounded reads and
link/hardlink rejection. The current private control-file ceiling is 2 MiB;
artifact content is limited to the already bounded scope and fixed-size identities.

Handoff checks and verification preflight load the artifact through one strict
parser, checking integrity, exact record binding, completed-input identity, and
typed obligation closure. Reuse also checks current scope and the existing
candidate-authority rules. Missing or malformed evidence blocks before another
reviewer call; restore the captured evidence rather than reconstructing results
from counts. Root records, failed reviews and terminal stops do not require a
successful checkpoint artifact.

These results remain private historical evidence, not approval of a later tree.
The final gate can consume them through bounded composition described below;
it never embeds descendant review history. The existing source, packet and unit
limits still apply to the full-review fallback; nesting does not lift them.

**Checkpoint candidate applicability:** `core/delivery_checkpoint_applicability.py`
derives a decision for the current assembled candidate and effective policy from
accepted typed evidence. An unchanged Git tree with a still-valid historical
handoff permits `exact` reuse. A different tree requires fresh verification;
unchanged contracts, path disjointness, Git ancestry and passing tests do not
establish semantic independence. A current semantic root rejection also requires
re-verification even when the tree is unchanged; it does not rewrite historical
admission. The final gate establishes applicability through either a full review
or a composed assessment grounded in current code and bounded change evidence.
Successful composition replaces the full semantic review for that candidate.
With separately verified final responsibility, required security review can also
compose accepted security evidence through its own applicability assessment.

For plans with checkpoints, a successful root gate persists its exact typed
obligation results, completed inputs, constraint coverage and verification binding
in a private `root-evidence-<content-sha256>.json` artifact. The root record's
`root_evidence_fingerprint` is its sole acceptance reference. Content addressing
preserves distinct results when root attempt numbers restart. Storage uses the
same bounded, owner-only, atomic and link-rejecting path as checkpoint evidence.
Publication rechecks coverage and artifact integrity under the delivery lock;
an orphan, interrupted write or unaccepted assessment cannot establish applicability.
Readiness, current root reuse and finalization also require this evidence. Missing evidence
cannot be reconstructed from aggregate success counts or audit history.

An accepted current root assessment or a separately accepted current-candidate
checkpoint review establishes `reverified` applicability for
historical checkpoints whose authority and completed inputs still match. Original
checkpoint records, artifacts and recovery budgets remain unchanged. Each private
decision binding includes the original receipt identity and fingerprint, the
current candidate/authority/policy identity and, when used, the accepted root
artifact fingerprint. Decisions are derived again from these durable inputs on
resume; no mutable historical receipt is relabeled as a newer pass. Changed trees
without accepted current evidence project `verification_required`; invalid
authority, unavailable evidence or terminal stops project `unavailable`. Without
an effective policy, applicability remains `not_checked`.

Ordinary checkpoint projections expose only this allowlisted `candidate_evidence`
status alongside the existing historical handoff status and the plan's assembled
candidate identity. Prompt bodies, result artifacts and decision bindings remain
private. Neither prior reviews nor evidence chains are added to provider prompts.
The normal root findings, bounded repair and re-verification path resolves changed
code; ordinary uncertainty does not add an operator approval step.

An eligible checkpoint repair depends only on its completed scope. Preparation
captures and rechecks only that scope's contracts and child execution evidence;
pending or unrelated units do not consume its contract context budget. Repair
write scope and inherited assets come from affected obligation owners within the
checkpoint, including when prepared publication resumes. Root repair retains its
full-plan contract and completed-child checks. Checkpoint repair publication
extends that checkpoint, unaccepted groups covering its full scope, and any later
group needing its repaired prerequisites,
and adds the repair dependency to downstream consumers. They therefore inherit
both the repaired assembly and normal dependency handoff evidence. Completed units
and contracts remain unchanged. Schema-3 coordinator repairs carry `repair_node`;
a later node's repair may extend root obligation ownership without retroactively
making it a prerequisite of an earlier accepted group. The earlier scope retains
only its own contributions; final verification still checks the complete outcome.
Nested composition applies the same scoped ownership rule to child obligations
and source constraints. Owners outside the current checkpoint do not change its
unchanged local delegation receipt. Owners added inside it must still satisfy
child attribution or invalidate that receipt. At the final gate the scope is the
whole plan: later repair owners cannot be discharged by an earlier child receipt,
and require renewed authority or a bounded full review.
Unfinished publication blocks children and resumes from private control snapshots.
Repair preflight determines accepted groups using currently usable handoffs under
the effective policy, not merely stored `passed` results. It freezes that set in
private repair control state before authoring; publication and resume reuse it so
stale covering groups inherit the repair consistently.

Each fixed logical node, including the root, permits one published repair and two
persistent authoring attempts. Thus N declared checkpoints permit at most N+1 repair
units and 2(N+1) authoring calls across resume. Renaming, removing or adding nodes
after verification starts is rejected; a new candidate cannot replenish a node's
budget. Schema-3 coordinator repairs cannot be split by amendment to expand the
fixed node budget; this is rejected before authoring/publication.
If crossing groups would require rewriting an already published repair's
dependencies, preflight stops with `delivery_repair.repair_lineage_bound` before
reserving another authoring attempt; changing that topology requires a follow-up
plan. Previously accepted groups keep their historical scope.
Root-only plans keep their existing one-repair budget. Checkpoint control
and append-only audit files use `checkpoint-<id>-integration-repair.json` / `.jsonl`
and `checkpoint-<id>-verification.jsonl` under the plan's private state directory.
Public status/run projections expose only bounded checkpoint identity, state,
coverage counts, attempt, candidate commit and stop code. Raw findings, contracts,
prompts and provider output remain private evidence.

The final gate is mandatory after all work, including repairs. It covers
cross-group and future obligations and approves only the exact final candidate.
Adaptive insertion/regrouping, recovery after local budgets are exhausted, rolling
windows and lifting global plan-capacity guards remain later work.

**Shared node composition:** `core/delivery_composition_scope.py` captures one
parent verification scope, its explicitly selected immediate children, exact
retained authority restored from validated receipts, and final-check applicability.
The verification snapshot carries this immutable composition scope alongside its
candidate identity. The plan adapter selects only declared immediate children for
the final gate or an intermediate checkpoint; leaf checkpoints have no composition
scope. Selection is adapter policy, never a traversal by the shared mechanism.
Preparation independently reviews delegation and interfaces at every composing
node. `composition_authority` contains input-bound intermediate receipts alongside
existing leaf and final receipts; private `verified_composition_authority` restores
only unchanged, independently checked packets. No receipt can be minted from graph
structure alone. Source attribution names affected ancestors as well as leaves,
including for context-only fragments. If a missing receipt restores a child's full
authority beyond its parent's scoped packet, composition is unavailable and each
node requires its preflighted full review.
`final_gate=false` delegates to one top-level subtree, not multiple unrelated owners.
Compact capture checks direct/inherited unit and obligation coverage, constraints,
source-fragment coverage and the exact set of independently checked interfaces.
It cannot authorize new source omissions or replace independent attribution.

Both roles use the same captured scope for packet construction and accepted-response
validation in `core/delivery_composition.py`. Attempt capture freezes accepted
historical and candidate-review references, checks candidate/attempt binding and
rejects children outside that scope. Typed closure construction checks each child's
scope and execution inputs before resolving complete parent coverage privately.
Only direct results and immediate child references enter the closure artifact;
child-local descriptions, outcome lists and history do not enter compact parent
prompts or response templates. Rendered preflight selects a bounded review route
for the parent and explicit immediate children, with final-only checks applied solely
by adapter policy.

`core/delivery_reverification.py` owns the common finite composition/child-review/
reassessment cycle. The delivery coordinator supplies the existing durable exchange,
review and persistence operations; it retains finalization, assembly reconciliation,
final validation and progress ownership. Real verification, readiness, audit,
resume and final evidence validation use these shared paths. Capturing a scope
neither allocates another attempt nor changes accepted identities, recovery budgets,
historical admission or terminal boundary precedence. Composition reservations,
accepted role decisions and finite re-verification control live on the executing
node's record. Intermediate checkpoint artifacts may contain typed closures with
direct results and immediate child references; recursive loaders check exact scope,
record binding, immutable execution inputs and cycles. Nested execution inputs use
canonical unit-ID ordering so closure reconstruction does not store descendant order
lists. Flat evidence keeps its existing ordering. No descendant descriptions or
history enter compact parent packets.

Scheduling is children-first regardless of declaration order. Explicit verification
also requires accepted immediate children. Existing selection, dry-run and direct
child-resume barriers remain enforced; deterministic assembly reconciliation still
precedes handoff checks. Repair adds ownership to the repaired node and its ancestors;
other consumers receive dependency edges without duplicating repair ownership.
Changed work invalidates affected evidence and must pass current verification.
Security/read-only boundaries survive concurrent candidate changes and audit failures.

Candidate re-review uses the same bounded node cycle recursively: a composing child
reviews its retained authority and immediate children, descending only when their
applicability is uncertain and reassessing integration on the return path. Finalization,
final-only validation and the mandatory exact-candidate final gate stay unchanged.
All current global and fallback limits remain; this is not a large-plan capacity claim.

**Bounded node composition:** the plan adapter to `core/delivery_composition.py`
supplies at most eight nonoverlapping immediate children and 32 direct units per
composing node, including the final gate. Only obligations whose complete current ownership lies inside a child can
be inherited; later repair owners leave an obligation direct. Without separately
verified final responsibility, the packet retains full source authority, constraints,
source accounting and direct work, replacing covered unit metadata with typed receipt
references and obligation descriptions. Required security review then remains full.

`core/delivery_final_authority.py` owns the optional compact final packet. Preparation
may mark a source-accounting fragment `final_gate: false` only when exactly one
checkpoint completely discharges that child-local requirement. The default is true.
Each child supplies at most 4 KiB of `integration_context`: an independently checked
interface description for assessing integration and security, not a substitute for
exact governing authority. Global, shared, cross-group and final-only requirements
remain exact final authority, including enclosing context and prohibitions.
The independent verifier sees the complete source and all contracts and must
separately approve `final_gate_authority_complete`. Its audited input fingerprint
binds exclusions and interfaces. Only an unchanged independently approved draft can
receive a `final_gate_authority` receipt, binding the proposed final packet and all
contract contents. This also requires every checkpoint's authority receipt.
Declarations alone never authorize omission; unsupported ownership, changed inputs
or missing receipts select full authority without minting replacement approvals.

The compact packet carries exact retained source, direct units/outcomes, applicable
constraints and immediate child references with checked integration context, coverage
hash/count, origin candidate and accepted evidence hash. Dependencies on child internals
are represented by checkpoint IDs. Child contracts, internal obligation lists and
internal accounting do not accumulate in the parent prompt. Both final reviewers use
this packet, with independent decisions and a conditional bounded fallback for each role.
It includes complete project-relative changes since each child candidate within
a shared 64 KiB delta budget (at most 32 changed paths per child), with a 128 KiB
serialized context ceiling. With independent parent/child authority, oversized
textual deltas first require bounded child evidence refresh as described below.
Binary, private-path or unsupported deltas select full review; no truncated delta
establishes independence. Git reads are
bounded and timed out. Path inspection and diff rendering both disable rename
detection so the original side of a rename cannot hide a private path.
Delta paths also obey configured private state/report roots and build-tool
environment-file exclusions, including deleted historical paths. All diff reads
explicitly disable submodule suppression; gitlink changes select full review
before diff content is read because pointer changes are not complete dependency evidence.
Individual review prompts retain the 512 KiB ceiling.
Rendered prompts include rules, JSON escaping, response templates and correction
headroom. Composition is chosen when its packet fits and is smaller than full review.
With independently checked retained/delegated authority it may also proceed when
the expanded full review does not fit, provided every required child has a bounded
route. These are supported-path bounds, not new plan-size limits.

The same read-only semantic reviewer assesses direct obligations, retained authority
completeness, cross-group integration and explicit `checkpoint_results`. Each
child decision is `applicable` or `verification_required`, with a bounded rationale;
changed-tree applicability must cite its supplied delta and inspect relevant code
and shared dependencies. Citations and schemas are checked deterministically;
semantic correctness remains the reviewer's responsibility. Native provider
inspection retains the existing read-only scope and timeout boundaries. This
slice does not claim a new cross-provider per-file retrieval quota.
Only applicable children enter the exact typed final obligation closure. On the
compact path, the final artifact stores direct results/inputs and bounded immediate
child evidence references, rather than duplicating every inherited outcome or unit.
Deterministic coverage validation resolves those children privately, restores declared
execution order and checks the original completed-input fingerprint and exact scope.
It checks typed results, never infers success from a hash or count. This host-side
resolution remains bounded by the current flat plan limits and never feeds expanded
child state or audit history back into prompts. With verified final authority,
ordinary uncertainty invokes selective candidate re-verification below. Child
regressions, partial repair findings, repeated uncertainty or two malformed
responses select the preflighted full semantic review. Confirmed
external-dependency, scope and unavailable-authority dispositions remain stops.
Security review, when required, independently assesses the current candidate.
Compact security composition requires accepted security results for every child and
uses its own `checkpoint_results` with empty functional `obligation_results`.
Semantic applicability never proves security applicability. Security uncertainty can
request the same selective child review; unsupported or still-uncertain results use
full security review. Confirmed security rejection and read-only violations remain
terminal even if applicability is uncertain or audit persistence fails. Ordinary
validation and final checks also remain mandatory.

Before the first composition call, the captured running final-gate record durably
sets `composition_attempted` for semantic review or `security_composition_attempted`
for security review. One initial exchange per role (at most two calls for format correction) is permitted
for that unchanged gate across resume; an interrupted initial exchange without
accepted evidence can use its single remaining full fallback if that packet fits;
otherwise it stops with `hierarchy_required`. A supported
uncertain result can additionally authorize one parent reassessment, as below. The read-only workspace boundary
is checked before each composition call, including a format correction. After private
audit succeeds and the candidate remains read-only, a content-addressed `composition-evidence-<sha>.json`
stores the typed response, packet fingerprint, current gate identity and immediate
receipt fingerprints. The record's role-specific `composition_evidence_fingerprint` or
`security_composition_evidence_fingerprint` alone accepts it under the delivery lock. An orphan or audit transcript is never reused. Accepted
decisions, including fallback decisions, survive interruption before security review;
missing referenced evidence blocks before providers. Final typed evidence binds the
composition reference, and readiness, reuse and finalization validate it. Historical
checkpoint admission and fixed logical-node repair budgets remain unchanged.
Non-approved authoritative stops are persisted as gate failures, not cached as
accepted composition. After an external prerequisite is resolved, an explicit retry
can run full review. Security and read-only boundary stops continue to preempt review.

**Selective checkpoint verification on the final candidate:**
`core/delivery_reverification.py` owns the bounded private control schema, candidate
identity, accepted-reference resolution and rendered-packet preflight. The existing
final-gate coordinator schedules the work; there is no new operator approval step.
Compact composition with independently verified authority can request this path;
a complete negative full review can also request one child under the attribution
rules below. Each request names a declared immediate child checkpoint.
The coordinator reviews its original exact authorized scope, current contracts and
completed execution inputs against the final candidate in a detached read-only
workspace, with configured validation and both required reviewer roles. Validation
for a child excludes root-only final checks; final validation remains mandatory.

Each composing node's private `reverification` control contains at most eight child
reservations/results, each bound to its original admission evidence fingerprint,
and per-role reassessment and fallback reservations. A candidate child's control is
stored in a content-addressed `candidate-node-<sha>.json` artifact; its parent keeps
only the immediate child's bounded record and a `reverification.reference` pointer.
These files bind the owning gate and contain local control, never recursively embedded
descendant control. Publishing updates references along the captured path under the
delivery lock. Ordinary descendant writes also require the captured initiating gate
identity and attempt to remain running, so an older invocation cannot overwrite a
resumed attempt's reservations or results. Terminal boundary capture remains exempt
from this freshness check. Candidate completion timestamps are reserved before immutable evidence
publication so interruption can reconstruct the same accepted result. Orphan files do not authorize reuse. Missing, altered, cyclic or
out-of-scope references block before providers. Terminal boundary classifications
propagate to ancestors independently of freshness and remain visible without loading
sidecars. The initiating record receives the terminal classification before descendant
control is refreshed; missing or unreadable sidecars cannot erase a detected boundary
or turn it into a retryable failure. Historical checkpoint admission records are
never overwritten.
Each child has a distinct
identity derived from its checkpoint policy and the captured parent gate, with one
attempt. Successful typed checkpoint artifacts use the existing immutable storage
and strict coverage parser; only the accepted control pointer authorizes reuse.
Original admission records, contracts, completed units and repair budgets are never
rewritten. Final closure can reference either original evidence whose applicability
was established or newly accepted exact-candidate evidence. A child pass alone does
not satisfy the final gate's retained/global authority or cross-group integration.
Required security establishes applicability independently.

For each unchanged composing node the maximum is one initial composition, one parent
reassessment and at most one fitting full fallback per role. Each exchange permits at most two calls
for format correction. Before entering a candidate node, its durable reservation
charges the worst case of 12 calls, including both roles, even if less work is needed.
The initiating gate and all recursively requested nodes share a maximum of 32 node
reservations (384 possible provider calls); reservations are the accepted control tree,
not a count inferred from audit or successful results. This is a recovery work bound,
not a plan-size limit. Repeated requests, role changes and resume do not refund or
refill it. Child identities bind the parent gate and therefore the captured authority
and hierarchy; reparenting cannot reuse reservations against changed authority.
The bound includes spent/interrupted exchanges, not just successes.
Children already accepted for one role's request serve the other role's request
without another child execution. Parent reassessment still reviews integration.
Repeated uncertainty, a consumed child exchange without accepted evidence or a
semantic gap outside the supported local recovery path selects the preflighted full
review and existing typed repair path. Confirmed external/authority/security/read-only
stops preempt further automatic review. After resolving an external prerequisite, explicit
verification can spend the remaining full fallback without reopening the child
exchange. Security/read-only child boundaries remain durable even
if auditing fails or assembly advances; they also block after candidate/policy changes.

A complete negative full semantic review at a composing node can also request one
immediate child's verification. The persisted full assessment must identify all
scoped outcomes, and every unsatisfied obligation and finding must belong wholly
to that one child under independently checked delegation, including unit ownership.
This is a request for fresh verification on the same candidate, not inherited repair
authority. Only the child's own eligible finding can enter the existing local repair
handoff, renewal and fresh ancestor verification. A child pass does not cancel the
parent rejection. Mixed, retained-parent and unattributed gaps keep the existing
bounded fallback or stop. The request reuses the same candidate reservations and
full-result storage; resume cannot replace the consumed full exchange with another
review. A stored rejection remains binding even after additional child gaps, whereas
a stored approval must cover every later child rejection. Terminal boundaries and
initiating attempt checks are unchanged.

**Bounded refresh for oversized checkpoint deltas:** for intermediate checkpoints
and the final gate, a complete metadata inspection may establish that a public
textual delta exceeds the shared byte allowance or the per-child path allowance.
With intact independent parent/child authority and accepted historical evidence,
this requires review of the affected immediate children before the first parent
composition exchange. It does not manufacture an applicability decision.
`core/delivery_delta.py` reads complete raw and numstat metadata incrementally,
using 4 KiB chunks and at most 16 KiB per NUL-delimited record. Counts and
length-delimited SHA-256 path-sequence digests bind the two views without retaining
all paths. Each origin/candidate inspection shares a 16 MiB total metadata budget,
a 100,000-path allowance and a 20-second deadline across both Git processes.
Successful EOF and process exit are required; timeout, interruption and parser
failure close/reap the subprocess and cannot authorize refresh. These are host-work
bounds, not prompt budgets or maximum plan sizes. No scan history or path inventory
enters parent prompts. Incomplete metadata, binary or
gitlink changes, private paths, unavailable Git and unsupported authority retain
the existing full-review/stop behavior. Missing or corrupt accepted evidence blocks
before providers. Other packet limits do not authorize refresh.

The node's private control optionally stores per-role `refreshes`, containing only
selected child IDs, original evidence fingerprints, typed `delta_bytes` or
`delta_paths` reasons and a `review_reserved` flag. The existing role-specific
composition-attempt flag reserves this cycle before child work. `review_reserved`
separately reserves its initial provider exchange after child success; interruption
after that reservation cannot replay the exchange. Requests inherit the captured
candidate, authority and initiating-attempt checks of ordinary descendant writes.
They are not accepted reviewer evidence and never appear in parent prompts.

Composing children use this same recursive cycle; leaves receive scoped verification.
Accepted exact-candidate results are shared across roles and resume. All child work
charges existing node/subtree reservations, with no additional refresh allowance.
Both roles' available full and prospective composed routes are sized before calls.
A sizing-only preview substitutes bounded exact-child references; execution rebuilds
the real parent packet from accepted child evidence and independently reviews retained
authority and integration. Child gaps use the existing scoped repair/fallback paths;
security, read-only and external boundary stops preempt parent work. Unusable or
still-oversized packets retain the preflighted fallback or technical/budget stop.
Global plan limits remain unchanged; full review is conditional on packet capacity.

**Shared private evidence resolution:** `core/delivery_evidence_resolution.py`
provides an explicit read context for one deterministic operation. Recursive
checkpoint/final-gate closure, composition, candidate-control and full-result
readers share parsed artifact JSON within that context. Checkpoint authority-file
Git fingerprints use the same bounded LRU and resource accounting. Each use still
validates the expected digest, accepted attempt, node, scope and candidate bindings; the
cache stores neither approval decisions nor expanded descendant closures.
Callers receive separate mutable copies. Status projection, barrier checks,
candidate preflight and finalization use the same readers. Publication closes its
read phase before writing. No context survives a provider exchange, lock
reacquisition, publication or a new status/resume snapshot.

Each resolution operation bounds artifact reads, memory use and evidence-tree
traversal in addition to the storage layer's per-file limit. Concrete allowances
are defined by `EvidenceResolutionLimits` in `core/delivery_evidence_resolution.py`.
Accounting includes integrity rechecks, repeated reads and parsing after cache
eviction, and expanded authority. Shared Git requests also charge unique request
identities, actual Git exchanges and output bytes, retained fingerprints and
caller copies; eviction requires a new Git read. Limits are shared with sidecars,
not multiplied by adding a second cache. Expanded descendant closures are never
memoized at each ancestor. These host-resource limits are independent of provider
budgets; existing source, plan and active-unit limits remain in force.

Private sidecar cache hits repeat secure filesystem identity checks. Before a read
operation returns successfully, every used sidecar is read again through the private
storage boundary and its raw-content hash is checked; timestamps alone cannot
attest unchanged content across platforms. The integrity read allowance is
reserved while loading. Resource exhaustion fails closed with
`delivery_verification.evidence_budget_exhausted` and
`resolve_delivery_evidence_budget`, without treating it as a semantic rejection,
refunding provider reservations or authorizing more provider work. Missing,
changed or corrupt evidence retains its existing stop behavior. Known terminal
security/read-only classifications are checked without needing descendant
sidecars and take precedence over resource resolution.

**Compact exact evidence closure:** accepted node evidence is represented in memory
by direct typed results and immediate-child references, matching the existing private
artifact structure. Sorted iterators merge execution bindings and obligation outcomes;
shared constraints retain union semantics. Every node checks exact identities,
duplicate coverage, accepted counts and its ordered execution fingerprint without
constructing and reparsing an expanded descendant payload. Scope checks and composition
outcome matching consume these views directly. Noncanonical declaration order uses a
temporary index at the requesting node; ordinary canonical traversal streams the hash.
Publication checks child execution against the captured snapshot and validates the
resulting closure through the same reader before acceptance.

Local typed allocations and traversal work charge the existing resolver budgets.
Typed results are retained once per occurrence in the loaded tree, rather than copied
into every ancestor. The tree still grows with evidence size, and existing per-node
execution hashes still require visiting covered units; this is not constant-memory or
linear-time validation of an arbitrary graph. Plan/scope snapshots and global capacity
limits remain unchanged. No persisted schema, prompt, provider allowance or acceptance
boundary changes with this representation.

**Conditional full fallback:** `core/delivery_review_route.py` measures full and
compact routes separately for each role. Preparation uses a sizing-only exact-child
preview restored from independently checked authority; it cannot predict later code
changes or reviewer outcomes. Leaves and nodes without checked delegation must fit
full scoped review. Every immediate child and required role must have a bounded
route; the full source (128 KiB), serialized plan (256 KiB) and active-unit (256)
guards remain in force. Readiness, fallback selection and the runtime reviewer all
enforce the local obligation bound as well as rendered prompt bytes for both roles.
A larger total outcome set requires checked composition with bounded direct work;
it cannot fall back to a full review that exceeds either bound. Typed evidence still
requires exact closure over every current outcome, including inherited children.

For completed candidates that need composition, readiness/dry-run inspects actual
child evidence and deltas in a temporary preview checkout. Execution repeats this
preflight in the candidate workspace before any provider call. Unsupported/private,
binary or gitlink deltas require full review; missing immutable evidence remains an
evidence stop. If the required packet cannot fit, `hierarchy_required` blocks work.
No preview is approval and no evidence is truncated to make a route available.
After a validated candidate-repair publication enlarges a child scope, readiness
checks the historical evidence's integrity but defers candidate composition until
ordinary checkpoint barriers obtain fresh admission. An unreconciled scope change
or missing/corrupt historical evidence remains blocking.

Eligible child and retained-parent gaps still use scoped repair and independent
authority renewal. Repair preflight sizes the proposed renewed local packets before
authoring or independent-review reservations; this private capacity preview cannot
authorize publication. Global limits and other readiness errors are never deferred,
and publication still requires every exact independent approval.
Malformed or interrupted composition, incomplete findings and
remaining uncertainty can use only an available, unspent full fallback. Its complete
prompt is checked again before any durable fallback reservation. If it cannot fit,
the unresolved assessment stops with `hierarchy_required`; consumed fallback budgets
retain `reverification_budget_exhausted`. Neither route grants approval or resets
reservations. Accepted results survive resume, and terminal security/read-only stops
continue to preempt ordinary freshness and audit/control failures.

A semantic rejection from a descendant requested by security also supersedes earlier
semantic composition passes along the affected ancestor path. Immediate references
retain a monotonic `semantic_gap` flag even when a descendant's local fallback later
approves; no descendant history or finding list is copied into ancestors. Before continuing security or accepting the final gate,
the coordinator routes an eligible leaf or retained parent finding to scoped candidate repair, or
uses an available full semantic fallback and its normal repair outcome. Without
either route it stops; earlier semantic approval cannot close the detected gap. Fallback
evidence binds the child rejections known at that review; an earlier fallback cannot
cover a later rejection or receive a new budget. This
requirement survives interruption and is checked by readiness and final evidence
validation. Security fallback rejection goes directly to terminal boundary
persistence for the captured attempt, without ordinary acceptance/freshness checks
that could discard it when assembly advances.

**Scoped recovery from candidate findings:** a semantic `repair_required` assessment
inside one independently attributed leaf can stop recursive composition with
`delivery_verification.candidate_repair_required`. The local assessment stays in
its existing private repair-input artifact. Each ancestor's repair-input artifact
contains only a bound immediate-child reference (node, gate, attempt and input
fingerprint), its own identity/attempt and captured repair policy. No flattened
finding list or audit replay authorizes repair. Both reviewer request paths use the
same handoff; a descendant semantic rejection invalidates prior ancestor approval.

The repair coordinator validates current initiating authority and the accepted
candidate-control chain before projecting the producing leaf record for repair.
Historical admission is not overwritten by that projection. Only findings whose
obligation owners and permitted scope lie inside the leaf qualify. Shared and
enclosing source authority comes from its independently checked packet; the repair
prompt includes exact selected fragments, local plan context and owner contracts.
Missing attribution and unsupported decomposition retain the full-review/stop path.
Parent-owned integration findings have the separately checked compact path below. Review authority must still match the candidate;
preparer-only policy corrections are allowed before authoring reserves an attempt.
Once reserved, the existing repair state's effective policy stays frozen.

`delivery run` and dry-run resolve this handoff to the original logical node's
repair state. One published repair and two authoring attempts remain the bound;
a candidate-review identity never creates another allowance. All ordinary repair
preflight, scope/asset/contract/handoff checks and provider workspace validation
apply before authoring. Publication appends ownership to the leaf and its ancestors.
Already completed consumers retain their execution dependencies. Runtime checkpoint
barriers cover direct and transitive consumers, including paths through completed
units, until the repaired scope passes again. Scope members (including the repair)
and independent units remain outside that barrier.

The prepared repair snapshot preserves prior progress/admission and binds the exact
enlarged plan. Once publication completes, that evidence permits affected checkpoints
to be reverified despite their already completed consumers, only while the original
unit records, exact plan and publication lineage remain intact. It never makes the
old receipt applicable to the enlarged scope or permits new downstream work. Fresh
checkpoint results and ancestor assessments, required security and final validation,
and a passing exact-candidate final gate are still required. Changed ownership
invalidates old attribution receipts; compact review requires independent renewal
as described below. Unsupported authority changes retain safe full-authority fallback.
Interrupted handoff/authoring/publication resumes accepted evidence without resetting
budgets, and superseded initiating attempts cannot publish ordinary review updates.
Terminal security/read-only boundaries remain independent of evidence freshness.

**Bounded parent integration repair:** a compact semantic composition may return a
complete `repair_required` assessment for its retained direct obligations while all
immediate children remain applicable. The accepted composition is persisted before
its repair input; that input additionally binds `composition_fingerprint` to the
record's semantic composition artifact. Loading the repair input requires exactly
the retained direct outcomes, not an invented satisfied result for every descendant.
The coordinator also reloads the accepted composition and typed child closure and
checks that the negative assessment is identical. An unowned finding, unresolved
child applicability, missing child evidence or a descendant semantic gap cannot
enter this parent-owned path. Security rejection remains a terminal boundary.

This works at an intermediate checkpoint and the final gate. Direct pending parent
repair is bound to its initiating attempt just like a descendant handoff; recursive
review can propagate it through the existing immediate-child handoffs. Repeating
verification on unchanged authority returns pending repair without another call.
Preparer-only corrections remain possible before the first authoring reservation.
The original logical parent's two authoring attempts and one published repair apply.

The author receives exact retained source, direct obligations and constraints,
relevant direct contracts, immediate-child interfaces and accepted evidence references.
Inherited asset declarations still apply, including assets from contributing children.
The prompt represents completed child dependencies through checkpoint references;
execution retains the complete dependency graph. All contributing owners' recorded
write scopes, required handoffs, completed contracts and captured execution evidence
are checked deterministically before authoring and on publication resume. Descendant
contracts, dependency lists and accumulated attempts are not expanded into the prompt.
The repair is appended to its parent and ancestors, never to unrelated child ownership.
Completed consumer dependencies and historical admissions remain unchanged; affected
barriers and fresh candidate verification remain mandatory. Ordinary incomplete or
oversized cases retain preflighted fallback/stop, and global limits are unchanged.

**Independent authority renewal after repair:** an eligible leaf or composing-parent
repair whose changed node, composing ancestors and final responsibility already have
valid independent receipts renews that chain before publication. This operation preserves the accepted source
partition and checks the exact coordinator-owned append; it cannot introduce new
delegation, source intent, ownership outside the supported repair or broader scope.
Unsupported hierarchies retain the existing full-authority path.

The configured `reviewer`, separate from `delivery_preparer`, assesses bounded before/
after authority packets. The leaf includes exact relevant source and local contracts,
including the authored repair. Each composing ancestor sees its retained source,
direct contracts, interfaces and an immediate-child renewal reference. Descendant
contracts, findings and prior attempts are not expanded. Packet identity binds the
captured verification/repair lineage, authoring attempt, proposed plan and contract
fingerprints, effective policy and candidate reviewer-rule contents. Existing receipts
must match the captured candidate inputs before any renewal call. Unchanged receipts
are retained only through their ordinary exact-input validation.
Inlined contract text uses the same universal newline normalization as contract
fingerprints, keeping packet identity stable across preview and execution checkouts.

The private prepared repair snapshot contains `authority_renewal` with an ordered
repair-node-to-final-gate `nodes` chain, `pending`/`accepted` status and bounded per-node
`reviews` (packet fingerprint, reserved attempts and accepted typed assessment).
There are at most 32 nodes and two independent calls per node per authored draft;
malformed, interrupted and failed calls consume reservations. The existing two
authoring attempts remain the overall draft bound. A substantive rejection can
send its private bounded feedback to the remaining authoring attempt, with fresh
independent assessments for the corrected draft. Repeating the rejected contract
does not authorize another review. Accepted nodes survive resume; missing outcomes
never refill exhausted reservations. Prompts, outputs, usage and failed attempts
remain in the private repair audit, including pending audit evidence on failure.

Deterministically knowable packet, evidence and reviewer workspace checks precede
authoring reservations; exact authored packets are sized before independent calls.
Publication revalidates the captured attempt and all approvals and atomically binds
the new contract/plan receipts through the existing recoverable assembly operation.
Every contract covered by renewed ancestor/final receipts, including contracts outside
the repaired checkpoint, must still match captured authority before review, on resume
and before and after publication. Comparison uses the receipt's normalized text identity.
Partial publication resume reconstructs those inputs against the original candidate,
without reauthoring or repeating accepted review. Terminal security/read-only verdicts
persist before audit failure can replace them. Authority renewal approves attribution
only: affected consumer barriers, fresh semantic/security evidence, validation and
the exact-candidate final gate remain mandatory. Publication uses the same conditional
review-route readiness; global capacity limits remain unchanged.

Reservations precede calls and private prompt/output audit precedes acceptance.
Child and fallback exchanges check the read-only boundary before format retries.
Accepted parent decisions and full fallback assessments survive interruption;
fallback results use content-addressed `candidate-review-<sha>.json` files. Missing
referenced child, initial-composition, reassessment or fallback evidence blocks
without regenerating it. An interrupted parent reassessment uses the remaining
fallback. A reserved fallback without an accepted result reports
`delivery_verification.reverification_budget_exhausted`; resume cannot replenish it
or advertise a successful resumable pause. This requires operator investigation or
follow-up work, not an automatic budget reset. Candidate changes invalidate ordinary
applicability; they do not reset logical-node repair budgets or terminal boundaries.

Shared readiness sizes every declared node's semantic/security routes, including
actual templates, rules, JSON escaping and correction headroom.
Sizing includes the possible executed and reused validation phase metadata, so reused
root validation cannot underestimate a child that must execute its named checks.
Execution traverses eligible descendants privately and checks their actual composed
packets (including deltas) and fallbacks in the captured candidate workspace before
the first composition call. Each parent prompt still contains only its local inputs.
Public status exposes only existing bounded candidate-evidence states: fresh child
evidence can show `reverified` while final integration remains pending. Neither
control records, child internals, typed outcomes nor history enter parent prompts.
Dry-run and finalization validate accepted references and exhausted reservations.
Selective child re-review retains local packet and global plan limits. Broader
unsupported-delta handling and lifting global capacity guards remain subsequent work.

**Delivery final integration gate:** newly prepared root-only plans use schema version 2;
plans with checkpoints use schema version 3. Both require `verification.mode: final_gate`.
Unsupported delivery formats are rejected without migration. Integration reviews require
protocol 2 and explicit `obligation_results`, including an empty list for security
reviews with no assigned obligations. Released 0.3.0 standalone task state remains
loadable and resumable; absence of delivery metadata is valid only for standalone tasks.
`core/delivery_verify.py` owns one
bounded integration-node execution, while `core/delivery_verification.py`
owns readiness and immutable identity construction,
`core/delivery_verification_validation.py` owns validation policy/reuse, and
`agents/delivery_integration_review_agent.py` owns the read-only semantic and
security protocols. Unknown verification policy values fail closed.

`core/delivery_verification_scope.py` defines the private immutable declared
verification scope. The root `(plan_id, root)` covers
all active units, all obligations and constraints, complete source accounting,
and the full source-task binding. A checkpoint selects a declared completed group,
its due obligations and applicable constraints. It uses full source authority unless
an unchanged independently reviewed attribution authorizes a scoped packet.
Relevant context-only fragments remain authority;
superseded units do not enter active coverage, but their sensitive risk tags still
require security review. Its prompt context is detached from mutable parsed-plan
lists. Readiness limits, prompt context and response-template sizing, expected
review results, obligation closure checks, and repair input/dependencies consume
this same node-scope definition. It is not a public JSON projection or a source
of new execution authority.

`core/delivery_authority.py` owns checkpoint source attribution. Source-accounting
records may declare `checkpoint_ids`: null/absent is global authority, a nonempty
list assigns local/shared authority, and an empty list reserves the fragment for
the final gate. All fragments remain final-gate authority unless a separately
verified final responsibility receipt authorizes child-local discharge, as above.
Preparation's independent verifier receives the complete source, every unit,
checkpoint and accounting decision; it must check inclusions and exclusions,
including context-only requirements, literals, assets, prohibitions, security and
cross-group rules. Its `checkpoint_authority_complete` decision and input fingerprint
are privately audited. Reported attribution gaps use the existing single bounded
draft correction and independent re-verification. Unknown relevance can be corrected
to global attribution; it is not an operator question. Deterministic validation
requires source for every covered contributor, even when an obligation is due later.

Only a writer with an independently accepted, unchanged draft can issue tracked
`checkpoint_authority` receipts. The writer checks that binding again after heading
canonicalization and asset assignment. If rendering changed the reviewed draft,
it publishes without scoped receipts and ordinary full-authority readiness applies;
rendering cannot transfer approval to contracts the verifier did not inspect.
Each receipt hashes the exact proposed node context,
source binding and covered contract contents under a fixed packet policy. These
receipts record preparation's decision, not cryptographic signatures: they are
protected by the existing immutable plan/source/contract authority checks. Hand-authored
attribution alone never enables omission. Loading validates receipts against current
inputs; absent or mismatched receipts select full-authority review, subject to normal
readiness bounds. Amendment/repair cannot mint new receipts. Widened covered ownership
adds the newly required source before comparison, so stale receipts cannot authorize
exclusion. Unrelated pending contracts do not change a node's receipt. Contract hashes
use universal Markdown newlines so Git checkout line endings do not change attribution.

A scoped packet retains original fragment IDs, hashes, exact text and enclosing
heading fragments, applicable constraints, local accounting and component context.
Unranked colon-style headings retain enclosing Markdown authority and remain context
within that section; they cannot discard its governing prose.
Cross-group accounting names the local contribution and reserves outcome closure
for the final gate. Shared fragments are resolved inline once; there is no hidden
authority retrieval, summary substitution, truncation, or historical audit replay.
Authority excluded from a checkpoint stays in immutable full source/accounting.
It is final-gate authority unless separately verified child-local discharge applies;
it is never a growing list copied into every checkpoint. The same resolver
feeds readiness, semantic review and required security review. Packet context enters
the checkpoint policy fingerprint and therefore typed evidence, handoff reuse and
resume identity. Readiness includes escaped source/context, rules, security context,
response templates and protocol/correction allowance. Terminal security/read-only
stops and all retry/repair budgets are unchanged. Full-source fallback remains
conditional on its packet fitting; current whole-plan limits still apply, so recursive
node review does not yet provide unbounded plan support. Failed composed semantic
assessments outside eligible local candidate or retained parent recovery require a
fitting full review before repair to retain complete obligation provenance. Changed repair ownership invalidates old attribution;
supported independent renewal restores compact authority, otherwise full authority
remains required.

`DeliveryVerificationSnapshot` binds that declaration to completed-unit commit
and handoff evidence and the exact candidate/config/source/plan/policy identity.
The gate captures it before validation and uses it throughout review. Logical
node identity is independent of candidate and attempt: another candidate requires
another current verification, while retries remain separate durable attempts.
Resume validates the captured scope and candidate identity before reusing
accepted evidence or continuing interrupted repair. A passing root record for a
checkpoint plan must reference its accepted typed result artifact; a pass without
that reference is incomplete control state, not an alternative resumable format.
Whole-plan completion remains required before the root gate. Checkpoints use the
same capture, validation, read-only review, typed findings and durable repair flow
for a declared partial scope.

The gate captures dependency-ordered assembly under the delivery progress lock,
parses and hashes one immutable plan byte snapshot, captures and hashes the exact
source text used by the attempt, records a `running` attempt, then releases the
lock. Its identity binds candidate commit/tree, source hash, those parsed plan
bytes, completed-unit/handoff scope, effective validation config,
applicable reviewer extra-rules paths and security context, and verification
policy. Validation and reviewer calls run in a detached worktree for that exact
commit, preserve the configured project prefix for nested projects, and disable
Git replacement objects. Configured reviewer rules are loaded from that candidate
through the configured `sandbox.allowed_read_paths`, which are stated in the
reviewer prompt and bound into gate identity. This first milestone invokes an
autonomous integration reviewer only when those paths include `.`, because the
provider boundary cannot yet enforce a narrower cross-provider read scope; narrower
configuration fails readiness before unit execution. Private source-task paths are
rejected by readiness before unit execution and rechecked during capture. The reviewer packet
includes the enabled validation phases and effective commands that produced its
phase results. Missing or unreadable rules fail closed. Before persisting a
terminal result, the gate reacquires the lock and recomputes every identity plus
the assembled branch ref;
mismatches are stale and never authorize the newer candidate. Persistence also
matches the current attempt number, so an older concurrent attempt cannot
overwrite a newer one. Status
projection compares passed evidence with the current plan and effective config;
mismatches are reported as `stale` and direct execution reruns the gate.

Exact-tree child validation may be reused only with the same enabled build/test/
check policy and successful final child evidence. Missing or unequal evidence
causes normal platform BuildTool validation to execute. Final-only configured
checks always execute without enabling a disabled sync phase, and enabled presync
remains independent of `run_build`.
Gitignored environment files needed by validation are removed before reviewer
workspace setup or provider execution. Semantic approval is mandatory; a
separate security approval is mandatory for plans marked by security constraints
or risk tags.
The candidate's repository configuration must match the exact configuration
source loaded by the command; a delivery unit that changes it blocks the gate
before validation and requires a fresh command context. Automatic `delivery run`
verification does not retry an unchanged candidate after an actionable reviewer
disposition; the recorded repair, amendment, dependency, or human-review action
must occur first.
Both providers use `run_readonly_agent`, exact-final-line structured output, one
bounded malformed-protocol retry, and fail closed on uncertainty or mutation.
For plans with source-bound obligations, semantic review returns
exactly one terminal `satisfied`, `missing`, `conflicting`, or `uncertain` result
for every obligation ID. Approval is impossible unless all outcomes are
`satisfied`. The security reviewer remains an independent gate and does not
duplicate functional obligation closure.

Delivery progress stores only current candidate identity, attempt, compact
phase statuses, obligation totals and closure/gap counts, other safe counts,
timestamps, stop code, and a project-relative local
audit reference. The append-only local audit owns private source prompts,
provider output, validation diagnostics, parser failures, and interruptions. Its
file is created without following the file or any parent symlink and remains
owner-readable only. Repeating verification for the exact current pass returns
before assembly, preserving any matching finalization metadata.
Reviewer failures preserve statuses for validation and earlier reviews that
already completed, and status maps actionable review dispositions to their
specific recovery operation rather than recommending an identical retry.
Any unit, assembly, or amendment change invalidates current evidence. Covered
finalization accepts only the exact passed candidate and never invokes an LLM or
synthesizes a post-review commit. The first gate measures source text, rendered
plan context, effective validation and final-check policy, applicable reviewer
rules, security context, the generated response template with every obligation ID,
and bounded protocol overhead. It also checks each exact
rendered reviewer prompt immediately before provider execution. Oversized
authority packets fail with `delivery_verification.hierarchy_required`; lifting global
authority and fallback limits remains subsequent scaling work.

**Delivery final branch command:** `sikula delivery finalize PLAN_FILE` records the
verified final candidate for a completed delivery plan. Its CLI wrapper lives in
`sikula_cli/delivery.py`; deterministic preflight and finalization persistence live
in `core/delivery_finalize.py`. Every supported plan requires status `done` and a
current passing gate identity. Finalize performs no assembly, validation or provider
calls. Assembly and conflict recovery belong to delivery execution and verification.
It revalidates the complete gate identity and final branch ref immediately before
persisting compact final branch, commit, timestamp and append-only finalization event
metadata. An external Git ref move fails closed. It does not embed child task state,
prompts, provider output, diffs, logs or validation records.
Any later unit progress update clears finalization metadata because the recorded
final branch is a snapshot of a specific completed unit set. `--dry-run` performs
the same preflight without mutating Git refs or progress and reports readiness only
for the exact already verified candidate.

---

## Execution flow (`Orchestrator.run()`)

The orchestrator's main loop. Called by `cmd_run()` after worktree setup, or directly by `cmd_review()` in fix mode.

```
task.md
   │
   ▼
Orchestrator.run()
   │
   ├─ terminal guard: if state.done or state.failed → return immediately (resume-safe)
   │
   ├─ Phase 0: presync  (only when run_presync: true; skipped if state.presync_done)
   │     BuildTool.generate_sources()  [configurable via build.presync_task; default: generateDebugSources]
   │     success → state.presync_done = True
   │     failure → state.presync_done = True (warning logged; analyst proceeds anyway)
   │     purpose → ensures OpenAPI DTOs and other build-generated sources exist in build/
   │               before the analyst reads the codebase
   │
   ├─ Phase 1: analyze  (skipped if state.implementation_prompt already set)
   │     AnalystAgent  [single-pass]
   │       reads  → task_description + guidelines (guidelines.context_files in YAML)
   │       calls  → LLMClient.run_readonly_agent(prompt, cwd=project_root)
   │       writes → state.analyst_prompt (assembled prompt — includes guidelines content)
   │                state.implementation_prompt
   │
   ├─ Phase 1.5: plan  (when run_planner: true or this is a delivery child;
   │                   skipped if state.plan_decided already set)
   │     PlannerAgent  [generate call — no codebase access]
   │       reads  → state.implementation_prompt
   │       calls  → LLMClient.generate(system, user)
   │       decides → SINGLE_PASS: state.plan stays empty → single-pass flow
   │              → numbered list: state.plan populated → step loop
   │       delivery child only → compare planned step count with the persisted
   │                             unit budget; fail before Phase 2 when exceeded
   │
   ├─ if state.plan non-empty → step loop (see below)
   └─ if state.plan empty    → single-pass (phases 2-5 once)
```

**Build sync ordering:** actual implementation and repair writes are classified by the
active `BuildTool.is_build_config_file()`. Relevant changes set `build_sync_required`
and invalidate `build_synced`, independently of review flags. With `run_build: true`,
pending configuration sync completes before the next enabled semantic or security
review. With both reviews disabled it runs before the next build. Ordinary source
changes do not trigger early sync merely because a run has never synchronized.
`run_build: false` disables this automatic sync; report-only review never invokes it.
Review-fix only synchronizes configuration changes made by its write passes, not a
pre-existing reviewed diff.

Early sync uses the existing output adoption and delivery mutation audit. Its success
does not separately invoke compile, tests or checks when per-step builds are deferred
(the configured sync command itself may compile). Sync failure enters bounded Fixer
recovery charged to the current build/fix budget, without calling review recursively.
Adoption invalidates approvals without resetting consumed review/security attempts.
Any gate-induced writes still require deterministic validation before completion.

Before invoking sync, the orchestrator persists `build_sync_pending`, containing the
original private artifact baseline bound to the worktree root, project root, HEAD
and effective build/write-scope policy. It clears this control only together with
the recorded sync outcome and adoption. Resume reruns interrupted sync against that baseline before
another agent runs, so an already-written output remains reviewable even if the replay
makes no further edits. Changed recovery authority blocks rather than silently
rebaselining; pending sync cannot resume with builds disabled. Baselines are local
private state, not public status output.

**Single-pass flow** (`state.plan` is empty — when `run_planner: false` or planner outputs `SINGLE_PASS`):

```
   ├─ Phase 2: implement  (skipped if state.files_changed already set)
   │     ImplementerAgent
   │       reads  → state.implementation_prompt + sandbox allowed_write_paths
   │       reads  → state.review_issues (if non-empty: review fix mode)
   │       calls  → LLMClient.run_agent(prompt, cwd=project_root)
   │                 the agent navigates the codebase using its file tools
   │                 and makes changes directly — no file content in prompt
   │       detects → changed files via git diff before/after agent call
   │       writes → state.files_changed
   │       guard  → aborts if no files changed (initial pass only)
   │
   ├─ Phase 3: review loop  (only when run_review: true; skipped if review_approved)
   │     ┌─────────────────────────────────────────────────────────┐
   │     │  ReviewerAgent  [read-only]                             │
   │     │    reads  → state.implementation_prompt                 │
   │     │    reads  → state.files_changed + git diff HEAD         │
   │     │    calls  → LLMClient.run_readonly_agent(prompt, cwd)   │
   │     │    writes → state.review_approved = True   ──────────── ┼─► proceed to Phase 3.5
   │     │          or state.review_issues (list of problems)      │
   │     │                                                         │
   │     │  if issues found:                                       │
   │     │      ImplementerAgent  (review fix pass)                │
   │     │        reads  → state.review_issues appended to prompt  │
   │     │        applies fixes, updates state.files_changed       │
   │     │        failure → state.failed = True, task aborted      │
   │     │        resets → state.tests_up_to_date = False          │
   │     │                                                         │
   │     │  repeat until approved or review_iterations ≥          │
   │     │              config.max_review_iterations               │
   │     │  → timeout: state.failed = True, task aborted          │
   │     │  review_iterations resets to 0 after each fixer pass   │
   │     └─────────────────────────────────────────────────────────┘
   │
   ├─ Phase 3.5: security review  (only when run_security_review: true; independent of run_review; skipped if security_approved)
   │     ┌─────────────────────────────────────────────────────────┐
   │     │  SecurityReviewerAgent  [read-only]                     │
   │     │    reads  → state.implementation_prompt                 │
   │     │    reads  → state.files_changed + git diff HEAD         │
   │     │    calls  → LLMClient.run_readonly_agent(prompt, cwd)   │
   │     │    APPROVED → state.security_approved = True ────────── ┼─► proceed to Phase 4
   │     │    warnings only → state.security_approved = True       │
   │     │    blocking issues → state.review_issues populated      │
   │     │    unexpected output (no APPROVED/warnings/issues) ─────┼─► treated as blocking
   │     │                  → state.review_issues populated        │
   │     │                                                         │
   │     │  if blocking issues:                                    │
   │     │      ImplementerAgent  (security fix pass)              │
   │     │        reads  → state.review_issues appended to prompt  │
   │     │        applies fixes, updates state.files_changed       │
   │     │        failure → state.failed = True, task aborted      │
   │     │      review loop re-runs (Phase 3)                      │
   │     │      security review re-runs                            │
   │     │                                                         │
   │     │  repeat until approved or security_review_iterations ≥  │
   │     │              config.max_security_review_iterations      │
   │     │  → timeout: state.failed = True, task aborted          │
   │     └─────────────────────────────────────────────────────────┘
   │
   ├─ Phase 4: test write  (only when run_test_writing: true; skipped if tests_up_to_date)
   │     TestWriterAgent
   │       reads  → state.implementation_prompt + git diff HEAD + changed files
   │       calls  → LLMClient.run_agent(prompt, cwd=project_root)
   │       write scope → prompt restricts writes to sandbox.allowed_test_write_paths
   │       writes → test files; updates state.files_changed
   │       sets   → state.tests_up_to_date = True on success
   │
   └─ Phase 5: build / fix loop  (only when run_build: true)
         │
         ▼
      ┌──────────────────────────────────────────────────────┐
      │  if not state.build_synced:                          │
      │      BuildTool.sync()           [platform-specific]  │
      │      known sync outputs → adopt + audit              │
      │          → append state.files_changed                │
      │          → stale review/security/test-writer gates   │
      │      unexpected repo artifacts → clean + audit        │
      │                                → cleanup failure/fix  │
      │      success → state.build_synced = True             │
      │      failure → state.errors.append(output)           │
      │             → fix phase (same as build failure)      │
      │             → continue (will re-sync next iteration) │
      │                                                       │
      │  BuildTool.compile_check()      [platform-specific]  │
      │      unexpected repo artifacts → clean + audit        │
      │                                → cleanup failure      │
      │                                  enters fix phase     │
      │      └ failure → state.errors.append(output)         │
      │               → fix phase (see below) → continue     │
      │                                                       │
      │  if run_tests: true                                   │
      │      BuildTool.run_tests()      [platform-specific]  │
      │          unexpected repo artifacts → clean + audit    │
      │                                    → cleanup failure  │
      │                                      fix              │
      │          └ failure → state.test_errors.append(output)│
      │                   → fix phase (see below) → continue │
      │                                                       │
      │  if run_checks: true                                  │
      │      for each check in build.checks:                  │
      │          BuildTool.run_check(name, task_config)       │
      │          unexpected repo artifacts → clean + audit    │
      │                                    → cleanup failure  │
      │                                      fix              │
      │          └ failure → state.check_errors.append(out)  │
      │                   → fix phase (see below) → continue │
      │                                                       │
      │  state.done = True  ──────────────────────────────── ┼─► END
      │                                                       │
      │  fix phase (shared for build, test, and check        │
      │  failures):                                           │
      │      FixerAgent                                       │
      │        reads  → state.errors + state.test_errors     │
      │               + state.check_errors                    │
      │        calls  → LLMClient.run_agent(prompt, cwd)     │
      │        detects → changed files via git diff           │
      │        appends → state.files_changed                  │
      │        clears  → state.errors, state.test_errors      │
      │                                                       │
      │      if fixer changed any build-config file:          │
      │        BuildTool.is_build_config_file(path)           │
      │          state.build_synced = False                   │
      │                (triggers re-sync next iteration)      │
      │                                                       │
      │      if fixer changed files:                          │
      │        state.fixer_changed_code = True                │
      │        if every changed file is under                 │
      │        sandbox.allowed_test_write_paths and           │
      │        has a recognized test artifact path/name:      │
      │          preserve review/test-writer gates,           │
      │          invalidate security review                   │
      │        else:                                          │
      │          state.review_approved = False                │
      │          state.security_approved = False              │
      │          state.tests_up_to_date = False               │
      │        continue build/test/check validation first     │
      │                                                       │
      │      after build/test/check are green again:          │
      │        review loop reruns (Phase 3)                   │
      │        security review reruns (Phase 3.5)             │
      │        test write reruns (Phase 4)                    │
      │        if those gates changed files → continue        │
      │        build/test/check validation before accepting   │
      │                                                       │
      │  repeat until state.done or current build/fix loop   │
      │              reaches config.max_iterations            │
      │  if the last allowed fixer pass changed files:        │
      │      run one final validation-only pass; failure      │
      │      aborts without another fixer attempt             │
      └──────────────────────────────────────────────────────┘
```

**Step loop** (`state.plan` is non-empty — when `run_planner: true` and plan parsed successfully):

Per-step flags (`step_implemented`, `review_approved`, `review_issues`, `review_iterations`, `security_approved`, `security_review_iterations`, `tests_up_to_date`) reset on each step transition. `files_changed` and `build_iterations` accumulate across all steps. New planned runs also track the current step's writes in `step_files_changed`; that list resets on each step transition and lets TestWriterAgent avoid repeatedly receiving the growing whole-task diff. `max_iterations` is applied per active build/fix loop, not globally across the whole task, so per-step builds do not consume the final full-task build budget.

Build behaviour is controlled by `run_build_per_step` (default: `false`):

| `run_build_per_step` | Build timing |
|---|---|
| `false` (default) | Build/fix loop runs **once after the last step** — avoids repeated builds while the task is still being assembled |
| `true` | Build/fix loop runs after **each individual step**, and the final full-task build/fix loop still runs after all steps complete — use when you want every step physically built |

Planner steps are still expected to be compile-safe after all preceding steps: a step
must include immediate dependencies for anything it introduces or references (for example
resource or localization keys, route/API/command constants, service registrations,
interface contracts and implementations).
Deferred build is a performance choice, not permission for obviously uncompilable steps.

```
   for step in state.plan:
       → state.history: {"agent": "orchestrator", "action": "step_start", "result": "Step N/M: <desc>"}
       Phase 2: implement  (skipped if state.step_implemented)
         prompt includes "CURRENT STEP N/M: <description>" — agent focuses on this step only
       Phase 3: review loop    (same as single-pass; prompt includes current-step scope)
       Phase 3.5: security review  (same as single-pass; prompt includes current-step scope)
       Phase 4: test write     (same as single-pass)
       Phase 5: build/fix loop  (only if run_build_per_step: true)
       → state.history: {"agent": "orchestrator", "action": "step_done", "result": "Step N/M"}
       → advance state.current_step
   → after last step: state.plan_completed = True
   → final full-task review/security/test gate
      prompt includes "FINAL FULL-TASK ..." scope — agents run one whole-task pass
      against the original task and do not restrict findings to the last step
   → final build/fix loop (if run_build: true)
   → on success state.done = True
```

The `step_start` / `step_done` markers in `state.history` make the JSON audit log unambiguous — every agent action between a pair of markers belongs to that step.

Current-step file tracking is enabled only when the active Sikula version successfully
creates a multi-step plan. Legacy persisted plans do not have trusted per-step provenance,
so resume leaves tracking disabled and TestWriterAgent falls back to the complete
`files_changed` list and full live diff. Single-pass runs and the final full-task gate also
use the complete change context.

After the last step completes, `plan_completed` guards resume so the final step is not
re-run just because the final review/build phase was interrupted. The final full-task
gate resets review/security/test-write flags on first entry and reruns those agents over
the complete planned task. Resume within that scope preserves consumed review attempts.
If the final build/fix loop later invokes `FixerAgent`, the follow-up
review, security review, and test writer also run with `active_scope = "final_full_task"`;
they are not scoped to the last planned step. When `run_build_per_step: true`, step-local
build/fix reviews remain step-scoped while they are still inside `_run_single_step()`;
the final full-task gate still runs after all steps complete.

Note: `step_start` is recorded at the top of the while loop, before idempotency checks. On resume, the current step gets a second `step_start` entry in the history; this is harmless — all idempotency guards still work correctly.

---

## Review flow (`sikula review`)

`cmd_review()` in `sikula_cli/review.py` (with a compatibility wrapper in `sikula.py`). Isolates an existing branch in a git worktree, runs the reviewer and security reviewer against a PR-style diff, and exits with a summary. Report-only review uses the initial computed diff; `review --fix` refreshes the diff as fixes are made.

**Setup (both modes):**

```
cmd_review()
   │
   ├─ guard: --description or --description-file is required
   │     (review scope must be explicit; no generated fallback)
   │
   ├─ guard: guidelines.context_files and configured review prompt overlays
   │     must exist as file blobs at the review worktree start ref, be tracked,
   │     and be clean before worktree creation. Report-only review checks reviewer rules
   │     plus security reviewer rules when security review is enabled;
   │     review-fix also checks test_writer.extra_rules when test writing is enabled.
   │
   ├─ worktree creation (differs by mode):
   │    report-only: git worktree add --detach .sikula/worktrees/<task_id> <sha>
   │                 (detached HEAD — works even when caller is on the reviewed branch)
   │    --fix --branch:
   │                 git worktree add .sikula/worktrees/<task_id> <branch>
   │                 (real branch checkout — _finalize_worktree commits to <branch>)
   │                 + copy gitignored build files via BuildTool.env_files()
   │                   (e.g. local.properties on Android — same as cmd_run())
   │    --fix --current-branch:
   │                 guard: current branch is named, current worktree is clean,
   │                        base ref resolves, and HEAD resolves
   │                 git worktree add --detach .sikula/worktrees/<task_id> <start_head>
   │                 (detached isolated worktree — avoids checking out the active branch twice)
   │                 + copy gitignored build files via BuildTool.env_files()
   │
   ├─ git diff <base_branch>...<target>  →  state.review_diff
   │    (initial three-dot diff: all commits introduced by branch)
   │
   ├─ git diff --name-only <base_branch>...<target>  →  state.files_changed
   │
   ├─ guard: no files changed → worktree removed, exit 0
   │
   └─ TaskState created with:
        implementation_prompt = description   (PR description serves as task context)
        plan_decided          = True          (planner always skipped)
        review_diff           = <initial PR-style diff>
        review_mode           = "review_fix" or "review_report"
        review_base_branch    = <base_branch>
        files_changed         = <list of changed files>
        current-branch fields = populated only for --fix --current-branch
```

After state creation, `cmd_review()` asks a read-only enrichment agent to inspect the
review description for local filenames such as screenshots, mockups, specs, PDFs, or
spreadsheets. Found files are appended to `state.implementation_prompt` under
`Files referenced in the task` so the reviewer, security reviewer, and `--fix` agents
share the same PR context. The enrichment prompt uses the explicit
`NO_REFERENCED_FILES` sentinel for the normal "nothing to inline" case; Sikula converts
that sentinel to no extra context and leaves `implementation_prompt` as the original
description. Enrichment failures are non-fatal and only skip this optional context.

**Report-only mode (default — no `--fix`):**

Orchestrator is **not** used. Agents are instantiated and called directly.

```
   ReviewerAgent  [read-only; diff from state.review_diff]
      │
      ├─ approved → SecurityReviewerAgent  (only if run_security_review)
      │                  ├─ approved → state.done = True
      │                  └─ issues   → state.failed = True
      │
      └─ issues → state.failed = True

   worktree removed on completion, provider failure, or interruption
   (including during optional enrichment)
   exit 0 (approved) or 1 (issues found)
```

Report-only review state is retained for audit. If the reviewer/security-reviewer
agent or optional referenced-file enrichment raises unexpectedly, `cmd_review()` marks
the state failed, clears the active operation, records the failure and cleanup, and
removes `worktree_path` / `worktree_base` after the detached worktree is removed.
Report-only review records the live Sikula process PID so `sikula status` can keep
showing `wait` while the review process is still running, including before progress
heartbeats start or when they are disabled. Once stale, report-only review is not reset
or resumed through `sikula run --task-id`; operators start a fresh review with
`sikula review`.

**Fix mode (`--fix`):**

Full `Orchestrator.run()` loop with these forced overrides:
- `run_planner: False` — always disabled; preserved on resume
- `run_review: True` — always enabled; preserved on resume
- `run_security_review` — resolved from CLI/config on the initial review run; reused from
  `state.config_snapshot` on resume unless the user passes `--security-review` /
  `--no-security-review`
- All other phases (`run_build`, `run_tests`, `run_checks`, …) follow project config

When `TestWriterAgent` changes test files during `--fix`, the orchestrator runs one
final reviewer/security-reviewer validation pass over the refreshed diff. That pass is
validation-only: if it rejects the test-writer changes, the task fails instead of
starting another review → fix → test-write cycle.

For `--fix --current-branch`, the current checkout is the review and delivery
target but not the writeable agent workspace. Sikula records the target branch
and starting commit in task state, runs the normal review-fix loop in the
detached isolated worktree, commits fixes there, then revalidates the original
checkout before delivery. Delivery requires the operator to still be on the
target branch, the current worktree to be clean, and `HEAD` to equal the
recorded starting commit. If those checks pass, Sikula runs `git merge
--ff-only <isolated_fix_commit>` from the original checkout. If they fail, or
the fast-forward fails, `review_delivery_status` becomes `"failed"` and the
isolated worktree is preserved for inspection or retry. A pending or failed
current-branch delivery is retried with `sikula run --task-id <task_id>` without
rerunning the agents; terminal failed tasks still require `--reset-failed`.

```
   Orchestrator.run()
      │
      ├─ state.done = True, files changed →
      │     --branch:
      │        git commit to <branch>: "sikula: review fixes for <branch>"
      │        worktree removed
      │     --current-branch:
      │        git commit in detached isolated worktree
      │        verify original checkout branch/cleanliness/start HEAD
      │        git merge --ff-only <isolated_fix_commit>
      │        worktree removed after delivery
      │
      ├─ state.done = True, no files changed →
      │     --branch: worktree removed ("no fixes needed")
      │     --current-branch: verify original checkout branch/cleanliness/start HEAD,
      │                       mark review_delivery_status = "no_changes",
      │                       then remove worktree
      │
      └─ state.done = False (failure) →
            worktree preserved at .sikula/worktrees/<task_id>/
            interrupted tasks resume via sikula run --task-id <task_id>
            terminal failed tasks resume via sikula run --task-id <task_id> --reset-failed
```

**Key differences from `cmd_run()`:**

| | `cmd_run()` | `cmd_review()` |
|---|---|---|
| Branch | New: `sikula/<stem>-<task_id>` | Existing: `--branch` |
| Diff source | `GitTool.diff_head()` (live, per agent call) | PR-style diff stored in `state.review_diff`; report-only keeps the initial `git diff base...branch`, `review --fix` refreshes it before reviewer/security-reviewer calls |
| Task context | Analyst output → `implementation_prompt` | PR description as both `task_description` and `implementation_prompt` |
| Planner | Per config | Always disabled (`plan_decided = True` on state creation) |
| Resume | Supported via `--task-id` | Report-only review is not reset or resumed; `review --fix` uses regular task resume (`--reset-failed` required for terminal failed state) |
| Report-only path | No | Yes — bypasses orchestrator entirely |

In current-branch review-fix mode, the `cmd_review()` branch column is the
operator's current branch, but the isolated task worktree is detached at the
recorded starting commit. This preserves the same inspect/resume boundary as
other Sikula worktree runs while avoiding a second checkout of the active
branch.

---

## Init flow (`sikula init`)

`sikula init` parser registration and command flow live in `sikula_cli/init.py`.
`sikula.py` keeps compatibility wrappers for existing imports and tests. The command
scans the project, generates `.sikula/config.yaml`, and optionally generates
`.sikula/guidelines.md` via `InitAgent`.

```
cmd_init()
   │
   ├─ if .sikula/config.yaml exists and --guidelines is passed without --force:
   │     preserves the existing config
   │     generates .sikula/guidelines.md
   │     minimally adds .sikula/guidelines.md to guidelines.context_files if missing
   │     returns
   │
   ├─ scanner.detect_build_tool(project_root)  →  build_tool name
   ├─ scanner.detect_language(project_root)    →  language string
   ├─ scanner.detect_platform(project_root)    →  platform string
   ├─ scanner.scan_source_paths(project_root)  →  allowed_write_paths
   │
   ├─ sikula_cli.init.generate_config():
   │     builds config dict from detected values + project name
   │     fills in appropriate build: block for detected build_tool
   │     writes .sikula/config.yaml
   │
   └─ if --guidelines flag:
         tech_stack = "<language>/<platform>" or just "<language>"
         InitAgent.generate_guidelines(project_root)
           calls LLMClient.run_readonly_agent(prompt, cwd=project_root)
           agent browses codebase, reads source files, returns cleaned Markdown
         writes cleaned Markdown to .sikula/guidelines.md
```

The final output reminds the user to commit `.sikula/config.yaml` and `.sikula/.gitignore`
before the first isolated run. If guidelines were generated, `.sikula/guidelines.md` is
listed as part of the suggested commit too. Isolated worktree creation enforces the loaded
config for task runs, every file referenced by `guidelines.context_files`, and every
`planner.extra_rules`, `reviewer.extra_rules`, `security_reviewer.extra_rules`, or
`test_writer.extra_rules` file consumed by an enabled phase in that workflow so worktrees
cannot silently run with stale or missing prompt policy. Review worktrees also require the
prompt context to be present as files in the reviewed branch or captured start commit.

**CLI flags:**
- `--guidelines` — trigger guidelines generation via `InitAgent`
- `--provider` — LLM provider for the `InitAgent` call; for an existing config, falls back to `llm.provider`
- `--model` — LLM model for the `InitAgent` call; for an existing config, falls back to `llm.model`

---

## Agents

### PlannerAgent (`agents/planner_agent.py`)

Runs after `AnalystAgent`, before `ImplementerAgent`. Active when
`run_planner: true`; delivery child tasks force it on so the unit budget can be
enforced consistently.

**Mechanism:** calls `LLMClient.generate(system, user)` — no codebase access needed because
the input is purely the `implementation_prompt` text produced by the analyst.

**Input:**
- `state.implementation_prompt` — the full structured prompt from the analyst

**What it does:** acts as a triage agent — first decides whether splitting adds value, then
either signals single-pass or produces an ordered list of steps.

Output is one of:
- `SINGLE_PASS` — task is focused enough for one pass; `state.plan` stays empty
- A numbered list of 2 to `planner.max_steps` steps — each compilable in isolation

When producing steps, the planner keeps compile dependencies with the step that first
uses them. For example, a step that references a new localization key, route/API
constant, service registration, or interface method must also create/update that
dependency in the same step. If that makes the split unclear, planner should choose
`SINGLE_PASS` or merge the coupled work into one step.

**Output written to state:**
- `state.planner_prompt` — full assembled prompt sent to the planner LLM (system + user sections); stored before the LLM call
- `state.planner_output` — latest raw planner response; kept in local task state for audit and never copied into parent delivery progress
- `state.planner_retry_records` — rejected over-limit planner outputs, including parsed step count, active global or delivery-unit limit, rejected output, and retry prompt when another attempt follows
- `state.plan_decided = True` — set after every successful decision; guards re-run on resume
- `state.plan` — list of step description strings (only set when splitting; stays empty for SINGLE_PASS)
- `state.current_step = 0` — reset to start (only when splitting)

**Fallback and retry:** if the output is neither `SINGLE_PASS` nor parseable into 2+ numbered steps,
`state.plan` stays empty, `state.plan_decided` is still set, and the orchestrator uses single-pass behavior.
For ordinary tasks, if the output parses into more than `planner.max_steps`
steps, Sikula rejects the output and retries once with a stricter format prompt.
If the retry is still over the limit, `plan_decided` remains false and the
orchestrator fails before implementation starts. For delivery children, the
initial prompt includes the effective `delivery_unit_budget.max_planner_steps`
limit. An oversized result gets one bounded re-evaluation that may consolidate
steps only when the whole unit remains complete, coherent, and compile-safe. A
second oversized result is preserved as the planner's honest split signal; the
original valid oversized plan is retained instead when the re-evaluation output
is invalid. The orchestrator then records a terminal `unit_budget_exceeded` stop
before implementation. That stop requires a delivery amend/split and cannot be
reset directly.

---

### AnalystAgent (`agents/analyst_agent.py`)

**Single-pass design** — guidelines + codebase exploration → implementation prompt.

**Mechanism:** calls `LLMClient.run_readonly_agent(prompt, cwd=project_root)`.
The LLM runs as an autonomous agent with read-only tools (`Read`, `LS`, `Glob`,
read-only `Bash` — grep/find/ls only). It browses the codebase, locates relevant files,
and produces the implementation prompt as its text output. No file writes occur.

Input (in the prompt):
- guidelines context (files listed under `guidelines.context_files` in the project YAML,
  capped at `guidelines.max_file_chars` chars each; truncated files include a marker
  instructing the agent to use its Read tool for the full content) — pre-loaded as starting context
- `state.task_description`

The agent then reads additional files from the codebase as needed before generating the prompt.

Output written to state:
- `state.analyst_prompt` — the full assembled prompt sent to the LLM (system + user sections, including guidelines content); persisted before the LLM call so it survives exceptions
- `state.implementation_prompt` — structured prompt for the implementer covering:
  context (module/layer), exact files and changes required (based on actual codebase exploration),
  architecture constraints, hard rules, cleanup candidates with verified class names, and acceptance criteria.
- `state.analyst_retry_records` — rejected analyst outputs when the response is empty, generic,
  or looks like a meta completion message instead of an implementation prompt.
- `state.analyst_cycle_records` — one bounded, content-free invocation record for every
  accepted, rejected, failed, or terminal-disposition Analyst call. Full accepted and
  rejected artifacts remain in their dedicated fields rather than being duplicated here.

Before `state.implementation_prompt` is stored, Sikula validates that the analyst response is
usable as implementation input. Meta responses such as "the prompt above is the final output" or
"the task is complete" are rejected. Sikula retries analysis once with a stricter instruction; if
the retry is still invalid, the orchestrator fails the task before planner or implementer phases run.

**Prompt rules enforced:**
- *No test changes* — the analyst must not suggest changes to test files (test/, androidTest/,
  __tests__/, spec/, …); a dedicated TestAgent handles tests. Test changes are omitted entirely.
- *Dead code ignores test references* — when checking for remaining references during cleanup,
  test files are excluded. A symbol referenced only in test files is treated as dead in
  production and its definition is removed.
- *Completeness* — for every file listed in Required Changes, the agent reads the full file
  before finalising the change list; grep results alone are not sufficient.
- *Autonomous implementation decisions* — exact names, values, signatures, and behavior
  remain authoritative when declared by the task, inherited constraints, or an existing
  compatibility contract. Otherwise the Analyst chooses a minimal project-conventional
  name or structure for newly introduced code and passes an executable decision to the
  Implementer. It leaves behavior outside the supported input contract unchanged or
  unspecified and does not turn unspecified internal, non-user-visible diagnostic text or
  a new symbol name into an operator-confirmation request. User-visible copy and
  localization-managed values remain subject to the string-resource contract. A URL or
  route literal does not by itself imply an endpoint integration, but new client or
  repository code that calls an existing endpoint still requires its authoritative response
  contract.
- *Structured input contracts* — for parsers, validators, expression engines, schemas, DSLs,
  config loaders, and rule engines, the implementation prompt must include accepted inputs,
  rejected inputs, expected result types for typed contexts, scope rules, literal handling, and
  whether failures belong in validation or runtime. These details stay semantic and
  platform-neutral unless the existing codebase exposes platform-specific contract names.
  Acceptance criteria distinguish materially different rejected input classes instead of
  relying on one generic invalid example.

---

### ImplementerAgent (`agents/implementer_agent.py`)

**Input:**
- `state.implementation_prompt` — what to change and why (from AnalystAgent)
- validated `TaskState` inherited-constraint context — the same fingerprinted authoritative block received by the Analyst, injected independently so an incomplete analyst output cannot remove a governing constraint
- `sandbox.allowed_write_paths` from project config — passed as constraint in the agent prompt
- project guidelines filenames from `guidelines.context_files` — implementer reads content via its tools
- In step mode: a `CURRENT STEP N/M: <description>` section is appended instructing the agent to focus only on that step; the orchestrator runs exactly as many passes as `state.plan` has entries

**Mechanism:** calls `LLMClient.run_agent(prompt, cwd=project_root)`.
The LLM runs as an autonomous agent with file tools (`Read`, `Edit`, `Write`, `LS`, `Glob`,
read-only `Bash` — grep/find/ls only), navigating the codebase and making changes directly.
No file content is passed in the prompt.
The Implementer preserves every authoritative requirement and concrete implementation choice
passed by the Analyst, unless it conflicts with higher-authority contracts or the inspected
codebase. It makes a minimal project-conventional choice only when the implementation prompt
leaves an ordinary detail unresolved or asks for operator confirmation about that ordinary
detail; it does not revisit an Analyst decision merely because the upstream task left that
detail open. Missing product, API, localization, security, privacy, or external-system
contracts remain blocking and must not be filled through this fallback.

**Sandbox (four layers):**
- *Git isolation* — each run works in a dedicated worktree and branch; all changes are
  visible via `git diff` before merge; nothing reaches main without a deliberate merge.
  With `--no-isolate` changes land as uncommitted working-tree modifications — equally
  visible before any commit.
- *Filesystem scope* — the agent subprocess runs with `cwd=project_root`, anchoring all
  relative paths to the project.
  For `CodexClient`, `--sandbox read-only` is used for single-shot and read-only calls;
  `--sandbox workspace-write` is used for write-capable agents. Sikula does not pass
  `--add-dir`; workspace boundary enforcement and any writable paths outside the working
  root are determined by the Codex CLI sandbox policy, not by Sikula.
  Sikula passes `--skip-git-repo-check` to Codex; task repository and worktree checks are
  enforced by Sikula before execution.
  For `ClaudeClient`, sandbox settings are built dynamically with absolute paths
  (`Path.home()` for `denyWrite`, `str(cwd)` for `allowWrite`) and passed explicitly via
  `--settings`; Sikula does not rely on project-level Claude settings for this boundary.
  OS-level enforcement via Seatbelt (macOS) or bubblewrap (Linux);
  `--permission-mode acceptEdits` auto-approves edits within that boundary.
  For `GeminiClient`, the `write_file` tool enforces a path check (`Path not in workspace`)
  that blocks writes outside the project directory. Sikula passes `--skip-trust` to Gemini;
  task repository and worktree checks are enforced by Sikula before execution.
  Project-local Gemini write settings are materialized through the generic provider
  workspace-preparation hook before a delivery scope baseline is captured, so Sikula-owned
  setup is not attributed to the agent invocation.
  Gemini permits writes to `~/.gemini/tmp/`
  — Sikula agents do not use this path.
  For `OpenCodeClient`, Sikula invokes the CLI with `cwd` and `--dir` set to the task
  project root. Sikula does not add an OS-level workspace sandbox for OpenCode; any
  additional workspace boundary behavior comes from OpenCode itself. `allowed_read_paths`
  and `allowed_write_paths` are prompt constraints, not OS-level. Before each OpenCode
  agent run, Sikula writes generated agent definitions to a temporary OpenCode config
  directory and passes it via `OPENCODE_CONFIG_DIR`, so generated OpenCode files are not
  written into either the task worktree or the original checkout.
  For `AntigravityClient`, Sikula invokes the CLI with `--new-project` and `--add-dir`
  set to the task project root. Because Antigravity print mode requires an argument and
  does not consume Sikula's stdin prompt, Sikula writes the complete request to an
  owner-private OS temporary directory, attaches that directory as a second `--add-dir`,
  and passes only a short attached-workspace file request through `--print`. Each physical
  provider call uses a distinct directory that is removed afterward. The transport is outside
  the project, so it cannot be included in worktree snapshots or result commits.
  Before starting `agy`, Sikula rejects absolute symlinks and relative symlinks that
  resolve outside the project root on paths kept by its Antigravity workspace policy.
  Untracked ignored local artifacts such as `.venv` and `node_modules` are pruned so
  ordinary dependency/runtime directories do not block runs; tracked or preserved paths
  inside soft-ignored directories are still checked. Antigravity calls require CLI 1.1.12 or
  newer. Before creating any prompt transport or starting an agent turn, Sikula consumes the
  structured, zero-turn `/hooks` result and fails closed
  when any workspace, plugin, or global hook is enabled or the effective hook set cannot be
  verified. Hooks are excluded because their external commands execute outside the
  configured agent tool boundary. For generation and read-only calls, Sikula creates a
  custom primary agent with only `view_file`, `list_dir`, `find_by_name`, and `grep_search`,
  no inherited MCP servers, subagent, skill dependency, plugin dependency, or shell
  capabilities, and invokes it with `--sandbox --disable-slash-commands` without automatic
  permission approval. Repository read-only calls additionally run against a disposable
  temporary copy. Sikula rejects any retained-path change,
  including one accompanying a timeout or non-zero exit, as a non-retryable
  `LLMReadOnlyViolation`, and sanitizes temporary paths back to project-relative paths on
  success. This preserves one usage observation for the rejected physical attempt without
  spending tokens on equivalent retries. Write-capable calls run against the task worktree
  after the same symlink preflight.
  Sikula also prepends an
  Antigravity-specific workspace-boundary instruction to write-capable prompts so
  the provider uses the task worktree rather than searching for a similar checkout.
  After each write-capable agent call, Sikula compares the files reported by that call
  with the active write path list and records a non-blocking `write_path_warning` in
  `state.history` when a file falls outside it. This is an audit signal, not a hard
  sandbox failure.
- *Bash restriction* — Sikula prompts agents to use only `grep *`, `find *`, `ls *`, and
  `git rm *`; no network tools and no destructive shell commands. Provider-level
  enforcement varies below. When `git rm` is used, deletions are tracked by git, visible in
  `git diff`, and reversible.
  All `run_readonly_agent()` prompts also include a shared read-only instruction that forbids
  using tools or commands to create, modify, delete, move, rename, format, or write files,
  while still allowing the model to return requested generated content in its final response.
  Commands that change files or project state are also forbidden. The same instruction asks
  read-only agents to reference project files with project-relative paths instead of absolute
  local paths or `file://` URIs.
  For `CodexClient`: prompt-level for write agents; `--sandbox read-only` blocks file writes
  at the OS level but does not per-command filter shell execution.
  For `ClaudeClient` this is technically enforced via `--allowedTools` for all agents.
  For `GeminiClient`: technically enforced for read-only agents (`run_shell_command` excluded
  from `tools.core`); prompt-level for write agents.
  For `OpenCodeClient`: technically enforced for read-only agents (`bash: deny`); prompt-level
  for write agents.
  For `AntigravityClient`: read-only calls combine an active-hook preflight, a generated
  read-tool-only agent, disabled slash expansion, and disposable-copy mutation detection; write-agent
  command restrictions are prompt-level plus any provider behavior from `--sandbox`.
- *No internet access* — all agent prompts include `AGENT_SECURITY_PREFIX`
  (defined in `agents/base_agent.py`), which instructs agents not to use network
  commands or access external services. Provider-specific tool restrictions may further reduce
  network-capable shell/tool access (for example, read-only Gemini/OpenCode calls remove shell
  access), but Sikula does not rely on an explicit provider-level network-deny setting.
  Network activity that occurs during `sync()` or `compile_check()` (e.g. Gradle/Cargo
  downloading dependencies) happens inside the `BuildTool`, outside agent control.

**Changed file detection:** git snapshot (`git diff HEAD` + `git ls-files --others`) before and
after the agent call. Each dirty/untracked file is identified by its SHA-256 content hash, so a
file that was already dirty before the run is still detected as changed if the agent modifies it.

**Output written to state:**
- `state.files_changed` — paths detected via git diff.
- `state.delivery_no_change_outcome` — `already_satisfied` only for a parser-validated
  delivery Implementer outcome paired with an empty changed-file set; cleared by a
  later changed or unclassified Implementer result. It allows configured downstream
  gates and no-op finalization to complete without treating free-form prose as control data.

---

### ReviewerAgent (`agents/reviewer_agent.py`)

**Read-only** — never writes files. Uses `LLMClient.run_readonly_agent()`.

**Input:**
- `state.task_description` — sole authority on scope; anything not mentioned here is out of scope regardless of what the implementation prompt claims
- validated `TaskState` inherited-constraint context — a fingerprinted hard-review boundary that may restrict but never expand task scope; injected independently of the implementation prompt
- `state.implementation_prompt` — the developer's plan; authoritative for required changes only; scope expansion claims ("this caller is intentionally affected") must be verified against the task description
- `state.files_changed` — list of all files modified so far
- diff (capped at 40 000 chars) — `state.review_diff` when set (`cmd_review()` sets the initial `git diff base...branch`; `review --fix` refreshes it before reviewer/security-reviewer calls); otherwise obtained live via `GitTool.diff_head()` (`git diff HEAD`)
- project guidelines content pre-loaded from `guidelines.context_files` (same mechanism as analyst; capped at `guidelines.max_file_chars` per file; truncated files include a Read-tool marker)
- previous reviewer outputs from `state.review_cycle_records` — passed as numbered history so the agent maintains consistent judgments across iterations and does not reverse a finding unless the code genuinely changed
- `state.test_files_written` — list of files written by the test writer agent; if non-empty, passed to the reviewer so generated tests are not flagged as scope violations. In normal `sikula run` mode, these files are not reviewer-owned output. In `sikula review` mode, changed test files are reviewed as normal branch output.
- recent test-related fixer records from `state.fix_cycle_records` — records whose
  `errors_before.test` is non-empty or whose `triage_scope` marks a test-origin validation
  fix are summarized, so the reviewer can audit whether a fix weakened a task, guideline,
  or structured input contract.
- effective configured validation pipeline — compile/test/check commands that the
  orchestrator will run, including `fix_command` entries, plus task-described validation
  commands extracted from `state.task_description` and marked as covered or not covered.

The agent reads the diff, then uses its `Read` tool to inspect any changed file in full.
New files (not in the diff) are read directly via their paths in `state.files_changed`.

**What it checks:**
1. *Completeness* — did the implementation cover everything the prompt required?
2. *Logical correctness* — are changed call sites, handlers, and data flows correct?
3. *Entry-point and async boundary consistency* — for changed behavior, identifies
   production entry points such as UI handlers, API/route handlers, CLI commands,
   lifecycle hooks, callbacks, queue/background jobs, timers, observers, and equivalent
   platform entry points. If multiple entry points call the same operation, each must
   handle success, failure, cancellation/absence where applicable, state transitions,
   and side effects correctly in its own context. Fire-and-forget async/deferred work
   (promises, futures, coroutines, tasks, threads, callbacks, queued work, etc.) must
   either have an observed error path or be explicitly safe to ignore.
4. *Semantic consistency* — do remaining callers of modified symbols still make sense given the task intent?
5. *Dead members* — for every type that had members removed, are all remaining members still referenced in production code?
6. *Shared function scope* — for any shared function or extension modified, greps for all callers in production code independently, reads each out-of-scope caller file, and verifies behavior is unchanged. Scope expansion claims in the implementation prompt ("this caller is intentionally affected") are verified against the task description — if the caller's screen or feature is not mentioned there, it is an unintended side effect and reported as an issue.
7. *Structured input contracts* — for parser, validator, expression engine, schema, DSL,
   config loader, or rule engine changes, verifies production validation enforces the full
   contract, including expected result types, rejected invalid shapes, unknown names,
   forbidden values, and scope/forward-reference violations. A validator that only checks
   syntax or known names when the task requires typed/shape-specific validation is a
   production correctness issue.
8. *Contract-bearing test weakening* — in normal `sikula run`, changed tests are still not
   reviewed as standalone output, but if changed test files or recent test-failure fixer
   records show that a task/guideline/structured-contract test was deleted, relaxed, or
   changed to a different invalid fixture, the reviewer uses that as evidence to re-check
   the production contract and reports the production issue when it still exists.
9. *Validation command coverage* — explicit validation commands in task descriptions are
   treated as acceptance criteria for the configured validation pipeline. The reviewer does not block
   merely because a covered command has not yet run during review; the build/test/check
   loop owns execution. If a `sikula run` task-described command is not covered by
   configured compile/test/check commands, the run fails as a validation coverage gap
   before the agent loop. In `sikula review` modes, commands found in PR/review text are
   informational branch-verification context and do not preflight-abort review/fix. A
   same-tool-family command with materially different flags, targets, scripts, packages,
   schemes, or paths is reported as a near match, not accepted as
   coverage. Gradle/Maven wrapper spelling for the same invocation (`./gradlew` vs
   `gradle`, `./mvnw` vs `mvn`), Python module forms (`python -m pytest` vs `pytest`,
   `python -m ruff` vs `ruff`), the npm `test` shortcut (`npm test` vs `npm run test`),
   and pnpm/Yarn package-script shorthands for common validation scripts (`pnpm typecheck`
   vs `pnpm run typecheck`, `yarn lint` vs `yarn run lint`) are accepted as coverage.
   Report-only review may still report the same gap as a review issue.

Test-file policy is mode-specific. In normal `sikula run` mode, test files are not
reviewer-owned output; the reviewer does not block approval because tests are stale,
missing, or need fixture updates, and may use tests only as evidence of a production
correctness problem. In `sikula review` mode, changed test files are branch-owned
output and are reviewed like any other changed file; stale fixtures, incorrect
assertions, misleading expectations, negative tests changed to easier/different
invalid fixtures, or material missing tests may be reported as review issues.

**Output written to state:**
- Approved: `state.review_approved = True`, `state.review_issues` cleared; output includes a structured verification summary — `Completeness:`, `Correctness:`, and `Callers verified:` lines, each omitted when not applicable — followed by `APPROVED` on its own line; record appended to `state.review_cycle_records` with `approved = True`
- Issues found: `state.review_issues` populated with structured issue list; `state.review_approved` stays `False`; record appended with `approved = False`

For a delivery child, the appended disposition contract replaces the standalone
approval marker: approval is the explicit `approved` JSON disposition on the final
non-empty line. One malformed disposition is retried read-only with protocol feedback;
the retry does not count as a review fix attempt.

**Re-review after fixer:** if `FixerAgent` changes production-impacting files, the
orchestrator resets `state.review_approved = False` and first reruns deterministic
build/test/check validation. Test-only fixer changes whose reported files are all under
`sandbox.allowed_test_write_paths` and have recognized test artifact paths/names preserve
reviewer approval, but still force deterministic validation. The review loop reruns after
production-impacting fixes once validation is green; if review fixes change files,
build/test/check validation runs again before the task or step can be accepted. In
`review --fix`, test-writer changes receive one final validation-only reviewer pass;
rejection fails the task rather than feeding another fix cycle.

---

### SecurityReviewerAgent (`agents/security_reviewer_agent.py`)

Runs in Phase 3.5 after the review phase. With the default `run_review: true`, that
means after reviewer approval; if `run_review: false`, it still runs unless
`run_security_review: false` or `state.security_approved` is already set.

**Read-only** — never writes files. Uses `LLMClient.run_readonly_agent()`.

**Input:**
- `state.task_description` and `state.implementation_prompt`
- validated `TaskState` inherited-constraint context — the same fingerprinted authoritative
  block received by the other child agents, injected independently between the original
  task and implementation prompt; it restricts but never expands unit, repository, or
  sandbox authority, and applies in task, step, repeated, and final full-task security review
- `state.files_changed` — list of all files modified so far
- diff (capped at 40 000 chars) — `state.review_diff` when set; otherwise `GitTool.diff_head()` (same priority and refresh behavior as ReviewerAgent)
- project guidelines content pre-loaded from `guidelines.context_files` (same mechanism as analyst; capped at `guidelines.max_file_chars` per file; truncated files include a Read-tool marker)
- `security.context` from the project config — optional free-text description of what the application does, what data it handles, and who the users are; injected into the system prompt to focus the audit on relevant threat categories; omitted from the prompt when blank
- previous security reviewer outputs from `state.security_review_cycle_records` — passed as numbered history for consistency across security review iterations

**What it checks (changed code only — pre-existing issues are ignored):**
- *Blocking:* hardcoded credentials/tokens/secrets; injection vulnerabilities (SQL, command,
  LDAP, …); missing or bypassable auth/authz checks; broken/weak crypto for security-sensitive
  operations; sensitive data (PII, passwords, tokens) logged in plaintext; path traversal;
  disabled or missing TLS certificate validation
- *Warnings (non-blocking):* insecure defaults, missing input validation on public API
  boundaries, potential info leakage in error messages; anything that does not clearly
  qualify as blocking but merits attention

**Output written to state:**
- All-clear approval: `state.security_approved = True`; `state.review_issues` cleared;
  output includes a `Security checks:` summary listing the categories examined, followed by
  `APPROVED` on its own line; record appended to `state.security_review_cycle_records` with
  `approved = True` and `has_warnings = False`
- Warnings only: `state.security_approved = True`; `state.review_issues` cleared; output
  contains `## Warnings` and no `## Security Issues`; record appended with
  `approved = True` and `has_warnings = True`. Warnings are stored in
  `security_review_cycle_records` and do not trigger a fix pass.
- Blocking issues: `state.security_approved = False`; `state.review_issues` populated with
  security issue list; `state.review_approved` reset to `False` → implementer fix pass runs,
  then review loop re-runs, then security review re-runs; record appended with `approved = False`
- Unexpected output (no `APPROVED` signal, no `## Warnings`, no `## Security Issues`):
  treated as blocking — same as blocking issues path

For a delivery child, all-clear and warning-only output use the explicit `approved`
JSON disposition as the terminal output object. The canonical form is a bare final
line; parser normalization also accepts one terminal Markdown JSON fence while still
rejecting trailing prose and ambiguous or embedded objects. One malformed or missing
disposition is retried read-only with protocol feedback and without consuming a security
fix attempt.

**Iteration limit:** uses `config.max_security_review_iterations` (independent of `config.max_review_iterations`); timeout sets `state.failed = True`.

**Reset after fixer:** if `FixerAgent` changes production-impacting files or executable test
artifacts, `state.security_approved` is reset to `False`. Test-only fixer changes whose
reported files are all under `sandbox.allowed_test_write_paths` and have recognized test
artifact paths/names preserve reviewer and test-writer approval, but still force deterministic
validation and a fresh security review before acceptance. After production-impacting fixes
validate green again, the security review re-runs after the review loop.

---

### TestWriterAgent (`agents/test_writer_agent.py`)

Runs after the review loop is approved (Phase 4), and again after production-impacting
fixer changes once deterministic build/test/check validation is green. Test-only fixer
changes preserve `state.tests_up_to_date`, so edited tests are validated physically
without reopening the test writer for an unchanged production diff. Skipped when
`run_test_writing: false` or `state.tests_up_to_date` is already set.

**Write scope:** the prompt restricts the agent to directories listed under
`sandbox.allowed_test_write_paths` and explicitly forbids production source edits.
Provider-level filesystem enforcement varies by `LLMClient` (see the ImplementerAgent
sandbox section above). After the agent returns, Sikula records a non-blocking
`write_path_warning` if any reported file falls outside the active test write paths.

**Input:**
- `state.task_description` — original task description; used to honor explicit testing requirements
- `state.implementation_prompt` — what was implemented and why
- current-step tracked files for a new multi-step plan; otherwise all `state.files_changed`
- git diff HEAD (capped at 40 000 chars) — constrained to the tracked current-step paths
  for a new multi-step plan, and otherwise the complete live diff
- current planner step description when `state.plan` is non-empty — injected as `CURRENT STEP`
- `test_writer.coverage_target` from project config (default: 90) — injected into the prompt
  as a target within the configured test surface
- `test_writer.test_surface_policy` from project config (default:
  `existing_infrastructure`) — controls whether missing test infrastructure is treated as
  a gap or kept outside the configured test surface
- project guidelines filenames from `guidelines.context_files` — test writer reads content via its tools

**What it does:**
1. Reads changed production files in full to understand new behaviour
2. Finds existing test files for those modules and reads them for conventions — mirrors their
   framework constructs, assertion style, naming patterns, and test doubles exactly; this
   governs HOW tests are written, not WHICH structure to use (see item 4)
3. Writes or updates tests covering new/changed behaviour, edge cases, error paths,
   and null/absent paths for every nullable value involved in the change
   - Explicit testing requirements from `state.task_description` are honored; in multi-step
     tasks, `CURRENT STEP` is the primary scope signal and tests for future steps are not added
   - When multiple production entry points reach the same changed operation and have
     distinct error handling, state transitions, cancellation/absence handling, or side
     effects, each entry point is tested separately. This is platform-neutral: entry
     points include UI handlers, API/route handlers, CLI commands, lifecycle hooks,
     callbacks, queue/background jobs, timers, observers, and equivalent framework hooks.
   - Async/deferred work started from an entry point is tested through observable success
     and failure paths when the configured test surface can do so. If the failure path
     requires new infrastructure outside that surface, the test writer follows
     `test_writer.test_surface_policy` instead of substituting broad source-inspection tests.
   - Coverage targets apply only inside the configured test surface. The test writer must
     not synthesize runtime/framework harnesses that recreate render trees, selector or
     event systems, lifecycle schedulers, navigation/history stacks, dependency containers,
     device/emulator APIs, filesystems, servers, command runners, or similar missing
     infrastructure. A test/helper that combines several fake runtime subsystems is treated
     as a synthetic runtime harness, even if each fake looks small in isolation. The test
     writer should prefer existing project-standard seams, narrow stable contracts, or a
     `TESTABILITY GAP`. Skipped, disabled, ignored, expected-failure, assumption-gated, or
     environment-gated tests that Sikula's configured validation will not execute do not
     count as coverage for changed behaviour.
   - Parser, validator, expression engine, schema, DSL, config loader, and rule engine
     changes get a positive/negative contract matrix, including wrong expected result type
     rejection when typed contexts exist; rejected input classes must stay distinct, so a
     malformed-shape case cannot be replaced with a different invalid fixture merely because
     it is easier to make pass
   - When observable through the public API, tests assert whether rejection belongs to
     parse/load validation, semantic validation, or runtime evaluation
4. Uses parametric tests when the project uses them anywhere in the test suite and the fit
   is natural — even if the specific file being edited does not currently use them;
   parametric structure takes precedence over mirroring the existing file; when multiple
   inputs exercise the same path with different values, or cases differ only in
   null/absent inputs, a parametric test is required (not optional)
5. When the change adds or modifies an enum value or sealed class case, adds that case to
   every existing parametric table that enumerates cases of the same type
6. Targets at least `coverage_target`% branch and line coverage on new/changed code within
   the configured test surface
7. Follows project nullability conventions — null paths tested explicitly, no unsafe unwrapping
8. Updates existing tests whose contract changed; never deletes unrelated tests
9. For every function whose signature or behaviour changed, greps for all its callers in
   production code independently (does not rely on the implementation prompt's caller list);
   for callers not in `files_changed`, checks whether existing tests cover their path through
   the modified function and adds tests if not
10. Prefers behaviour tests through public APIs, public state, public routing contracts,
    command outputs, or project-standard test helpers. Source-file inspection is weak
    coverage and must not be used for UI implementation details such as component
    structure, layout branches, framework modifiers, view-tree shape, or literal calls
    inside screen/view files. Narrow source inspection remains acceptable for stable
    static contracts that are not meaningfully executable through the available surface,
    such as route constants, string/resource keys, API annotations/signatures,
    schema/config keys, or generated registry entries. Such tests must resolve paths
    without relying on the runner's current working directory and must not require
    production source, build configuration, dependency declarations, runtime
    configuration, or pipeline settings to change merely so the test can pass. If
    meaningful coverage requires new test infrastructure outside the configured test
    surface, the agent follows `test_writer.test_surface_policy` instead of replacing
    missing coverage with broad source-inspection tests:
    `existing_infrastructure` uses the best meaningful existing-surface coverage and does
    not report a gap merely because a heavy UI/browser/device/runtime harness is absent;
    `complete` opts in to structured `TESTABILITY GAP` reports for missing test
    infrastructure outside that surface. Sikula records reported gaps in
    `state.testability_gaps`; by default they are visible warnings, or blocking failures
    when `test_writer.testability_gap_policy: fail` is configured. Gap records can include
    `covered_by` to document the existing-surface tests or seams that still cover the
    runnable portion while the out-of-surface behaviour remains excluded from the prompt
    coverage target.
    Before running the test writer, Sikula marks a pending post-agent audit, stores
    per-file execution-gate signature counts in task state, and stores a temporary limited
    restore snapshot in the internal state store outside the task JSON. The signature counts
    can cover all configured test/inline-test candidates, but the text snapshot is limited
    to task-known test artifacts and later to files reported by the test writer; it is not a
    full source snapshot of broad roots such as `"."`. That snapshot is used only to roll
    back the interrupted test-writer pass without discarding valid uncommitted test changes
    from earlier task steps, and it is deleted when the pending audit is cleared. If the
    process is interrupted after the agent saves
    `tests_up_to_date` but before deterministic audits finish, `resume` completes the
    pending audit instead of skipping test write entirely. If resume sees that the pending
    marker was saved before the test-writer invocation completed, it restores any partial
    unknown dirty test output to the git baseline and task-known test output to the limited
    restore snapshot, then reruns the test writer instead of treating the marker as
    audit-only.
    Recovery restores reject symlinked restore paths instead of following them, so rollback
    writes cannot escape the project sandbox boundary.
    After the test writer returns, Sikula audits only test files and inline-test source
    files written or modified in that invocation for newly added skipped, disabled,
    ignored, expected-failure, assumption-gated, or environment-gated execution paths.
    Existing project skips are not blocked. New gates are recorded in
    `state.test_execution_gate_records` and fed into the build/fix loop as test-origin
    validation issues.
    Sikula also audits the current Sikula-modified test file or inline-test source file
    against the task baseline for generated synthetic runtime harnesses that combine
    multiple locally declared fake runtime subsystems such as render trees,
    event dispatch, navigation/history,
    networking, scheduler/lifecycle, dependency-container, filesystem/command-runner, or
    platform/device runtime fakes. This catches harnesses assembled across multiple agent
    passes while leaving baseline project helpers and normal project-standard test
    infrastructure usage alone. Findings are recorded in
    `state.synthetic_test_harness_records`, surfaced as audit warnings, and fed back into
    later test-writer/fixer prompts without raw source excerpts. The orchestrator also
    restores affected generated test files to the pre-agent snapshot and retries once; if
    the process resumes after that in-memory snapshot was lost, Sikula restores the affected
    files to the stored pre-agent snapshot before retrying. If that internal snapshot is
    unavailable, the fallback is the git baseline (or removal for newly added files). If the retry
    recreates the broad harness, Sikula restores it again, records a `TESTABILITY GAP`, and
    continues normal validation without adding `test_errors` solely for the synthetic
    harness audit.
11. For framework/container wiring such as dependency injection modules, provider trees,
    route registries, plugin registries, or service containers, does not hand-copy the
    production registration logic into a local test-only container. It must exercise the
    real production configuration through existing project-standard helpers, test a stable
    public seam reached by that wiring, or follow `test_writer.test_surface_policy` when
    meaningful coverage requires missing infrastructure.

**Output written to state:**
- `state.tests_up_to_date = True` — set on success regardless of whether files changed
- `state.test_writer_audit_pending`, `state.test_writer_audit_agent_completed`,
  `state.test_writer_audit_files_written`, and `state.test_writer_audit_gate_counts` —
  transient resume-safe post-agent audit state; counts are sanitized execution-gate
  signatures, not source excerpts. `test_writer_audit_agent_completed` distinguishes
  "agent finished, audit pending" from "pending marker saved before the agent finished" so
  resume can rerun the test writer when needed. A temporary limited restore snapshot for
  task-known/reported test files is stored separately in the internal state store and removed
  after pending audit recovery completes.
- `state.files_changed` — test file paths appended (de-duplicated)
- `state.test_files_written` — same paths also appended here (de-duplicated); used by ReviewerAgent to exempt these files from scope violation checks. In `sikula review` mode, the files are still reviewed for correctness and relevance.
- `state.test_write_records` — one record appended per invocation with `step`, `build_iteration`, `scope`, `test_surface_policy`, `test_writer_prompt`, `test_writer_output` (`None` on exception), `files_written`, and `timestamp`
- `state.testability_gaps` — one record per `TESTABILITY GAP` reported by the test writer or test-only fixer, with `source`, `step`, `build_iteration`, optional `scope`, the raw gap message, and any parsed `target`, `reason`, `covered_by`, `recommended_action`, and `risk` fields. `tests_up_to_date` still becomes `True` for test-writer gaps; the gap means Sikula did all it safely could for the current diff under the configured test surface, not that full behaviour coverage exists.
- `state.test_execution_gate_records` — one record per deterministic audit finding when a
  Sikula-modified test file or inline-test source file under configured test write paths
  introduces a new skip/disable/ignore/expected-failure/assumption/environment gate. These
  records include `source`, `step`, `build_iteration`, optional `scope`, `status`, and
  `findings`; active findings are rechecked against the current working tree on resume and
  before fixer retries.
- `state.synthetic_test_harness_records` — one record per audit finding when a Sikula-modified test file newly crosses the broad synthetic-runtime-harness threshold relative to the task baseline. Entries include `source`, `step`, `build_iteration`, optional `scope`, `status`, timestamp, and per-finding `path`, `subsystems`, baseline subsystems, sanitized line metadata, and recommendation. Raw source excerpts are intentionally omitted. Active findings are deduplicated prompt context and terminal audit warnings; they also drive soft recovery by restoring affected generated tests and retrying once. Resolved findings remain for audit.

**Reset after fixer:** if `FixerAgent` changes production-impacting files, the
orchestrator resets `state.tests_up_to_date = False`. Test-only fixer changes whose
reported files are all under `sandbox.allowed_test_write_paths` and have recognized test
artifact paths/names preserve `tests_up_to_date`, but the build/test/check loop still
validates the edited tests. After production-impacting fixes validate green again, the
test write phase reruns after review/security gates (only when `run_test_writing: true`).
If the test writer changes files, build/test/check validation runs again. In
`review --fix`, test-writer changes are reviewed once as a final validation gate and do
not trigger another test-writing loop.

---

### FixerAgent (`agents/fixer_agent.py`)

**Constraints given to the agent:** fix only what the errors describe — no refactoring, no unrelated changes. Both the write-path allowlist and the test file constraint are context-dependent:

| Error type | `allowed_write_paths` used in prompt | Test files |
|---|---|---|
| Build errors (`state.errors` non-empty) | `sandbox.allowed_write_paths` (production dirs) | Off-limits |
| Build/check errors whose diagnostic references all point at test files or recognized test targets | First pass: `sandbox.allowed_test_write_paths`. Retry pass: same test-only write paths, only after the first pass violated scope and Sikula restored that pass's writes. Second production-enabled pass, after a triage that classifies any failure as `production_defect` (and did not explicitly choose `test_code`): `sandbox.allowed_write_paths` + `sandbox.allowed_test_write_paths`. Test-only writes may be kept before this pass only when separate `stale_test`/`malformed_test` triage explicitly authorizes `test_code`; otherwise a production-defect triage must not change files before the confirmed pass. | May repair malformed/stale tests in the first pass. Production writes during a test-only pass are rejected: Sikula restores that pass's writes and retries once; a restore failure or second scope violation fails the task. If diagnostics name production paths or targets too, or name no paths or recognized targets at all, Sikula falls back to the normal build/check scope. |
| Test failures only (`state.test_errors` non-empty, `state.errors` and `state.check_errors` both empty) | First pass: `sandbox.allowed_test_write_paths`. Retry pass: same test-only write paths, only after the first pass violated scope and Sikula restored that pass's writes. Second production-enabled pass, after a triage that classifies any failure as `production_defect` (and did not explicitly choose `test_code`): `sandbox.allowed_write_paths` + `sandbox.allowed_test_write_paths`. Test-only writes may be kept before this pass only when separate `stale_test`/`malformed_test` triage explicitly authorizes `test_code`; otherwise a production-defect triage must not change files before the confirmed pass. | May repair malformed/stale tests in the first pass. If the failing test encodes the original task, implementation prompt, project guidelines, or a structured contract, the test-only pass must report a production defect without changing files unless a separate triage block authorizes an actual malformed/stale test repair. Production writes during a test-only pass are rejected with the same restore-and-retry behaviour as test-origin validation failures. |
| Check errors only (`state.check_errors` non-empty, `state.errors` empty) | `sandbox.allowed_write_paths` + `sandbox.allowed_test_write_paths` | May modify production or test files if explicitly named in the check errors |

**Input:**
- `state.errors[-3:]` — last three build error blobs (if non-empty, labelled "BUILD ERRORS")
- `state.test_errors[-3:]` — last three test failure blobs (if non-empty, labelled "TEST FAILURES")
- `state.check_errors[-3:]` — last three check failure blobs (if non-empty, labelled "CHECK ERRORS")
- `state.test_files_written` — included for test-failure and test-origin validation prompts
  so the fixer can distinguish generated tests from pre-existing project tests
- `state.task_description` — original task (high-level context)
- `state.implementation_prompt` — analyst's detailed implementation plan (gives fixer intent behind each file change)
- write-path allowlist from project config — see constraint table above
- project guidelines filenames from `guidelines.context_files` — fixer reads content via its tools so fixes follow architecture conventions

Both error sources are included in the same prompt when present; in normal flow at most one
is non-empty at a time (build errors are cleared by a passing build before tests run).
Build, test, sync, and check error blobs are diagnostic excerpts, not plain tails: Sikula
preserves failure-marker blocks from long command output so the fixer still sees the concrete
compiler diagnostic, failing test, assertion, panic, traceback, or tool error even when the
build tool prints many lines after the failure.
For isolated standalone tasks and modern delivery children on supported POSIX
filesystems, a Fixer in an ordinary or `production_confirmed` triage pass, or an
Implementer addressing semantic/security review findings, may request one
`quarantine_untracked` operation in its structured output. Initial Implementer
calls collect provenance but do not receive removal authority. Standalone calls
use the configured sandbox write scope; delivery calls retain their effective unit
scope. Delivery retains its required scope audit, private pending markers and
interruption recovery. Standalone uses an optional process-local observation around
each physical provider attempt to establish removal authority. It reuses sparse
snapshots and scope checks; it does not persist a delivery audit baseline or add a
whole-tree content snapshot. Ordinary clean tracked files are not added merely
to enable quarantine; existing test-classification content requirements and
platform-owned ignored build-output exclusions remain in effect. The separate
pre-attempt inode inventory still includes excluded files without reading their
contents, preventing their adoption as newly created files.
Standalone Fixer observation uses Fixer's existing test-change classifier only
after checking membership in the captured test-write scope. Configuring a mixed
source root for tests does not by itself authorize arbitrary production changes;
mixed-source exceptions still require the build-tool hook. Delivery retains its
existing stricter unit-scope classification.
A failed provider attempt or unavailable observation revokes all quarantine
candidates. Changed ignore rules, including `.gitignore` in an excluded build
directory, invalidate the observation rather than stopping an otherwise successful
standalone call. A quarantine request without a certified observation is rejected.
Git/reference/ignore bindings and exact write policy must remain valid to certify
an attempt; an observed scope violation still stops the run, except that standalone
test-only Fixer passes retain their existing rollback and bounded retry. Their
violation is recorded and quarantine authority revoked before Fixer recovery;
restore failure or a repeated violation remains terminal. The observation is
not a replacement for the existing sandbox or a promise of full delivery-style
scope enforcement when evidence is unavailable. Ordinary authorized ignore edits
and ignored generated outputs keep their existing standalone behavior.
Quarantine moves in both modes retain the same durable `moving` record, completion
record and cleanup/recovery protocol. Losing process-local observation state never
restores removal authority and never clears an interrupted move.
The provider call
does not execute the mutation. After that call passes the provider-independent scope audit,
the orchestrator consumes its exact captured write policy and current-process provenance;
`DeliveryQuarantineTool` then moves the matching ordinary-untracked, single-link regular
file outside the worktree. A successful audited Implementer or Fixer attempt may
retain ownership through an atomic rewrite: its before-snapshot must match the
recorded identity, digest and mode, and its after-snapshot must remain an ordinary
untracked regular file. A replacement inode must not belong to another file in
the pre-attempt file inventory. A separate descriptor-relative walk inventories
the actual worktree, including clean tracked files, ignored build artifacts and
private metadata; content-audit exclusions do not exclude identities. Inventory
is captured after durable attempt-audit writes and immediately before the provider
call, so those writes cannot release recorded inodes for reuse by new provider files.
The walk reads no file contents and never follows links. Tracked descendants of a directory
replaced by a regular file are absent; linked tracked ancestors remain invalid.
Missing identity evidence blocks the provider attempt. The refreshed provenance
binds the new identity, digest and mode; failed or scope-violating writes revoke
the affected file's authority.
Changes before the attempt cannot renew stale provenance, and a new process
still clears prior quarantine authority rather than adopting existing files.
If a filesystem move fails with the source known to be unmoved or restored,
the tool rechecks its exact identity, contents, mode, ordinary-untracked status
and unchanged Git binding. Only a successful recheck permits the orchestrator
to restore current-process provenance alongside the durable `aborted` record
and retry the move once without another provider call. Each move has its own
intent and audit record. Repeated failure stops the requesting agent; uncertain moves,
changed evidence and intent/completion persistence failures do not grant a retry.
The intent is persisted before the move and completion is
persisted immediately afterward, invalidating build sync and affected pipeline gates.
The intent also reconciles all project writes observed in the requesting provider
attempt and classifies their build-sync requirements. Completion invalidates gates
for those writes together with the quarantined path, so interruption cannot lose a
configuration change merely because the removed file is ordinary source.
An Implementer removal-only review repair counts as a mutation and invalidates
semantic/security approval, test freshness and final full-task review without
resetting consumed review, security or build budgets. Security repair retains the
consumed semantic-review count throughout its provider call and any interrupted
quarantine; the usual semantic allowance reset applies only after successful repairs
that did not quarantine a file. Failed Implementer file-operation requests with
retained writes also invalidate these gates before the task stops, so resume cannot
reuse test freshness from before those writes. A request can consume only
the current agent invocation's successful physical-attempt audit; a previous
invocation cannot supply its authority. Review-fix mutations also set durable
`review_validation_pending`. The unchanged-review fast path cannot bypass it on
resume, including after `--reset-failed` or interrupted-quarantine cleanup. It is
cleared only at successful completion of the configured validation pipeline, not
by reviewer approval or a passing compile check alone. A fresh unchanged review
keeps its existing validation-skipping behavior.
When standalone observation rejects a provider's scope, observed project-relative
mutations are reconciled into file tracking and invalidate these gates before the
stop is persisted, even if the agent never returns its changed-file result.
Repair counters remain consumed. Test-only Fixer attempts instead retain their
existing rollback-and-retry ownership of rejected writes.
When a scope audit stops a completed provider attempt, its response and reported
changed paths remain in the Implementer or Fixer's private failure cycle record.
The stop stays terminal: the response is not executed, retried, or exposed through
ordinary diagnostics or usage events. This applies to standalone and delivery runs.
Clean quarantined paths are removed from the net `files_changed` projection;
their audit remains in `delivery_quarantine_records`. For `review --fix`, provenance
and the durable move record retain whether the path belonged to the original
review changes before its creation. New paths disappear from net tracking, while
original branch changes (including deletions temporarily recreated by an agent)
remain through quarantine, interrupted-audit recovery and cleanup.
An interrupted `moving` record blocks
resume until explicit cleanup confirms that the retained entry exists. Non-isolated
runs and unsupported platforms (including Windows) never receive or parse this protocol.
Existing `delivery_quarantine_*` state fields retain their names and types and hold
both standalone and delivery audit records; no state migration is needed.
The `test_only` and `test_only_retry` triage passes also never advertise or execute
quarantine: their writes may still be rejected and restored. A subsequent
`production_confirmed` pass uses its own freshly audited write scope; requests
from preceding passes are never carried forward. Quarantined bytes are not unlinked
by the pipeline. A delivery child or current planner step whose only changes were
quarantined cannot complete unless its Implementer supplied the existing
parser-validated `already_satisfied` outcome. The step-completion check applies even
when build validation is deferred to the end of the plan or disabled.
Legacy resumed plans without per-step change tracking retain their cumulative
completion check. Quarantine within such a delivery planner step is unavailable:
the current step's remaining changes cannot be established. Final full-task
quarantine uses cumulative change tracking and remains eligible.
For test failures, and for build/check failures whose diagnostics reference only test files
or recognized test targets, the fixer is explicitly told to decide whether the failure is
caused by production behaviour or by an incorrect/stale test. Target-only diagnostics are
matched conservatively: unknown, production, or mixed production/test references fall back to
the normal build/check scope. The first pass is test-only: production source, build
configuration, runtime configuration, dependency declarations, and pipeline settings are not
allowed outputs for that pass. The fixer must not delete, relax, or rewrite assertions just to
make the run green. Its final response for these test-origin failures must begin with
`TEST FAILURE TRIAGE`, classifying the failure as `production_defect`, `stale_test`,
`malformed_test`, or `unclear`, naming the affected contract when present, and stating whether
the chosen fix is production code or test code (`chosen_fix` must be `production_code` or
`test_code`, never `none`). When several independent failures are reported it emits one block
per failure. If any block classifies a `production_defect` (and did not explicitly choose
`test_code`), Sikula runs a second production-enabled fixer pass after the test-only pass and
records both. A pass may legitimately repair a `stale_test`/`malformed_test` in test files *and*
defer a separate `production_defect` to that confirmed pass; those authorized test-only writes are
kept and merged into the change set so the production change still re-runs the full review. If a
test-only pass writes production files, or requests a production fix while changing files that no
block authorizes as a test fix, Sikula treats the attempt as tainted: it restores every
write from that attempt to the pre-attempt worktree snapshot, records
`test_only_scope_violation`, and
retries the test-only pass once with explicit recovery context. A restore failure, a second
test-only scope violation, or a production-confirmed second pass that changes only tests marks
the task failed before the pipeline can accept the change.
When the failure is in a file listed in `state.test_files_written`, the fixer prompt includes
that generated-test context. The fixer may replace or delete such generated tests only when
they are malformed/stale or depend on unavailable/brittle harness internals and do not encode
the original task, project guidelines, or a structured contract. It must preserve real
coverage through a stable-seam replacement when possible, and it must not delete or weaken
pre-existing tests just to make validation pass. For framework/container wiring tests, it is
also told not to mirror production registration logic in a local test-only container; it
should exercise the real production configuration with existing helpers, use a stable public
seam, or explain the testability gap.
If repeated test-only fixer passes have already changed Sikula-generated tests, tracked in
`state.generated_test_fix_counts`, the next test-origin fixer prompt includes a
`GENERATED TEST RE-TRIAGE` contract. The fixer must
choose between `replace_with_narrower_seam_test`, `remove_malformed_generated_test`,
`report_testability_gap`, or `production_defect`, and state what existing-surface coverage
is preserved or added through `covered_by`. Sikula records that block inside the current
`fix_cycle_records` entry for audit, but the pipeline decision is driven by the dedicated
counter rather than observability records. The block must include all required fields
(`strategy`, `target`, `reason`, and `covered_by`) or it is treated as missing. This does
not add a new automatic fail condition; it changes the model contract so repeated
generated-test failures are re-scoped instead of patched indefinitely. If the fixer edits
Sikula-generated tests while this contract is active but omits the re-triage block, Sikula
treats that pass as recoverably non-compliant:
it restores all writes from the pass, records `generated_test_retriage_violation`, and
retries once with explicit recovery context before running validation again. If Sikula
cannot restore the first pass, the task fails because the worktree can no longer be
returned to a known safe state. A second missing re-triage block on the retry remains
recorded in `generated_test_retriage_violation`, but the retry's file changes continue
into normal validation so prompt-compliance alone does not prevent an otherwise valid task
from finishing.
The fixer must also avoid stabilizing generated tests by adding skipped, disabled, ignored,
expected-failure, assumption-gated, or environment-gated tests for changed behaviour
that the configured validation surface cannot execute. If a generated test failure is in a
test/helper that combines several fake runtime subsystems, the fixer should treat that as a brittle
synthetic harness instead of repeatedly fixing one fake subsystem at a time. If a test-only
fix exposes missing runtime infrastructure instead of a fixable test defect, the fixer may
output a structured `TESTABILITY GAP`; Sikula records fixer gap blocks in task state for
audit.
After a test-writer or fixer pass that creates a synthetic runtime harness finding, Sikula
restores the affected generated test files to the pre-agent snapshot before the harness can
remain in branch output. The agent gets one retry with the active audit context. If the
retry recreates the broad harness, Sikula restores it again and records an orchestrator
`TESTABILITY GAP` instead of failing solely on the soft audit.
After any fixer pass that writes recognized test artifacts or inline-test source files
under configured test write paths, Sikula compares those files against the pre-fixer
snapshot. Newly added execution gates are not accepted as coverage; they are recorded in
`state.test_execution_gate_records`, refreshed against the current working tree to avoid
stale retries, and surfaced as test errors so the next fixer pass can remove the gate, add
real existing-seam coverage, or report a `TESTABILITY GAP`.
This audit does not rely only on `allowed_test_write_paths`: when a project uses broad test
write roots, such as a platform module directory that contains both production and test
sources, Sikula still treats non-test artifacts under that root as production writes. Build
files, dependency manifests, project/workspace files, generated-source config, and runtime
configuration therefore cannot be used to make malformed generated tests pass unless the
fixer explicitly classifies the failure as a production defect and chooses a production-code
fix.
For mixed source/test files, the production-write audit may ask the active `BuildTool`
whether the fixer's incremental before/after diff is test-only. This is opt-in and fail-closed:
the default hook returns `False`, and platform subclasses must use syntax-aware checks. Cargo
currently recognizes only edits inside an already-existing Rust `#[cfg(test)] mod tests`
block; creating a new inline test block or changing any production hunk remains a production
write.

**Mechanism:** calls `LLMClient.run_agent(prompt, cwd=project_root)`.
The agent reads the error output, locates relevant files, and applies fixes directly — no file
content pre-loaded in the prompt.

**Changed file detection:** same git diff mechanism as ImplementerAgent.

**Output written to state:**
- `state.files_changed` — new paths appended (existing entries kept)
- `state.errors`, `state.test_errors`, and `state.check_errors` — all cleared after agent runs successfully
- `state.fix_cycle_records` — stores the fixer prompt, output, errors snapshot, files written,
  scope, build iteration, optional `triage_scope`, optional `triage_pass` (`test_only`,
  `test_only_retry`, or `production_confirmed`), optional `confirmed_test_failure_triage`,
  optional `scope_recovery`, and optional `test_only_scope_violation` restore audit; reviewer
  prompts summarize recent test-related records for contract-weakening audit.

**Re-sync trigger:** the orchestrator calls `BuildTool.is_build_config_file()` on
implementation and repair writes, including re-edits of already-recorded files.
Matches set `state.build_synced = False` and `state.build_sync_required = True`.
Sync then precedes the next enabled review or build, as described in execution flow.
The patterns are defined by the `BuildTool` implementation, not the orchestrator.

**Sync output adoption:** after `BuildTool.sync()` succeeds, the orchestrator compares the
non-ignored repository snapshot taken before sync with the snapshot after sync. Platform
`BuildTool` subclasses classify source-controlled outputs that sync may intentionally update
through `is_sync_adoptable_file(path)`, for example lockfiles or dependency verification
metadata. Project configs can add project-relative patterns with `build.sync_adopt_paths`.
Built-in platform classifications adopt only tracked files that already existed before sync;
brand-new generated outputs require explicit `build.sync_adopt_paths` opt-in. Adopted outputs
are appended to `state.files_changed`, included in sync validation metadata, and make reviewer,
security reviewer, and test-writer approvals stale so the final branch output is reviewed
after deterministic validation. Paths outside `project.root_path` are not adopted into task
state; known tracked sync outputs there fail closed after cleanup. Other non-ignored sync
artifacts are treated like validation artifacts: restore them to the pre-sync snapshot, record
the cleanup, and fail validation only when cleanup cannot be completed.

---

### InitAgent (`agents/init_agent.py`)

**Not part of the orchestrator loop** — called only by `cmd_init()` when `sikula init --guidelines` is run. Does not use `TaskState`.

**Purpose:** generates a `guidelines.md` file from codebase analysis. The file is intended to be committed and referenced under `guidelines.context_files` in the project config — it is loaded into every agent's context during normal `sikula run` execution.

**Mechanism:** calls `LLMClient.run_readonly_agent(prompt, cwd=project_root)`. The LLM browses the codebase, reads source files and documentation, and produces Markdown as its text output. No files are written by the agent — `cmd_init()` writes the returned string to `.sikula/guidelines.md` after `InitAgent` removes any leading provider progress text before the generated guidelines heading.

**Input:**
- `tech_stack` string (e.g., `"Kotlin/Android"`, `"Python"`) — injected into the system prompt to focus the analysis
- `project_root` Path — the directory the agent explores

**System prompt rules:**
- Extract only conventions evidenced by actual code — do not invent rules not present in the codebase
- Focus: module/file organisation, naming conventions, error handling, testing conventions, architectural constraints, platform-specific patterns
- Output is raw Markdown only — no commentary, no summary, no surrounding text
- First generated content line must be `# Development Guidelines`

**Output:**
- Cleaned Markdown string returned to `cmd_init()` → written to `.sikula/guidelines.md`

---

## TaskState fields (`core/state.py`)

Task state JSON is an audit/debug artefact and can contain sensitive project data. It
stores full LLM prompts and outputs, which may include task descriptions, source-code
excerpts, inlined guidelines content, build/test/check output, and security-review
findings. Review and redact state files before sharing them outside your project.
`JsonStateStore` serializes reads/writes through one store instance and writes state
files by replacing a completed temporary file, so heartbeat updates do not race with
retry/audit saves in the same Sikula process. Running the same task from multiple
Sikula processes at once is still unsupported.

| Field | Type | Set by | Purpose |
|---|---|---|---|
| `task_id` | `str` | `StateStore.create()` | 32-char hex UUID (`uuid4().hex`), used to resume tasks |
| `task_description` | `str` | caller | Original plain-text task |
| `schema_version` | `int` | `StateStore.create()` | State file schema version; used by `JsonStateStore.load()` to run migrations before constructing `TaskState`; current value is `SCHEMA_VERSION = 2` |
| `task_file` | `str \| None` | `cmd_run()` in `sikula_cli/run.py` | Basename of the task file (e.g. `add-login.md`); set on first run via `--task-file`; used by `status` for display; `None` for tasks created before this field was added or when resuming via `--task-id` only |
| `delivery_plan_id` | `str \| None` | `cmd_run()` in `sikula_cli/run.py` | Parent delivery plan ID; together with `delivery_unit_id`, identifies a delivery child and forces planner execution |
| `delivery_unit_id` | `str \| None` | `cmd_run()` in `sikula_cli/run.py` | Selected delivery unit ID; together with `delivery_plan_id`, identifies the parent unit whose budget is enforced |
| `delivery_plan_path` | `str \| None` | `cmd_run()` in `sikula_cli/run.py` | Project-relative path to the delivery plan file (e.g. `.sikula/delivery/my-plan/plan.yaml`); set only by `delivery run-next` child creation, defaults to `None` for existing/non-delivery state, and must not drive pipeline control flow |
| `delivery_unit_budget` | `dict[str, int]` | `delivery run-next` / `cmd_run()` | Effective allowlisted unit budget snapshot persisted at child creation; always includes `max_planner_steps` (default `1`) |
| `delivery_budget_stop` | `dict \| None` | Orchestrator | Structured terminal planner budget stop with stable code, budget name, limit, actual count, phase, and timestamp; preserved for audit and parent progress classification |
| `delivery_stop_code` | `str \| None` | Orchestrator | Closed-set terminal child boundary outcome. Includes scope violation, scope-amendment, external-dependency, and invalid-advertised-Implementer-disposition stops; forces failed/not-done state and blocks unchanged reset recovery. |
| `delivery_stop_disposition` | `dict \| None` | Delivery agents / Orchestrator | Parser-validated bounded disposition, sanitized summary, recovery action, source, schema version, and timestamp. Raw provider output remains in the agent cycle record and is not projected to parent progress. |
| `delivery_disposition_parse_error` | `dict \| None` | ImplementerAgent / Orchestrator | Bounded durable evidence that Implementer output advertised an invalid delivery disposition, whether malformed or semantically inconsistent with its changed files: schema version, stable error code, source, and timestamp only. Drives terminal `implementer_disposition_invalid` without storing raw output in the control field. |
| `delivery_no_change_outcome` | `str \| None` | ImplementerAgent | Closed positive delivery no-change outcome. The only supported value is `already_satisfied`, accepted only from a parser-validated Implementer result with no changed files. It permits downstream gates and no-op completion but is not a terminal stop or amendment evidence. |
| `delivery_constraint_context_schema_version` | `int \| None` | `delivery run-next` / `cmd_run()` | Version marker for the inherited-constraint snapshot. Every delivery child uses the current version even when no constraints apply; standalone state keeps `None`. |
| `delivery_source_task` | `dict[str, str] \| None` | `delivery run-next` / `cmd_run()` | Allowlisted project-relative source-task path and SHA-256 binding copied from the validated parent plan. Raw source task text and absolute paths are never persisted here. |
| `delivery_inherited_constraints` | `list[dict]` | `delivery run-next` / `cmd_run()` | Bounded normalized parent-plan constraints whose unit references include this child. The snapshot is private audit/context data and is not projected through ordinary delivery output. |
| `delivery_constraint_context_fingerprint` | `str \| None` | `delivery run-next` / `cmd_run()` | SHA-256 integrity fingerprint over the complete versioned constraint snapshot and its parent plan/unit/path correlation. Every delivery context must match before agent prompt injection; standalone state keeps `None`. |
| `delivery_write_scope_schema_version` | `int \| None` | `delivery run-next` / `cmd_run()` | Version marker for the effective production write-scope snapshot. Every delivery child uses the current version; standalone state keeps `None`. |
| `delivery_write_scope_mode` | `str \| None` | `delivery run-next` / `cmd_run()` | Resolution mode captured at child creation: `repository_default` for absent/empty unit scope or `unit_explicit` for a non-empty declared unit scope. Standalone state keeps `None`. |
| `delivery_declared_write_paths` | `list[str]` | `delivery run-next` / `cmd_run()` | Canonical project-relative production paths declared by the selected delivery unit. Empty in repository-default and standalone state. |
| `delivery_declared_write_exact_file_paths` | `list[str] \| None` | `delivery run-next` / `cmd_run()` | Schema-v2 subset of declared paths that were exact files at child creation. `None` is valid for standalone state; a delivery snapshot requires a list. |
| `delivery_effective_write_paths` | `list[str]` | `delivery run-next` / `cmd_run()` | Canonical project-relative production paths resolved from configured write scope and unit scope before child creation. They are the persisted upper bound for fresh and resumed child runtime; the current configured production policy may narrow but never expand them. This private audit snapshot is not added to ordinary delivery output. |
| `delivery_effective_write_exact_file_paths` | `list[str] \| None` | `delivery run-next` / `cmd_run()` | Schema-v2 subset that preserves exact-file semantics in the persisted upper bound. Runtime construction stops if an entry is missing or has become a directory in the authoritative child tree. |
| `delivery_runtime_write_scope_binding` | `dict \| None` | `cmd_run()` | Versioned immutable post-assembly production-scope binding. A `bound` value stores canonical lexical roots together with their resolved project-relative identities and exact-file kinds; a `denied` value records failed initial construction. Resume validates the original identities and can derive only a narrower active scope without replacing the binding. Children stopped before binding keep `None`; amendment evidence then uses their captured creation-time upper bound. |
| `delivery_scope_audit_pending` | `dict \| None` | Orchestrator | Dedicated versioned control marker containing the active audited write actor (Implementer/Fixer or an allowlisted deterministic mutation phase), authoritative project prefix, immutable pre-call Git commit ID, absolute Git/common-directory bindings, Git-reference and Git-ignore fingerprints, typed lexical and resolved production roots, and lexical and resolved Fixer test-write roots authorized for that invocation. It is persisted before the private sparse worktree baseline and cleared only after the post-mutation or resume audit result is saved. Resume accepts only the current complete marker schema, verifies that Git discovery and reference authority still match those bindings, computes Git candidates against the saved commit, audits its immutable policy before applying current runtime-scope changes, and never derives or broadens authority from current `HEAD`, errors, config, filesystem aliases, or `active_operation`; malformed, incomplete, unsupported, unavailable, retargeted, mutated-ref, or orphaned marker/baseline state fails closed. |
| `delivery_quarantine_candidates` | `list[dict]` | Delivery scope audit / Orchestrator | Current-process, bounded quarantine authority for ordinary-untracked regular files first observed after a successful Implementer or Fixer provider attempt. Each record binds a project-relative path to digest, mode, filesystem identity, and a random process-session token stored only in private task state. A new process uses a different token and clears the list, failed or violating attempts cannot mint authority, and starting a move consumes the matching record before filesystem mutation. |
| `delivery_quarantine_records` | `list[dict]` | Orchestrator / cleanup | Durable audit and cleanup state for requested file quarantine. `moving` is saved before rename and blocks resume after interruption; an in-process failure known to leave the source unmoved or successfully restored changes it to non-blocking `aborted`. Quarantine-only cleanup changes `moving` to `cleaned` when the exact retained entry proves rename completed, or when an idempotent retry finds both the retained entry and original worktree path absent after cleanup. An existing original path remains blocked. `quarantined` proves the bytes were moved outside the worktree and semantic gates were invalidated; explicit forced cleanup/delete removes storage for `aborted` or retained records and changes them to `cleaned`. Records contain bounded path and file metadata, never file contents or the private storage path. |
| `delivery_handoff_schema_version` | `int \| None` | `delivery run-next` / `cmd_run()` | Required schema marker on delivery children. Standalone tasks keep `None`; completed units with no child execution do not require handoff artifacts. |
| `delivery_dependency_handoffs` | `list[dict]` | `delivery run-next` / `cmd_run()` | Validated, fingerprinted, allowlisted snapshots from the child unit's completed dependency closure. `AnalystAgent` consumes them as supporting evidence; malformed resume-state entries are ignored and recorded as warnings rather than injected into prompts. |
| `config_snapshot` | `dict` | `cmd_run()` / Orchestrator | Effective run configuration captured on first run before agents start (never overwritten on resume): project name, all `run_*` flags, `max_iterations`, `max_review_iterations`, `max_security_review_iterations`, `progress.*`, `sandbox.allowed_write_paths` / `allowed_test_write_paths` / `allowed_read_paths`, `build.*` settings, `planner.*` settings, `test_writer.*` settings, and per-agent `provider`/`model`/`agent_timeout`. It is also saved for contract-gate failures that exit before `Orchestrator.run()`. Visible in `show <task_id>`. |
| `run_invocation_schema_version` | `int \| None` | Orchestrator / report-only review | Set to `1` only with the first invocation record for a newly created state, proving that the audit is complete from that invocation. Fresh states blocked before tracked execution and legacy states keep `None`; later resume records never promote legacy partial history. This marker is audit-only and never drives pipeline behavior. |
| `run_invocation_records` | `list[dict]` | Orchestrator / report-only review | Append-only record for each non-terminal `Orchestrator.run()` call, or the equivalent report-only review execution, containing `started_at` and the effective `config_snapshot` used by that invocation. It preserves configuration changes across resume for audit and external metrics projection. Terminal no-op calls are omitted, and records never drive pipeline behavior. |
| `implementation_contract` | `dict` | `cmd_run()` in `sikula_cli/run.py` | Implementation-contract snapshot for fresh task-file runs: task path/format/hash, readiness status/score, gap metadata, clarifying question IDs, and validation coverage counts. By default it is warning-only additive metadata. Fresh `run TASK_FILE` can opt into pre-agent gating with `--require-contract-ready` or `--min-contract-score N`; resume/review flows do not recompute or re-gate it. |
| `implementation_asset_records` | `list[dict]` | `cmd_run()` in `sikula_cli/run.py` | Sanitized, non-blocking asset metadata snapshot for fresh task-file runs, copied from the implementation-contract preflight asset references. Contains path/kind/status/project path/hash/declared hash/size/MIME/git status/requested target/provenance metadata only; no raw asset content, OCR text, binary data, internal parser fields, or source excerpts. Used for audit and terminal summary counts, not for run/resume/review control-flow decisions. |
| `implementation_asset_drift_records` | `list[dict]` | `cmd_run()` in `sikula_cli/run.py` | Sanitized, non-blocking asset drift audit entries recorded when a prepared contract's Asset manifest hash differs from the current file at fresh run start, or when resume/worktree startup sees current asset files differ from the saved `implementation_asset_records` snapshot. Contains path/kind/phase/status/expected hash/current hash/current status/git status/size/MIME metadata only. It is warning-only audit data and must not drive run/resume/review control-flow decisions. |
| `implementation_asset_target_records` | `list[dict]` | `cmd_run()` in `sikula_cli/run.py` | Sanitized, non-blocking delivery asset target audit entries recorded after successful task completion for delivery assets with explicit requested targets. Contains asset path/project path/phase/status/requested target/matched path/timestamp metadata only. It records exact target matches, existing unchanged targets, missing targets, out-of-project targets, or missing target specifications; it does not infer platform-specific conversions and must not drive run/resume/review control-flow decisions. |
| `contract_gate_blocked` | `bool` | `cmd_run()` in `sikula_cli/run.py` | True when an opt-in contract readiness gate failed before worktree creation or agent startup. Such states are kept for audit but are not reset via `--reset-failed`; users should prepare the implementation contract and start a fresh task-file run. |
| `analyst_prompt` | `str \| None` | AnalystAgent | Full assembled prompt sent to the analyst LLM (system + user sections, including inlined guidelines content); stored before the LLM call so it captures the exact input even on exception; enables post-run analysis of analyst behaviour |
| `planner_prompt` | `str \| None` | PlannerAgent | Full assembled prompt sent to the planner LLM (system + user sections); stored before the LLM call; `None` when `run_planner: false` or planner not yet reached |
| `planner_output` | `str \| None` | PlannerAgent | Latest raw planner response, including an oversized delivery-unit plan; retained only in full task audit state and omitted from parent delivery progress and ordinary projections |
| `implementation_prompt` | `str \| None` | AnalystAgent | Structured prompt fed to ImplementerAgent; the analyst's key output |
| `presync_done` | `bool` | Orchestrator | Set True after Phase 0 presync attempt (success or failure); guards re-run on resume |
| `files_changed` | `list[str]` | Implementer / Fixer | Paths touched so far; used by orchestrator for build-config re-sync detection |
| `build_synced` | `bool` | Orchestrator | Guards unnecessary re-syncs; reset when build-config files change |
| `build_sync_required` | `bool` | Orchestrator | Configuration changes require sync before enabled reviews; defaults to false, independently of initial build sync |
| `build_sync_pending` | `dict` or `None` | Orchestrator | Private pre-sync artifact baseline and recovery binding; retained until outcome/adoption is saved |
| `build_iterations` | `int` | Orchestrator | Total build/fix attempts across the task; used as an audit/correlation counter in validation and agent records |
| `build_loop_key` | `str \| None` | Orchestrator | Active build/fix loop identity (`"task"`, `"step:N"`, or `"final_full_task"`); persisted so resume keeps the same loop budget |
| `build_loop_start_iteration` | `int` | Orchestrator | Global `build_iterations` value at the start of the active build/fix loop; `config.max_iterations` is enforced relative to this value, with one final validation-only pass allowed when the last fixer attempt wrote files |
| `build_status` | `str \| None` | Orchestrator | `"success"` or `"failed"` |
| `test_status` | `str \| None` | Orchestrator | Final test phase outcome: `"success"`, `"failed"`, or `"skipped"`; `None` until the test phase is reached |
| `check_status` | `str \| None` | Orchestrator | Final configured-check phase outcome: `"success"`, `"failed"`, or `"skipped"`; `None` until the check phase is reached |
| `errors` | `list[str]` | Orchestrator | Build output blobs (stdout+stderr) for current fix cycle; Fixer reads last 3, clears after fix |
| `test_errors` | `list[str]` | Orchestrator | Test failure blobs for current fix cycle; Fixer reads last 3, clears after fix |
| `check_errors` | `list[str]` | Orchestrator | Check failure blobs for current fix cycle (from `run_checks` phase); Fixer reads last 3, clears after fix |
| `review_issues` | `list[str]` | ReviewerAgent | Issue list from last review; cleared on approval; passed to Implementer on fix pass |
| `review_iterations` | `int` | Orchestrator | Fix attempt counter for the current review cycle (counts completed review→implement pairs); resets to 0 after each fixer pass; guarded by `config.max_review_iterations` |
| `review_approved` | `bool` | ReviewerAgent / Orchestrator | Set True on approval; reset to False when Fixer changes production-impacting files |
| `security_approved` | `bool` | SecurityReviewerAgent / Orchestrator | Set True when security review passes (no blocking issues); reset to False when Fixer changes production-impacting files or step transitions; guards re-runs |
| `security_review_iterations` | `int` | Orchestrator | Security fix attempt counter for the current cycle (counts completed security-review→implement pairs); independent of `review_iterations`; resets to 0 on step transitions and fixer passes; guarded by `config.max_security_review_iterations` |
| `analyst_warnings` | `list[str]` | AnalystAgent | Warnings produced by the analyst (e.g. ambiguous task scope, missing context); logged for visibility, never block the pipeline |
| `analyst_retry_records` | `list[dict]` | AnalystAgent | Append-only records for analyst outputs rejected before `implementation_prompt` is stored, including attempt number, reason, whether another retry follows, timestamp, the rejected output, and the retry prompt when another attempt follows. These records are audit-only and never drive pipeline control flow. |
| `analyst_cycle_records` | `list[dict]` | AnalystAgent | One append-only bounded record per Analyst LLM invocation, including attempt, outcome (`accepted`, `rejected`, `error`, or `terminal_disposition`), timestamp, correlation fields, and bounded reason/error/disposition metadata when applicable. Full prompts and outputs remain only in `analyst_prompt`, `implementation_prompt`, or `analyst_retry_records`. These records are audit-only and never drive pipeline control flow. |
| `planner_retry_records` | `list[dict]` | PlannerAgent | Append-only records for planner outputs rejected because the parsed step count exceeded the active global or delivery-unit planner limit, including attempt number, reason, active step limit, parsed step count, whether another retry follows, timestamp, the rejected output, and the retry prompt when another attempt follows. These records are audit-only and never drive pipeline control flow. |
| `llm_usage_records` | `list[dict]` | `core/retry_history.py` / built-in LLM clients | Append-only, content-free record for each physical provider invocation attempt made while an agent is attached to task state. Records contain bounded agent/provider/model/operation identifiers, attempt relationship, outcome, elapsed time, input/output character counts when measurable, and optional structured provider-reported token counts. They never contain prompts, provider output, source excerpts, paths, credentials, or estimated tokens/costs, and never drive pipeline behavior. |
| `review_diff` | `str \| None` | `cmd_review()` in `sikula_cli/review.py` / Orchestrator | PR-style diff passed to ReviewerAgent and SecurityReviewerAgent; initially set to `git diff base...branch` (three-dot) in `sikula review` mode; refreshed in `"review_fix"` mode before reviewer/security-reviewer calls so uncommitted fixes are included; `None` in standard `sikula run` flow (agents fall back to `GitTool.diff_head()`) |
| `review_mode` | `str \| None` | `cmd_review()` in `sikula_cli/review.py` | Review task kind: `"review_report"` for report-only review (not reset or resumable) or `"review_fix"` for `sikula review --fix` (resumable via `sikula run --task-id`) |
| `review_validation_pending` | `bool` | Orchestrator / quarantine recovery | Review-fix mutations still require configured validation; survives reset/resume and blocks the unchanged-review fast path until successful completion. Defaults to false for older state files. |
| `review_base_branch` | `str \| None` | `cmd_review()` in `sikula_cli/review.py` | Base branch used to refresh `review_diff` in `"review_fix"` mode. Report-only review keeps the original frozen diff; review-fix refreshes against the merge base before reviewer/security-reviewer calls so fixes are reviewed against the current branch state. |
| `review_delivery_mode` | `str \| None` | `cmd_review()` in `sikula_cli/review.py` / `cmd_run()` in `sikula_cli/run.py` | Review-fix delivery strategy metadata. `None` for report-only review, normal `--branch` review-fix, and standard task runs. `"current_branch"` for `sikula review --fix --current-branch`; this tells resume/finalization to deliver the isolated fix commit back to the originally current branch instead of treating `worktree_branch` as a checked-out delivery branch. |
| `review_target_branch` | `str \| None` | `cmd_review()` in `sikula_cli/review.py` | Named branch that was current when `--current-branch` started. Delivery and retry require the operator's checkout to still be on this branch before fast-forwarding or declaring a no-change result. |
| `review_target_start_commit` | `str \| None` | `cmd_review()` in `sikula_cli/review.py` | Commit SHA for the target branch `HEAD` captured before creating the detached isolated worktree. Current-branch delivery requires the target branch to still point at this commit unless it already equals the delivered commit. |
| `review_isolated_fix_commit` | `str \| None` | `_deliver_current_branch_review_fix()` in `sikula.py` | Commit SHA created in the detached isolated worktree for current-branch review fixes. Persisted so `sikula run --task-id` can retry delivery without rerunning agents or creating a second isolated commit. |
| `review_delivery_status` | `str \| None` | `cmd_review()` in `sikula_cli/review.py` / `cmd_run()` in `sikula_cli/run.py` | Current-branch delivery state. `None` outside current-branch review-fix. `"pending"` means agents have not produced a terminal delivery result yet; `"committed"` means an isolated fix commit exists and delivery can be retried; `"failed"` means delivery safety checks, commit creation, fast-forward, or cleanup failed and the worktree is preserved; `"delivered"` means the target branch has the isolated fix commit; `"no_changes"` means agents produced no changes after safety checks passed. `"delivered"` and `"no_changes"` are terminal delivery states. |
| `review_delivery_result` | `str \| None` | `cmd_review()` in `sikula_cli/review.py` / `cmd_run()` in `sikula_cli/run.py` | Short human-readable audit result for current-branch delivery, including failure reasons and delivered/no-change summaries. It is for status, `sikula show`, and final summary reporting only; it must not replace the explicit status field for control-flow decisions. |
| `implement_cycle_records` | `list[dict]` | ImplementerAgent | Structured observability — one entry per implementer invocation: `step`, `build_iteration` (`0` = pre-build; `>0` = review/security fix after a post-fixer validation pass), `review_iteration` (`0` = initial or security fix; `>0` = review fix pass N), `security_review_iteration` (`0` = initial or review fix; `>0` = security fix pass N), `scope` (`"task"`, `"step"`, or `"final_full_task"`), `step_description`, `implementer_prompt`, `implementer_output` (`None` on exception), `files_written`, `timestamp`; both iteration counters `== 0` and `build_iteration == 0` means initial implementation; never read for pipeline decisions. **Correlation note:** to find the reviewer record that triggered this implementer, look for a `review_cycle_records` entry with the same `step`, `build_iteration`, and `review_iteration: N-1` |
| `review_cycle_records` | `list[dict]` | ReviewerAgent | Structured observability — one entry per reviewer invocation: `step`, `build_iteration` (`0` = pre-build; `>0` = after a post-fixer validation pass), `review_iteration` (fix-pass index within this step's review loop), `security_review_iteration`, `scope` (`"task"`, `"step"`, or `"final_full_task"`), `reviewer_prompt`, `reviewer_output`, read-only `files_written` (always `[]`), `approved`, `has_warnings`, `timestamp`; also read by the reviewer to retrieve its own prior outputs for context. In `final_full_task` scope, reviewer history is limited to earlier final full-task reviews, not step-scoped reviews. **Correlation note:** a reviewer record with `review_iteration: N` that found issues triggered the implementer record with `review_iteration: N+1` — the orchestrator increments the counter before calling the implementer |
| `security_review_cycle_records` | `list[dict]` | SecurityReviewerAgent | Structured observability — one entry per security reviewer invocation: `step`, `build_iteration` (`0` = pre-build; `>0` = after a post-fixer validation pass), `review_iteration`, `security_review_iteration` (fix-pass index within this step's security review loop), `scope` (`"task"`, `"step"`, or `"final_full_task"`), `reviewer_prompt`, `reviewer_output`, read-only `files_written` (always `[]`), `approved`, `has_warnings`, `timestamp`; also read by the security reviewer to retrieve its own prior outputs for context. In `final_full_task` scope, security history is limited to earlier final full-task security reviews. **Migration note:** state files from schema version 1 stored security reviewer entries inside `review_cycle_records` with `reviewer = "security_reviewer"`; `JsonStateStore.load()` moves them here and removes the redundant `reviewer` field. |
| `test_write_records` | `list[dict]` | TestWriterAgent | Structured observability — one entry per test-writer invocation: `step`, `build_iteration` (`0` = before first build; `>0` = after a post-fixer validation pass), `scope`, `test_surface_policy`, `test_writer_prompt`, `test_writer_output` (`None` on exception), `files_written`, `timestamp`; never read for pipeline decisions |
| `testability_gaps` | `list[dict]` | TestWriterAgent / FixerAgent | Structured audit signal for behaviour Sikula could not safely cover within the configured test surface. Entries include `source`, `step`, `build_iteration`, optional `scope`, `message`, `timestamp`, and optional parsed `target`, `reason`, `covered_by`, `recommended_action`, and `risk`. For test-writer gaps, the default policy is warning-only; `test_writer.testability_gap_policy: fail` turns those gaps into task failures. |
| `test_execution_gate_records` | `list[dict]` | Orchestrator | Structured audit signal for newly added execution gates in Sikula-modified test files or inline-test source files under configured test write paths, including skip/disable/ignore/expected-failure/assumption/environment gates. Entries include `source` (`test_writer` or `fixer`), `step`, `build_iteration`, optional `scope`, `status` (`detected` or `resolved`), timestamp, and per-finding `path`, `line`, `category`, `reason`, `signature`, `baseline_count`, and `occurrence`. Raw source excerpts are intentionally omitted. Active findings are resolved by recounting the added gate occurrence against the current file so pre-existing identical gates do not keep stale findings active; resolved findings remain for audit. |
| `synthetic_test_harness_records` | `list[dict]` | Orchestrator | Structured audit signal for generated/modified tests that newly cross the broad synthetic-runtime-harness threshold relative to the task baseline, including harnesses assembled across multiple agent passes. Entries include `source` (`test_writer` or `fixer`), `step`, `build_iteration`, optional `scope`, `status` (`detected` or `resolved`), timestamp, and per-finding `path`, `subsystems`, `baseline_subsystems`, sanitized line metadata, and recommendation. Raw source excerpts are intentionally omitted. Active findings are deduplicated and included in later test-writer/fixer prompts and terminal audit warnings. The orchestrator uses them for soft recovery by restoring affected generated tests and retrying once, but the findings never directly fail a task. |
| `fix_cycle_records` | `list[dict]` | FixerAgent | Structured observability — one entry per fixer invocation after a failed sync/build/test/check attempt: `build_iteration` (globally unique, never resets), `step`, `scope`, `errors_before` snapshot (sync/build/test/check), `fixer_prompt`, `fixer_output` (`None` on exception), `files_written`, optional `triage_scope` (`test_failure` or `test_origin_validation`), optional `triage_pass` (`test_only`, `test_only_retry`, or `production_confirmed`), optional `confirmed_test_failure_triage`, optional `generated_test_retriage`, optional `generated_test_retriage_violation`, optional `scope_recovery`, optional `test_only_scope_violation` restore audit, `timestamp`; never read for pipeline decisions |
| `validation_cycle_records` | `list[dict]` | Orchestrator | Structured observability — one entry per presync/sync/build/test/check outcome with `phase`, `status`, `build_iteration`, `step`, `timestamp`, optional `scope`, optional `elapsed_s`, optional `check_name`, and diagnostic `error_excerpt` plus high-signal `diagnostic_summary` lines on failure; excerpts preserve failure-marker blocks from long tool output instead of storing only the final tail, including Gradle's bounded raw `What went wrong` block, while summaries highlight shortened compiler locations, failed tests, sanitized assertion failures, and linter rules for terminal audit output sampled across failed validation attempts without echoing source-code frames, assertion values, quoted literal payloads, secret-looking key/value tokens, or absolute path prefixes; delivery scope audit records preserve bounded actual project-relative changed paths on pass and failure plus separately labeled worktree-relative paths outside a nested project root; raw excerpts and audit paths are sensitive local audit data available through explicit state inspection, are never copied into delivery handoffs, and never drive pipeline decisions |
| `validation_artifact_records` | `list[dict]` | Orchestrator | Structured observability for unexpected non-ignored repository changes produced by sync/build/test/check validation commands, plus sync outputs that cannot be adopted safely. Each record stores `phase`, `status` (`cleaned`, `blocked`, or `cleanup_failed`), `build_iteration`, `step`, optional `scope`, optional `check_name`, and changed paths with before/after status. Cleanup success allows validation to continue for unexpected artifacts; cleanup failure, or a blocked sync output such as an adoptable file outside `project.root_path`, is treated as that validation phase failing. |
| `active_operation` | `dict \| None` | Orchestrator | Current long-running operation heartbeat for status visibility while an agent or validation command is blocked. Contains `phase`, optional `agent`, optional `scope`, `started_at`, `last_heartbeat_at`, `heartbeat_count`, optional `heartbeat_interval_seconds`, and optional `message`. Cleared when the operation completes; never drives pipeline decisions. |
| `test_files_written` | `list[str]` | TestWriterAgent | Cumulative list of all files written by the test writer agent across all runs; never cleared; passed to ReviewerAgent so it does not flag those files as implementer scope violations. In normal `sikula run`, these files are not reviewer-owned output; in `sikula review`, changed test files are reviewed as branch output. |
| `generated_test_fix_counts` | `dict[str, int]` | FixerAgent | Pipeline state counting test-only fixer attempts that modify each Sikula-generated test file. Drives the repeated-generated-test re-triage prompt and enforcement without reading `fix_cycle_records` observability data. |
| `test_writer_audit_pending` | `bool` | Orchestrator | Resume-safety marker set before TestWriterAgent runs and cleared after post-agent execution-gate and synthetic-harness audits finish. Allows `resume` to complete audits even if `tests_up_to_date` was saved by the agent before the audit completed. |
| `test_writer_audit_agent_completed` | `bool` | Orchestrator | Set only after TestWriterAgent returns and its reported `files_written` are saved. If `resume` finds `test_writer_audit_pending` with this flag false, it reruns TestWriterAgent instead of treating the marker as audit-only. |
| `test_writer_audit_files_written` | `list[str]` | Orchestrator | Files from the pending test-writer invocation that still need post-agent audit. If an interruption happens before this list is saved, the orchestrator falls back to `test_files_written` or the current configured test-file candidates rather than reading observability records for control flow. |
| `test_writer_audit_gate_counts` | `dict[str, dict[str, int]]` | Orchestrator | Sanitized per-file execution-gate signature counts captured before TestWriterAgent runs. Used only to finish pending execution-gate audits on resume without exposing raw source snapshots in task state. A matching limited text restore snapshot for task-known/reported test files is stored separately as a temporary internal state-store blob for recovery and removed when the pending audit is cleared; broad roots such as `"."` do not cause Sikula to persist a full source snapshot. |
| `fixer_changed_code` | `bool` | Orchestrator | Set True when FixerAgent writes files; used on resume to continue deterministic build/test/check validation before stale semantic gates rerun; cleared after the following compile check succeeds |
| `tests_up_to_date` | `bool` | TestWriterAgent / Orchestrator | Set True after test write; reset to False when Fixer changes production-impacting files; preserved for test-only fixer changes on recognized test artifact paths so validation can rerun without redundant test-writer passes while security review still reruns for the executable test changes. A pending test-writer audit takes precedence over this flag on resume. |
| `worktree_path` | `str \| None` | `cmd_run()` in `sikula_cli/run.py` / `cmd_review()` in `sikula_cli/review.py` | Absolute path of the effective project root within the worktree — equals `worktree_base` when `root_path` is itself a git root, or `worktree_base/<rel>` for subdirectory projects; used as `cwd` by all agents; `None` for `--no-isolate` runs |
| `worktree_base` | `str \| None` | `cmd_run()` in `sikula_cli/run.py` / `cmd_review()` in `sikula_cli/review.py` | Absolute path of the git worktree root (where `git add/commit/worktree remove` run); equals `worktree_path` when project is its own git root; `None` for `--no-isolate` runs |
| `worktree_branch` | `str \| None` | `cmd_run()` in `sikula_cli/run.py` / `cmd_review()` in `sikula_cli/review.py` | Branch name for the worktree; `sikula/<stem>-<task_id>` for `cmd_run()`; the existing PR branch name for `cmd_review()`; `None` for `--no-isolate` runs |
| `result_commit` | `str \| None` | `_finalize_worktree()` in `sikula.py` | Commit SHA created by Sikula when an isolated `run` or `review --fix` task finalizes with file changes; `None` for report-only review, `--no-isolate`, or runs with no commit to create |
| `history` | `list[dict]` | `state.record()` | Append-only audit log: agent, action, result, timestamp, elapsed_s, plus action-specific entries such as `llm_retry` provider/model/attempt fields and `write_path_warning` write-scope audit messages; in step mode, `step_start` / `step_done` orchestrator entries delimit each step's events |
| `runtime_metadata` | `dict` | `StateStore.create()` / `cmd_review()` in `sikula_cli/review.py` | Runtime snapshot captured when the task state is created: Sikula package version when available, Python version, platform, system, and machine. Used for later debugging only |
| `final_summary` | `dict` | `JsonStateStore.save()` | Compact terminal summary written when the state reaches an audit-terminal result: normal `done` / `failed`, or for current-branch review-fix delivery only after `review_delivery_status` becomes `"delivered"`, `"no_changes"`, or `"failed"`. Pending/committed current-branch delivery keeps this empty so audit timing reflects delivery completion, not just orchestrator completion. The summary includes result, branch, commit, build/test/check status, counts for files, validation records, fix attempts, review records, test-writer runs, test audit records, LLM retries, numeric LLM usage aggregates overall and by agent, history events, timestamps, and wall elapsed time when available. The CLI also derives a human-readable completion report from the same state, including validation status, review status, audit warnings, sampled unique testability gap details, and recovered issues. |
| `done` | `bool` | Orchestrator | Set True on passing build or after implement in no-build mode when no active deterministic audit finding still requires the build/fix loop |
| `failed` | `bool` | Orchestrator | Hard abort: set True on review timeout, active build/fix loop iteration limit reached, or unhandled agent exception; loop exits immediately. Use `--reset-failed` CLI flag to clear this and resume for normal run and `review --fix` tasks; audit-only failures such as contract-gate failures before worktree creation and report-only review failures are not reset or resumed. The flag resets `review_iterations`, `security_review_iterations`, `build_iterations`, and active build-loop markers, clears `errors`/`test_errors`/`check_errors` (prevents stale error blobs from appearing in the fixer's prompt on the first resumed iteration), and auto-populates `files_changed` from `git diff` if empty. Sync, build, and check failures are NOT hard aborts — they store the error and run the fixer |
| `finished_at` | `str \| None` | `JsonStateStore.save()` | ISO-8601 UTC timestamp set once when the task first reaches an audit-terminal result; not overwritten by later terminal saves. For current-branch review-fix, pending/committed delivery does not set this timestamp even when the orchestrator has set `done = True`; it is set only when delivery reaches `"delivered"`, `"no_changes"`, or `"failed"`. |
| `plan` | `list[str]` | PlannerAgent | Ordered step descriptions; empty = single-pass mode |
| `plan_decided` | `bool` | PlannerAgent | Set True after any successful planner decision (SINGLE_PASS or split); guards re-run on resume; not set on planner failure (allows retry) |
| `plan_completed` | `bool` | Orchestrator | Set True after the final planned step completes its step-scoped implement/review/security/test-write phase. On resume, skips the step loop and continues with the final full-task gate/build instead of rerunning the last step. |
| `active_scope` | `str \| None` | Orchestrator | Transient/persisted scope signal for agent prompts. `None` means normal single-pass or current-step behavior; `"final_full_task"` means all planned steps are complete and review/security/test-writer/implementer-fix prompts must evaluate the complete task instead of the last step. |
| `final_full_task_review_done` | `bool` | Orchestrator | Set True after the final full-task reviewer/security/test-writer gate has completed for the current files. Reset when final-scope fixer changes code, then set True again after the post-fix final-scope review/security/test pass. |
| `current_step` | `int` | Orchestrator | Index into `plan`; advances after each step completes its implement/review/security/test-write phases. With `run_build_per_step: true`, each step also passes build/fix before advancing; otherwise build/fix is deferred until all steps are complete. |
| `step_implemented` | `bool` | Orchestrator | Set True after implementer succeeds for the current step; reset on step transition; guards re-runs on resume |
| `step_file_tracking_enabled` | `bool` | Orchestrator | True only after the current Sikula version successfully creates a multi-step plan. Distinguishes trusted per-step file provenance from legacy resumed plans, which safely retain the default False and use complete TestWriter change context. |
| `step_files_changed` | `list[str]` | Orchestrator | De-duplicated paths reported or adopted during the current planner step; reset on step transition. When per-step tracking is enabled, scopes TestWriterAgent's current-step file list and live diff and checks for a net implementation change at delivery step completion. It does not replace cumulative `files_changed`, and final full-task gates ignore it. |
| `pid` | `int \| None` | `Orchestrator.run()` | PID of the orchestrator process; set at the start of every run (including resume); used by `sikula status` to detect interrupted tasks. A fresh `active_operation` heartbeat takes precedence when the PID is not visible across process namespaces; otherwise, if the PID is no longer running, status shows `INTERRUPTED`. |
| `created_at` | `str` | `StateStore.create()` | ISO-8601 UTC timestamp set once at task creation; never overwritten |
| `updated_at` | `str` | `JsonStateStore.save()` | ISO-8601 UTC timestamp refreshed on every save; reflects last mutation |

---

## BuildTool interface (`tools/base_tool.py`)

The orchestrator loop calls a small fixed interface on the registered `"build"` tool.
`env_files()` is a static method called by `cmd_run()` in `sikula_cli/run.py` and `cmd_review --fix` in `sikula_cli/review.py` when creating a worktree.
Everything else (assemble, …) are platform-specific extras on the subclass. BuildTool methods
return `ToolResult`. Text subprocess output keeps the platform-default decoder and uses
replacement error handling so malformed or mismatched bytes cannot turn a completed build
command into a decoding failure.

| Method | Contract | AndroidGradleTool impl |
|---|---|---|
| `generate_sources()` | Generate build-time sources before the analyst runs; must tolerate pre-existing compile errors in unrelated modules. Default implementation delegates to `sync()` — override for platform-specific behaviour. | `./gradlew <build.presync_task> --parallel` (default task: `generateDebugSources`; use `openApiGenerateAll` to skip compile dependencies) |
| `sync()` | Resolve deps + generate sources before the first build | `./gradlew generateDebugSources --parallel` |
| `compile_check()` | Compile / type-check the project | `./gradlew <build.compile_task>` — task is configurable per project (see below) |
| `run_tests()` | Run the project unit test suite | `./gradlew <build.test_task>` — task is configurable per project (see below) |
| `run_check(name, task_config)` | Run a named quality check (lint, detekt, …). `task_config` is the opaque dict from `build.checks[i]` in the project YAML — the orchestrator passes it through unchanged; each BuildTool subclass interprets it. | `task_config["command"]` is the shell command to run (falls back to `name` if absent). `task_config["timeout"]` overrides the compile timeout. Uses `_run_shell()` — identical interface to PythonTool. |
| `is_build_config_file(path)` | True if the file affects the build graph | `*.gradle`, `*.gradle.kts`, `*.properties`, `*.toml`, `gradle/`, `buildSrc/`, `build-logic/` |
| `is_sync_adoptable_file(path)` | True if `sync()` may intentionally update this source-controlled project-relative path and the final branch diff should include it when the file already exists as a tracked file. Default returns `False`; platform subclasses only classify paths, while the orchestrator owns adoption, cleanup, audit records, and stale semantic gates. Brand-new generated outputs require explicit `build.sync_adopt_paths` opt-in. | Gradle dependency lock files and verification metadata; other platforms classify their own lockfiles such as `Cargo.lock`, Node package-manager lockfiles, or SwiftPM `Package.resolved`. |
| `is_ephemeral_build_path(path)` | True only for ignored dependency caches or disposable build-output trees whose regular content delivery-scope snapshots may prune. Classifiers split paths with `BuildTool._delivery_scope_path_parts()` so POSIX backslashes remain literal filename characters while Windows separators are recognized. Git-visible tracked, staged, and ordinary untracked candidates remain audited even under a matching path, and active write roots retain metadata-only symlink/special-file traversal through matching directories. Default returns `False`. | Gradle `.gradle/` and `build/` trees; other platforms classify conventional outputs such as Node `node_modules/` plus Yarn Berry `.yarn/cache/`, `.yarn/unplugged/`, and `.yarn/install-state.gz`, Cargo/Maven `target/`, Python virtualenv/cache directories, and Xcode `.build/`, `build/`, or `DerivedData/`. |
| `is_test_only_change(path, before, after)` | Optional conservative hook for mixed source/test files during test-failure fixer audit. Default returns `False`; platform subclasses may return `True` only when syntax-aware diff analysis proves the fixer changed test-only code. | Cargo treats edits limited to an already-existing Rust `#[cfg(test)] mod tests` block as test-only. |
| `requires_test_only_change_content(path)` | Optional conservative selector for files whose before/after bytes must be retained so `is_test_only_change()` can inspect a mixed source/test edit. Default returns `False`; selected content is still dropped when binary or over the audit size limit. | Cargo selects Rust source outside generated `target/` trees. |
| `env_files()` *(static)* | Filenames of gitignored files that must be present for the build; copied from the original project root to each new worktree. Default returns `[]`. | `["local.properties"]` (SDK path) |

#### `project` config keys

| Key | Required | Default | Description |
|---|---|---|---|
| `project.root_path` | no | `"."` | Project root; `"."` (the default) resolves to the directory containing `.sikula/config.yaml`; use an absolute path only when the config lives outside the project tree |
| `project.build_tool` | no | `"gradle-android"` | Selects the `BuildTool` implementation: `"gradle-android"` → `AndroidGradleTool`; `"gradle-jvm"` → `JvmGradleTool`; `"maven"` → `MavenTool`; `"node"` → `NodeTool`; `"python"` → `PythonTool`; `"cargo"` → `CargoTool`; `"xcodebuild"` → `XcodeTool` |
| `project.platform` | no | — | Target platform (e.g. `Android`, `iOS`); injected into agent prompts as part of tech stack |
| `project.language` | no | — | Tech stack language (e.g. `Kotlin`, `Python`); injected into agent prompts |
| `project.ui` | no | — | UI framework (e.g. `Jetpack Compose`); injected into agent prompts |
| `project.name` | no | — | Human-readable label; not parsed by any component |

#### Top-level phase flags (`.sikula/config.yaml`)

These keys enable or disable orchestration phases. All default to `true` except `run_presync` and `run_build_per_step`.

| Key | Default | Description |
|---|---|---|
| `run_presync` | `false` | Run `BuildTool.generate_sources()` before the analyst to ensure build-generated sources (OpenAPI DTOs, KSP output, …) exist in `build/`; failure is non-fatal |
| `run_planner` | `true` | Run PlannerAgent after analyze; decides SINGLE_PASS or multi-step split |
| `run_review` | `true` | Run ReviewerAgent after each implement pass; issues feed back to the implementer |
| `run_security_review` | `true` | Run SecurityReviewerAgent after the review phase; independent of `run_review`; blocking issues feed back to the implementer; warnings are logged non-blocking |
| `run_test_writing` | `true` | Run TestWriterAgent after review/security phases complete |
| `run_build` | `true` | Enable the build/fix loop (`compile_check` + optional `run_tests`) |
| `run_tests` | `true` | Run `BuildTool.run_tests()` after each passing build (requires `run_build: true`) |
| `run_checks` | `true` | Run named quality checks (`build.checks`) after tests pass; failures feed the fixer like build/test failures |
| `run_build_per_step` | `false` | Also run build/fix loop after each planned step; the final full-task build/fix loop still runs when `run_build: true` |

#### `progress` config keys

Progress settings live under `progress:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `heartbeat_interval_seconds` | `60` | Seconds between heartbeat updates; `0` disables the heartbeat |

#### `build` config keys — all BuildTools

All keys live under `build:` in `.sikula/config.yaml`.

`sync_adopt_paths` is supported by all BuildTools. It is a string or list of project-relative
path patterns for source-controlled files/directories that `sync()` may intentionally update
and that should be included in the final branch diff. Use it for project-specific generated
artifacts not covered by a platform default, for example `generated/api/` or
`schema/generated/**/*.json`. Keep cache and build-output directories gitignored instead.

| Key | Default | Description |
|---|---|---|
| `sync_adopt_paths` | `[]` | Additional project-relative paths or glob patterns to adopt after successful `sync()`, including brand-new generated files that are intentionally part of the final diff. Directory patterns ending in `/` include all files below that directory. |

#### `build` config keys — PythonTool (`project.build_tool: python`)

All keys live under `build:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `compile_command` | `ruff check .` | Shell command run by `compile_check()` |
| `test_command` | `pytest` | Shell command run by `run_tests()` |
| `timeout` | `300` | Timeout in seconds for all PythonTool operations |
| `checks` | `[]` | List of named quality checks run when `run_checks: true`. PythonTool keys: `name` (display name), `command` (shell command), `timeout` (seconds, defaults to `build.timeout` = 300), optional `fix_command` (shell command to run automatically on failure — see below). Example: `{name: ruff-check, command: "python3 -m ruff check .", timeout: 60}` |

#### `build` config keys — CargoTool (`project.build_tool: cargo`)

All keys live under `build:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `sync_command` | lockfile-aware (`cargo fetch --locked` when `Cargo.lock` exists at the Cargo workspace/project root; otherwise `cargo fetch`) | Shell command run by `sync()`. Omit this key to preserve existing lockfiles while keeping library-style projects without committed lockfiles usable. If Cargo reports that the lockfile needs to be updated during the locked default sync, CargoTool retries once with `cargo fetch` and includes retry details in the sync validation record metadata. Explicit `sync_command` values are run exactly as configured and do not get default fallback behavior. |
| `compile_command` | `cargo check` | Shell command run by `compile_check()`. Use `cargo check --workspace` for workspace projects |
| `test_command` | `cargo test` | Shell command run by `run_tests()`. Use `cargo test --workspace` for workspace projects |
| `timeout` | `600` | Timeout in seconds for all CargoTool operations (sync, compile, test, check). Rust compilation is slower than interpreted languages — 600 s is a safe default |
| `checks` | `[]` | List of named quality checks run when `run_checks: true`. Keys: `name` (display name), `command` (shell command), `timeout` (seconds, defaults to `build.timeout` = 600), optional `fix_command`. Example: `{name: clippy, command: "cargo clippy -- -D warnings", timeout: 120}` |

Failed Cargo test commands preserve Cargo's structured `failures:` block and
`error: test failed, to rerun pass ...` line before generic diagnostic truncation,
so large workspace runs do not let repeated successful harness summaries crowd out
the failing test name, panic/assertion message, or focused rerun command.

#### `build` config keys — NodeTool (`project.build_tool: node`)

All keys live under `build:` in `.sikula/config.yaml`.

`sikula init` detects the package manager from lockfiles or `package.json#packageManager`,
then chooses package-script defaults in this order:

- compile/type-check: `typecheck`, `type-check`, `check-types`, `check`, `build`; when no script exists but `tsconfig*.json` exists, it falls back to `tsc --noEmit` through the package manager.
- tests: `test`
- checks: `lint` and a non-mutating format check script such as `format:check`, with `fix_command` set only when a separate formatter script exists.

| Key | Default | Description |
|---|---|---|
| `package_manager` | auto-detected `npm`, `pnpm`, `yarn`, or `bun` | Package manager used only for default command generation; explicit command fields always win |
| `sync_command` | `npm install`, `pnpm install --no-frozen-lockfile`, `yarn install`, or `bun install` | Shell command run by `sync()`; defaults can regenerate lockfiles after manifest changes |
| `compile_command` | detected package script, `tsc --noEmit`, or build script fallback | Shell command run by `compile_check()`. Common values: `npm run typecheck`, `pnpm typecheck`, `yarn typecheck`, `npm run build` |
| `test_command` | package-manager test command (`npm test`, `pnpm test`, `yarn test`, `bun run test`) | Shell command run by `run_tests()` |
| `sync_timeout` | `600` | Timeout in seconds for `sync()` |
| `compile_timeout` | `600` | Timeout in seconds for `compile_check()` |
| `test_timeout` | `600` | Timeout in seconds for `run_tests()` |
| `checks` | detected non-mutating package scripts, otherwise `[]` | Named quality checks. Keys: `name`, `command`, `timeout`, optional `fix_command`. Example: `{name: lint, command: "npm run lint", timeout: 120}` |

Automatic Node sync permits lockfile updates after manifest changes. Default Yarn
sync sets `YARN_ENABLE_IMMUTABLE_INSTALLS=false` in its subprocess environment,
including in CI; other commands and explicit sync overrides inherit the environment
unchanged. `sikula init` leaves sync unset so this policy remains in `NodeTool`.
Existing frozen/immutable overrides are never silently rewritten or retried with
weaker options; projects wanting regeneration must remove or replace that override.

`is_build_config_file` triggers on `package.json`, lockfiles, workspace files
(`pnpm-workspace.yaml`, `lerna.json`, `rush.json`), `tsconfig*.json`, `jsconfig.json`,
common framework/tool config files (`vite.config.*`, `next.config.*`, `eslint.config.*`,
`vitest.config.*`, etc.), files under `.yarn/`, and files under `patches/`.

#### `build` config keys — XcodeTool (`project.build_tool: xcodebuild`)

All keys live under `build:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `scheme` | `"Countries"` | Xcode scheme passed to all `xcodebuild` invocations; set to the scheme name that builds and tests the app |
| `destination` | `"generic/platform=iOS Simulator"` | Build destination for `compile_check()` — generic simulator avoids requiring a specific device |
| `test_destination` | `"platform=iOS Simulator,OS=latest,name=iPhone 16"` | Test destination for `run_tests()` — requires a running simulator or one resolvable by name |
| `compile_timeout` | `1800` | Timeout in seconds for `compile_check()` and `sync()` (SPM dependency resolution) |
| `test_timeout` | `1800` | Timeout in seconds for `run_tests()` |
| `checks` | `[]` | List of named quality checks run when `run_checks: true`. Keys: `name` (display name), `command` (shell command), `timeout` (seconds, defaults to `compile_timeout`), optional `fix_command`. Example: `{name: swiftlint, command: "swiftlint lint --strict .", timeout: 120}` |

`is_build_config_file` triggers on: `Package.swift`, `Package.resolved`, `*.xcconfig`.

#### `build` config keys — AndroidGradleTool (`project.build_tool: gradle-android`, default)

All keys live under `build:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `sync_command` | unset | Optional shell command replacing `generateDebugSources --parallel`; executed exactly as configured with `sync_timeout`, without appended tasks or flags. Does not override presync. |
| `presync_task` | `generateDebugSources` | Gradle task run by `generate_sources()` (presync phase). Use `openApiGenerateAll` when `generateDebugSources` fails due to pre-existing compile errors in unrelated modules |
| `presync_clean` | `false` | Run `clean` before `presync_task`. Removes stale generated files (e.g. old DTOs from removed spec entries). Significantly slower — enable only when incremental build produces outdated sources |
| `compile_task` | `compileDebugKotlin` | Gradle task run by `compile_check()` — see table below |
| `test_task` | `testDebugUnitTest` | Gradle task run by `run_tests()` (only when `run_tests: true`) |
| `sync_timeout` | `1800` | Timeout in seconds for `sync()` and `generate_sources()` |
| `compile_timeout` | `1800` | Timeout in seconds for `compile_check()` |
| `test_timeout` | `1800` | Timeout in seconds for `run_tests()` |
| `checks` | `[]` | List of named quality checks run when `run_checks: true`. Keys: `name` (display name), `command` (shell command, e.g. `"./gradlew lintDebug"`), `timeout` (seconds, defaults to `compile_timeout`), optional `fix_command` (shell command to run automatically on failure — see below). Example: `{name: lint, command: "./gradlew lintDebug", timeout: 1800}` |

**`compile_task` options:**

| Task | Speed | Catches |
|---|---|---|
| `compileDebugKotlin` | Fast | Kotlin compilation errors only |
| `assembleDebug` | Slow | Kotlin errors + resource errors (R class, strings.xml, …) |

Use `compileDebugKotlin` for Kotlin-only tasks. Use `assembleDebug` when tasks may touch resources (layouts, strings, drawables).

#### `build` config keys — JvmGradleTool (`project.build_tool: gradle-jvm`)

All keys live under `build:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `compile_task` | `classes` | Gradle task run by `compile_check()`. `classes` compiles all sources and triggers annotation processors (Lombok, MapStruct, OpenAPI codegen, …). Use `compileKotlin` or `compileJava` for faster incremental builds when the project has no codegen. |
| `test_task` | `test` | Gradle task run by `run_tests()` |
| `sync_task` | `classes` | Gradle task run by `sync()` with `--parallel` when `sync_command` is unset |
| `sync_command` | unset | Optional shell command taking precedence over `sync_task`; executed exactly as configured with `sync_timeout`. Does not override presync. |
| `presync_task` | `classes` | Gradle task run by `generate_sources()` (presync phase) |
| `presync_clean` | `false` | Run `clean` before `presync_task` |
| `sync_timeout` | `600` | Timeout in seconds for `sync()` and `generate_sources()` |
| `compile_timeout` | `600` | Timeout in seconds for `compile_check()` |
| `test_timeout` | `600` | Timeout in seconds for `run_tests()` |
| `checks` | `[]` | Named quality checks — same structure as AndroidGradleTool |

For default task commands on Windows, Gradle-based tools select `gradlew.bat` and Maven selects `mvnw.cmd`;
both route wrappers through the shared batch-command resolver. A custom Gradle
`sync_command` instead uses the existing platform shell runner and must use syntax
and wrapper names appropriate to that operating system. On other platforms
they continue to execute the extensionless wrappers directly. Python dependency
sync invokes the active interpreter as an argument vector so interpreter paths with
spaces remain valid.

#### `build` config keys — MavenTool (`project.build_tool: maven`)

All keys live under `build:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `compile_command` | platform wrapper `compile` (or `mvn compile`) | Optional shell-command override for `compile_check()`. The default auto-detects `mvnw` or `mvnw.cmd` and otherwise uses `mvn` from PATH. |
| `test_command` | platform wrapper `test` | Optional shell-command override for `run_tests()` |
| `sync_command` | platform wrapper `dependency:resolve --batch-mode` | Optional shell-command override for `sync()` |
| `presync_command` | platform wrapper `generate-sources --batch-mode` | Optional shell-command override for `generate_sources()` (presync phase) |
| `presync_clean` | `false` | Run `mvn clean` before `presync_command` |
| `sync_timeout` | `300` | Timeout in seconds for `sync()` and `generate_sources()` |
| `compile_timeout` | `600` | Timeout in seconds for `compile_check()` |
| `test_timeout` | `600` | Timeout in seconds for `run_tests()` |
| `checks` | `[]` | Named quality checks — same structure as AndroidGradleTool |

`is_build_config_file` triggers on: `pom.xml`, files under `.mvn/`.

#### `fix_command` in check entries (all BuildTools)

Any check entry may include an optional `fix_command` key — a shell command run automatically when the check fails, before the fixer agent is considered. All BuildTools (PythonTool, AndroidGradleTool, JvmGradleTool, MavenTool, NodeTool, CargoTool, XcodeTool) support it: the orchestrator calls `run_check(f"{name}_autofix", {"command": fix_command})`, forwarding `timeout` only when the check entry explicitly sets it; otherwise the BuildTool falls back to its own default.

```yaml
# PythonTool example
checks:
  - name: ruff-format
    command: "python3 -m ruff format --check ."
    fix_command: "python3 -m ruff format ."
    timeout: 60

# AndroidGradleTool / JvmGradleTool example
checks:
  - name: ktlint-format
    command: "./gradlew ktlintCheck"
    fix_command: "./gradlew ktlintFormat"
    timeout: 600
```

When a check fails and `fix_command` is set, the orchestrator runs the fix immediately instead of calling the fixer agent. If the fix succeeds, the check re-runs. If the re-run passes, the task proceeds as if the check had passed on the first try — the fixer agent is never called. If the fix fails or the re-run still fails, the error is treated as a normal check failure and the fixer agent runs on the next loop iteration.

Use `fix_command` only for deterministic, idempotent formatters (e.g. `ruff format`, `ktlint --format`, `./gradlew spotlessApply`) — not for linters or checks that require human judgment.

Do not rely on task descriptions to execute validation commands. Agents may mention or
review them, but only configured build/test/check commands are executable pipeline steps.
Validation command extraction is intentionally structural and platform-independent.
Canonical output uses `## Validation` or `## Verification`; the shared heading semantics
also preserve existing accepted aliases and heading levels. Commands in a recognized section
must use a list item beginning with a backticked command, a shell code fence, or a
`$`-prompted line. List items accept Markdown unordered (`-`, `*`, `+`) and ordered markers;
`console` and `terminal` transcript fences extract only `$`-prompted lines, not command
output. Each heading owns content only until the next heading, so a nested section uses its
own semantics. Ambiguous legacy `Test`, `Tests`, and `Test plan` sections accept commands
only from shell fences or `$`-prompted lines so backticked test names do not become commands.
Command-like text elsewhere is descriptive, including runtime examples and result wording,
and does not create a coverage requirement. The extractor does not
maintain executable, subcommand, or prose-verb allowlists, so a future platform's exact
configured command works without parser changes.
When `sikula run` task text requires a validation command that is not represented by the
effective pipeline config, Sikula reports a validation coverage gap instead of asking an
agent to run the command manually. In `sikula review` modes, commands found in PR/review
text are informational branch-verification context and do not preflight-abort review/fix.
A command from the same tool family is only a diagnostic near match when flags, targets,
scripts, packages, schemes, or paths differ. Gradle/Maven wrapper spelling for the same
invocation (`./gradlew` vs `gradle`, `./mvnw` vs `mvn`) is accepted
as coverage, as are Python module forms (`python -m pytest` vs `pytest`,
`python -m ruff` vs `ruff`), the npm `test` shortcut (`npm test` vs `npm run test`),
and pnpm/Yarn package-script shorthands for common validation scripts (`pnpm typecheck`
vs `pnpm run typecheck`, `yarn lint` vs `yarn run lint`). Run-task validation coverage
gaps are not fixed inside the current task worktree: update the Sikula config file used
for the run (default `.sikula/config.yaml`, or the file passed with `--config`) or the
task and rerun so the effective pipeline is loaded with the right command set.

#### `planner` config keys

All keys live under `planner:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `max_steps` | `8` | Maximum number of steps the planner may produce; injected into the prompt as an upper bound and enforced before implementation starts |
| `extra_rules` | — | Path (relative to project root) to a Markdown file appended to the planner's system prompt as `## Project-specific rules` with an explicit override statement. Scope: task-splitting decisions only — which concerns to split, which to keep atomic. Has no effect on what individual agents do. When the planner runs in an isolated worktree, the file must exist as a file blob in the worktree start ref, be tracked by git, and be clean before worktree creation. |

#### `reviewer` config keys

All keys live under `reviewer:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `extra_rules` | — | Path (relative to project root) to a Markdown file appended to the reviewer's system prompt as `## Project-specific rules`. Use for project-specific correctness checks: invariants, architecture constraints, thread safety requirements. The reviewer is read-only — these rules cannot trigger file writes. When the reviewer runs in an isolated worktree, the file must exist as a file blob in the worktree start ref, be tracked by git, and be clean before worktree creation. |

#### `security_reviewer` config keys

All keys live under `security_reviewer:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `extra_rules` | — | Path (relative to project root) to a Markdown file appended to the security reviewer's system prompt as `## Project-specific rules`. Use for project-specific security requirements: compliance rules (GDPR, PCI), data classification, threat model specifics. Appended before the BLOCKING/WARNING output format — project rules take priority over the defaults. When the security reviewer runs in an isolated worktree, the file must exist as a file blob in the worktree start ref, be tracked by git, and be clean before worktree creation. |

#### `test_writer` config keys

All keys live under `test_writer:` in `.sikula/config.yaml`.

| Key | Default | Description |
|---|---|---|
| `coverage_target` | `90` | Minimum branch+line coverage % the agent must aim for on new/changed code within the configured test surface |
| `test_surface_policy` | `existing_infrastructure` | `existing_infrastructure` stays within existing project test infra and does not treat missing heavy UI/browser/device/runtime harnesses as gaps by themselves; `complete` opts in to `TESTABILITY GAP` reports when important behaviour needs missing test infra outside the existing surface. The test writer prefers behavioural seams and should not replace missing UI/browser/device/runtime harnesses with broad source-inspection tests, synthetic runtime/framework harnesses, or skipped/disabled tests that the configured validation will not execute. |
| `testability_gap_policy` | `warn` | `warn` records visible test-writer `TESTABILITY GAP` entries and allows the task to continue; `fail` records the same entries and fails the task |
| `extra_rules` | — | Path (relative to project root) to a Markdown file appended to the test writer's prompt as `## Project-specific rules`. Use for project-specific testing conventions: required test doubles, naming patterns, mandatory parametric table rules. Note: unlike the analyst, reviewer, and security reviewer, the test writer does not have guidelines content pre-loaded — it reads `guidelines.context_files` via its file tools. `extra_rules` is the correct configuration point for test-specific conventions that the test writer should apply without needing to read the full guidelines. When the test writer runs in an isolated worktree, the file must exist as a file blob in the worktree start ref, be tracked by git, and be clean before worktree creation. |

---

## Extending the system

### Add an agent

1. Create `agents/your_agent.py`, subclass `BaseAgent`, implement `run(state) -> AgentResult`.
2. Register in `Orchestrator.__init__`: `self._agents["your_agent"] = YourAgent(_llm("your_agent"), self._tools, pc)`.
   The `_llm()` helper returns the per-agent override from config if present, otherwise the default LLM.
   Also add the agent name to the `agent_llms` comprehension in `sikula.py` so per-agent LLM overrides are picked up.
3. Call it from the right method in `Orchestrator`:
   - Phases that run once per task (before or after the main cycle): `_loop()`
   - Phases that run once per step in a multi-step plan: `_run_single_step()`
   - Phases that apply to both single-pass and per-step mode: both `_run_single_pass()` and `_run_single_step()`
4. Update this document and the capabilities table in `README.md`.

### Add a platform (iOS, backend, …)

1. Create `tools/maven_tool.py` (or `tools/<platform>_tool.py`), subclass `BuildTool`.
2. Implement `sync()`, `compile_check()`, `run_tests()`, `run_check()`, `is_build_config_file()` for that platform.
   Override `env_files()` if the platform needs gitignored files copied to new worktrees (e.g. `Secrets.xcconfig`, `.env`).
   Override `is_sync_adoptable_file()` only for source-controlled outputs that `sync()` may
   intentionally update and that should enter the final diff. Override
   `is_ephemeral_build_path()` only for ignored dependency caches and disposable build
   output that can be omitted from delivery-scope filesystem traversal; split these
   filesystem-derived paths with `_delivery_scope_path_parts()` and do not classify
   persistent generated sources or configuration. Override
   `is_test_only_change()` only when syntax-aware diff analysis can prove mixed
   source/test file edits are test-only; otherwise leave it fail-closed. When that
   analysis requires before/after bytes, also override
   `requires_test_only_change_content()` narrowly enough to exclude generated trees.
   Optionally override `generate_sources()` if `sync()` is too broad for the presync phase —
   the default calls `sync()` which is fine when sync doesn't trigger compilation:
   - **iOS / SPM**: `sync()` resolves SPM dependencies (no compilation) → default is fine.
     Override `generate_sources()` only if the project uses codegen tools (Apollo, Sourcery, SwiftGen).
   - **Maven**: `sync()` resolves deps → default is fine.
     Override `generate_sources()` to run `mvn generate-sources` if the project uses OpenAPI Generator or similar.
   If `generate_sources()` emits source/IDL files under gitignored build output paths
   that analyst/reviewer/security-reviewer agents must inspect, update the
   Antigravity read-only generated-source preservation rules in `core/llm_client.py`
   and add regression coverage in `tests/test_llm_client.py`; keep gitignored secrets
   and environment files excluded from provider workspace copies.
3. Add a branch to `_build_tool()` in `core/orchestrator.py`: check `project_config["project"]["build_tool"] == "your_build_tool"` and return an instance of your new class. Add the new build tool name to the docstring comment beside the factory.
4. Add auto-detection to `tools/scanner.py`: add an entry to `_SIGNATURES` (trigger files, build tool name, language, platform) and implement path detection helpers (`_detect_<platform>_paths()`).
5. Extend `generate_config()` in `sikula_cli/init.py` to emit the platform-specific `build:` block so that `sikula init` generates a correct config for the new platform.
6. Create `.sikula/config.yaml` in the project directory with:
   - `project.build_tool: your_build_tool` — must match the branch key added in step 3
   - `project.platform: iOS` (or `Android`, `backend`, …) — injected into agent prompts as tech stack context
   - `sandbox.allowed_write_paths` — writable source directories
   - `sandbox.allowed_test_write_paths` — writable test directories (`"."` = entire project root for projects with inline tests anywhere under the repo)
   - `sandbox.allowed_read_paths` — readable directories (`"."` = entire project root)
   - `guidelines.context_files` — platform-specific guidelines docs
   - `guidelines.max_file_chars` — max chars read per guidelines file
7. Update `tests/test_platform_onboarding.py` so the supported build tool set, env-file
   factory, orchestrator factory, scanner surface, and generated init config stay in sync.
8. If the platform supports inline tests in source files with suffixes not already covered,
   update `_TEST_GATE_AUDIT_SOURCE_SUFFIXES` in `core/orchestrator.py`. If it introduces
   test framework skip/disable/ignore/expected-failure/assumption idioms that are not
   already covered, update
   the test execution gate audit registry in `core/test_execution_gate_audit.py` and its
   coverage in `tests/test_test_execution_gate_audit.py`. These are audit registries, not
   platform-specific orchestration logic.
9. If the platform introduces common fake runtime idioms not already covered by the
   synthetic harness detector, update `core/synthetic_test_harness_audit.py` and
   `tests/test_synthetic_test_harness_audit.py`. This remains a soft audit and recovery
   pattern registry, not platform-specific orchestration logic.
10. Update this document.

The agents and the orchestration loop need no changes — they are platform-neutral by design.

### Add a general-purpose tool

1. Create `tools/your_tool.py`, subclass `BaseTool`.
2. Instantiate in `Orchestrator.__init__`: `self._tools["your_tool"] = YourTool(sandbox, root)`.
3. Pass `self._tools` to any agent that needs it (agents receive the full dict).
4. Update this document.

### Configure per-agent LLM

Each agent can use a different LLM model or provider. Add an `agents:` block to the project
YAML; any field omitted falls back to the top-level `llm:` section:

```yaml
llm:
  provider: codex
  model: gpt-5.3-codex

agents:
  analyst:
    llm:
      model: gpt-5.5           # stronger model: analyst output determines the entire task outcome
  reviewer:
    llm:
      model: gpt-5.5           # stronger model: thoroughness matters more than speed here
  security_reviewer:
    llm:
      model: gpt-5.5           # stronger model: must reliably detect subtle security issues
```

`build_orchestrator()` in `sikula.py` reads the per-agent overrides and passes a
`agent_llms: dict[str, LLMClient]` to `Orchestrator`. Agents without an override use the
default client. The analyst, reviewer, and security reviewer benefit most from a stronger model:
the analyst's output determines the outcome of the entire task; the reviewer and security reviewer
need strong reasoning to catch subtle issues reliably.

---

### Add an LLM provider

Five providers are built in: `CodexClient` (`provider: "codex"`), `ClaudeClient` (`provider: "claude"`),
`GeminiClient` (`provider: "gemini"`), `OpenCodeClient` (`provider: "opencode"`, model in
`provider/model` format), and `AntigravityClient` (`provider: "antigravity"`).
See [Providers](docs/providers.md) for provider setup and the extension entry point. Three methods must be implemented in `core/llm_client.py`:

| Method | Used by | Contract |
|---|---|---|
| `generate(system, user) -> str` | PlannerAgent, DeliveryPreparationAgent | Single-shot text generation; returns the model's text response |
| `run_readonly_agent(prompt, cwd) -> str` | AnalystAgent, ReviewerAgent, SecurityReviewerAgent | Runs the model as an autonomous read-only agent in `cwd`; returns text output (stdout) |
| `run_agent(prompt, cwd) -> tuple[list[str], str]` | ImplementerAgent, TestWriterAgent, FixerAgent | Runs the model as an autonomous agent with file read/write tools in `cwd`; returns `(changed_file_paths, agent_text_output)` — paths via git diff, text best-effort |

Providers that create project-local settings for read-only calls override the
optional `prepare_readonly_agent_workspace(cwd)` hook. Final integration
verification invokes it before its immutable workspace baseline; the subsequent
provider call must be idempotent and any later mutation fails the gate.

Providers that must create or update project-local files before a write-capable call
override the optional `prepare_write_agent_workspace(cwd)` hook. The operation must be
idempotent. Delivery orchestration invokes it before capturing the external scope-audit
baseline; `run_agent()` must still be safe when called directly.

The `system` argument passed to `generate` and the `prompt` argument passed to `run_readonly_agent` and `run_agent` already contain `AGENT_SECURITY_PREFIX` (defined in `agents/base_agent.py`) — the network and filesystem constraint is injected by each agent before calling the provider. Provider implementations do not need to add it.
For CLI-backed providers, `LLMConfig.agent_timeout` applies to provider subprocess calls for `generate`, `run_readonly_agent`, and `run_agent`; `delivery_preparer` timeout overrides therefore apply to delivery prepare authoring even though it uses `generate()`.

CLI-backed providers should pass large prompts through stdin or another non-argv input channel
when the provider CLI supports that mode. Reviewer, analyst, and implementation prompts can
exceed operating-system command-line argument limits on large tasks. If a provider CLI requires
the prompt as an option value for non-interactive mode, preserve that provider contract.

CLI providers and platform tools use the shared batch-command resolver in
`core/subprocess_utils.py`. On Windows, commands resolved to `.cmd` or `.bat` wrappers are
invoked through the configured command processor with encoded wrapper paths and arguments,
including literal percent signs, and without a general `shell=True` fallback. Native
executables and non-Windows commands retain direct subprocess execution. Provider text-mode
stdin and stdout use UTF-8 independently of the process locale. Streaming provider calls use
a Windows process group plus a Job Object for both native executables and batch wrappers.
Batch-backed one-shot provider calls and Windows shell-backed build-tool calls use the same
job-backed lifecycle. These paths terminate the managed process tree on timeout, caller
interruption, detected fatal provider errors, or completion while descendants remain.

CLI-backed agent calls use `_run_agent_subprocess_streaming()` for subprocess lifecycle
management. It starts stdout/stderr reader threads, reads real provider pipes with non-line
`os.read()` chunks plus incremental text decoding, streams chunks through queues, keeps
provider output for diagnostics and structured error parsing, and enforces `agent_timeout`
while both waiting for the provider process and draining queued provider output. The non-line
pipe read is intentional: structured provider errors may be emitted without a trailing newline
while the provider process remains alive. The timeout path terminates the whole provider process
group before raising `subprocess.TimeoutExpired`, which the built-in provider wrappers convert
into `LLMTimeoutError`.

---

## Retry behaviour (`core/llm_client.py`)

Retry is implemented by Sikula's built-in CLI-backed providers (`CodexClient`,
`ClaudeClient`, `GeminiClient`, `OpenCodeClient`, `AntigravityClient`), not by the abstract `LLMClient`
interface itself. Custom providers must implement their own retry policy if they need one.

Provider subprocess output is classified into typed `LLMProviderError` subclasses. Fatal
provider/account failures such as quota exhaustion (`LLMQuotaExceeded`), authentication
failure (`LLMAuthError`), and invalid provider/model configuration
(`LLMConfigurationError`) are not retried. Retryable failures use `LLMTransientError`;
subprocess timeouts are wrapped as `LLMTimeoutError`. Local provider subprocess
`OSError` failures with permission, read-only filesystem, quota, or disk-space errno
values are converted to `LLMEnvironmentError` for read-only and write-agent calls;
free-form provider stderr/stdout text is not classified as an environment error by
filesystem phrases alone.

The built-in providers retry `generate()` and `run_readonly_agent()` through
`_call_with_retry()` only for retryable failures. Up to **4 attempts** total are made, with
delays of 30 s, 60 s, and 120 s between them (`_RETRY_DELAYS`).

When an agent is run through Sikula's orchestration or report-only review path, each retry
attempt before the next sleep is appended to `state.history` as `action = "llm_retry"`.
The entry stores provider, model, operation, attempt number, max attempts, delay, error type,
and a truncated provider error message.

The same state-bound context installs a separate usage observer. Each physical provider
attempt, including successful, retryable, fatal, and timed-out attempts, appends one
content-free `llm_usage_records` entry. The observer records measured elapsed time and
input/output character counts where available. Optional token fields are recorded only
when a provider CLI returns explicit structured usage; missing token data remains unknown,
and Sikula does not estimate tokens or monetary cost. Observer failures are logged but
cannot change provider results, retry classification, or pipeline control flow.

The built-in providers also retry `run_agent()` only for retryable failures, with an
additional safety guard:

**`run_agent` safety guard:** after each failure the implementation takes a fresh git snapshot.
If files were changed before the failure, the retry is skipped — running the agent again on a
partially-modified workspace would produce an inconsistent state. The error is re-raised
immediately in that case.

## Audit history signals

`state.history` stores lightweight audit events that are useful for debugging but do not
drive pipeline decisions. The CLI surfaces these signals in terminal completion reports
without changing the terminal success/failure decision. Two important examples:

- `llm_retry` — recorded by `core/retry_history.py` while a provider call is being retried.
  The entry includes provider, model, operation, attempt, max attempts, delay, error type,
  and a truncated provider error message.
- `write_path_warning` — recorded by `agents/base_agent.py` after a write-capable agent
  returns changed files outside the active write scope. Implementer uses
  `allowed_write_paths`, test writer uses `allowed_test_write_paths`, and fixer uses the
  active scope selected for the current error type. This is an audit signal only: it does
  not fail the task and it only covers files reported by the provider's `run_agent()` result.
