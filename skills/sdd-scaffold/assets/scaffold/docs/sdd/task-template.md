# <task-id>: <assignment>

- Assignment version: <n>
- Stage: <development / case design / test implementation / checks / review / documentation>
- Stable role: <specialization; task/report directory name>
- Native profile: <actual .codex/agents/<native-name>.toml, or verified external route>
- Complexity: <complex / medium / easy; explain classification>
- Concrete model: <exact verified ID, no unresolved alternatives>
- Reasoning effort: <actual file value; external unspecified only if verified route supports omission>
- Specification: <docs/specs/<id>.md>, version <n>, requirements approval <source>
- Criteria: <AC IDs or investigation question>
- Human-document language: <initial conversation language unless explicitly changed>
- Agent exchange language: English
- Status: <draft / ready awaiting launch / authorized / running / complete / blocked / skipped>
- Dependencies and user inspections: <actual evidence or unresolved prerequisites>
- Permanent report: <docs/changelog/<stable-role>/dated-filename.md>

## Explicit launch authorization

- Launch approval: absent
- Actual user command/source: <exact quote or link; date; never infer from silence>
- Authorized assignment/version and specification/version: <explicit match>
- Authorized scope and named sequential assignments: <none by default>

Do not launch until explicitly authorized. Requirements approval, positive feedback,
role creation and result inspection do not authorize execution. Native-file model
and effort override spawn settings: choose the correct separate complex/medium
profile, not an ineffective override. Unverified model/routes remain blocked.
Medium test-writer complexity is unspecified; clarify it rather than invent policy.

## Stage skips and gaps

<Explicit user skip/acceptance-of-limitations decision, source/date, unchecked
aspects, revised dependencies; otherwise none. A skip is not passing or launch
permission for the next stage. Documentation requires its own launch approval
and clean review or explicit review skip/acceptance of remaining limitations.>

## Assignment and completion

<Concrete result, actual inputs, completion criteria, verifier and user checkpoint.
Implementation requires approved requirements and launch approval. Do not expand
scope. Corrections/reruns require updated assignments and explicit permission.>

## Boundaries

- Read: <paths/sources, including root rules, spec and required reports>
- Modify: <exact paths; empty means no writes>
- Create: <files/limited directories, including report>
- Delete: <nothing by default; no automatic target migration cleanup>
- Commands: <actual allowed commands, cwd and side effects, including read-only viewing>
- Prohibited: <settings, dependencies, index/history, publication etc. unless explicitly allowed>
- Nested delegation: prohibited; no subagents or external executors

Follow AGENTS.md constraints and attribution rules. Stop dependent work for missing
permissions/decisions and report to the coordinator. Do not revert others' changes
or write overlapping files concurrently. These boundaries do not override the
inherited sandbox or higher-priority instructions.

## Handoff

Save a self-contained English report using docs/sdd/report-template.md with AC
evidence, exact profile/model/effort, commands/cwd/exit codes, files, gaps and
limitations. Final handoff in English: status, report path, blockers. Keep permanent
evidence outside this temporary assignment. Do not declare user acceptance.
