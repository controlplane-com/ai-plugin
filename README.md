<p align="center">
  <a href="https://controlplane.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/controlplane-com/brand@main/logo/Control_Plane_logo_full_light.svg">
      <img src="https://cdn.jsdelivr.net/gh/controlplane-com/brand@main/logo/Control_Plane_logo_full_dark.svg" alt="Control Plane" width="240">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.controlplane/mcp">
    <img src="https://glama.ai/mcp/connectors/com.controlplane/mcp/badges/score.svg" alt="Control Plane MCP connector: tool definition quality and endpoint health on Glama">
  </a>
</p>

# Control Plane AI Plugin

Run containerized workloads across AWS, GCP, Azure, OCI, and your own hardware under one API. It loads Control Plane's domain knowledge, production guardrails, and live MCP tools into Claude Code, Codex, and Antigravity CLI so your assistant can deploy, troubleshoot, secure, and migrate workloads with verified `cpln` commands.

## Installation

### Claude Code

```text
/plugin marketplace add https://github.com/controlplane-com/ai-plugin.git
/plugin install controlplane@controlplane
/reload-plugins
```

Or install from a terminal, which an AI agent can run for you, then type `/reload-plugins` in any running Claude Code session:

```bash
claude plugin marketplace add https://github.com/controlplane-com/ai-plugin.git
claude plugin install controlplane@controlplane --scope user
```

Update with `/plugin marketplace update controlplane` then `/reload-plugins` (third-party marketplaces don't auto-update unless you enable it in `/plugin` → **Marketplaces**).

### Codex

```bash
codex plugin marketplace add https://github.com/controlplane-com/ai-plugin.git
codex plugin add controlplane@controlplane
```

Start a new Codex session to load it. You can also install `controlplane` from `/plugins` inside Codex. The MCP server supplies the core rules when it connects.

Update with `codex plugin marketplace upgrade controlplane`, then restart Codex.

### Antigravity CLI

Install the plugin with Antigravity CLI (`agy`):

```bash
agy plugin install https://github.com/controlplane-com/ai-plugin/plugins/cpln
```

### Migrate from v2 to v3

Version 3 renames the plugin and its MCP server from `cpln` to `controlplane`. A v2 install keeps working, but it gets no updates until you switch.

**Claude Code** switches when you update, from inside a session as below or with `claude plugin marketplace update controlplane` in a terminal:

```text
/plugin marketplace update controlplane
/reload-plugins
```

Then sign in again from `/mcp`. If you saved permission rules for the plugin's tools, replace `mcp__plugin_cpln_cpln__` with `mcp__plugin_controlplane_controlplane__` in them.

**Codex** needs these commands in this order, then a new session:

```bash
codex plugin marketplace upgrade controlplane
codex plugin remove cpln@controlplane
codex plugin add controlplane@controlplane
codex mcp login controlplane
```

**Antigravity CLI** needs a reinstall. Sign in again from `/mcp` afterwards:

```bash
agy plugin uninstall cpln
agy plugin install https://github.com/controlplane-com/ai-plugin/plugins/cpln
```

### Generic MCP client

Point any other MCP client at the hosted server:

```json
{
  "mcpServers": {
    "controlplane": {
      "type": "http",
      "url": "https://mcp.cpln.io/mcp"
    }
  }
}
```

The bare URL serves the default `core` tool set. A client that loads tools on demand can add `?toolsets=full` for every tool.

### Agent Foundation (a13n)

Control Plane is listed as a built-in remote MCP preset in [Agent Foundation (`a13n`)](https://a13n.dev/integrations/#control-plane). In **Harness UI**, save the following YAML configuration and complete OAuth sign-in:

```yaml
schema_version: "2"
kind: mcp_server
id: mcp-control-plane
name: Control Plane
transport:
  url: https://mcp.cpln.io/mcp
  oauth:
    registration: dcr
```

In **Service Console**, add `https://mcp.cpln.io/mcp` as a remote HTTP MCP server with OAuth.

## Authentication

MCP uses OAuth 2.1 + PKCE. Sign in to let the assistant act on your Control Plane organizations — you choose which orgs it may operate on, and the token is scoped to those orgs and enforced server-side on every call. Sign in again to change the grant. Treat MCP access as production access to the orgs you grant. How to sign in:

- **Claude Code**: run `/mcp`, select `plugin:controlplane:controlplane`, and choose **Authenticate**, or run `claude mcp login plugin:controlplane:controlplane` in a terminal.
- **Codex**: run `codex mcp login controlplane`.
- **Antigravity CLI**: run `/mcp`, select `controlplane`, and choose **Authenticate**, then paste the code the browser shows back into Antigravity.

## Environment variables

Optional — only for the `cpln` CLI workflows some skills generate (CI/CD, Terraform, Pulumi). See `.env.example`.

| Variable       | Purpose                                                 |
| -------------- | ------------------------------------------------------- |
| `CPLN_TOKEN`   | Service-account token for `cpln` CLI calls (sensitive). |
| `CPLN_ORG`     | Default organization.                                   |
| `CPLN_GVC`     | Default GVC.                                            |
| `CPLN_PROFILE` | Local `cpln` CLI profile.                               |

## Usage

Ask in natural language — the assistant routes to the right skill or agent:

- "Troubleshoot why my `payments-api` workload in `production` keeps restarting."
- "Put `app.example.com` in front of my `web` workload with auto-TLS."
- "Give my `analytics` workload credential-free read access to S3 bucket `prod-event-logs` — no IAM keys."
- "Provision a production Postgres with HA failover and S3 backups."
- "Convert this `kustomization.yaml` to Control Plane and apply it to `staging` after I confirm."

Two workflows also have slash commands in Claude Code — `/controlplane:troubleshoot WORKLOAD` and `/controlplane:migrate-k8s FILE`; in other clients, ask for the same workflows by name.

## What's included

- Domain skills across CLI usage, access control, autoscaling, networking, observability, migration, templates, stateful storage, and security.
- Two guided agents: workload troubleshooting and Kubernetes / Compose / Helm migration.
- A short set of core rules for Control Plane tasks, with the full operating guide as a skill read on demand.
- Pre-configured access to the hosted Control Plane MCP server.

## Security

- MCP access is production access — scoped to the orgs you grant and your own RBAC.
- Destructive actions (deleting resources, shrinking/deleting volumes, replacing workloads, applying to production) require explicit confirmation.
- Secret values never pass through the chat: Control Plane generates the values nobody needs to know, the user types their own values into the Console, and tools return secret metadata only.
- The plugin stores no logs, secrets, prompts, or telemetry; your AI client and model provider process prompts per their own policies.

Report vulnerabilities per [SECURITY.md](SECURITY.md).

## Where data goes

The plugin's one declared connector is the hosted MCP server at `https://mcp.cpln.io/mcp`, which acts only on the orgs you grant when you sign in, with your own permissions.

When a task needs it, the skills also run these tools on your machine, each with your own credentials:

| Tool | Sends data to |
| --- | --- |
| `cpln` CLI | The Control Plane API (`api.cpln.io`), your org's image registry (`ORG.registry.cpln.io`), and the metrics endpoint (`metrics.cpln.io`), using your CLI profile or `CPLN_TOKEN` |
| `docker` | The image registries you push to and pull from |
| `kubectl`, `helm` | The Kubernetes cluster you point them at, when migrating from it or installing the Control Plane Kubernetes operator |
| `terraform`, `pulumi` | The Control Plane API, through the Control Plane provider |
| `gcloud` and other cloud CLIs | Your own cloud account, when connecting a private network or creating an agent VM |
| `curl` | Your own domain, to check it after setup |

The plugin itself stores nothing. Resources, app files, and invitations the assistant creates are stored in your Control Plane org until you delete them, and the org's audit trail records each change.

## More

- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md)
- Docs: [docs.controlplane.com](https://docs.controlplane.com) · Support: `support@controlplane.com` or Slack
- License: MIT — see [LICENSE](LICENSE)
