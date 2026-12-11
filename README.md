# SDD Scaffold for Codex

**English** · [Русский](README.ru.md) · [Deutsch](README.de.md)

A Spec-Driven Development scaffold: the main conversation agent coordinates the
work, specialized subagents receive written assignments and save reports, and
the user decides which stages to run, skip, or repeat.

## Current status

The `codex` branch is exclusively for Codex. This README covers its installation,
updates, roles and workflow.

Implementation is in progress: native role files and coordinator rules are not
complete yet. Before applying the scaffold to a project, verify that the preview
contains the Codex layout described below. The [skill](skills/sdd-scaffold/SKILL.md)
and [scaffold files](skills/sdd-scaffold/assets/scaffold/) are maintained in this branch.

## Workflow: user approval at every stage

The coordinator investigates the task, prepares a specification and individual
assignment files, checks role coverage, and presents a table with **role, model,
reasoning effort, assignment link, and launch status**. If a specialization is
missing, it proposes a new role and waits for the user's instruction to create it.
Creating a role does not start it.

```mermaid
flowchart TD
    Task["User describes a task"] --> Plan["Coordinator: specification, role check, assignments and model table"]
    Plan --> Choice{"User chooses the next stage"}
    Choice -->|"Explicitly approve launch"| Run["Subagent performs the authorized assignment"]
    Choice -->|"Explicitly skip"| Skip["Record the skip and any validation gap"]
    Choice -->|"Request changes or pause"| Plan
    Run --> Report["English report; coordinator summarizes it in the conversation language"]
    Report --> Inspect["User inspects the result and gives feedback"]
    Inspect -->|"Next stage or corrections"| Plan
    Skip --> Plan
    Inspect -->|"Accept the result"| Done["Record user acceptance"]
```

The usual sequence for a large task is:

| Stage | Executor and output | User checkpoint |
| --- | --- | --- |
| Development | Specialized developers: implementation and reports | Inspect the implementation and give feedback |
| Test design | Test analyst: cases and automation requirements | Inspect cases before approving test work |
| Test implementation | Test writer: executable tests | Inspect the report; authorize test execution if not already included |
| Test execution | Test analyst: checks and coverage assessment | Inspect results before deciding on review |
| Code review | Reviewer: combined result and findings | Decide on fixes, documentation, or an explicit skip |
| Documentation | Documenter: documentation, decisions and summary | Inspect and accept the final result |

**Every stage needs explicit user approval to launch. Any stage may be explicitly
skipped by the user.** Skipping never starts the next stage. The coordinator records
the decision and what remains unchecked, then presents the next assignments for
approval. A skipped review is not a clean review: documentation can proceed if the
user explicitly skips review and authorizes documentation.

A command can authorize named assignments in sequence, such as writing tests and
then running them. It does not authorize other stages or remove requested user
checkpoints. New assignments, changed scope and reruns require explicit launch
instructions too. Specification approval, positive feedback and silence are not
launch instructions. The coordinator neither skips stages on its own nor bypasses
the process by implementing the task itself. Subagents do not launch other agents.

Corrections follow the same cycle: updated assignments and model table → user
launch approval → responsible executor → authorized affected checks/review →
user inspection. For documentation-only changes, checks are proportional;
executable tests are not invented just to fill a stage.

## Default roles and models

| Role | Complexity | Model | Reasoning effort |
| --- | --- | --- | --- |
| Documenter | Any | Terra 6.1 (`gpt-6.1-terra`) | high |
| Test analyst | Any | Sol 6.1 (`gpt-6.1-sol`) | medium |
| Test writer | Complex | Sol 6.1 | medium |
| Test writer | Easy | DeepSeek v4.1 or Grok 4.7 | DeepSeek: unspecified; Grok: high |
| Code reviewer | Any | Sol 6.1 | high |
| Developer, one role per specialization | Complex | Sol 6.1 | high |
| Developer, one role per specialization | Medium | Sol 6.1 | medium |
| Developer, one role per specialization | Easy or repetitive | DeepSeek v4.1 or Grok 4.7 | DeepSeek: unspecified; Grok: high |

Frontend, backend and other developers are separate roles created as needed.
Before launch, the coordinator selects one concrete model instead of leaving
“DeepSeek or Grok” unresolved. Exact external model IDs, CLI support and effort
support still need verification. Versions and providers are never silently
substituted. A medium-complexity test-writer policy is not defined; clarify it
when needed. Model availability depends on the environment.

## Language policy

- The coordinator uses the language in which the user **started the conversation**
  until the user explicitly requests a change.
- Human-facing specifications, architecture, decisions, flags, summaries and commit
  messages use that language. Each assignment names it explicitly.
- Subagent assignments, reports, test cases, automation requirements, review issues
  and final subagent handoffs are **English**, reducing language overhead between agents.
- The coordinator summarizes reports in the conversation language and links to the
  English originals so the user can inspect them.
- Code identifiers, paths, commands and quoted source text are not translated.
  Reusable templates remain English. By explicit project choice, this public README
  is English with Russian and German translations.

## Installation with npx skills

You need Node.js with npm/npx, Git and Codex. Python 3 is needed later by the
bundled scaffold generator; installing the skill does not require Python commands.

No clone or manual copying is needed.

### For one project

Run from the root of your target project. The second command lists installed
Codex skills so you can confirm that `sdd-scaffold` is present:

```bash
npx skills add https://github.com/IvanDuvanOFF/sdd-scaffold/tree/codex --skill sdd-scaffold --agent codex
npx skills list --agent codex
```

### For all projects

Choose this scope instead if the skill should be available across your projects:

```bash
npx skills add https://github.com/IvanDuvanOFF/sdd-scaffold/tree/codex --skill sdd-scaffold --agent codex --global
npx skills list --agent codex --global
```

Project scope uses `.agents/skills/` in the project; global scope uses
`~/.agents/skills/`. Choose one scope to avoid duplicates. Existing local changes
should be backed up before reinstalling. Private repositories require GitHub
access configured on the device. If the skill is missing from Codex, restart it.
See the [Skills CLI](https://github.com/vercel-labs/skills).

## Using the skill

In Codex CLI/IDE, mention `$sdd-scaffold` or select it in the client's skill picker:

```text
Create the Codex SDD scaffold in this project. Show the planned files first.
Do not launch any subagents.
```

The coordinator prepares a file plan before applying the scaffold. The expected
layout is `AGENTS.md`, native roles in `.codex/agents/`, and
`docs/{architecture,specs,tasks,tests,changelog,commits,sdd}`. If the plan does
not match this Codex layout, the implementation is not ready to initialize the
project; do not apply it. The generator has a preview mode, preserves existing
files, and stops on conflicting content.

Installing or updating a skill does not create project files or launch subagents.
Creating the scaffold is a separate request; each subsequent stage follows the
user approval rules above. See [native Codex roles](https://learn.chatgpt.com/docs/agent-configuration/subagents).

## Updating

Before updating, inspect and back up any changes made to the installed skill.

For a **project installation**, run from that project's root:

```bash
npx skills update sdd-scaffold --project
```

For a **global installation**:

```bash
npx skills update sdd-scaffold --global
```

These commands update only the named skill in the selected scope from its
recorded source. Confirm the result with the matching `npx skills list` command
from the installation section. Restart Codex if necessary.
See the [CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).

Updating the installed skill does **not** migrate existing generated project files.
Ask the coordinator to prepare a separate update plan, compare rules and templates,
and show conflicts before applying changes. Preserve project rules, custom roles,
specifications, assignments, reports, approvals and history. No executor starts
as a side effect of an update.

## Removal

For the project scope, run from the project root:

```bash
npx skills remove sdd-scaffold --agent codex
```

For the global scope, add `--global` to that command. Generated project files
remain in place; removing or migrating them is a separate action.

## External executors

Companion repository:
[multi-provider-subagent](https://github.com/IvanDuvanOFF/multi-provider-subagent).

It provides an assignment/report approach for external CLI executors. Consult
its own installation and update instructions. Codex-coordinator integration and
the exact DeepSeek v4.1 / Grok 4.7 configuration still need verification here.
Installing it does not authorize any runs.

Before an approved external run, identify the provider and the project context
sent to it. Do not include secrets. Verify changed files against assignment
boundaries and inspect the report. Keep `.mps-runs/` out of version control when
using the companion. Missing CLI, login or model support is reported to the user;
the coordinator does not silently switch executors.
