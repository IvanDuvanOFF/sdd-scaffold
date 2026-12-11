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
contains the Codex layout described below. Track implementation in
[CODEX-001](docs/specs/CODEX-001.md); the [skill](skills/sdd-scaffold/SKILL.md)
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

## Installation

### Get the source

Requires Git, Python 3 and a Codex client with subagent support.
Once the `codex` branch is available on the remote:

```bash
git clone --branch codex --single-branch https://github.com/IvanDuvanOFF/sdd-scaffold.git
cd sdd-scaffold
```

If the branch exists only locally, use that checkout; remote cloning requires
publishing it separately. These instructions do not publish anything.
Private repositories require GitHub access on the installation device.

### Install the Codex skill

[Codex discovers local skills](https://learn.chatgpt.com/docs/build-skills) in
`~/.agents/skills/` for the user and `.agents/skills/` in a target repository.
From the source repository root, install for the current user:

```bash
python -c "import shutil; from pathlib import Path; shutil.copytree('skills/sdd-scaffold', Path.home() / '.agents/skills/sdd-scaffold')"
```

For one project, copy the complete `skills/sdd-scaffold` directory to
`<target-project>/.agents/skills/sdd-scaffold` instead. Choose one installation
scope to avoid duplicates. The command above refuses to overwrite an existing
destination. On Windows, `Path.home()` is the user home directory. Use `python3`
if that is your Python 3 command. If the skill does not appear, restart Codex.

This installation uses a local Codex skill directory. Native project roles belong
in `.codex/agents/`; installing the skill does not start them.

### Preview and use

From the source checkout, preview the files without writing to the target project:

```bash
python skills/sdd-scaffold/scripts/scaffold.py --target /path/to/project --dry-run
```

The Codex scaffold must include `AGENTS.md`, `.codex/agents/` and documentation.
Check that these paths are present before applying it. If the preview does not
match this layout, stop: that checkout is not ready to initialize a Codex project.
Once the layout is verified, remove `--dry-run` to create missing files; this
does not authorize executor runs. Different existing content is a conflict:
the generator stops before writing, and compatible changes must be merged
explicitly. It does not follow symlinks.

After installing the Codex skill, invoke `$sdd-scaffold` in Codex CLI/IDE or
select it in your client's skill picker. For example:

```text
Create the Codex SDD scaffold in this project. Show the planned files first.
Do not launch any subagents.
```

The target layout contains coordinator rules in `AGENTS.md`, native roles in
`.codex/agents/` and `docs/{architecture,specs,tasks,tests,changelog,commits,sdd}`.
See [native Codex role configuration](https://learn.chatgpt.com/docs/agent-configuration/subagents).
Instructions govern behavior; the environment enforces actual permissions.

## Updates and removal

1. In a clean source checkout on `codex`, inspect the status and update:

   ```bash
   git status
   git pull --ff-only origin codex
   ```

   Preserve local edits first; do not reset them to force an update. The remote
   branch must exist.
2. Read the changes. Back up the installed skill **outside skill discovery
   directories**, compare local customizations, and move the old installation out.
   Copy the complete new version using the installation procedure. Do not overlay
   a release onto an old directory by overwriting files.
3. Check the installed version. If Codex does not pick up the change, restart it.
   Updating a skill does not update generated projects.
4. For an existing generated project, run `--dry-run` from the updated source,
   inspect conflicts, and merge compatible rule/template changes. Preserve project
   rules, custom roles, specifications, reports, approvals and history. Re-running
   the generator is not an automatic migration or a way to overwrite old files.

To uninstall a manually copied skill, remove only its installation directory
from the chosen scope. Generated project files are independent and remain in
place; removing or migrating them is a separate action.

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
