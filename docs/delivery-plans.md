# Delivery Plans

Delivery plans are the planned parent layer for large work that should be split
into small Sikula delivery units. The current MVP offers artifact authoring with
deterministic writing, validates tracked plan files, reports privacy-safe parent
progress, and can run one eligible unit at a time through the normal
`sikula run` pipeline.

Use delivery plans when a request is too large for one implementation contract or
when the work spans multiple streams such as backend, web, Android, iOS, docs, or
release tasks.

```text
large request
  -> delivery plan
  -> delivery units
  -> one normal Sikula run per unit
  -> final delivery branch
```

## Execution And Recovery Limits

Delivery runs one unit at a time in one Git repository. Checkpoints verify
completed groups before dependent work proceeds, and every plan requires a
current passing final integration gate before finalization. A checkpoint pass
alone does not approve later changes to the assembled candidate.

Sikula can repair ordinary validation failures and eligible integration findings
within finite budgets. After a resumable interruption or a unit/time limit, rerun
`delivery run`. An eligible failed child requires an explicit `--reset-failed`;
this retries that child once in the invocation and preserves completed units.
It does not reset checkpoint or final-gate repair budgets, bypass security or
scope boundaries, or reconstruct missing evidence. Use `delivery status` to
inspect the blocker and supported next action. Exhausted local repair budgets
require operator action or follow-up work; a new invocation does not provide
another automatic repair allowance.

Hierarchical preparation and verification bound individual model requests.
Whole-source, plan-size and active-unit limits still apply; a plan must fit a
complete supported verification route. The
[capacity experiment](hierarchical-delivery-capacity.md) verifies deterministic
coordination and recovery with fake providers, not model judgment or unattended
reliability on arbitrary large tasks. The
[recovery acceptance matrix](delivery-autonomy-acceptance.md) distinguishes
automatic recovery from explicit operator intervention.

## Compatibility

Loading and resuming standalone task states from the released 0.3.0 remains
supported. Delivery plans were introduced after that release. Intermediate
unreleased delivery formats are not migrated; retain the matching Sikula
revision for an active development-version plan rather than editing progress
or verification evidence to make it load in another revision.

## Choose An Execution Mode

After refining a task, ask Sikula for an advisory workflow recommendation:

```bash
sikula delivery assess .sikula/tasks/my-task.refined.md
sikula delivery assess .sikula/tasks/my-task.refined.md --json
```

Assessment returns one of:

- `single_run` for one cohesive implementation-contract boundary;
- `delivery_plan` for multiple independently reviewable surfaces, platforms,
  components, risk boundaries, or dependency-ordered outcomes;
- `needs_clarification` when the available scope, acceptance, ownership, or
  validation evidence is insufficient.

A delivery-plan recommendation includes the proposed unit count. The
model-authored outline remains in the local audit rather than ordinary text or
JSON output; `delivery prepare` authors the reviewable unit metadata and task
Markdown after the operator chooses that workflow. The same decision flow
applies to every supported project stack and to mixed-platform monorepos.

`delivery assess` is read-only with respect to project source, task and
delivery state, worktrees, and Git. It does not start `sikula run` or
`delivery prepare`; the operator still chooses the workflow explicitly.
For `needs_clarification`, the suggested `task refine` command uses an
explicit first-available `.vN.md` output so it does not overwrite the assessed
task.
Prompts and raw provider output remain in the local
`.sikula/contract-reports/<task-stem>[-<path-hash>].delivery-assess.auto-llm.jsonl`
audit, with a path hash when same-named tasks would otherwise collide,
while text and JSON output contain only validated reason codes, deterministic
summaries, the proposed unit count, and project-relative artifact paths.
Suggested commands use paths relative to the invocation directory when it is
inside the project. They are omitted outside the project and when the current
platform cannot represent the path as a portable safe command token.

## Authoring Assistance

Ask Sikula to author reviewable delivery plan source artifacts from one
refined task file:

```bash
sikula delivery prepare .sikula/tasks/my-task.refined.md
sikula delivery prepare .sikula/tasks/my-task.refined.md --json
```

When `--output` is omitted, Sikula derives the delivery slug from the task
filename and writes:

- `.sikula/delivery/<slug>/plan.yaml`
- `.sikula/delivery/<slug>/units/<unit-slug>.md`

You can select a different tracked delivery-plan directory explicitly:

```bash
sikula delivery prepare .sikula/tasks/my-task.refined.md --output .sikula/delivery/<slug>
```

`delivery prepare` validates the task and output paths, calls the
`delivery_preparer` assistant through plain text generation with no provider
agent/tool mode, parses one strict structured draft, then deterministically
writes `plan.yaml` and `units/<unit>.md` source artifacts. It is an authoring step only: it does not
start implementation, create `TaskState`, run delivery units, mutate
`.sikula/state/delivery/<plan-id>/`, create worktrees, update branches, launch
nested Sikula commands, or record delivery progress.

Existing plan or unit artifacts are refused by default. `--force` may replace
ordinary existing artifacts inside the selected output directory, but symlinks,
path traversal, absolute output paths, path collisions, outside-project writes,
`.git`, `.sikula/state`, `.sikula/worktrees`, or `.sikula/contract-reports`
targets remain rejected.
Generated plan titles and unit title, stream, component, phase, kind, and
platform metadata must also be bounded, single-line, and free of absolute local
paths. Explicit HTTP routes such as `GET /api/v1/resource` and full `http://` or
`https://` URLs remain valid metadata. The parser and deterministic writer both
enforce this boundary before writing.

Generated unit task files should remain product and behavior descriptions with
acceptance criteria, reviewer focus, security/privacy notes, out-of-scope notes,
and verification expectations. They should not become file-by-file
implementation scripts.

For larger requests, the preparation assistant can choose a hierarchy of local
groups. Each group receives independent checks of its contracts and assigned
source requirements. Parents review their own work and checked child interfaces
without receiving every descendant contract. The resulting plan uses the same
readiness, execution, checkpoint, repair and final-gate commands as a flat plan.

A child interface that exceeds its size limit can be shortened through the group's
existing single correction round, together with other review findings. The corrected
proposal still needs independent approval; source requirements and interface promises
must be preserved. If it remains too long, preparation stops with
`delivery_prepare.hierarchy_interface_too_large`. Detailed feedback stays in the
private audit. This does not increase size limits or add retry rounds.

A single missing JSON quote escape in a generated unit contract can use that same
correction round when the rest of the proposal remains fully readable and valid.
The original response stays in the private audit. The corrected response must be
valid JSON and pass the existing authority and review checks; fixing only its
serialization cannot erase a review rejection. Other malformed responses still stop.

Repeating `delivery prepare` resumes saved hierarchical preparation when inputs
and configuration are unchanged. Completed responses and finite attempt budgets
are retained, including rejections and terminal stops. Changed inputs require a
new plan ID. Private preparation records live under
`.sikula/state/delivery-preparation/`, separately from execution progress.
The opt-in [preparation smoke](hierarchical-preparation-smoke.md) exercises this
path with a real provider; it does not execute the generated plan.

When the source task contains canonical direct-list `## Assets` as described in
[Writing Sikula Tasks](writing-tasks.md#task-assets), the authoring assistant
assigns every declared path to at least one relevant unit through the unit's
structured `asset_paths` list. A source asset may be assigned to multiple units.
Assignment values may retain the source declaration's spelling; Sikula resolves
them against canonical project paths for matching only.
The deterministic writer rejects unknown or duplicate assignments, unassigned
source assets, repeated canonical source paths, and generated unit Markdown
containing its own asset declarations. It copies each selected declaration and
its direct child metadata without rewriting their content, preserving
classification, target, source/license, hash, and other constraints. Unterminated fenced blocks or HTML
comments that could hide the appended section also block preparation. Other
task asset syntax retains the existing readiness behavior.
Amendment authoring uses the same `asset_paths` contract for replacement units
and renders selected-unit declarations before proposal fingerprinting. When the
selected unit is a prepared implementation contract, replacements retain its
`## Asset manifest` form and merge compatible child constraints retained in the
original `## Assets` declaration. Conflicting repeated constraints block the
amendment instead of selecting one declaration. This keeps apply and recovery
tied to the complete replacement task bytes.
The later `## Asset manifest` remains reserved for prepared implementation
contracts and is rejected as delivery-prepare source input.

Sikula derives writer-facing paths from the output directory and unit IDs. Path
fields from LLM output are rejected instead of trusted. Unit task contracts are
checked for readiness before source artifacts are finalized, and the generated
plan is validated after writing. If readiness, validation, or filesystem writing
fails, Sikula rolls back so half-valid source artifacts are not left behind. Raw
prompts and raw provider output are written to local
`.sikula/contract-reports/<task-stem>.delivery-prepare.auto-llm.jsonl` audit
records; ordinary text and JSON output expose only project-relative,
allowlisted metadata such as written paths, plan validation status, and unit
readiness status.

The assistant output accepted by `delivery prepare` contains exactly one
schema-matching top-level JSON object. The object may be raw, fenced, or
surrounded by incidental model prose; malformed, nested, and multiple response
objects are rejected. Top-level fields are `plan_id`,
`title`, `planning_mode`, `warnings`, `constraints`, `obligations`, `source_accounting`,
`checkpoints`, and `units`; unknown fields are rejected.
`planning_mode`, when present, must be `fixed_window`. `units` must be a
non-empty list of objects with `id`, `title`, `depends_on`, `task_markdown`,
and optional `stream`, `component`, `phase`, `kind`, `platform`, and
`scope_paths`. The authoring-only `asset_paths` list assigns canonical source
assets for deterministic rendering into the unit task; it is not copied into
`plan.yaml`. Units may also include optional sizing metadata:

- `estimated_size`: `small`, `medium`, or `large`
- `risk_tags`: supported tags are `api_surface`, `audit_artifacts`,
  `auth_permissions`, `automation_behavior`, `build_pipeline`, `cli_surface`,
  `configuration`, `data_persistence`, `docs_coverage`,
  `execution_boundary`, `external_execution_boundary`,
  `external_integration`, `migration`, `privacy`, `public_output_contract`,
  `release`, `security_boundary`, `structured_output_contract`,
  `test_hardening`, `ui_surface`, and `validation`
- `budget`: positive integer fields such as `max_planner_steps`,
  `max_elapsed_minutes`, `max_review_cycles`, `max_security_cycles`,
  `max_changed_files`, `max_changed_modules`, and `max_generated_test_files`

`max_planner_steps` defaults to `1`. Delivery authoring writes that default
explicitly. `2` is allowed only for a tightly coupled unit that cannot remain
compile-safe as separate units. Values of `3` or greater are invalid and signal
that the unit must be split. The other budget fields remain advisory until an
execution gate is defined for them.

Automatically authored non-empty `scope_paths` must
name an existing repository entry or a new direct child of an existing
directory. They are execution-boundary metadata and may use repository paths
explicitly required by the source task or established by trusted project
context; the source task does not otherwise need to describe repository layout.
At this stage they normally represent coarse ownership bounds, not a prediction
of every concrete file the unit will change. Authoring must not derive paths
from package, namespace, module, or import names. An unresolved generated path
blocks artifact publication with the affected unit field; Sikula does not guess
a replacement or broaden the explicit boundary to the repository default.
Concrete file selection belongs to later repository-aware analysis within this
upper bound. This prepare-time check does not change validation or runtime
semantics for manually authored and existing plans.

`constraints` is required in fresh authoring output and may be empty only when
the source task contains no hard delivery constraints. Each constraint contains
`id`, `kind`, a bounded single-line paraphrased `summary`, exact generated
`unit_ids`, and `disposition`. Supported kinds are
`repository_ownership`, `authoritative_read_only_dependency`,
`stop_and_follow_up`, `security_boundary`, and `prohibited_fallback`.
Sikula deterministically rejects substantive summary text copied from a source-task
line both during authoring and whenever the published plan is checked. Authoring
gets one bounded retry with explicit paraphrasing feedback for this specific
failure; rejected summaries remain local audit evidence and are omitted from public
invalid-plan projections. Dispositions are
`preserved`, `needs_review`, and `conflict`; the writer blocks
the latter two before creating delivery artifacts. It never publishes raw task
excerpts, prompts, provider output, absolute paths, or unresolved constraints.
`preserved` does not resolve a `stop_and_follow_up` constraint: that kind records
that an external decision or required input must exist before implementation can
start. Delivery prepare therefore reports each affected unit as blocked, includes
the bounded constraint ID and summary in text and JSON diagnostics, and writes no
plan artifacts. Resolve the prerequisite in the authoritative task input and run
prepare again; constraint repair is not allowed to erase the stop.
Authoring uses this kind only for prerequisites known to be unavailable before
execution. Conditional ownership, security, or fallback rules use their respective
constraint kinds; blockers discovered during a child run use
`external_dependency_gap`.
Unless the parsed draft already identifies a prerequisite stop, Sikula makes a separate command-free
read-only verification call with the authoritative source task and every candidate
unit. The verifier must independently confirm that the constraint list is complete,
echo every constraint identity and unit assignment exactly, and mark every disposition
preserved. An empty authored list is accepted only when that verification confirms the
source has no omitted hard rule. An incomplete result must identify every detected
omitted constraint or missing unit assignment with bounded metadata. Sikula gives those
metadata-only gaps to one constraints-only repair call and independently verifies the repaired list.
The constraint repair call cannot change units, dependencies, task Markdown, scope, asset
assignments, sizing, risk tags, or budgets, cannot remove or rewrite existing constraints,
and cannot add anything outside the verifier gaps. A malformed repair, a second incomplete result,
unresolved uncertainty, or conflict after supported bounded correction blocks before the writer creates files and reports the remaining
bounded gaps. Every authoring, verification, and repair invocation remains in the local
preparation audit with its actual round index and Sikula runtime version.

Constraint and obligation repairs are checked by ID rather than list position.
Existing items keep their protected fields; new items must correspond exactly to
reported omissions. Sikula restores the original item order and places additions
in gap order before independent verification. Reordering does not grant permission
to change ownership, source references, or unresolved dispositions.
If authoring, verification or repair fails, text and JSON errors include its phase
and an allowlisted error code alongside the overall `delivery_prepare.authoring_invalid`
or `delivery_prepare.authoring_failed` error. Unknown codes use
`delivery_prepare.output_invalid`. Consult the local audit for exact exception
details and affected identifiers; raw model output is never included in diagnostics.

Verification receives explicit closed schemas for omitted and incompletely assigned
constraint/obligation gaps. Extra fields such as `detail` are rejected. A malformed
JSON/envelope or unsupported-field result can receive one protocol correction using
the same inputs, including during post-repair verification. Initial authoring uses
its existing two-attempt budget for these errors. The correction must still pass all
identity, provenance and ownership checks; it does not add a semantic repair round.
Known prerequisite stops, authority mismatches and provider/read-only failures do
not receive this retry. Both verifier calls are retained in the audit with the same
`round_index` and distinct `protocol_attempt` values. A second invalid response
blocks preparation and reports the failing phase and code.

Fresh authoring also requires `obligations`. Sikula deterministically splits
the complete source task at Markdown headings and top-level list items and gives
the author stable source-fragment IDs. Each obligation describes one observable
outcome, references the exact fragments that establish it, and names every
generated unit that owns it. The independent verifier reports specific omitted
obligations and missing owners; one obligation-only repair may apply only those
gaps before a second verification. Unknown fragments, unknown or superseded
owners, duplicate IDs, unresolved dispositions, and a second incomplete result
block publication. `plan.yaml` stores obligation identities, bounded summaries,
provenance references, and owners, not source excerpts. Hand-authored plans may
omit the obligations list.

Fresh authoring also requires `source_accounting`: exactly one record per source
fragment, with `source_fragment_id`, a `mapped`, `context_only`, or `unresolved`
disposition, `obligation_ids`, `constraint_ids`, and a private bounded `rationale`.
Checkpoint plans also attribute relevance with `checkpoint_ids`, as described under
[intermediate integration checkpoints](#intermediate-integration-checkpoints).
Mappings must agree with obligation provenance in both directions. Context-only
records explain why a heading or other context introduces no requirement; the
independent verifier can reject that decision. Unknown, duplicate, missing, or
unresolved records cannot publish. The plan retains only the mapping and
`rationale_sha256`; rationale text remains in the private preparation audit.
Every plan with non-empty `obligations` must include exhaustive `source_accounting`,
including hand-authored and edited plans. Omitting it reports
`source_accounting.required` and blocks checking, verification, and finalization.
Current plans without obligations remain valid without
source accounting; they do not acquire fabricated coverage. Accounting changes alter the plan
fingerprint and invalidate incompatible final-gate evidence.

For a concrete unit-contract gap, an unresolved interpretation, or a disputed
source classification, preparation can make one bounded draft correction and
verify it independently. It may change only affected task Markdown and the
reported accounting/requirement gaps; unit identities, dependencies, scope,
assets, budgets, and unrelated contracts remain fixed. The verifier can request
up to eight project-relative context files, read once within `allowed_read_paths`
(maximum 16 KB per file, 64 KB total). Private runtime paths, environment files,
links, binary files, and oversized files are unavailable to this reader. The
retrieved evidence and correction decisions remain in the private audit and are
also supplied to the second independent verification. This is preparation only;
it does not execute repair units or automatically apply amendments.

Known `stop_and_follow_up` constraints stop before another provider call, even
when unrelated bookkeeping is incomplete. A prerequisite discovered by the
verifier likewise preempts repair; one discovered during correction blocks immediately
without another verification call. No correction may invent a replacement for an
unavailable dependency, erase a terminal stop, or broaden authority. Existing
`external_dependency_gap`, reset, and amendment-follow-up boundaries are unchanged.
An unresolved decision after the bounded correction remains blocked; provider,
protocol, and context capability failures do not imply a new product requirement.
Unresolved source or contract gaps report `delivery_prepare.authority_unresolved`;
required evidence unavailable within the read capability reports
`delivery_prepare.context_unavailable` (or `delivery_amend.context_unavailable`
during amendment preparation). Any failed required read stops before correction or
another verifier call; provider approval cannot waive missing evidence. Retry
preparation after the required evidence becomes accessible. Private audit retains
the failed retrieval details.

The metadata-only constraint repair does not rewrite unit tasks. Separately, the same independent
verification pass checks that each unit task is self-contained for source-defined
identifiers and values that must be used verbatim. If localization keys, enum values,
API field names, fixed copy, or similar exact source lines are missing, deterministic
code appends only the verifier-identified complete source lines to the affected unit's
Markdown and verifies the result again. No other unit field changes. A persistent gap
blocks publication and identifies the unit and missing-value count without projecting
the source values through ordinary CLI output.

For successful authoring, deterministic code adds `source_task.path` and
`source_task.sha256` to `plan.yaml` from the actual task input. `delivery check`
recomputes the UTF-8 task hash and rejects stale fingerprints. Source paths in
environment files, VCS metadata, or Sikula runtime/report roots are invalid;
verification also applies configured state/report roots and platform environment
files before assembly or reviewer invocation. Published
constraint entries must use `preserved`, reference known non-superseded units,
and remain bounded. The fields are additive: existing plans without
`source_task` or `constraints` stay valid, while any plan that declares
constraints must also carry a valid source-task fingerprint.

Writer-facing path fields such as `task_path`, `path`, `unit_path`,
`output_path`, `plan_path`, `units_dir`, and `output_dir` are rejected because
paths are derived deterministically. IDs must be path-safe and unique.
Dependencies must reference known units, contain no duplicates or
self-dependencies, and be acyclic. Scope paths must be project-relative, stay
inside the project, and must not contain parent-directory (`..`) traversal.
Unit Markdown must include non-empty Goal, Current behavior,
Desired behavior, Acceptance criteria, Security/privacy, Reviewer focus, Out of
scope, and Verification sections; Verification must include explicit validation
commands as backticked Markdown list items, shell code fences, or `$`-prompted
lines. Command-like examples outside recognized validation sections are not
validation requirements. Legacy `Test`, `Tests`, and `Test plan` sections require
a shell fence or `$` prompt to distinguish commands from test identifiers.
`## Assets`, `## Asset manifest`, and `sikula:generated-*` markers are
rejected in assistant-authored unit Markdown; source task assets are assigned
with `asset_paths` and rendered by the writer.

Delivery authoring should prefer smaller units with one primary production
surface each. Units should avoid combining unrelated risk surfaces. When
relevant, split surfaces such as UI/API/CLI behavior, data model or persistence
changes, structured-output parsing or schema validation, automation or
prompt-driven behavior, external provider/tool execution boundaries,
privacy/public output, audit/log artifact persistence, and docs/test-only
hardening. External provider, tool, or integration boundary changes should
usually become their own hardening unit.
Parsing or structured-output validation should usually be separate from
execution or integration behavior, and entry-point preflight/flag/route/request
or path validation should usually be separate from generation or downstream
execution behavior. Docs and coverage can be a final hardening unit unless they
are essential to validate a specific unit.

Sizing metadata is explicit guidance for authoring, `check`, and `status`.
`max_planner_steps` is also enforced before delivery child implementation; the
remaining sizing fields are advisory. No sizing metadata weakens final
review/security gates or makes unsafe units pass. Current plan validation warns
when one unit combines
several high-risk tags, for example external execution boundaries, structured
output contracts, and CLI surface, so operators can split the plan before
running that unit.

## Amend And Split A Unit

An in-progress plan can replace one eligible pending or failed unit with smaller
units without regenerating the whole plan:

```bash
sikula delivery amend prepare .sikula/delivery/<slug>/plan.yaml \
  --split-unit <unit-id>
sikula delivery amend apply .sikula/delivery/<slug>/plan.yaml \
  --proposal <proposal-id> --dry-run
sikula delivery amend apply .sikula/delivery/<slug>/plan.yaml \
  --proposal <proposal-id>
```

`amend prepare` is the only model-assisted phase. It uses the existing
`delivery_preparer` configuration and accepts the same scoped model, provider,
and timeout overrides as `delivery prepare`. Incidental prose around one
schema-matching top-level JSON object is tolerated, while malformed, nested,
or multiple response objects are rejected. The assistant returns only new
replacement units; deterministic code derives task paths, makes replacement
roots inherit the target's upstream dependencies, identifies replacement
leaves, and determines which direct downstream units need rewiring.
Replacement unit component metadata is constrained by the source plan: when the
plan has no top-level components, replacements must omit component; when
components exist, replacements may omit it or use only an exact declared
component ID. Omitted values keep the existing target-inheritance behavior, and
unknown IDs still fail deterministic validation with units.component_unknown.

Prepare stores a normalized, content-addressed proposal under
`.sikula/contract-reports/delivery-amendments/<plan-id>/`. The proposal includes
the project-relative source plan path, exact replacement definitions and task
Markdown, plus fingerprints of the source plan, selected target task contract,
sanitized parent progress, the exact delivery assembly base and head, and, for
an eligible failed child, bounded evidence correlated to that child and unit.
The child evidence may include the stable failure code and recovery action,
inherited-constraint and declared/effective-scope metadata, changed and violating
project-relative paths with counts, bounded review/security dispositions and
summaries, and dependency-handoff identities. It never includes raw child state,
task bodies, prompts, provider output, diffs, source contents, validation logs, or
absolute paths. Raw prompts and provider output stay in the separate local
authoring audit. Sikula
captures those fingerprints before invoking the assistant and discards the
draft if the plan, target task, parent progress, child evidence, or assembly
input changes before proposal storage. Prepare rechecks the source fingerprints
and deterministic replacement paths before and after publication; if either
changes during publication, Sikula removes the new proposal and reports
preparation as blocked. Pre-existing files or symlinks block
publication. Replacement task Markdown must also pass the normal
contract-readiness and configured validation-coverage gate, and the resulting
amended plan must pass deterministic plan validation.
When the target is constrained, amendment preparation replaces its reference in
each applicable constraint with every replacement unit ID before validation.
The original ordering is preserved, duplicates are removed, and the superseded
target is not left as a constraint owner; each replacement child therefore
receives the inherited constraint context. Applicable constraints are passed from
the validated plan on pending, budget-split, and failed-child amendment paths rather
than being inferred only from optional failure evidence. A separate read-only verifier
must confirm that all replacements preserve every applicable constraint before
deterministic proposal publication.
For source-bound obligations, the amendment author supplies `obligation_assignments`
mapping every applicable obligation ID to a non-empty subset of replacement IDs.
Independent verification checks that those contracts collectively preserve the
target unit's entire contribution. Other owners retain their unchanged contributions;
replacements of a sole owner must cover the whole outcome. Apply preserves other owners, obligation identity, summary, and source
provenance. The mapping is fingerprinted in the proposal and validated again on
load/apply; unknown or missing owners cannot publish. A proposal without explicit
assignments for its applicable obligations is rejected rather than assigning every
replacement automatically.
Hard constraints still apply to every affected replacement. Uncertain, omitted,
or conflicting outcomes block the proposal.
Proposal publication uses a same-directory temporary file and atomic
no-overwrite publish, so the content-addressed proposal is complete or absent.
Directory fsync is best effort, matching Sikula's other state writers.
Plans under `.git`, `.sikula/state`, `.sikula/worktrees`, configured task state,
or configured contract-report directories cannot be amended. A selected target
task resolving into any of those private trees is rejected before its contents
are read or sent to the authoring model. The authoring boundary validates the
task location before and after reading and requires its bytes to match the
captured snapshot before constructing the model request. Prepare does not modify
the tracked plan, unit files, progress, events, child task state, worktrees,
branches, or Git refs. Completed prerequisite commits are checked against the
plan's assembled `final_branch`, not the operator's current `HEAD`, so prepare
does not require a helper branch containing earlier unit commits.

A scope-stopped child can produce an ordinary corrected in-repository split
proposal. If the bounded evidence instead establishes an externally owned
dependency, preparation returns non-zero with
`delivery_amend.external_dependency_follow_up_required`, recommends
`external_dependency_follow_up`, and writes no proposal. An authoritative
`external_dependency_gap` child stop takes this path deterministically without
calling the authoring model; an amendment author can reach the same no-proposal
outcome while evaluating a scope stop. This recovery never broadens the current
repository's delivery plan to pretend that externally owned work can be
implemented locally.

`amend apply --dry-run` loads the exact stored proposal and performs the complete
deterministic preflight in memory. It invokes no LLM and writes no proposal,
audit, plan, unit, progress, event, child-state, worktree, branch, or Git-ref
artifact. Mutating apply repeats the same checks under the delivery mutation
lock and rejects stale plan, target task, or progress fingerprints instead of
regenerating the proposal. Preflight reruns replacement contract readiness
against the current effective project configuration. Mutating apply publishes
replacement tasks with atomic no-overwrite semantics, rechecks source
fingerprints, and replaces the plan using the same temporary-file plus
`os.replace` pattern as Sikula's other state writers. It rechecks target task,
progress, and every published replacement fingerprint before success. If plan
rollback cannot be confirmed, replacement task files are retained so the
published plan does not reference missing contracts. Failure to create or open
the delivery progress lock also returns a structured blocked result. External
checkout mutation during mutating apply is unsupported; the delivery lock
serializes cooperating Sikula operations.

Successful apply creates one bounded artifact commit directly on
`final_branch`. The commit is based on the validated assembled delivery head and
changes only the paths needed to publish the updated plan and a complete,
byte-verified snapshot of every contract referenced by that plan. Content is
stored through clean conversion defined by the assembly parent's
`.gitattributes`, not the operator checkout. The proposal records the canonical
source-plan blob ID used by interrupted recovery, and existing tracked file
modes are preserved. Named Git `filter` attributes are rejected before prepare,
preview, or apply can execute an external filter command; built-in `text` and
`eol` conversion remains supported. Git plumbing uses a temporary index and a
compare-and-swap direct-ref update, so the
operator's checkout, `HEAD`, and index are not changed. Parent progress records
the resulting assembled commit before replacement work can start, and the
`plan.amended` event records the branch and commit. A failed transaction restores
progress, tracked artifacts, and newly appended events; it restores the ref only
while the compare-and-swap guard proves that no competing update would be
overwritten. Repeating apply for the same proposal is idempotent: Sikula verifies
the exact local file bytes and proposal-specific artifact commit, completes a
missing artifact integration, or repairs a missing assembly checkpoint or
success event without creating a duplicate commit. Missing progress can be
reconstructed only for an interruption immediately after the matching durable
`plan.amend_started` event; any later delivery event makes recovery fail closed.
Repeated contract references are resolved to canonical project-relative Git
paths and coalesced.
Dry-run performs the same
preflight but creates no Git objects or refs.

Completed units are immutable. Running units must first be resumed or
reconciled. A failed unit may be superseded while its original progress,
failure metadata, and child task link remain inspectable. The tracked plan keeps
the original target entry and task file, adds `superseded_by` to that entry, and
adds `supersedes` to each replacement. Pending direct dependents are rewired from
the target to all replacement leaves. Replacement roots retain all active target
prerequisites; persisted or imported amendment metadata that weakens that
ordering is invalid. Missing references, cycles, path collisions, non-pending
downstream state, completed prerequisite commits absent from the delivery
assembly, and any
completed-unit change fail closed.

Optional `amend_reason` and `budget_exceeded.name` metadata use stable codes,
not free-form model output, because they are projected into status and audit
events.

After apply, `delivery status` projects the retained target as `superseded` while
preserving its historical progress metadata. Superseded units are not eligible
for `run-next`, do not keep the effective plan failed or pending, and are ignored
when determining whether the active graph is ready for `finalize`. Successful
apply records `plan.amend_started`, `unit.split_recommended`,
`unit.superseded`, `unit.replacement_added`, and `plan.amended` events. Failed
mutating attempts record `plan.amend_failed` when the plan and proposal identity
can be established. Failure to append that terminal event is surfaced alongside
the original amendment failure. Interruptions roll back artifact changes, append
`plan.amend_failed`, and then propagate to the caller. Existing progress and
earlier events are never rewritten. Blocked results use a blocked message, and
outside-project input paths are redacted from human and JSON diagnostics.

Planner-step budget stops use this amendment flow for recovery. By default the
operator prepares and applies the split proposal after inspecting the stopped
child task and parent status. `delivery run-next --prepare-budget-split` is an
explicit opt-in that verifies an unambiguous parent/child budget stop and invokes
the same proposal preparation flow. It does not apply the proposal.

## After Preparing

After `delivery prepare`, check the tracked plan and preview execution before
running the first unit:

```bash
sikula delivery check .sikula/delivery/<slug>/plan.yaml
sikula delivery run .sikula/delivery/<slug>/plan.yaml --dry-run
sikula delivery run .sikula/delivery/<slug>/plan.yaml
sikula delivery run-next .sikula/delivery/<slug>/plan.yaml --dry-run
sikula delivery run-next .sikula/delivery/<slug>/plan.yaml
```

The tracked source artifacts live under `.sikula/delivery/<slug>/`. Runtime
parent progress, created only by execution commands such as `run` and
`run-next`, lives under `.sikula/state/delivery/<plan-id>/`.

## Prepare JSON Output

`sikula delivery prepare --json` returns one allowlisted object, not raw state:

```text
{
  status: str,
  ready: bool,
  prepared: bool,
  force: bool,
  overwrite_allowed: bool,
  selected_plan_id: str | null,
  unit_ids: list[str],
  paths: {
    task_file: str | null,
    output_dir: str | null,
    plan_file: str | null,
    units_dir: str | null
  },
  unit_task_paths: object[str, str],
  written_artifacts: list[{kind: str, path: str}],
  existing_artifacts: list[{kind: str, path: str}],
  plan_validation: {
    status: str,
    valid: bool | null,
    errors: list[issue],
    warnings: list[issue]
  },
  unit_readiness: {
    status: str,
    units: list[{
      unit_id: str,
      path: str,
      readiness_score: int,
      status: str,
      ready_for_autonomous_delivery: bool,
      blocking_gap_count: int,
      warning_gap_count: int,
      blocking_gap_ids: list[str]
    }]
  },
  authoring: {
    drafted: bool,
    unit_count: int,
    planning_mode: str | null,
    audit_path: str | null
  },
  errors: list[{severity: str, code: str, message: str, path: str | null}],
  warnings: list[{severity: str, code: str, message: str, path: str | null}],
  message: str
}
```

## Intermediate integration checkpoints

`delivery prepare` asks the LLM to choose useful intermediate boundaries from the
source requirements, dependencies, repository context and integration risks. The
operator does not need to place checkpoints or edit YAML. Small cohesive plans
can remain root-only. Checkpoint plans use schema version 3 and include declarations
such as:

```yaml
checkpoints:
  - id: storage-integration
    unit_ids: [read-api, write-api]
    obligation_ids: [consistent-read-after-write]
```

This group must include every prerequisite of `read-api` and `write-api`, and all
contributors required for its declared outcome. Other units consume the group via
ordinary `depends_on` edges. The coordinator rejects unknown references, future
contributors and cycles introduced by barriers. Malformed LLM declarations receive
one audited correction before publication; hard prerequisite stops take precedence.

Checkpoints can be nested with `parent_id`. Each parent's `unit_ids` and
`obligation_ids` cover its subtree, while `depends_on` still orders unit
execution. Children pass before the parent releases downstream consumers.
Each level reviews its own integration requirements and immediate child evidence
within a local packet bound and retains its own repair budget across resume.

Preparation also attributes source authority to checkpoints and independently
checks that attribution against the complete source and all unit contracts.
Each source-accounting record can carry `checkpoint_ids`: null or omission means
global authority, a list names the checkpoints that need it, and `[]` reserves it
for the final gate. Attribution covers contextual requirements and prohibitions as
well as explicit outcomes. A checkpoint still needs source governing its contribution
when the whole outcome depends on later work.

After successful independent verification, the writer records `checkpoint_authority`
input fingerprints. These enable packets containing the relevant **exact** source
fragments, enclosing context, shared constraints and local component/accounting data
for both semantic and security review. Editing a source, covered contract or node scope
invalidates its attribution; missing or mismatched fingerprints use full authority
within existing limits. Attribution declarations alone cannot omit source. These
fingerprints belong to the immutable prepared plan and should not be rewritten by
hand. Amendments and repairs do not issue replacement attribution approvals.
Private preparation audit retains the independent decisions and rationales.

Preparation can also propose `final_gate: false` on source-accounting records that
are fully discharged by exactly one checkpoint. The default is true: shared rules,
cross-group requirements and final-only authority stay in the final review. A checkpoint
can supply a bounded `integration_context` describing its interface and integration
responsibilities. The independent verifier separately checks these descriptions and
all exclusions against the complete source and contracts before the writer can issue
`final_gate_authority`. Manual declarations alone cannot enable omission.

With that unchanged approval, the final gate receives exact retained source and
accounting, direct work and compact child evidence references with checked interfaces.
Child internal requirements, contracts and historical reviews do not accumulate in
its prompt. Missing or changed approval uses full authority within the packet limit.
Nested checkpoints apply the same local review boundary at each level;
whole-plan limits still apply. An oversized packet is rejected before provider
work, never truncated.

`delivery run` checks a completed group before downstream execution. An eligible
semantic gap triggers the existing bounded repair flow, followed by another
checkpoint review. The repair depends only on the completed group and becomes a
prerequisite of its downstream consumers, so their worktrees and handoff context
contain the repair. `run-next` cannot bypass a pending checkpoint; use `delivery run`
to verify/recover it. Dry-run checks the same deterministic evidence prerequisites
without provider calls or state writes. Missing handoffs, edited executed contracts,
external dependencies, security and read-only violations remain blockers.

`delivery status --json` and `delivery run --json` add bounded `checkpoints` entries.
`accepted_handoff` means the historical group result remains usable. It does not
approve later commits: the final gate still checks all source outcomes and the exact
final candidate. Normal downstream commits do not replay an accepted checkpoint;
changed source, covered inputs/contracts or applicable policy invalidate it.
If consumers already started, invalidated handoffs stop for reconciliation rather
than silently adopting changed completed work. `delivery.verification.final_checks`
run at the root only; ordinary configured validation also runs at checkpoints.

Status distinguishes historical admission from evidence for the current assembled
candidate. Both `delivery status` and the `delivery run` text summary show these
checkpoint statuses, including successful checkpoints, for example
`Checkpoint storage: accepted_handoff (candidate evidence: verification_required)`.
JSON exposes the same distinction through `status` and `candidate_evidence`:

- `exact`: the Git tree is unchanged and the historical evidence still matches
  the current authority and effective policy;
- `reverified`: a fresh final-gate assessment or targeted checkpoint review supplies
  accepted typed evidence for the changed candidate; final integration may still be pending;
- `verification_required`: code changed and no current accepted assessment
  establishes the earlier outcomes, or a current root assessment rejected them;
- `unavailable`: authority or required evidence is invalid, or a terminal boundary
  prevents acceptance;
- `not_checked`: effective policy has not been supplied to the status projection.

Changed files outside a unit's declared scope are not automatically independent:
shared dependencies can affect earlier behavior. For supported groups, the final
gate combines direct work with checkpoint results and explicitly assesses their
applicability to the current code. It uses a bounded change packet and inspects
relevant code, including shared dependencies. This replaces the repeated full
semantic review when the composed prompt is smaller. With independently checked
final responsibility, uncertain applicability first reviews the affected checkpoint
on the final candidate, then reassesses integration. This includes required security
review and configured validation. A confirmed semantic gap wholly owned by one
independently attributed leaf checkpoint can feed its existing bounded repair
directly, without full ancestor review merely to recreate that finding. This also
applies when security requested the checkpoint review. A complete compact semantic
review can also send a gap in a parent's retained integration requirement directly
to that parent's bounded repair, including at the final gate. Every immediate child
must have applicable evidence; uncertain children first need verification. The repair
uses exact retained requirements, direct contracts and child interfaces, without
expanding all descendant contracts or dependencies into its prompt. Unsupported
findings and repeated uncertainty select full review; external-dependency and security
boundaries remain stops. Full-review findings also feed bounded repair.
Historical admission records and already completed units remain unchanged.

Each composed review supports up to eight immediate child checkpoints and 32 direct
units, within fixed context and change budgets. Other shapes use full review when its rendered packet fits;
otherwise verification reports `delivery_verification.hierarchy_required`. Required security review
and final validation still cover the current candidate. With separately approved
final responsibility and accepted child security evidence, the security reviewer
makes its own compact applicability assessment. It can request targeted checkpoint
review too; remaining uncertainty uses full security review only within its packet
limit. Without a supported bounded route, verification stops without approval. Confirmed security
rejection remains a stop. Semantic approval cannot replace security.
A later repair owner outside a checkpoint makes its obligation direct again and
invalidates compact final attribution.
For unchanged candidate/policy, each reviewer gets one initial composition exchange,
one parent reassessment after targeted checks, and at most one fitting full fallback. Each requested
checkpoint is reviewed at most once, with both required roles. Every exchange allows
at most two calls for format correction; reservations survive interruption.
Resume reuses accepted decisions, child evidence and fallback results. A consumed
exchange without a result uses the remaining fitting fallback, or stops with
`delivery_verification.hierarchy_required` if full review is too large; an interrupted fallback with
no accepted result stops with `delivery_verification.reverification_budget_exhausted`.
Further automatic calls require investigation or follow-up work, not a budget reset.
All referenced evidence remains private and must be intact, including original
checkpoint evidence. Candidate reviews never overwrite historical admission or
rerun completed units, and they do not replenish repair budgets.

When verification reports `delivery_verification.candidate_repair_required`,
`delivery run` resolves its private evidence to the affected checkpoint and prepares
one repair using that checkpoint's existing allowance. `--dry-run` performs the same
evidence and repair preflight without authoring. Rerunning verification on the same
candidate returns the pending recovery instead of spending another review attempt.
Missing or changed handoff evidence blocks recovery before providers are called.
Preparer-only overrides can be corrected before the first authoring reservation;
authoring thereafter retains its captured effective policy and remaining attempts.

The repair preserves completed units and their original dependencies, and appends
new work to the affected verification branch. Only its exact published plan and
preserved execution evidence allow reconciliation of already completed consumers.
New dependent work remains behind the checkpoint barrier. After execution, the
repaired checkpoint and affected ancestors must be verified again, followed by the
mandatory final gate. Earlier checkpoint artifacts remain available for audit;
the original pass cannot approve the repaired scope. Local repair exhaustion still
requires follow-up work or operator action; this path does not reset budgets.

Successful final verification of a plan with checkpoints retains exact typed
results in private content-addressed evidence. Compact final evidence stores direct
results and immediate child evidence references; deterministic checks resolve exact
coverage without copying inherited outcome lists into the artifact or prompt. Dry-run, resume and finalization validate
the accepted artifact; missing or damaged evidence cannot be reconstructed from
success counts or audit logs. Original checkpoint evidence remains required.
Only bounded status metadata is projected publicly. Neither artifact contents
nor past review history accumulate in provider prompts.

Recursive evidence checks share parsed artifacts only within the current read
operation. File contents are rechecked before completion, and a new operation
reloads them. Aggregate limits bound file reads, parsing, retained cache and
coverage traversal. Exact hierarchical coverage is checked through direct results
and child references, without repeatedly materializing all descendant outcomes.
Execution bindings, obligation identities and shared constraint coverage remain
validated; counts alone cannot establish approval. Plan-size limits are unchanged.
`delivery_verification.evidence_budget_exhausted` reports a
technical resource stop: investigate the evidence graph and supported limits
before continuing. It does not request a semantic repair, reset provider budgets
or override an existing security/read-only stop.

Each checkpoint and the root allow one repair unit and two durable authoring
attempts. N checkpoints therefore allow at most N+1 automatic repair units, bounded
further by `--max-units` / `--max-elapsed-minutes` per invocation. Resume, new
candidates and `--reset-failed` cannot reset budgets; changing node identities after
verification starts is rejected. Interrupted preparation/publication resumes its
existing repair. A schema-3 coordinator repair cannot be split by amendment to
expand its fixed node budget; further decomposition requires a follow-up plan.
If crossing checkpoint groups would require changing an earlier published repair's
dependencies, `delivery_repair.repair_lineage_bound` stops before authoring or
consuming another attempt. Resolving that topology requires a follow-up plan.
Plans without checkpoints retain their prior one-repair behavior.

Nested composition and selective candidate review use bounded per-node contexts.
Git change metadata is inspected incrementally before a large public-text delta
can select fresh child review. Both complete path sequences must agree; configured
private paths, binary content and submodule pointers remain outside that refresh
route even when they occur after many ordinary changes. Inspection has finite
memory, work and time budgets. A failed or interrupted scan does not authorize
review from a partial file list, and scan history never grows the parent prompt.
Independently checked local authority can support verification without a fitting
expanded fallback. Leaves still require a bounded full scoped review. Known
unsupported candidate representations block before review if full review cannot fit;
missing evidence and terminal stops cannot be bypassed. Whole-source, plan-file and
256-active-unit guards remain. Broader corrective decomposition, adaptive regrouping
and lifting these global capacity guards remain subsequent work.


## Current MVP Commands

Validate a plan file:

```bash
sikula delivery check .sikula/delivery/<slug>/plan.yaml
sikula delivery check .sikula/delivery/<slug>/plan.yaml --json
```

Show parent progress for a plan:

```bash
sikula delivery status .sikula/delivery/<slug>/plan.yaml
sikula delivery status .sikula/delivery/<slug>/plan.yaml --json
```

`delivery status` evaluates the execution state and marks running and failed units with their actionable next steps. In JSON output, each unit includes `run_next_available` (boolean), `run_next_action` (`"resume_or_reconcile"`, `"retry_failed"`, or omitted), and `run_next_blocked_reason` (a stable blocker code or omitted).
It also reports a numeric `llm_usage` aggregate for the plan and for each unit.
These aggregates are loaded best-effort from linked child task state and include
invocation attempts, outcomes, measured provider time, character counts, and
explicit provider-reported token counts when available. Missing or legacy child
state contributes zero attempts and unknown token usage; status never estimates
tokens or cost and never copies prompts or provider output into the delivery
projection. When valid project configuration is discovered or supplied with
`--config`, status honors `tasks.state_dir`; without usable implicit
configuration it retains the `.sikula/state` default.
For example, running units with linked child task IDs are marked as recoverable (`resume` or `reconcile` action) by `delivery run-next`, which will resume a non-terminal child or reconcile a terminal child after metadata validation. A running unit without a child task ID is a fail-safe condition marked as `block`: `run-next` blocks and does not select pending work. Failed units with linked child task IDs are marked as retryable (`retry` action) with `delivery run-next --reset-failed`. Failed units without linked child task IDs are not retryable through `run-next`.
Budget-stopped units are the exception: they are marked with
`run_next_blocked_reason: unit_budget_exceeded` and require an amend/split even
when their child task remains linked and inspectable. Both dry-run and mutating
`run-next` report `delivery.unit_budget_exceeded`; passing `--reset-failed` does
not change that recovery action.
Four other terminal delivery stops also remain inspectable but are never
retryable through `run-next`:

- `unit_scope_violation` / `delivery.unit_scope_violation`: inspect the preserved
  child worktree and prepare a scoped amendment.
- `scope_amendment_required` / `delivery.scope_amendment_required`: prepare and
  inspect an amended unit proposal.
- `external_dependency_gap` / `delivery.external_dependency_gap`: create an
  explicit external follow-up; no local retry or amendment proposal is implied.
- `implementer_disposition_invalid` /
  `delivery.implementer_disposition_invalid`: inspect the preserved partial
  work and invalid structured-output audit, then replace the failed child; an
  unchanged retry cannot adopt the partial writes.

For these stops, `failure_code` and `run_next_blocked_reason` use the exact
unprefixed value, `run_next_available` is false, and `run_next_action` is omitted.
Text and JSON commands return non-zero with the matching public `delivery.*`
error. Ordinary, dry-run, and `--reset-failed` preflight do not resume the child,
start agents, append events, or mutate parent progress.
Direct `sikula run --task-id <child-task-id>` summaries and `sikula status`
next-action projections use the same recovery mapping, so they do not advertise
an impossible `--reset-failed` command for these terminal children.

Preview the next eligible unit without changing delivery progress:

```bash
sikula delivery run-next .sikula/delivery/<slug>/plan.yaml --dry-run
sikula delivery run-next .sikula/delivery/<slug>/plan.yaml --dry-run --json
```

The dry run mirrors execution preflight, including effective unit write-scope
resolution, dependency result-commit checks, and referenced handoff integrity checks,
but does not acquire the progress lock,
write parent progress, create child task state, or start agents.

Run the next eligible unit:

```bash
sikula delivery run-next .sikula/delivery/<slug>/plan.yaml
sikula delivery run-next .sikula/delivery/<slug>/plan.yaml --json
sikula delivery run-next .sikula/delivery/<slug>/plan.yaml --prepare-budget-split
sikula delivery run-next .sikula/delivery/<slug>/plan.yaml --reset-failed
sikula delivery run-next .sikula/delivery/<slug>/plan.yaml \
  --agent-provider implementer=antigravity \
  --agent-provider fixer=antigravity
```

`run-next` without `--dry-run` acquires a parent delivery progress lock and first
checks for a recoverable `running` unit. If exactly one unit is running with a
linked non-terminal child task, it appends a `unit.resume_intent` event first,
then resumes that child through `sikula run --task-id <child_task_id>`. The child
task state must carry matching delivery metadata for the same parent plan, unit,
and project-relative plan path before it can be resumed this way. It does not
create a new child task for that unit. Resume and retry paths require the child
task to have an isolated worktree path recorded; `run-next` blocks instead of
forwarding `sikula run --task-id` for child states created before worktree setup.
If the running unit has no linked child task id, the child state is missing, the
child metadata does not match this run, or the child is terminal (`done` or
`failed`) with mismatched metadata, `run-next` blocks with a targeted deterministic
error and does not select a new pending unit.
Without `--reset-failed`, failed units block instead of silently rerunning children.
With `--reset-failed`, a running unit whose linked child task is already failed
is retried through the same child task id immediately after metadata validation.
If no ambiguous running unit exists, `run-next` otherwise selects the first failed
unit with a linked child task id before pending work. It preserves the same parent
unit and child task id, appends a `unit.retry_intent` event, and forwards reset
semantics to the child task path (`sikula run --task-id <child_task_id> --reset-failed`).
`--reset-failed` does not bypass running-unit ambiguity, dependency result-commit checks, or a planner-step budget stop and does not select later pending work while retry selection is active. Child runs preserve normal `sikula run` semantics, and delivery execution still runs one unit at a time.
`--prepare-budget-split` is mutually exclusive with `--dry-run`. It supports a
budget stop produced by the current child run and an already persisted,
unambiguous budget-stopped unit. Sikula first finishes the normal child and
parent failure recording and releases the `delivery.run-next` progress lock.
If another delivery operation owns that lock, split preparation does not invoke
`delivery_preparer` or write proposal/audit artifacts.
It then verifies that parent progress and the linked failed child identify the
same plan and unit. The child stop must come from the planner phase, and its
`max_planner_steps` limit must match parent progress, the child budget snapshot,
and the current unit budget before Sikula invokes `delivery_preparer`. Missing,
ambiguous, stale, or mismatched evidence blocks before authoring. Runtime agent
overrides continue to reach the child, while a `delivery_preparer` override is
used only for split preparation.

Successful opt-in preparation writes the normal local content-addressed
proposal and authoring audit, but does not change the tracked plan, unit task
files, progress, events, child state, worktrees, branches, or Git refs beyond
the budget failure already recorded by `run-next`. Text and JSON output expose
an allowlisted `budget_split_preparation` result with the proposal id,
replacement ids, project-relative artifact paths, and verified budget values.
The delivery unit remains failed and `run-next` exits non-zero because no
implementation completed. The operator must still inspect and run `delivery
amend apply`, then start replacement units separately. Automatic apply,
replacement execution, and delivery-branch assembly are not performed.
The JSON/text output remains privacy-safe and allowlisted.
If the running unit has a terminal child with matching metadata and is not
retrying a failed child through `--reset-failed`, `run-next`
reconciles through shared completion logic instead of starting a new child run:
it records `unit.reconcile_intent` first, then records `unit.done` or `unit.failed`
through the same completion pipeline used after normal child execution.
If multiple units are `running`, `run-next` also blocks so the operator can
manually reconcile parent progress.
When resume-path blocks occur, `run-next --json` returns allowlisted metadata
only (error code, task IDs, and paths) and does not expose raw child task state.
Terminal reconciliation does not duplicate child execution and still reports
allowlisted JSON/text output.
When no running unit blocks, `run-next` marks the selected pending unit as
`running`, creates one child `sikula run` state, then updates parent progress with
that child task id and a `unit.child_linked` event before agent execution. If that
update fails, `run-next` stops before agents start and reports
`delivery.child_link_failed`. It restores parent progress to the pre-start state
and records an audit event for the failed child-link attempt.
For compatibility with existing or manually authored plans, dry-run and execution
also inspect the selected unit for `stop_and_follow_up`. An unresolved stop returns
`delivery.stop_and_follow_up_required` before child creation or progress mutation.
The check is repeated after acquiring the progress lock, and `--reset-failed`
cannot bypass it.
`delivery status` derives the same boundary from the current plan. Affected units
report `run_next_available: false`, omit `run_next_action`, and expose
`run_next_blocked_reason: stop_and_follow_up_required`, even when progress would
otherwise advertise resume or retry. Pending affected units are not shown as
eligible. Independent eligible units remain runnable; when none remain, the
plan-level next action directs the operator to resolve the authoritative input
and prepare again.
When `delivery.child_link_failed` occurs, `run-next` returns the child task id and
deterministic failure code while omitting absolute filesystem paths from JSON/text
output.
After child execution starts, it records the terminal unit status as `done` or
`failed`.
It accepts the same per-agent `--agent-model`, `--agent-provider`, and
`--agent-timeout` overrides as `sikula run` and passes them to the child run.
When starting the child run, Sikula automatically configures and persists the parent delivery metadata in the child's `TaskState` (specifically the parent `delivery_plan_id`, `delivery_unit_id`, a project-relative `delivery_plan_path`, the effective `delivery_unit_budget`, the current `delivery_handoff_schema_version`, and validated `delivery_dependency_handoffs`). It also snapshots the inherited constraints assigned to the unit and validates that fingerprinted context independently before the Analyst, Implementer, Reviewer, or Security Reviewer invokes a provider. Every delivery child requires the parent path, source binding and captured constraint/write-scope snapshots; missing or malformed authority fails closed. After assembled-worktree or resume validation, Sikula separately persists the actual runtime-effective production scope. Amendment evidence validates that narrower value against the preserved authoritative child worktree when present instead of resolving it against the operator checkout or presenting the creation-time upper bound as writable.

Explicit unit `scope_paths` must retain their lexical project identity. Sikula rejects a
symlinked declared root, a declared path below a symlinked prefix, or an assembled
dependency that turns the declared path into an in-project alias. Repository-default
configured write paths may still use internal aliases and remain protected by their
immutable runtime binding.

Implementer and Fixer calls also receive a private pre-call filesystem snapshot.
The post-call audit uses Git-visible tracked, staged, and ordinary untracked paths as
sparse candidates, traverses persistent gitignored paths such as local configuration,
and separately scans active write roots for symlinks and special files. The active
platform `BuildTool` prunes regular content in ignored disposable dependency caches and
build-output trees, but cannot hide a Git-visible candidate. Ephemeral directories below
an active root still receive a metadata-only traversal so symlinks and special files
cannot bypass scope validation. For Yarn Berry this includes
ignored `.yarn/install-state.gz`, `.yarn/cache/`, and `.yarn/unplugged/` install state;
tracked zero-install content under the same paths remains audited. Known Sikula
runtime/state roots are also excluded. The baseline survives an interrupted provider call;
missing, malformed, or unreadable evidence fails closed. Symlinks at or below an
active write root are accepted only when their resolved targets stay inside the
production and Fixer test-write roots active for that invocation. The interrupted
audit marker preserves the pre-call Git commit, project prefix, and both the lexical and
resolved identities of typed production roots and active test roots. Repository-default internal symlink
roots therefore keep their lexical identity while authorizing changes to the same resolved
filesystem objects; retargeting the alias outside that immutable identity stops.
Tracked and staged candidates are diffed against that saved commit rather than the
provider-controlled current `HEAD`, including after interruption. Worktree discovery uses
a temporary index rebuilt from the saved commit, so live-index flags such as
`assume-unchanged`, `skip-worktree`, and fsmonitor metadata cannot suppress a candidate.
Committing a change or modifying Git index metadata therefore cannot remove it from scope
enforcement.
NUL-delimited Git paths use reversible filesystem decoding, so non-UTF-8 filenames remain
tied to their actual filesystem entries instead of being dropped or decoded lossily.
Resume audits that immutable policy before applying current scope configuration, so it
cannot authorize an interrupted write by broadening either production or test paths.
Directory recursion uses no-follow handles and identity checks where supported so a
directory replaced by a symlink cannot redirect the snapshot outside the worktree.
Hosts without directory-handle support use same-API no-follow path identity checks before
and after directory traversal and regular-file reads. An out-of-scope change or an
invalid assembled-tree scope records terminal `unit_scope_violation`, so status does
not advertise `run-next --reset-failed` for a tree that would fail unchanged.

Delivery children always run the planner, even when ordinary task planning is disabled. The planner receives the effective `max_planner_steps` limit in its first prompt. If its plan is oversized, Sikula performs one bounded re-evaluation that may consolidate steps only while preserving the complete compile-safe unit. If the second result is still oversized, Sikula preserves it; if the re-evaluation is invalid, Sikula retains the original valid oversized plan instead. It then records `delivery_budget_stop` and fails before the implementer starts. Parent progress and the terminal `unit.failed` event receive `failure_code: unit_budget_exceeded` and allowlisted `budget_exceeded` metadata. This allows the parent plan relationship and stop reason to be recovered from the configured state directory without copying prompts or raw child state into parent progress.

Delivery agents use structured dispositions rather than free-form issue text for
delivery review decisions. Reviewer and Security Reviewer use `approved` when no
blocking issue exists. Approval remains audit history and is not amendment failure
evidence; `fix_in_scope` continues the normal bounded fix loop.
When repository inspection proves that an active unit or planner step is already
implemented, the delivery Implementer can return `already_satisfied` with no file
changes. Sikula rejects this outcome if the provider changed a file, rejects
unclassified delivery no-ops, and still runs every configured downstream gate before
the child can finish. An accepted no-op therefore does not bypass review or validation.
Reviewer or Security Reviewer `requires_scope_amendment` stops with
`scope_amendment_required`; Analyst, Implementer, Reviewer, or Security Reviewer
`external_dependency_gap` stops with that same stable code. Once a terminal stop is
recorded, the child does not start another write agent or continue into later
review, test-writing, validation, commit, handoff, or assembly phases.
One malformed Reviewer or Security Reviewer disposition receives a read-only retry
with protocol feedback and does not consume a fix iteration. A repeated malformed
result fails the child without starting a write agent. Review prompts request the
disposition as a bare final JSON line; the parser also tolerates one terminal Markdown
JSON fence, but not trailing verdict text, embedded JSON, or multiple schema markers.
If Implementer output advertises the disposition schema marker but is malformed,
Sikula stores bounded parser metadata, stops with
`implementer_disposition_invalid`, and applies the same no-later-phase and
no-reset guarantees even when the provider already made partial writes.
Child task prompts, provider output, diffs, logs, and full task state remain in
the normal child task state and are not embedded in delivery progress JSON.
`delivery run-next --json` reports deterministic failure codes and the child task id
when link creation succeeds but parent progress mutation fails.
The parent unit is marked `done` only when the child run exits successfully, the
child task state is done, and the child result is finalized. A finalized result
has either a recorded result commit or no preserved task worktree left to
deliver, which represents a no-op unit. If a child task is done but still keeps a
worktree without a result commit, the parent unit is recorded as failed with
`child_run_unfinalized`. The same rule applies to terminal-reconciled children.
An `already_satisfied` child normally reaches this existing no-op finalization path:
its handoff may have an empty file list and no result commit, and assembly records the
unit as `no_op` without moving the assembled branch.

New delivery children also produce a versioned handoff at
`.sikula/state/delivery/<plan-id>/handoffs/<unit-key>.json` before their parent
unit becomes `done`. The bounded filename key combines a readable unit ID prefix
with a SHA-256 digest of the complete ID, so legacy IDs and IDs that differ only
by case cannot collide on common filesystems. The parent progress entry records
the handoff schema and content fingerprint. The artifact contains only
correlated unit, branch/commit, changed-file path, validation status/count, and
test file/gap-count metadata. Unit title and component labels that exceed the
metadata bound use a bounded prefix with a SHA-256 suffix instead of failing
handoff creation. It does not contain task bodies, prompts, model output, diffs,
logs, validation output, source excerpts, or raw child state.

Before a dependent child is created, `run-next` validates referenced handoffs
across its completed dependency closure and snapshots them into the new child
state. The Analyst receives this evidence as supporting context, while the
current unit task remains the scope authority. A missing, malformed, stale, or
mismatched referenced handoff, including a symlink or path outside the project
root, blocks before child creation. Correlation includes the current plan's unit
title, component, dependencies, and scope paths so edited plan metadata cannot
silently reuse stale evidence. Every completed unit linked to a child task requires
a handoff marker and artifact. An explicitly completed unit without child execution
may omit them; it does not acquire fabricated handoff evidence. If writing a new handoff fails after the
child completed, the parent unit is durably persisted as `running`; rerunning
ordinary `delivery run-next` retries terminal reconciliation without rerunning
the child agents, including after a `--reset-failed` attempt.

Before starting a new child, `run-next` assembles completed unit result commits
into the plan's `final_branch` in dependency-safe order. Fast-forward,
already-applied, merge, and no-op outcomes are recorded as compact events.
Independent histories are combined with a two-parent merge commit so every
original unit result SHA remains an ancestor; Sikula does not cherry-pick or
rewrite unit results. The selected child worktree starts from the assembled
commit, so dependent units no longer require a manual merge into the operator
checkout. Before child state or a worktree is created, the assembled commit's
`.sikula/config.yaml` must match the committed config loaded from the operator
checkout; a unit that changes runtime config therefore requires a fresh run
from that updated config. Completed no-op prerequisites have no result commit,
but their own dependency closure is still checked.

Assembly does not check out `final_branch` and does not change the operator
working tree or index. `final_branch` must be a direct ref; symbolic refs are
rejected, and ref updates are non-dereferencing compare-and-swap operations.
Missing commits or recorded refs, checked-out branches, diverged refs, stale
branches ahead of the base without recorded assembly progress, and merge
conflicts fail closed with stable `delivery.assembly_*` codes. A merge between
independent unit commits requires Git 2.38+ and fails in preflight with
`delivery.assembly_git_unsupported` on older installations; pure fast-forward,
already-applied, and no-op assembly does not require this merge capability.
Progress retains the assembly base, current assembled commit, failure code, and
blocked unit. Resolve a reported conflict on `final_branch`, switch that
worktree away, and rerun `delivery run-next`; ancestry checks make the retry
idempotent.

Unlike `check` and `status`, `run-next` loads project runtime config because it
uses the same project settings as `sikula run`.

Run a bounded sequence of units through the same one-unit execution path:

```bash
sikula delivery run .sikula/delivery/<slug>/plan.yaml --dry-run
sikula delivery run .sikula/delivery/<slug>/plan.yaml
sikula delivery run .sikula/delivery/<slug>/plan.yaml --max-units 3
sikula delivery run .sikula/delivery/<slug>/plan.yaml \
  --max-elapsed-minutes 60 --json
sikula delivery run .sikula/delivery/<slug>/plan.yaml --reset-failed
```

`delivery run` is a thin coordinator over `delivery run-next`. It reloads the
durable plan status after every child and runs only one child at a time through
the normal Sikula pipeline. By default, one invocation can attempt at most the
active units that exist when it starts, plus one integration-repair slot for
source-bound plans with obligations. Only a repair published by this coordinator
is admitted beyond that initial snapshot; unrelated amended units wait for
another invocation. `--max-units` sets an explicit total including repair work.
The optional `--max-elapsed-minutes` limit is soft: Sikula checks it between child runs
and before repair preparation,
and never terminates an active child.

The coordinator stops immediately when a unit fails, waits, exceeds its budget,
or encounters an assembly or reconciliation blocker. Each explicit
`delivery run --reset-failed` invocation retries the current failed child once
and continues normal bounded execution only after that retry succeeds. The
permission is consumed by that retry: a later failed unit stops again and
requires another explicit invocation. The flag does not bypass planner budget
stops, prepare or apply amendments, split units, or skip blocked work. Operators
use the existing `status`, `run-next`, and amendment commands for other recovery
decisions, then rerun `delivery run`.

Reaching a unit or elapsed limit is a successful stop when work can resume.
An exhausted integration repair budget or terminal repair blocker remains an
error even if the invocation has also reached its unit or elapsed limit.
When a plan becomes `done`, the coordinator runs the required final integration
gate and finalizes only the exact candidate that passed. Rerunning an already
current finalized plan is idempotent and does not append another finalization event.
`--dry-run` previews the next unit, verification, or finalization preflight without creating
state, worktrees, commits, or refs. `--json` emits one compact aggregate
document; child JSON is kept on stderr rather than nested into the public
result. Runtime agent model, provider, and timeout overrides are forwarded to
each child in the same way as `run-next`; reviewer and security-reviewer
overrides also govern the final gate.
`delivery_preparer` overrides govern integration repair authoring and are not
forwarded to implementation agents.
`reviewer` overrides also govern independent repair-authority renewal when the
existing hierarchy supports it.

While `delivery run` checks a checkpoint or the final gate, it prints a start
message and then the result, elapsed time and available obligation counts to
stderr. `delivery verify` uses the same progress output. Interruptions and
unexpected failures are reported without exposing provider exception details.
These messages describe the verification invocation, which can reuse current
evidence; they do not imply a fresh provider call. With `--json`, stdout remains
a single JSON result. Dry runs do not invoke verification.

The `delivery run` summary reports the separate `Final gate` status, its recorded
gate ID, and, when an assessment exists, its satisfied/total obligation counts and gaps.
Failed assessments include their final-gate stop code. Its JSON `verification`
object uses the same public metadata projection as `delivery status`; checkpoint
acceptance alone does not imply that the final gate passed.

### Bounded integration repair

If a complete full subgroup review finds defects wholly assigned to one immediate
child with independently checked authority, Sikula verifies that child on the same
candidate. Its own confirmed eligible finding can enter local repair, followed by
authority renewal and fresh affected ancestor/final-gate checks. The original
subgroup rejection remains binding if the child approves. Mixed or unattributed
findings retain the existing bounded fallback or stop. This uses existing durable
review reservations and repair allowances; interruption does not refill them.

For a source-bound plan with exhaustive source accounting, `delivery run`
automatically recovers an eligible semantic `repair_required` result by appending
one repair unit. Every finding must identify current unsatisfied source
obligations. Legacy evidence without structured repair input, security-review
rejections, unmapped findings, validation failures, scope amendments, and external
dependency stops do not enter this repair path.

The author inspects the exact assembled candidate in a detached read-only
workspace. It may decide implementation details from authorized project evidence,
but cannot rewrite the source intent or expand scope. Sikula fixes the new unit's
identity, dependencies on completed units, inherited hard constraints, obligation
assignments, exact inherited asset declarations, and one-planner-step budget. Its
write scope is bounded by the affected owners' recorded scope and current sandbox.
The contract must pass readiness and
match enabled validation commands before publication. A newly discovered external
dependency, missing required evidence, scope, or security blocker stops preparation
without publishing substitute work or invoking another recovery provider.

For a leaf or composing parent with independently checked authority through the
final gate, Sikula also asks the separate reviewer to assess the proposed authority
change before publication. A leaf receives its exact source and repair contract;
a composing node receives retained requirements, direct contracts and immediate-child
references. A final-gate-owned repair renews final authority itself. New
receipts permit compact subsequent verification, not approval of the implementation.
Incomplete prior attribution or unsupported source repartition retains the conservative
full-review/stop path.

Independent renewal allows two calls per node per authored draft, along a chain of
at most 32 nodes. Interrupted and malformed calls consume those reservations.
An independent rejection can use the remaining repair authoring attempt to correct
the contract; an unchanged rejected contract is not reviewed again. Accepted reviews
survive resume, including interrupted publication. Exhausted assessment reservations
report `delivery_repair.authority_budget_exhausted`; rejected repair proposals report
`delivery_repair.authority_rejected`. Neither permits a successful resumable bound
stop without remaining supported recovery. This does not add another repair unit
allowance or bypass fresh checkpoint/security review and the mandatory final gate.

Each verification node permits one published automatic repair unit and at most two authoring
attempts (one node for root-only plans), including malformed-output corrections and interrupted calls. Attempts
are reserved only after checking that the plan with the appended repair fits the
final gate's unit-count, plan-size, and verification-packet limits, and checking
the complete rendered prompt size, including JSON escaping and correction instructions.
These plan limits also apply to dry-run and checks before a resumable bound stop.
Invalid preparer configuration, rejected provider workspace settings,
and an oversized initial prompt stop before creating repair control state and do
not consume an authoring attempt. The gate, source, completed child authority, and
repair policy remain bound together. Changing preparer overrides before preparation
starts refreshes the gate and its repair input on the next `delivery run`. Once
preparation starts, changing overrides cannot reset its budget or terminal stops.
Inherited assets are checked in the exact reviewed candidate before authoring,
and again when publishing or resuming publication, even if they are absent from
the operator checkout. The gate, source, completed child authority, and original
contracts are revalidated before each provider call, including a format correction.
The contracts must match the task text captured when their children ran; if child
evidence is absent, the unchanged contract must exist in the reviewed candidate.
Read-only violations reported by the provider also persist as terminal stops,
including during workspace preparation before the first authoring call, even
when its disposable workspace hides the mutation from the coordinator. The
bounds survive new `delivery run` invocations and `--reset-failed`; the flag never
resets the repair budget or clears a terminal boundary. Additional automatic repair
rounds require a follow-up plan. Existing explicit amendments remain available for
eligible pending or failed units.

Repair publication retains completed units and their handoffs, adds the contract
and updated plan to `final_branch` using the existing artifact assembly engine,
and leaves the operator checkout's index untouched. Durable preparation snapshots
allow interruption recovery after task, plan, assembly-ref, or progress publication
without generating duplicate units. While publication is incomplete, use
`delivery run`; `run-next` blocks before starting a child. The new unit uses the
normal isolated execution, review, security, testing, and validation policy. Only
a fresh passing final gate can authorize finalization of its result.

Private `repair-input-*.json` files hold typed gate-bound assessments, separate
from the append-only verification audit. `integration-repair.json` holds current
recovery control state and `integration-repair.jsonl` retains prompts, outputs,
usage, and transitions. If appending invocation evidence fails, repair blocks and
preserves the pending record in `integration-repair-pending-audit.json` when private
storage remains writable; that diagnostic file never authorizes recovery.
All live under `.sikula/state/delivery/<plan-id>/`, with
owner-only files and no linked parents or files. Public results expose stable
stop codes and ordinary unit metadata, never repair prompts or contract bodies.
Dry-run checks the current recovery boundary, inherited contracts, repair
destination, and owner scope against the exact candidate without providers or
changes to project artifacts, control state, or the original Git repository.
Repair also validates referenced dependency handoffs with the same checks as
child execution, before reserving each authoring attempt and throughout
publication and resume. Missing or invalid handoffs stop repair without spending
another authoring attempt; restoring the matching evidence permits recovery.
Explicitly completed units without child execution may omit handoff references.
Completed units linked to child tasks require valid handoff evidence.

Verify a completed assembled candidate explicitly:

```bash
sikula delivery verify .sikula/delivery/<slug>/plan.yaml
sikula delivery verify .sikula/delivery/<slug>/plan.yaml --json
```

Newly prepared root-only plans use `schema_version: 2`; checkpoint plans use
`schema_version: 3`. Both require
`verification: {mode: final_gate}`. Verification binds its result to the exact
candidate commit and tree, source-task hash, plan content, completed-unit scope,
effective validation configuration, and policy. Long validation and read-only
provider calls run in a detached candidate worktree without holding the delivery
progress lock; short capture and completion sections revalidate the binding
under that lock. A concurrent amendment, unit update, ref move, source change,
plan change, or config change makes the attempt stale. Plan parsing and hashing
use the same immutable byte snapshot, and status projects a previous pass as
`stale` whenever its identity no longer matches current plan or configuration.

The source text is captured and checked against its declared hash before the long
attempt begins. Integration review honors `reviewer.extra_rules`; required
security review also honors `security_reviewer.extra_rules` and `security.context`.
Those applicable settings participate in gate identity, configured rule files are
read from the exact candidate, and an older concurrent attempt cannot replace a
newer attempt's result. Reviewer provider or model overrides also participate in
that identity. After a standalone `delivery verify` with `--agent-provider` or
`--agent-model`, pass the same overrides to `delivery status` and `delivery
finalize` so those commands evaluate the same gate configuration.

`delivery check` loads project configuration when one is available so it can
reject unsupported build tools or reviewer providers before unit execution. It
does not require a config file, instantiate a provider, or run a command; omitted
settings use Sikula's normal runtime defaults.

Exact-tree child validation is reused only when its enabled phases and effective
policy match. Otherwise the gate reruns configured build, tests, and named
checks; configured presync runs even when build is disabled, and configured
final-only checks always run without implicitly enabling sync. Environment files
copied only for validation are removed before reviewer setup. Every covered candidate receives
a read-only semantic integration assessment. Plans with a `security_boundary`
constraint or any retained security, privacy, authorization, or
execution-boundary risk tag, including one on a superseded unit, additionally
require an independent read-only security approval.
Malformed output gets one bounded format retry and never becomes approval.
For plans carrying source-bound obligations, the semantic reviewer must return
one `satisfied`, `missing`, `conflicting`, or `uncertain` result per obligation.
Only an all-`satisfied` set can approve. Status and JSON expose only bounded
obligation totals and satisfied/gap counts; detailed assessments remain in the
private local verification audit.
If a later reviewer fails, status retains completed validation and earlier review
phases. Rejected review dispositions select repair, amendment, external-dependency,
or human-review recovery instead of recommending an unchanged verification retry.

Optional final-only checks use the normal platform BuildTool command boundary:

```yaml
delivery:
  verification:
    final_checks:
      - name: integration-contracts
        command: python3 -m pytest tests/integration -q
```

Verification bounds each local authority packet: source task, rendered plan
context, direct obligations, validation and final-check policy, applicable reviewer
rules, security context, and protocol overhead. Independently checked hierarchy
composition can cover a larger total outcome set through child evidence without
expanding those outcomes into the parent prompt. Flat authoring and individual
reviews retain their local limits. Plan loading and readiness still enforce total
capacity, source size, plan size and active-unit limits; a valid plan file alone
does not establish a supported execution route.
The local outcome count and exact rendered prompt are checked again before each
provider call. Missing a complete bounded route for either required role fails with
`delivery_verification.hierarchy_required`; content is not truncated and oversized
full review is not an available fallback. Verification requires `sandbox.allowed_read_paths` to include `.`;
narrower read scopes fail readiness because the autonomous provider boundary cannot
enforce them consistently across providers. The packet shows the enabled validation
phases and effective commands behind the reported results. Repeating verification
for an unchanged current pass reuses it before assembly, so an already recorded
finalization remains intact.

Preview final delivery branch creation after every unit is done:

```bash
sikula delivery finalize .sikula/delivery/<slug>/plan.yaml --dry-run
sikula delivery finalize .sikula/delivery/<slug>/plan.yaml --dry-run --json
```

Record the verified candidate as finalized:

```bash
sikula delivery finalize .sikula/delivery/<slug>/plan.yaml
sikula delivery finalize .sikula/delivery/<slug>/plan.yaml --json
```

`finalize` requires the delivery plan status to be `done` and a current passing
final gate. It performs no assembly, validation or provider call: it accepts only
the exact verified candidate and revalidates the final branch immediately before
recording finalization. Otherwise it recommends `delivery verify`, which owns
assembly reconciliation and verification. `finalize` loads project runtime config
to validate the effective verification identity. `--dry-run` performs the same
checks without writing refs, Git objects or progress.

Any later unit progress update clears the recorded final branch metadata, so an
extended or rerun delivery plan must be finalized again after it returns to
`done`.

The validator checks:

- `schema_version: 2` / `3` with the required recognized
  `verification.mode: final_gate` policy,
- required plan metadata such as `plan_id`, `title`, and a valid local-branch
  `final_branch`,
- delivery unit IDs,
- unit task paths,
- unit dependency references and cycles,
- consistent `supersedes` and `superseded_by` amendment links, preserved target
  prerequisites, and active dependencies that do not point to superseded units,
- optional stream references,
- optional monorepo component references and project-relative scope paths,
- single-repository scope.

Unsupported delivery formats are rejected. Prepare a new plan from the source
task instead of changing only the schema number.

`delivery status` first runs the same plan validation, then reads ignored parent
progress from `.sikula/state/delivery/<plan-id>/progress.json` when present. If
that progress file does not exist yet, all delivery units are reported from the
plan as `pending`, with dependency blockers derived from `depends_on`. After
`delivery finalize` succeeds, status includes the final branch, final commit,
and finalization timestamp.

## Plan Shape

Example:

```yaml
schema_version: 2
plan_id: checkout-redesign
title: Checkout redesign
planning_mode: fixed_window
final_branch: sikula/delivery/checkout-redesign
source_task:
  path: .sikula/tasks/checkout-redesign.md
  sha256: sha256:<fingerprint-of-logical-utf8-source>
verification:
  mode: final_gate
obligations:
  - id: reject-invalid-carts
    summary: Invalid cart submissions are rejected without changing valid checkout behavior.
    source_fragment_ids:
      - source-18-20-0123456789ab
    unit_ids:
      - 01-domain-model
      - 02-api
source_accounting:
  # Include one record for every source fragment, including context-only fragments.
  - source_fragment_id: source-18-20-0123456789ab
    disposition: mapped
    obligation_ids:
      - reject-invalid-carts
    constraint_ids: []
    rationale_sha256: sha256:<fingerprint-of-private-rationale>
streams:
  - id: backend
    label: Backend
components:
  - id: api
    label: API package
    path: packages/api
    stream: backend
units:
  - id: 01-domain-model
    title: Add checkout domain model
    stream: backend
    component: api
    scope_paths:
      - packages/api/src
      - packages/api/tests
    platform: shared
    task_path: .sikula/delivery/checkout-redesign/units/01-domain-model.md
    depends_on: []
  - id: 02-api
    title: Add checkout API endpoints
    stream: backend
    platform: shared
    task_path: .sikula/delivery/checkout-redesign/units/02-api.md
    depends_on:
      - 01-domain-model
```

Unit task files are ordinary Markdown task descriptions for future Sikula runs.
The parent plan stores structure and ordering; it should not duplicate raw task
content. Current `delivery prepare` output emits the selected plan metadata,
final branch, implicit single-repository entry, streams derived from unit
streams, and unit entries with deterministic task paths, dependencies, and
rendered unit metadata (`stream`, `platform`, `phase`, `kind`, and
`scope_paths`). It does not synthesize top-level `components` metadata.

## Monorepo Components

Plans may define `components` to describe project-local parts of a monorepo, then
tag individual units with `component` and optional `scope_paths`:

```yaml
components:
  - id: android
    label: Android app
    path: apps/android
    stream: mobile
units:
  - id: 03-android-login
    component: android
    scope_paths:
      - apps/android/app/src/main
    task_path: .sikula/delivery/product/units/03-android-login.md
    depends_on: []
```

The MVP validates that component paths and unit scope paths are portable
project-relative paths inside the current Git repository, and that unit
`component` references point to declared components. Component fields remain
planning and grouping metadata. Unit `scope_paths`, however, constrain delivery
child production writes: an absent or empty list keeps the configured
`sandbox.allowed_write_paths`, while a non-empty list uses its canonical
intersection with those configured paths. A malformed or empty intersection
blocks before parent progress, child state, worktree, or agent creation. The
persisted effective scope is an upper bound on resume: current config may narrow
it but cannot broaden it. Fresh and resumed isolated children revalidate that
scope after selecting the active worktree created from the assembled delivery
commit. This rejects a dependency that replaced an allowed path with a symlink
escaping the child project before Orchestrator, tools, or providers start. Scope
snapshots also retain whether a root was an exact file; deleting that file or
replacing it with a directory cannot turn it into a descendant-authorizing prefix.
Test
writes remain independently governed by
`sandbox.allowed_test_write_paths`; unit scope does not filter validation
commands, infer dependencies, or create additional worktrees.

After each Implementer or Fixer invocation, Sikula computes actual changed paths
independently of the provider's file report. Git-visible changes and persistent ignored
paths remain candidates, while the active platform prunes only ignored disposable
dependency-cache and build-output content; active roots retain symlink and special-file
traversal through those directories. Provider-owned project setup is stabilized before
the baseline. The audit covers the complete Git
worktree even when `project.root_path` is nested: paths within the project are evaluated
relative to that root, and sibling worktree changes are terminal rather than eligible for
unit scope. A dedicated persisted pending marker, independent of progress heartbeats,
keeps that baseline authoritative across `KeyboardInterrupt` and process termination;
resume fails closed on missing, malformed, or orphaned recovery state. A production
change outside the effective unit scope records a sanitized
`unit_scope_violation`, preserves the child worktree and audit evidence for inspection,
and skips all later child phases, commit, handoff, and delivery assembly. Successful
audits retain bounded actual project-relative changed paths, including non-ephemeral
ignored files, so
a later reviewer-requested amendment receives complete evidence. Nested-project sibling
paths remain separately labeled, bounded, worktree-relative amendment evidence and never
become project scope. Test-only changes
continue to use the separate test-write policy; snapshot content is retained only for
bounded, non-binary files whose platform-specific mixed source/test classification needs
it.

On supported POSIX systems, a Fixer in an ordinary or production-confirmed triage
pass, or an Implementer addressing review findings, may ask Sikula to quarantine one ordinary-untracked
file that a successful audited agent attempt created in the current process.
Sikula verifies the file identity and exact active write scope, then moves the
file out of the child worktree without deleting its contents. Tracked, staged, ignored,
linked, pre-existing, stale, private, or cross-session files are rejected. The retained
copy is outside the assembled Git tree and remains available until an explicit
`sikula cleanup <task-id> --force` or `sikula delete <task-id> --force`; the corresponding
dry run reports its count and size. The capability is not advertised on Windows,
non-isolated runs, initial Implementer calls, or the Fixer `test_only` and
`test_only_retry` subpasses. Isolated standalone tasks support the same operation;
see [reversible file removal](sandbox.md#reversible-removal-of-agent-created-files).
A `production_confirmed` pass can edit production files and request quarantine
in the same response. The move happens only after that pass's successful scope
audit and before the next validation cycle, with no request deferred from an
earlier triage pass. The same rule applies to triage of test-origin build/check failures.
If a process is interrupted while a quarantine move is recorded, run
`sikula cleanup <task-id> --quarantine-only --force` to remove only retained quarantine
storage while preserving the child worktree, followed by
`sikula run --task-id <task-id> --reset-failed` to resume with stale gates rerun. This
resume path is available only when the retained entry proves the move completed. If the
process stopped before rename, cleanup fails closed and preserves the worktree for explicit
inspection or normal cleanup with `--discard`. On resume, a unit with no remaining net
changes must still provide the normal explicit `already_satisfied` outcome before the unit
or current planner step can complete.

## Repository Scope

The MVP supports one Git repository. If `repositories` is omitted, Sikula treats
the plan as a single implicit repository:

```yaml
repositories:
  - id: main
    root: .
```

Multi-repo plans are reserved for a later delivery-plan phase. Until then,
`delivery check` rejects multiple repositories instead of pretending that Sikula
can coordinate cross-repo branches, locks, validation, and result sets.

## Privacy

`delivery prepare --json`, `delivery check --json`, `delivery status --json`,
`delivery run-next --json`, `delivery run --json`, `delivery verify --json`, and
`delivery finalize --json` return allowlisted metadata such as written artifact
paths, plan validation status, unit readiness, plan metadata, validation issues,
unit paths, compact progress fields, selected child task IDs, handoff
schema/fingerprint references, assembly/final branch metadata, and branch/commit
pointers when available. They do not embed child task state, source task bodies,
unit task file bodies, prompts, provider output, diffs, logs, validation output,
credentials, tokens, or source excerpts. Privacy-safe projections such as
`delivery prepare --json`, `delivery status --json`, `delivery run-next --json`,
`delivery run --json`, and `delivery verify --json` use project-relative paths for local delivery
artifacts where possible. The `delivery verify --json` contract is published as
`docs/schemas/delivery-verification-result.v2.schema.json`; v1 remains available
for consumers pinned to the earlier projection. Extended status, run,
and finalize projections include their projection schema version, Sikula version,
command identity, and privacy mode. The operator-oriented `delivery check --json`
may still include a local plan path. The parent plan path stored in the child task state
is saved as a project-relative path (`delivery_plan_path`). This metadata is
strictly allowlisted state metadata and does not expose raw prompts, provider
output, diffs, logs, or source excerpts.
Unsafe free-form delivery metadata is replaced with `<redacted>` in public text
and JSON projections. Unsafe identity values and their graph references use the
same stable opaque fingerprint, preserving correlation without exposing the
original value or changing execution behavior.
