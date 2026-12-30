# Contributor context — Claude Code

End-user install and capability docs live in `README.md`. Development principles, validation, and release process live in `CONTRIBUTING.md`. This file is the working context for Claude Code sessions on this repo.

## Repo layout

**Everything lives under `plugins/cpln/`.** All skills, rules, commands, agents, hooks, and per-client manifests are authored there, and every client (Claude Code, Codex, Cursor, Antigravity CLI) resolves that single directory as its plugin root.

| Path | Purpose |
| --- | --- |
| `plugins/cpln/` | The plugin itself. Claude, Codex, Cursor, and Antigravity CLI all resolve this as their plugin root. |
| `plugins/cpln/skills/<name>/SKILL.md` | One domain skill per folder. Companion files (`*.md`) load on demand. |
| `plugins/cpln/agents/<name>.md` | One self-contained guided workflow per file. |
| `plugins/cpln/commands/<name>.md` | Slash command for Claude / Codex / Cursor. |
| `plugins/cpln/rules/*.md` | `controlplane-core.md` (`alwaysApply: true`) is the short core rule set: the `SessionStart` hook in `plugins/cpln/hooks/hooks.json` injects it (Claude / Codex), Cursor loads it in every chat, and the MCP server sends it in its handshake. The operating guide is the `operating-guide` skill, read on demand: plugin hosts load it as a skill, and the MCP server serves it to MCP-only clients through `get_cpln_skill`. Antigravity has no SessionStart hook and loads a plugin rule only when its frontmatter sets `trigger`, so `controlplane-core.md` carries `trigger: always_on` beside `alwaysApply: true`. |
| `plugins/cpln/.claude-plugin/plugin.json` | Claude plugin manifest, with the Claude MCP config inline under `mcpServers`. The Claude directory refuses a separate `.claude-mcp.json`. |
| `plugins/cpln/.codex-plugin/plugin.json` + `mcp.json` | Codex manifest and MCP config. |
| `plugins/cpln/.cursor-plugin/plugin.json` + `mcp.json` | Cursor manifest and MCP config. `hooks` is empty on purpose: Cursor loads the rule file itself and expects JSON from session hooks. |
| `plugins/cpln/plugin.json` + `mcp_config.json` | Native Antigravity CLI (`agy`) manifest and MCP config (remote server uses `serverUrl`, not `httpUrl`). Antigravity has no `SessionStart` hook event (its hooks are PreToolUse/PostToolUse/PreInvocation/PostInvocation/Stop), so the core rules reach it as an `always_on` rule and through the MCP handshake, and the operating guide as the `operating-guide` skill, not a hook. It loads only the first 24000 bytes of a skill body, so keep every `SKILL.md` below that. `agy plugin validate ./plugins/cpln` gates it; install with `agy plugin install https://github.com/controlplane-com/ai-plugin/plugins/cpln`. |
| `.claude-plugin/marketplace.json` | Claude marketplace entry. Source: `"./plugins/cpln"`. |
| `.agents/plugins/marketplace.json` | Codex marketplace entry. |
| `.cursor-plugin/marketplace.json` | Cursor marketplace entry. |

Each per-client MCP config points at the hosted server with a profile chosen for that client. Claude Code (`mcpServers` in `.claude-plugin/plugin.json`) and Cursor (`.cursor-plugin/mcp.json`) use `https://mcp.cpln.io/mcp?toolsets=full&skills=plugin`, because both load tools on demand. Codex (`.mcp.json`) and Antigravity (`plugins/cpln/mcp_config.json`) use `https://mcp.cpln.io/mcp?toolsets=core&skills=plugin`, because Codex sends every tool on models without tool search. `skills=plugin` tells the server the plugin supplies the skills, so it does not advertise `get_cpln_skill`; the MCP handshake still carries the core rules for every client, since Codex runs the rules hook only once the user has reviewed and trusted the plugin's hooks. Keep them in sync when changing URL or auth shape. The remote-URL field name differs per client: Claude/Codex/Cursor/generic use `url`, Antigravity uses `serverUrl`.

## Plugin id vs display name

- Plugin id is **`controlplane`**: the `name` field in every plugin manifest and marketplace entry. Never change it: every install and slug depends on it. The `renames` map in `.claude-plugin/marketplace.json` moves Claude Code installs of the former id `cpln`, so keep that entry.
- The MCP server key in every client config is `controlplane` too, which gives the `mcp__controlplane__` tool prefix. The folder stays `plugins/cpln`: install URLs and the hosted MCP server read that path.
- Brand name is **"Control Plane"** — appears in Codex `interface.displayName` + `interface.developerName`, every manifest's `description`, every `author.name`, and the marketplace id (`controlplane`).
- The two are separate fields by design (like `aws` vs "Amazon Web Services").

## Naming conventions

| Component | Folder/file name | Frontmatter `name:` | Slug in clients |
| --- | --- | --- | --- |
| Skills | bare kebab-case (`image`, `access-control`) | **must match folder** (`name: image`) — Cursor enforces this | Claude/Codex: `controlplane:image`; Cursor: `/image` |
| Commands | bare kebab-case (`troubleshoot.md`) | match file (`name: troubleshoot`) | Claude/Codex: `/controlplane:troubleshoot`; Cursor: `/troubleshoot` |
| Agents | bare kebab-case (`workload-troubleshooter.md`) | **prefixed** (`name: controlplane-workload-troubleshooter`) — the model invokes by `name:` directly | n/a — invoked programmatically |

Skills and commands use bare names because the plugin namespace (`controlplane:`) handles disambiguation in slug-invoking clients, matching the ecosystem convention (`everything-claude-code:e2e-testing`, `claude-mem:make-plan`). Agents are different — they're invoked via the Agent tool by raw `name:`, so the `controlplane-` prefix prevents collisions with agents shipped by other plugins.

## Authoring rules

- **Never write a `cpln` command from memory.** Verify with `cpln <command> --help`. The `cpln` skill (`plugins/cpln/skills/cpln/SKILL.md`) is the canonical CLI reference — command structure, the resource command map, and hallucination traps live there.
- Frontmatter on skills, agents, commands: `name` and `description` only. Do not add `version:` — Claude/Codex/Cursor/Antigravity ignore it.
- Skill `description` budget: ≤ ~220 characters (≤ ~270 for the primary `workload` skill). One "what it is" sentence plus a "Use when the user asks about…" trigger-keyword list — no trailing "Covers…" sentence, no MCP tool names. Clients cap the per-session skill listing (Claude Code: ~1% of context); over-budget descriptions get truncated to bare names, which kills intent routing.
- YAML placeholders in examples use uppercase: `WORKLOAD`, `GVC`, `ORG`.
- MCP tool names in Claude examples use the `mcp__controlplane__` prefix; Codex/Antigravity use the bare name.

## Local development

```bash
claude --plugin-dir ./plugins/cpln
```

Loads the plugin from this working tree for one session. Edits to skills, agents, commands, rules pick up on `/reload-plugins`; edits to `plugin.json`, hooks, or MCP configs require restarting the session.

Enable the pre-commit hook once per clone so the tool-mention gate runs locally before each commit:

```bash
git config core.hooksPath .githooks
```

## Validation

```bash
claude plugin validate .
agy plugin validate ./plugins/cpln
jq empty \
  .claude-plugin/marketplace.json \
  .agents/plugins/marketplace.json \
  .cursor-plugin/marketplace.json \
  plugins/cpln/plugin.json \
  plugins/cpln/mcp_config.json \
  plugins/cpln/.claude-plugin/plugin.json \
  plugins/cpln/.codex-plugin/plugin.json \
  plugins/cpln/.mcp.json \
  plugins/cpln/.cursor-plugin/plugin.json \
  plugins/cpln/.cursor-plugin/mcp.json \
  plugins/cpln/hooks/hooks.json
```

Codex has no CLI validator; install the plugin and check `~/.codex/log/codex-tui.log` for `cpln`/`controlplane` warnings (there should be none).

## Knowledge map (tool to skill)

`plugins/cpln/knowledge-map.json` maps each MCP tool to the skill that covers it. It is a reference, never a precondition: no tool requires reading a skill first. The hosted MCP server fetches this file at runtime (with a bundled fallback), so a mapping change is a one-line edit here, with no server redeploy. Schema:

- `skills`: the valid skill names.
- `toolSkills`: `"<tool_name>": "<skill-name>"`, the skill that covers that tool (the skill must exist in `skills`).

The server validates entries on load and drops any that reference an unknown skill or tool.

The server knows the fetched map's skills plus those of the map bundled in its build, so a skill removed here stays listed and served (from the bundled copy) until the server is redeployed without it.

## Versioning

Work lands on `develop`, which the test MCP server reads; `main` is the released line that installs and the production MCP server read. A release is `scripts/bump-version.sh <X.Y.Z>` run on `develop`: it updates every plugin manifest and the marketplace entries in lockstep, promotes the CHANGELOG `[Unreleased]` block, commits, pushes `develop`, and opens the release pull request to `main`. Once it is approved and merged (squash or rebase), `scripts/bump-version.sh <X.Y.Z> --finish` tags `main` and moves `develop` onto it. Don't edit version strings by hand. Details: `CONTRIBUTING.md`.

In the CHANGELOG, keep only the headings that have entries — omit empty `Added` / `Changed` / `Fixed` / `Removed` sections (including under `[Unreleased]`). Keep each entry as short as possible — one customer-facing line that summarizes rather than enumerates; specifics and internal refactors live in git history, not the changelog. Avoid arrow characters like `→` — write `to`, `-`, or `/` instead.
