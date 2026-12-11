# Role and complexity profiles

This catalog supplies configuration choices, not launch authorization. Check the
actual target client's models, effort support and custom-role discovery before
launch. Do not silently substitute. A blocked profile remains blocked even when
an assignment has launch approval.

| Stable role | Complexity | Native profile or route | Model | Effort | State |
| --- | --- | --- | --- | --- | --- |
| documenter | Any | [documenter](../../.codex/agents/documenter.toml) | `gpt-6.1-terra` | high | Native file; verify availability |
| test-analyst | Any | [test-analyst](../../.codex/agents/test-analyst.toml) | `gpt-6.1-sol` | medium | Native file; verify availability |
| test-writer | Complex | [test-writer](../../.codex/agents/test-writer.toml) | `gpt-6.1-sol` | medium | Native file; complex only |
| test-writer | Medium | Unspecified | Unspecified | Unspecified | Clarify classification; no invented default |
| reviewer | Any | [reviewer](../../.codex/agents/reviewer.toml) | `gpt-6.1-sol` | high | Native file; no different-provider requirement |
| Developer specialization | Complex | [complex example](profiles/developer-complex.toml) | `gpt-6.1-sol` | high | Instantiate only on user instruction |
| Developer specialization | Medium | [medium example](profiles/developer-medium.toml) | `gpt-6.1-sol` | medium | Instantiate separately on user instruction |
| Developer specialization | Easy/repetitive | External DeepSeek route | DeepSeek v4.1 | Unspecified | Blocked: exact ID, CLI and effort support unverified |
| Developer specialization | Easy/repetitive | External Grok route | Grok 4.7 | high | Blocked: exact ID, CLI and effort support unverified |
| test-writer | Easy | External DeepSeek route | DeepSeek v4.1 | Unspecified | Blocked: exact ID, CLI and effort support unverified |
| test-writer | Easy | External Grok route | Grok 4.7 | high | Blocked: exact ID, CLI and effort support unverified |

## Native schema and precedence

[Official Subagents documentation](https://learn.chatgpt.com/docs/agent-configuration/subagents)
defines standalone project files in `.codex/agents/` with required `name`,
`description` and `developer_instructions`. These examples also set `model` and
`model_reasoning_effort` explicitly. No runtime-specific Markdown frontmatter,
provider commands, sandbox keys or invented role keys are used.

A custom file's model/effort values take precedence over spawn settings. To run
medium work, do not spawn the complex high profile with a medium override. On
user instruction, create a separate native file and unique name such as
`backend-developer-medium`, with medium explicitly set, alongside
`backend-developer-complex` with high. Scope both to the actual specialization.
The examples below `profiles/` are inert templates, outside `.codex/agents/`.
Never register their generic specialization names as real project developers.
Use the [agent template](agent-template.md) to instantiate them. Record the
concrete native name, file, model, effort and stable task/report directory role
in each assignment and pre-launch table. Profile creation does not authorize launch.

Assignments and reports can use one stable specialization directory (for example
`docs/tasks/backend-developer/` and `docs/changelog/backend-developer/`) while
recording the exact complex/medium native profile for every run. Do not use
runtime IDs or erase history when changing profiles. A fresh client session may
be needed to load new profiles; verify discovery without launching product work.
Parsing TOML only checks syntax and these keys, not live support.

## External routes are blocked

User model labels are preserved exactly: DeepSeek v4.1 or Grok 4.7. No native
TOML claims an unverified external model ID. DeepSeek effort is unspecified; do
not invent one. Select one concrete verified provider/model before asking for
launch permission, never leave an “or” in a ready assignment.

[multi-provider-subagent](https://github.com/IvanDuvanOFF/multi-provider-subagent)
is a companion whose current integration is not verified Codex-native. It does
not prove these versions exist in a CLI or support the requested effort. A
separate user-authorized investigation/configuration must establish the exact ID,
CLI integration, provider/context disclosure and effort support. Record evidence
and a flag with source, consequence and closure condition. Do not install tools,
change personal settings, invent invocation commands, silently use another version
or fall back to native Sol. Approval never resolves a technical support blocker.
