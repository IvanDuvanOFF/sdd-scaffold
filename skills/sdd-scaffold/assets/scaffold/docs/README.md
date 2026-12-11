# Project documentation

This scaffold does not define the product, stack, commands or components.
Starter guides are English; localize human-facing prose during initialization
using the [procedure](sdd/README.md#localization-after-generation), preserving paths.

- [Coordinator and shared executor rules](../AGENTS.md).
- [Workflow and launch gates](sdd/README.md), [profile catalog](sdd/role-profiles.md).
- Native roles: [documenter](../.codex/agents/documenter.toml),
  [test-analyst](../.codex/agents/test-analyst.toml),
  [test-writer, complex](../.codex/agents/test-writer.toml),
  [reviewer](../.codex/agents/reviewer.toml).
- [Architecture](architecture/README.md), [components](architecture/components/README.md).
- [Specifications](specs/README.md), [assignments](tasks/README.md).
- [Cases and automated test requirements](tests/README.md).
- [Reports, issues and flags](changelog/README.md), [summaries](changelog/summaries/README.md).
- [Requested commit messages](commits/README.md).

Templates and profile examples are generic, not approvals or results. Each stage
requires explicit user launch approval. Missing developer roles are created only
on user instruction. Explicit user skips preserve gaps and do not start a next stage.
