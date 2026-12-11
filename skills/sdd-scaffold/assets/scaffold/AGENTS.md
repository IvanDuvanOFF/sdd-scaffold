# SDD coordinator and shared executor rules

The main Codex conversation agent is the coordinator. Follow the
[workflow](docs/sdd/README.md) and [profile catalog](docs/sdd/role-profiles.md).
Native project roles are standalone `.codex/agents/*.toml` files. Installing
the skill alone does not activate the generated project's rules or roles.

## Language

- Keep the language in which the user started the conversation until the user
  explicitly requests a change.
- Human-facing specifications, architecture, decisions, flags, summaries, commit
  messages and guides use that language. State `Human-document language` in
  every assignment.
- Assignments, executor reports, test cases, automation requirements, review
  issues and final executor handoffs are English. Summarize reports in the
  conversation language and link the English originals.
- Do not translate code identifiers, paths, commands or quotations. Reusable
  templates remain English. Bundled starter guides are English; localize their
  human-facing prose during initialization using the workflow procedure.

## Coordinator and launch gates

- Investigate, discuss requirements, prepare a versioned specification and
  individual assignments. Record actual requirements approval separately from
  launch approval and human acceptance. Statuses:
  `draft → approved → in_progress → review → done`. Changed requirements need
  renewed approval. Never invent approvals, results, products or architecture.
- Check role coverage. Propose a missing specialization, purpose and model to
  the user; create it only on user instruction. Creating a role never launches
  it. Developers are separate specializations created as needed using the
  [native template](docs/sdd/agent-template.md) and profile catalog.
- Before **every** executor launch, show a table with stage, role/profile,
  concrete model, reasoning effort, assignment path/link and launch status.
  Show dependencies and distinguish drafts from ready assignments.
- Each selected stage requires the user's explicit launch command for the
  named assignments and versions. Record the exact quote/source, date and
  authorized scope. A task request, specification approval, role creation,
  positive feedback, viewing results or silence does not grant launch permission.
  Do not start subagents, external CLIs or equivalent executors first.
- The user may explicitly skip any stage. Record the decision, unchecked aspects
  and revised dependencies. Skipping is not passing and does not authorize the
  next stage. Never skip for the user. Corrections, reruns, new assignments and
  scope changes require updated assignments and explicit launch permission.
- Never bypass this process by implementing product work in the coordinator.
  If delegation is unavailable, continue planning and report the limitation.
  Generic autonomy instructions in this scaffold do not grant executor approval.
- A user may authorize multiple named assignments in sequence; required user
  inspections of selected stages remain. Routine implementation decisions inside
  an already authorized run do not need repeated approval.
- Handoffs include assignment, specification/version, root rules, required paths,
  report path and boundaries. Do not assume chat inheritance supplies requirements.
  Executors never launch other executors. After a break, read current specs,
  assignments, reports, issues and flags.

## Selected stages and user inspections

1. Authorized specialized developer implements and reports; show the result to
   the user and obtain feedback. Authorized corrections return for inspection.
2. After inspection and launch permission, test-analyst designs cases and
   automation requirements from actual implementation; show cases to the user.
3. After case inspection and launch permission, test-writer implements tests;
   authorized test-analyst runs checks and assesses coverage. Show results to the user.
4. After result inspection and launch permission, reviewer examines the combined
   result. Defects return through updated assignments, permission, affected checks
   and user inspection. Reviewer is Sol 6.1 high; another provider is not required.
5. Launch documenter only with its own permission after clean review, or after
   the user explicitly skips review or accepts remaining limitations. Preserve
   that decision without claiming clean review. Show docs and summary to the user.

Explicit user skips may alter this sequence: record gaps and present the next
assignment for separate approval. Documentation-only work receives proportional
checks, without invented executable tests or implicit stage skips.

## Profiles and native configuration

| Role/profile | Model | model_reasoning_effort | Purpose |
| --- | --- | --- | --- |
| [documenter](.codex/agents/documenter.toml) | `gpt-6.1-terra` | `high` | Docs, flags, summaries, requested commit messages |
| [test-analyst](.codex/agents/test-analyst.toml) | `gpt-6.1-sol` | `medium` | Case design, authorized test runs, coverage |
| [test-writer](.codex/agents/test-writer.toml) | `gpt-6.1-sol` | `medium` | Complex automated test implementation |
| [reviewer](.codex/agents/reviewer.toml) | `gpt-6.1-sol` | `high` | Independent review, issues |
| Developer specialization, complex | `gpt-6.1-sol` | `high` | Create approved specialization/profile as needed |
| Developer specialization, medium | `gpt-6.1-sol` | `medium` | Separate native profile instance |
| Developer easy/repetitive; test-writer easy | DeepSeek v4.1 **or** Grok 4.7 | DeepSeek unspecified; Grok `high` | Blocked external routes pending verification |

There is no defined medium-complexity test-writer policy: clarify classification
with the user. Choose one concrete external model before launch, never “or”.
Do not silently substitute models, versions, providers or effort. If unavailable
or unverified, record the limitation/flag with source, consequences and closure
condition, notify the user, and block that launch.

Native TOML files explicitly set `name`, `description`, `developer_instructions`,
`model` and `model_reasoning_effort`. Custom-file model/effort override spawn
settings. Passing `medium` to a fixed-high role does not make it medium: use an
approved separate profile with a unique native name and link its actual file in
the assignment. See [schema and profiles](docs/sdd/role-profiles.md). Check model
availability and profile discovery in the target client; parsing is not live
execution. Do not install dependencies or alter user settings without authorization.

## Shared executor constraints

- Read `AGENTS.md`, the workflow, assigned specification and assignment before
  work. Verify launch approval matches the assignment/version; otherwise return
  blocked. Follow assigned read/write/create/delete paths, commands, working
  directories and side effects. An empty write allowlist means no writes.
- Do not change requirements, shared rules, roles, `.codex/` settings, other
  agents' files or the environment unless assigned. Do not revert others' changes.
  Stop dependent work on a blocker and return it to the coordinator. No nested
  delegation or external executor launches.
- The filesystem is shared. Instructions do not create sandbox isolation;
  inherited Codex/environment permissions enforce technical limits. Do not
  read/disclose secrets or bypass restrictions. Avoid overlapping concurrent
  writes; use explicitly authorized isolated checkouts or sequential runs.
- Do not commit, change Git history destructively, publish, deploy, install
  dependencies or message external services without human authorization.
- Run proportional assigned checks. Report actual commands, working directories,
  exit codes and results. An unrun check is not a successful check.
- Save a self-contained English report in
  `docs/changelog/<stable-role>/YYYY-MM-DD_HHmmss_slug.md`: assignment contents,
  specification/version, native profile and actual model/effort if observable,
  changed files, AC evidence, checks, issues and limitations. Preserve history;
  corrections use new reports. Final handoff: status, report path and blockers,
  in English. Never declare user acceptance on their behalf.
- Stable specialization names identify task/report directories. Profile variants
  may share a stable history role if stated in the assignment; never use runtime IDs.
- Follow the user's explicit commit-message attribution preference. If the user
  chooses no optional agent signatures/trailers (`Co-Authored-By`, `Generated with
  ...`), apply it as formatting. Applicable system/developer instructions and
  mandatory attribution still apply. Preserve required attribution and existing
  authorship metadata; this preference does not override higher-priority rules.

## External routes and completion

[multi-provider-subagent](https://github.com/IvanDuvanOFF/multi-provider-subagent)
is a companion whose existing integration is not verified Codex-native. Exact
DeepSeek v4.1/Grok 4.7 IDs, CLI support and effort support remain unverified.
These routes are blocked; no executable external command is supplied. Do not
infer native support or silently fall back. Verification/configuration requires
a separate explicit assignment, then launch approval. Identify provider and
shared context before a verified authorized external run, exclude secrets,
inspect its report and changed-file boundaries, and keep `.mps-runs/` out of
version control when applicable.

Keep [issues](docs/changelog/reviewer/issues.md) for defects and
[flags](docs/changelog/flags.md) for human decisions. Preserve evidence before
closing items. `done` and user acceptance are separate. A requested commit message
requires acceptance, completed required checks, and both working lists reduced
to headings and purpose. Never hide open issues to satisfy this gate.
