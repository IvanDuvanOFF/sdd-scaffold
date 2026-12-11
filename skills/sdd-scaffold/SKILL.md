---
name: sdd-scaffold
description: "Create a self-contained Spec-Driven Development scaffold for Codex: AGENTS.md coordinator rules, standalone .codex/agents/*.toml roles, specifications, assignments, reports, test cases, architecture guides and eight templates. Use when asked to initialize or migrate an SDD scaffold, not for ordinary execution of an existing workflow."
---

# Create a Codex SDD scaffold

Use the self-contained [payload](assets/scaffold/), not this repository's history.
Explicit user instructions and existing target project rules take precedence.
This skill creates the scaffold; it does not authorize product executors.

1. Identify the target root. Read applicable `AGENTS.md`, native roles and existing
   documentation without accessing secrets. Do not invent a stack, product,
   architecture or requirements approval. Preserve existing rules and history.
2. Show the planned paths with the installed skill's absolute path:

   ```text
   python3 <skill-dir>/scripts/scaffold.py --target <project-dir> --dry-run
   ```

   Python 3 is required (`python` may be its local executable name). The generator
   lists create/unchanged/conflict, preflights conflicts before writes, rejects
   symbolic links and never overwrites existing files.
3. With no conflicts, run without `--dry-run`. Scaffold creation is authorized by
   the scaffold request and may happen in the coordinator; it is not permission
   for subsequent product implementation or executor launch.
4. For existing projects, preview is only a comparison, not a migration. Obtain
   explicit authorization for a concrete compatible merge before editing differing
   rules, roles or docs. Preserve project requirements, custom roles, attribution,
   reports and history. Do not delete obsolete files in the target automatically.
   Merge compatible sections into existing `AGENTS.md`; do not rely on an
   unsupported import mechanism. Refer unresolved substantive conflicts to the
   user. Do not overwrite or rename an unrelated native role silently.
5. Validate TOML and local links. Four bundled native roles and developer
   complex/medium templates explicitly set `model` and `model_reasoning_effort`.
   Follow the [profile catalog](assets/scaffold/docs/sdd/role-profiles.md): native
   file values override spawn values. Verify target-client profile discovery and
   model/effort availability separately. If unsupported or unverifiable, record
   a flag with source, consequences and closure condition; block the affected
   launch. Do not silently substitute or change user settings.
6. During initialization, localize the English starter human-facing guides to
   the conversation's initial language, unless explicitly changed by the user.
   Preserve identifiers, paths and commands; keep universal templates and agent
   exchange documents English. See the
   [localization procedure](assets/scaffold/docs/sdd/README.md#localization-after-generation).
   Report localized files and remaining gaps; the generator copies English prose,
   it does not translate. Post-generation edits can cause conflicts on a future
   preview: preserve them rather than overwrite them.
7. Report created/merged paths, actual checks, model/discovery limitations and
   language work. New native roles may need a fresh session in the target client.
   Parsing TOML does not demonstrate discovery or live execution.

## Scope and approvals

The payload is `AGENTS.md`, four `.codex/agents/*.toml` roles, and
`docs/{architecture,specs,tasks,tests,changelog,commits,sdd}`. Eight templates,
an explicit profile catalog and two developer profile examples are in `docs/sdd/`.
Project developer specializations are created only on user instruction; creating
one is not launch approval. Every selected stage requires explicit launch
permission after a table of stage, role, concrete model, effort, assignment link
and status. Users may explicitly skip stages: record gaps, never treat skips as
passing or permission for the next stage. No nested delegation, external executor
launch or coordinator product-implementation bypass. Documentation has its own
launch gate after clean review or explicit skip/acceptance of limitations.

Do not create a product specification just to initialize the generic scaffold.
Do not launch test-writer to create guides, install dependencies, commit, publish,
clear assignments or modify live personal settings. Files instruct; inherited
Codex sandbox/permissions enforce technical boundaries.

## External providers

[multi-provider-subagent](https://github.com/IvanDuvanOFF/multi-provider-subagent)
is linked for reference. Its existing integration is not verified Codex-native.
Exact DeepSeek v4.1/Grok 4.7 identifiers, CLI and effort support remain unverified;
external easy developer/test-writer routes are blocked. No external commands,
provider installation or silent fallback are authorized by scaffold creation.
