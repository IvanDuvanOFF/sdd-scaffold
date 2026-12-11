# Codex SDD workflow

The main conversation agent coordinates; authorized specialized agents execute.
Shared rules are in [AGENTS.md](../../AGENTS.md), native roles in
`.codex/agents/*.toml`, and complexity choices in the [profile catalog](role-profiles.md).
This file and the eight templates are self-contained generic scaffold content.
They do not assert any actual product, history, completed check or approval.

## Structure

```text
AGENTS.md                         # Coordinator and shared executor rules
.codex/agents/<native-name>.toml   # Standalone roles; model/effort explicit
docs/
  architecture/README.md           # Overall architecture after approval
  architecture/components/         # One document per actual component
  specs/<spec-id>.md               # Versioned requirements and acceptance
  tasks/<stable-role>/<id>.md      # Individual temporary English assignments
  tests/                           # English cases and automation requirements
  changelog/
    flags.md                       # Human decisions
    reviewer/issues.md             # English implementation defects
    <stable-role>/                 # Permanent English reports
    summaries/                     # Human-facing batch summaries
  commits/                         # Requested human-facing commit messages
  sdd/                             # Workflow, templates and profile examples
```

Documenter, test-analyst, test-writer and reviewer are bundled native roles.
Developer specializations are created only when needed and on user instruction.
Complex/medium profile examples in `docs/sdd/profiles/` are inert, not registered
roles. Unique native profile names can use the same stable specialization task
and report directories when explicitly mapped in assignments. No runtime IDs in
history paths. No arbitrary bundle of frontend/backend/product roles is invented.

## Planning and launch table

Discuss goals and constraints, inspect the project, prepare a versioned
[specification](spec-template.md) and record actual requirements approval.
Prepare one [assignment](task-template.md) per executor/stage, with specification
version, exact native profile/model/effort, complexity, dependencies, path and
command permissions, expected results, report path and human-document language.
For missing roles, present purpose/model and wait for an instruction to create
one. Creation never starts it.

Before every executor launch present this table, with concrete values and links:

| Stage | Stable role / native profile | Concrete model | Effort | Assignment | Launch status and dependencies |
| --- | --- | --- | --- | --- | --- |
| <stage> | <role / actual TOML file> | <verified exact ID> | <explicit value> | <assignment link and version> | <draft / blocked / ready, awaiting explicit launch / authorized with source> |

Do not label future drafts ready. Record the user's actual launch quote/source,
date and assignment/specification version. A task request, requirements approval,
positive feedback, viewing results, role creation or silence is insufficient.
No subagent, external CLI or equivalent executor starts without permission.
The coordinator does not bypass delegation by implementing product work itself.
If the required agent mechanism is unavailable, report it and continue planning.

## Iteration and user inspections

Every selected stage needs explicit user launch approval. Any stage may be
explicitly skipped by the user. Record the decision, unchecked aspects and
revised dependencies; skipping is not success and does not authorize another
stage. Never decide to skip for the user. The usual selected-stage sequence is:

1. Authorized developer implements and saves a [report](report-template.md).
   Show implementation and report to the user for feedback. Corrections receive
   updated assignments and explicit launch permission, then another inspection.
2. After implementation inspection and launch approval, test-analyst designs
   [cases](testcase-template.md) and [automation requirements](autotest-task-template.md)
   against the actual implementation and approved spec. Show cases to the user.
3. After case inspection and launch approval, test-writer implements tests.
   Authorized test-analyst runs permitted checks and assesses results/coverage.
   A command may authorize these two named assignments sequentially; it does
   not remove the required case/result inspections. Show results to the user.
4. After result inspection and launch approval, reviewer examines the combined
   batch, recording [issues](../changelog/reviewer/issues.md), not fixing code.
   Assign corrections and affected reruns only after explicit launch permission;
   preserve closure evidence. Reviewer is Sol 6.1 high; another provider is not
   mandatory. Intermediate reviews do not imply a final clean review.
5. Documenter launches only with its own approval after clean review OR an
   explicit user decision to skip review or accept remaining limitations. Record
   that decision without claiming clean review. Read reports, issues and flags;
   reconcile docs/architecture with approved actual implementation. Show the
   documentation and [summary](summary-template.md) to the user.
6. Record actual user acceptance separately from requirements approval and `done`.
   Only on request, after acceptance, required checks and clearing both working
   lists with preserved evidence, documenter prepares a
   [commit message](commit-message-template.md). Only completed assignments in
   that accepted batch may then be deleted, if explicitly within assigned scope,
   after preserving their content, AC and decisions in reports and summary.
   Keep future, unfinished and unrelated assignments. No automatic cleanup when
   no message is requested. Preparing a message never authorizes `git commit`.

New assignments, scope changes, corrections and reruns require explicit launch
permission. Routine decisions during an authorized run need no new approval.
User inspections of selected stages remain even if several assignments are
approved together. Documentation-only work gets proportional checks rather than
invented executable tests; stage skips still require an explicit user decision.
If changes follow acceptance/message preparation, update affected evidence,
summary and message under the same authorization rules.

## Native profiles and blocked routes

Use standalone TOML with required `name`, `description`, `developer_instructions`
and explicit `model`/`model_reasoning_effort`, as in the
[official schema](https://learn.chatgpt.com/docs/agent-configuration/subagents).
The custom file wins over spawn model/effort: a fixed-high complex role does not
become medium from a spawn override. Instantiate an approved separate profile
with a unique native name and medium explicitly set. Check the target client
loads it (a fresh session may be needed) and supports the selected model/effort.
Syntax validation is not role discovery or live execution. Do not silently substitute.

The [catalog](role-profiles.md) preserves DeepSeek v4.1 and Grok 4.7 easy routes
as blocked: exact IDs, CLI support, effort and Codex integration are unverified.
DeepSeek effort is unspecified; medium test-writer classification also needs
clarification. The linked companion is not proof of Codex-native support. No
external command or dependency installation is supplied to make these routes work.

## Working lists, boundaries and history

Reviewer owns implementation issues: ID, severity, source/location, violated
requirement/consequences, closure condition and verification method. Documenter
owns flags: human decisions, IDs, sources and closure conditions. Cross-link
related items instead of duplicating lists. Preserve closure evidence and user
decisions in dated reports/summaries before removing items. A cleared list has
only heading and purpose, no empty tables or claims hiding unresolved items.

Executors read root rules, specification and assignment. Never launch nested
agents/external executors. Shared files and path/command allowlists are behavioral
boundaries, not independent technical isolation; inherited Codex sandbox and
permissions still apply. Avoid overlapping concurrent writes. Do not change
settings, dependencies, secrets, index/history or publish without authorization.
Use proportional actual checks and record command, cwd, exit code, outcome and
limitations. Unrun checks are not passes. Preserve all prior reports.

Report, summary and message filenames: `YYYY-MM-DD_HHmmss_slug.md`. Default time
zone: `Asia/Novokuznetsk (UTC+07:00)`; explicitly change it before records begin
if needed. Include actual time and offset; add a suffix for collisions. Summaries
name an actual base commit and endpoint (working tree before a commit). If HEAD
is absent, state no commits yet. Inspect staged/unstaged/new files read-only;
do not include others' work or invent hashes. Preserve user attribution choices
under AGENTS.md mandatory attribution and system/developer priority rules.

## Localization after generation

The generator copies English starter prose byte-for-byte; it does not localize.
During scaffold initialization, the coordinator uses the conversation's initial
language unless explicitly changed. Localize human-facing prose in `AGENTS.md`,
directory `README.md` guides, the flag purpose and this workflow/catalog guidance
after generation, within the authorized scaffold creation. Leave technical paths,
commands, code identifiers, native TOML, universal templates and English agent
exchange formats intact. Keep review issues English. Public repository READMEs
are an explicit EN/RU/DE exception, not evidence that starter guides are localized.
Report files localized and remaining gaps. For an existing target, localized or
custom content requires explicit compatible-merge authorization; a new generator
preview may show differences and must not overwrite those edits.

## Existing projects and transfer

Installing/updating the skill does not update generated projects. Preview and
compare existing rules, native/custom roles, templates and guides; present a
separate compatible merge plan and obtain explicit authorization before changing
conflicting files. Preserve reports, specs, assignments, approvals, history and
attribution. Do not automatically delete obsolete files in the target project.

Transfer only the generic payload: AGENTS.md, native role files, workflow,
templates, profile examples and directory guides. Do not transfer Git/IDE data,
secrets, live user settings or another project's specs/reports. Creating a missing
role still needs user instruction; no executor launches as a side effect. Recheck
models, time zone and actual project commands, deriving architecture only from
approved requirements. Instructions cannot bypass environment permissions.
