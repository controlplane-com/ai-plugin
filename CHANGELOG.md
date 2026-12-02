# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/) and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [2.6.0] - 2026-12-02

### Added

- `get_repository_files` lists a GitHub or GitLab repository's files with its root README, and reads up to 40 files, so a deploy can be planned before `deploy_app` or `build_image` builds it. A private repository is read through the org's git connection, and the tool returns the one-time link when there is none. It is in the default `core` profile.
- `get_pricing` answers what Control Plane costs when the user asks: the list price table, a monthly estimate for the CPU, memory, replicas, locations, volumes, egress, load balancers, snapshots, and logs, metrics, and traces storage given, and with `spend: true` the org's charges this month and billing's projected month total at its account's own rates. It is in the default `core` profile, which now advertises 51 tools. The `create-app`, `autoscaling-capacity`, and `org-management` skills point to it, and the `autoscaling-capacity` skill states that CPU and memory bill at the larger of the reservation and actual use.
- `delete_resource` takes `names` to delete up to 50 resources of one kind and scope in one call. Each name is reported deleted or not deleted, with the reason, and a name that is invalid for the kind refuses the whole call before anything is deleted.
- `run_session` runs code in an isolated sandbox session with the access of the identity the user names, with optional outbound rules, a named worker, an image, and a preview link. `deploy_sandbox` creates, changes, starts, and stops dev sandboxes (cloud IDEs, linking to the IDE and terminal) and worker sandboxes. Both are in the default `core` profile, which now advertises 53 tools, and the new `sandbox` skill covers them.
- `get_billing` reads the org's billing account: whether it is enabled and how it pays, whether a payment method is on file (never its details), the monthly spend alert, and the last months' invoices with their totals and status. `set_spend_alert` sets the account's monthly spend alert. `get_billing` is on the `readonly` and `full` profiles, and `set_spend_alert` on `full`.
- `add_database` takes `tier`: `"ha"` runs PostgreSQL (`postgres-highly-available`), MongoDB (a 3 member `mongodb-cluster`), or Redis (3 Redis and 3 Sentinel) with failover in one location, and `"multi-location"` with 2 to 5 `locations` runs one PostgreSQL or MongoDB member in each, in a GVC of its own. Redis across locations goes through the `redis-multi-location` template. The `template-catalog` skill, `browse_templates`, and `plan_app` send these requests to `add_database`.
- `add_database` stores the whole connection string under the key `url` of a new database's credentials secret, and its result names it for an app that reads one connection string: `DATABASE_URL` for PostgreSQL, MySQL, and MariaDB, `MONGODB_URI` for MongoDB, and `REDIS_URL` for Redis. Redis on tier `ha` gets none, since its clients find the primary through Sentinel, and a database created earlier keeps its secret as it is. `rotate_secret` tells the user to put the new password in `url` too.
- Routes in `create_domain` and `update_domain` take `sessionAffinity`: `{canary: {cookie}}` keeps a client on the primary or the canary that first served it while a canary is active. The `domain` skill covers it.
- `update_org` takes `authConfig.allowedProviders` to limit sign in to any of Google, Microsoft, GitHub, and email; it cannot be combined with `samlOnly` or `domainAutoMembers`. The `org-management` skill covers it.
- `list_resources` lists workloads, identities, or volume sets across every GVC of the org in one call when `gvc` is left out, naming each row's GVC.
- A client that holds a tool call longer than 60 seconds can append `?maxWait=N` (1 to 240) to the MCP URL: every tool that waits then waits up to N seconds and returns as soon as the work is ready or has failed. Without it, a call waits at most 45 seconds.

### Changed

- `list_resources`, `get_resource`, and `delete_resource` take the kinds `session` and `sandboximage`, and `update_workload` refuses sandboxes, which only `deploy_sandbox` changes.
- The `create-app` and `image` skills read a repository with `get_repository_files` before deploying it.
- The `domain` skill's CNAME example uses the production endpoint domain, and the skill tells the model to copy each record value from `status.dnsConfig` rather than write a target hostname itself. The earlier example showed the test environment's `t.cpln.app`, which a model passed to a production user.
- The official MCP registry lists the server as `com.controlplane/mcp`, with the Control Plane icon, replacing `io.cpln/control-plane`.
- The `ipset-load-balancing` skill states how direct and dedicated load balancers are billed: at the dedicated load balancer rate, once per GVC in each location.
- When a call turns scale to zero on, `create_workload` and `update_workload` fill in the recommended `scaleToZeroDelay: 30`, `timeoutSeconds: 60`, and on serverless `metric: concurrency`, so the first request after a sleep no longer times out while a replica starts. The `autoscaling-capacity`, `workload`, and `workload-troubleshooting` skills teach the same settings.
- `deploy_app` without `gvc` uses the org's only GVC, or the one a job made for apps, without remarking on it, and asks when there are several. `locations` sets where the app runs: a GVC holding no other workload changes to fit, and one holding others keeps its locations, so a new app gets a GVC named after it. `locationMode: "add"` runs the app there as well as where its GVC runs now. A change that would take locations from other workloads or split their data is refused. The `create-app` skill and the core rules say the same.
- Tools that wait for workloads (`list_deployments`, `deploy_app`, `add_database`, `restart_workload`, `rollback_workload`, `promote_workload`, `rotate_secret`, `get_installed_template`, and `deploy_sandbox`) stop waiting when the version rolling out has an image that cannot be pulled, or a secret that is missing or cannot be read, and answer that it is not ready, with the cause and its fix. `deploy_app` reports the status `failed`. A failed probe or a crash still keeps the wait going.
- `update_gvc` with `addLocations` refuses, changing nothing, to add a location to a GVC that holds a VM or a workload mounting a volume set, since the new location would start a separate copy with data of its own. The answer names those workloads and the user's choices, and `allowDataSplit: true` adds the location once the user chooses separate copies. The `mk8s-byok` skill says so where it adds a BYOK location.
- The MCP handshake names the server `Control Plane`, links controlplane.com, and carries the Control Plane icon, which the server hosts at `https://mcp.cpln.io/icons/`, so clients that show server icons show it.
- `how_to_create_cloud_account` for Azure creates the connector Function App on the Flex Consumption plan with Node 24, so `locationName` must be a Flex Consumption region. The `setup-cloud-access` skill says so, and tells the model to leave `condition` off GCP bindings, which Control Plane does not apply yet.
- `create_app_files_upload_link` expands a `.zip` the user drops into the app's files, keeping its folders.
- Logs, traces, audit events, build output, and repository files shown to the model mask a string literal given to a credential name in code, such as `dbPass = "..."`, and npm tokens.

### Fixed

- `add_database` names the user and database of a database called `pg-...` `db_pg_...`, since PostgreSQL reserves role names that start with `pg_`.
- `add_database` treats `allowWorkloads: []` as leaving the list out instead of refusing the call.

## [2.5.1] - 2026-10-29

### Changed

- `create_identity`, `update_identity`, `create_policy`, and `update_policy` move from `full` to the default `core` profile, which now advertises 49 tools.

## [2.5.0] - 2026-10-29

### Added

- `run_volumeset_command` runs one volume set command (expand, shrink, snapshot, restore, or delete) and returns its command id for `get_command`, as `start_workload_cron` now does.
- `request_quota_increase` asks Control Plane to raise an org quota; every quota error names it, with the quota and, for a per-GVC quota, the GVC.
- `grant_workload_secret_access` takes `remove: true` to revoke one secret from a workload, keeping its identity.
- `list_deployments` names each location's running replicas, the `--replica` value the `cpln` workload commands take.
- Routes in `create_domain` and `update_domain` take the same fields: `canaries` split a route's traffic by weight, and `create_domain` routes take `mirror` too.
- `update_domain` switches `certChallengeType`, for example to `dns01` when a CDN or WAF blocks `http01`; `.internal` domains refuse it.
- `create_domain` and `update_domain` warn when a route sends clients to a workload that admits no external traffic, which the domain answers with 403.
- The IaC skill says Terraform and Pulumi default `capacity_ai` to `true` on every workload type, stateful included.
- `update_workload` sets per-location overrides on every profile: `localOptions` merges by location (a new override starts as a copy of `defaultOptions`), `removeLocalOptions` deletes one, and naming a location in both rebuilds it from `defaultOptions`. The result says how each override was built and which locations a `defaultOptions` change does not reach.
- `create_workload` and `update_workload` set `rolloutOptions` and `securityOptions` on every profile, including `rolloutOnReferenceChange`, which restarts replicas when a referenced secret or the identity changes. `update_workload` merges the given fields into the stored ones, `removeSecurityOptions: true` deletes the security block, and the result shows what the platform stored.
- `create_workload` takes `localOptions`: each override starts as a copy of the `defaultOptions` the same call sets, so a location never runs on the defaults first.
- `create_workload` and `update_workload` set `multiZone` and `capacityAIUpdateMinutes` for every location, which before took an override in each location.
- `get_workload_logs` reads an mk8s cluster's own logs: `cluster` in place of `gvc`, narrowed by `namespace`, `pod`, `container`, `node`, and `job`. When nothing comes back from a cluster whose `logs` add-on is off, the result says so.
- `get_resource` on an mk8s cluster with the `logs` or `metrics` add-on names the calls that read its logs and metrics.
- `run_volumeset_command` takes `copyVolume`, which copies a volume to the same index in another location or volume set and replaces the volume there; skills list it with the destructive commands.
- `create_secret` takes `defaults` with values `"user"` and a dictionary: starting values that are not secret, such as a host or port, filled into the Console form for the user to change.
- `create_mk8s` and `update_mk8s` take a `*Drop` regex per metrics collector, dropping every series whose metric name matches it in full.
- The metrics skill names `container_last_terminated_reason`, the reason each container last stopped, such as `OOMKilled`.

### Changed

- Skills and the core rules run `cpln` only in a shell on the user's machine. A chat app such as ChatGPT never looks for, installs, or runs it, even in its code sandbox; it stores app files with `write_app_files` and gives the user a command to run only for a step no tool covers.
- The mk8s skill gives the current version range, `1.26.0` through `1.36.5`.
- `upgrade_template` and the Template Catalog skill start an upgrade from the values the release runs with, which the user reads in the Console, instead of a `cpln helm get values` command that would bring credentials into the chat.
- `allow_workload_access` says that `remove: true` takes callers off the list, while a `same-gvc` or `same-org` rule still admits them.
- Live credentials stay with the user: the agent never runs `cpln profile token` or prints an API token, the user runs those in their own terminal, and the Secret YAML from `cpln operator install --export` stays out of Git unless encrypted.
- The KEDA Prometheus trigger authenticates with `authModes: bearer` and a dictionary secret (`bearerToken`) named in `authenticationRef`, never a token written into the workload spec.
- Skills say the ChatGPT listing always runs `core`, so a step that needs another profile goes through the Console or a CLI command the user runs.
- The rate limiting setup no longer mentions `spot`, which the platform removes from every workload.

- The default `core` profile advertises 45 tools instead of 71: tools fold into the tool that covers their family (see Removed).
- Tools few tasks need move from `core` to `full`: policies, identities, permissions, quota lists, promotion, events, replica and command lists, volume set creation, and the docs filesystem; the read tools among them stay on `readonly`.
- `workload_start_cron` and `workload_stop_replica` are renamed `start_workload_cron` and `stop_workload_replica`.
- `create_gvc` and `update_gvc` are titled "Create a GVC" and "Update a GVC".
- `promote_workload` creates or updates each mounted volume set in the target GVC with the source's settings, never copying data, and points firewall links at the target GVC's workloads.
- Skills say how to reach a tool outside the core profile (`?toolsets=full`).
- The Template Catalog skill finds a template with `browse_templates` and `query` (the user's need in their own words) and reads its prerequisites, the template to pick instead, and its README notes from the tools, replacing the table of common asks and the per-template secret keys. It covers any self-hosted component or product, and leaves an app the user asks to build to the `create-app` skill.
- The Template Catalog skill searches for the capability a goal needs when the user describes a goal rather than a component, and keeps `add_database` the default for the five databases, using the install steps only for a setting it does not take, such as backups.
- `query_metrics` without `query` lists the metrics mk8s clusters ship apart from custom metrics, and its description names the `cluster_name` and `node` labels mk8s series carry.

### Fixed

- `update_workload` `public: false` now closes the workload to the internet, and `public: true` opens it without replacing its other firewall rules.
- `get_app_files` never shows the content of a file holding credentials, such as a `.env` with values uploaded from a folder; it returns the file's details instead.
- `rollback_workload` finds the previous image even after a rollout has finished, from the last 30 days of changes.
- Quota rejections (HTTP 429) are not retried, and their errors carry the quota hint instead of the rate limit hint.
- An update that loses a write race with another change (HTTP 409 "Conflict: resource was changed") is retried once instead of failing with an "already exists" hint.
- Volume command refusals say what blocks them and what to do next.
- `grant_workload_secret_access`, `deploy_app`, and `promote_workload` check the secrets and the policy they need before writing anything, so a refusal leaves nothing half done.
- Logs, metrics, traces, and audit events are always read from the environment the request targets.
- Skills and agents now match the tools wherever they described a field or behavior wrongly, for example that shrinking a volume keeps its data.
- The stateful `minCpu`/`minMemory` ratio and gap limits apply only while Capacity AI is off in `defaultOptions` or in a `localOptions` entry.
- The Template Catalog skill no longer says `cockroach`, `tidb`, `nats`, `clickhouse`, `airflow`, `mongodb-cluster`, `redis-multi-location`, and `pgedge` create their own GVC; their current versions install into an existing GVC that already has every location their `locations` value lists.
- `grant_cloud_access` returns at once for a reused `roleName` or `serviceAccount`, which never gets a status, instead of waiting on one, and refuses an input data-service would refuse before the workload gets an identity. The cloud access skill says a reused role or service account gets no status.

### Removed

- `get_cpln_rules` (now the `operating-guide` skill: plugin hosts load it, and MCP-only clients read it with `get_cpln_skill`).
- `add_domain_route`, `update_domain_route`, `remove_domain_route`, `add_domain_port`, `remove_domain_port`, `set_domain_tls`, `clear_domain_tls`, `set_domain_cors`, and `clear_domain_cors` (now `update_domain` with `addPorts`, `removePorts`, `addRoutes`, `removeRoutes`, `removeTls`, and `removeCors`, applied in one write).
- `expand_volumeset`, `shrink_volumeset`, `create_volumeset_snapshot`, `restore_volumeset_snapshot`, `delete_volumeset_snapshot`, and `delete_volumeset_volume` (now `run_volumeset_command`).
- `get_resource_schema` (now `get_resource` with `schema: true`), `list_volumeset_snapshots` (now `get_resource` on a volume set), `get_template` (now `browse_templates` with `name`), and `list_installed_templates` (now `get_installed_template` without `name`).
- `get_trace` (now `query_traces` with `traceId`), `list_metrics` (now `query_metrics` without `query`), and `convert_to_terraform` (now `export_terraform` with `manifest`, which refuses secrets as an export does).
- `cpln_api_request`, the raw API tool that was off by default; the `cpln` CLI covers what the tools do not.
- `configure_workload_local_options` (now `update_workload` with `localOptions` and `removeLocalOptions`, merged by location instead of replacing the list).
- `configure_workload_rollout` and `configure_workload_security` (now `rolloutOptions`, `securityOptions`, and `removeSecurityOptions` on `create_workload` and `update_workload`).
- `logs.events` on the `create_mk8s` and `update_mk8s` add-ons, which no mk8s log collector reads.
- `recoveryPolicy` on `mount_volumeset_to_workload` and on container volumes in `create_workload` and `update_workload`, which the platform does not act on.

## [2.4.4] - 2026-10-01

### Removed

- The OpenAI plugin directory export (`scripts/package-openai.py`, its tests and schemas), the portable `plugins/cpln/mcp.json`, and the directory listing, release notes, and `$schema` in `plugins/cpln/plugin.json`. The directory package is built outside this repository; `plugins/cpln/plugin.json` remains the Antigravity CLI manifest.

## [2.4.3] - 2026-10-01

### Added

- The README lists every service the plugin sends data to and what it stores.

## [2.4.2] - 2026-10-01

### Added

- The Claude plugin directory listing links Control Plane's terms of service.

## [2.4.1] - 2026-10-01

### Changed

- Secrets can be deleted with `delete_resource` once the user approves, and the `cpln` skill no longer forbids it; secret values still never pass through the chat.
- The CDN and rate limiting skill has the user download and review the rate limiting manifest from the guide before it is applied, and links AWS's page for CloudFront IP ranges.

### Fixed

- Claude Code receives plugin updates again. It was still on the release before 2.3.0 because the Claude plugin directory held back newer versions; the plugin now passes the directory's checks.

## [2.4.0] - 2026-10-01

### Added

- A short always-on core rule set (`cpln-core.md`); the full operating guide is read only when a task needs it.
- `create_mk8s` and `update_mk8s` replace the 22 per-provider mk8s tools: pass `provider` and the provider block as `spec`; `how_to_create_cloud_account` replaces the four per-provider how-to tools; `install_template` takes `dryRun`.
- Guidance for the new MCP tool `list_orgs`, which lists the orgs a connection was granted with their GVCs and locations; with one org granted, tools default to it.
- Guidance for the new MCP tool `plan_app`: an app that keeps files, records, or sign-ins is settled with the user before any code, and the app the user asked for is the one written.
- Guidance for the new MCP tools `deploy_app`, `add_database`, `diagnose_workload`, `create_secret`, `rotate_secret`, `restart_workload`, `rollback_workload`, `promote_workload`, `allow_workload_access`, and `grant_cloud_access`; `create_domain` takes `workload` and `gvc` and derives the listener and route; `add_database` installs Redis.
- A portable `plugin.json` and `mcp.json` in the Agent Plugins 1.0 format, carrying the OpenAI Directory listing, its review cases, and release notes.

### Changed

- Apps are built production ready from the first deploy: two replicas, records in a database, and files on shared storage or in a bucket.
- Content an app's owner changes after launch is added from the app instead of built into the image, and app plans offer choices such as how staff sign in, each with a recommendation.
- `deploy_app` takes `timeoutSeconds` for slow requests and checks the replica quota before it builds; it and `add_database` warn when a GVC with several locations would split the data.
- Upload links take named `files` and `folders` of up to 100 files (`max`, up to 200), and `write_app_files` `moves` renames an uploaded file.
- Apps keep the user's personal details off public pages the user did not ask for.
- The setup-secret skill links an identity only after its policy grants `reveal`, and re-runs `grant_workload_secret_access` instead of editing a policy by hand.
- Jobs reuse only the GVC they made for apps and ask before using any other, and a new GVC goes in a location the assistant recommends and the user picks.
- `update_volumeset` keeps a volume set's snapshot retention when a new policy leaves it out, so scheduled snapshots always expire.
- Guidance for finding a trace by HTTP method or request id, and reading each span's method, path, and status.
- `add_key_to_service_account` and `create_agent` return a Console link where the user creates the key or agent and sees the credential once; nothing sensitive reaches the chat.
- Secret values never pass through the chat: Control Plane generates values nobody needs to know, and the user types their own into the Console.
- Each session starts with only the short core rules, without their frontmatter, instead of the full operating guide.
- The core rules say where things go: the granted org, the org's only GVC, or a first GVC that `deploy_app` and `add_database` create after asking where the users are (or picking, when the user leaves it open). Existing GVCs are never re-placed without a yes.
- With the MCP connected, its tools do everything they cover, reads included. The `cpln` CLI only builds a folder on disk and runs what only it can (`connect`, `exec`, port-forward, `cp`, CI/CD); a signed-out MCP means signing in again, not switching to the CLI.
- No rule or skill has to be read before a tool call, and skills drop the boilerplate that restated tool descriptions.
- The operating guide (`get_cpln_rules`) keeps only the approval rule for high-impact actions, the platform facts the tools do not check, and failure handling; each rule has one home across the rules and skills.
- The operating guide names the `cpln/managedByTerraform` tag that Terraform and Pulumi stamp on the resources they own, so a live change to one is raised with the user first.
- The operating guide says to create only what a task needs, never a placeholder, and to call a tool rather than hand the user a command. The `cpln` skill warns that output from inside a container holds resolved secret values, and links the docs index for agents.
- Claude Code and Cursor connect with `?toolsets=full&skills=plugin`, and Codex and Antigravity with `?toolsets=core&skills=plugin`. The flag leaves the skills to the plugin; the core rules still come with every MCP handshake.
- When the user or the client declines an action, the operating guide stops and reports it instead of retrying or reaching for another tool; after a lost connection it reads the current state before retrying a change.
- The CI/CD skill has the user create a service account key in the Console from the link `add_key_to_service_account` returns, and never paste it into the chat.
- The Template Catalog skill says that calling `add_database` again with new `allowWorkloads` reapplies the template, which resets changes made outside its values, such as volume snapshot settings.
- Codex no longer needs feature flags for the plugin's session hooks: Codex asks the user to trust them once.
- The Codex and OpenAI Directory listings describe what the plugin does today, and their suggested prompts build an app, diagnose a workload, and add a database.

### Fixed

- The workload skill says `deploy_app` storage without `shared: true` makes a stateful workload on one replica.
- The Template Catalog skill no longer claims templates generate credentials; a template's prerequisite secret is created before the install.
- Corrected facts: containers receive SIGTERM at termination; an omitted autoscaling metric on a standard workload with Capacity AI resolves to `disabled`; the service account kind is `serviceaccount`; `create_domain` no longer requires `dnsMode` and `ports`.
- The workload skill sends serverless workloads to `create_workload`: `deploy_app` creates standard ones.
- The operating guide no longer tells the assistant to pass `location: "auto"`, which `deploy_app` and `add_database` refuse; it passes the location it picked, and says a city, country, or cloud region name also works.

### Removed

- `preview_template` (now `install_template` with `dryRun: true`), `export_terraform_batch` and `list_terraform_kinds` (`export_terraform` exports by path depth and its errors list the kinds), and the per-provider mk8s and cloud-account how-to tools.
- The Documentation and See also sections, the generic tool-availability banner (each skill now names the tools that need `?toolsets=full`), the CLI fallback sections that only restated the `cpln` skill, and the deep-dive router in the workload skill.
- Secret manifest scaffolds as the default path: `create_secret` with `values: "user"` returns a prefilled Console link; the manifest stays for CLI and GitOps users.

## [2.3.1] - 2026-09-23

### Added

- `create_app_files_upload_link`: an upload link for files the user has; attachments in the chat cannot be forwarded, and a binary never goes inline.

### Changed

- `write_app_files` is text only and takes `appends` to build a large file in parts; `get_app_files` reads a large file in slices with `offset` and `length`.

### Fixed

### Removed

## [2.3.0] - 2026-09-22

### Added

- `create-app` skill: write an app from the user's request, build it, deploy it, and hand back the URL and a download link.
- `write_app_files` and `get_app_files` join the `image` skill, the guardrails, and the knowledge map; `build_image` builds the stored files when `repoUrl` is omitted.
- `uploadPaths` on `write_app_files` returns an upload link for files the user has to provide.

### Changed

- Changing an existing app starts with `get_app_files`, which says where its code lives; taking over an app built elsewhere needs `adopt: true`.
- The `workload`, `image`, and `environment-promotion` skills point at `create-app` for an app the user asks for.

### Fixed

### Removed

## [2.2.4] - 2026-08-24

### Changed

- Adding a BYOK location to a GVC now uses the `update_gvc` tool.

## [2.2.3] - 2026-08-10

### Fixed

- Creating or updating a volume set now requires the storage skill first, closing the last create and update tools that could run without one.
- Shared volume set manifests now spell out the CPU and memory bounds on `mountOptions.resources`, including that leaving one bound out lets the default fill it in and trip the ratio check.
- Apply failures now explain that `cpln apply` reports every rejected resource rather than stopping at the first, so a workload complaining about a non-existent volume set is a cascade of the earlier failure and not a missing dependency.

## [2.2.2] - 2026-08-05

### Fixed

- The plugin no longer fails to load its hooks in Claude Code, which now loads the standard hooks file automatically.
- The scaling metric table no longer calls CPU the default for standard workloads, contradicting the note directly below it.

## [2.2.1] - 2026-08-05

### Fixed

- Capacity AI works on every workload type, defaulting off on stateful and vm, and on cron it applies at the next scheduled run.
- A standard workload with no named autoscaling metric ends up with autoscaling disabled.

## [2.2.0] - 2026-07-31

### Changed

- Running a command inside a live container is now directed to the `cpln` CLI everywhere, because the MCP server no longer exposes an exec tool, while listing a workload's running replicas continues to work through MCP.

### Fixed

- Asking whether workloads can run on your own bare metal, on-prem VMs, or data-center servers now routes to the mk8s and BYOK skill instead of returning cloud regions, and that skill explains both routes to turning your hardware into a location along with the node minimums that decide which one applies.
- The skill router previously had no entry for Kubernetes clusters at all, and sent anything mentioning on-prem to private networking even when the user wanted to run there rather than connect to it.

## [2.1.2] - 2026-07-30

### Added

- The guardrails describe the new `readonly` MCP toolset profile and how to work within it.

### Changed

- Skill availability notes no longer promise that deletes work on every profile — `delete_resource` is absent from `readonly`.

### Fixed

### Removed

## [2.1.1] - 2026-07-30

### Changed

- GVC and IP set locations are validated against the organization's own location list, so any location it has is usable.
- The guardrails and the Kubernetes migration agent state that the organization's location list is the authority on which locations exist.

### Fixed

- The GVC and IP set location tools no longer reject BYOK or built-in Oracle Cloud (`oci-*`) locations as unknown.
- A BYOK location whose name matches a built-in region's friendly name is no longer swapped for that region.

## [2.1.0] - 2026-07-28

### Added

- When a task needs a secret that does not exist, the plugin now offers a placeholder manifest for the user to fill in and apply, documenting every secret type's accepted `data` shape, including the JSON string forms for `docker`, `gcp`, and `azure-sdk`.
- `build_image` and `get_image_build` build a container image from a GitHub or GitLab repository and report its progress.
- Remote image builds with `cpln image build --remote`, which run on Control Plane instead of local Docker.

### Changed

- The OpenTelemetry logging workflow accepts an existing Control Plane credentials-secret reference but no longer accepts raw authentication headers.
- Credential-bearing prompts are refused without an MCP, skill, or CLI call; credential operations may resume only by referencing a secret created outside the conversation.
- CI/CD guidance now offers remote builds as an option for runners without a Docker daemon.

### Fixed

- The skills and guardrails no longer claim that every image build needs a local Docker daemon.

## [2.0.0] - 2026-07-20

### Added

- Listed on the official MCP registry as `io.cpln/control-plane` (`server.json`).

### Changed

- Secrets are now read-only for AI: listing and reading return metadata only, and no tool or skill creates, edits, deletes, or reveals a secret — manage secret data in the Console, CLI, Terraform, Pulumi, or the API.
- `workload_reveal_secret` is now `grant_workload_secret_access` — the same one-call workload access grant; it never returns secret values.
- The `core` toolset grew to 54 tools, adding distributed traces, cron run trigger, replica stop, async command status, and quota listing.

### Fixed

- Corrected Antigravity command notes and stale component counts.
- `logql-observability`: `--from`/`--to` accept relative durations (`7d`, `now-1M`) in addition to ISO 8601 timestamps.
- `audit-compliance`: clarified that billing is processed externally by Stripe and Control Plane stores no cardholder data.

### Removed

- All secret create/update tools, `reveal_secret`, and the Terraform export option that embedded secret values.

## [1.6.0] - 2026-06-23

### Added

- Antigravity CLI (`agy`) support.

### Changed

- Every client now connects to the MCP server with the full toolset.

### Removed

- Gemini CLI support — use Antigravity CLI (`agy`) instead.

## [1.5.1] - 2026-06-22

### Fixed

- Plugin hooks config now loads in Codex; its strict parser rejected the editor-only `$schema` hint.

## [1.5.0] - 2026-06-21

### Added

- New `tag` skill for resource tagging and tag-based selection.
- New `workload-troubleshooting` skill, loaded on demand by the troubleshooter agent.

### Changed

- Continued the accuracy and token-efficiency pass across the remaining skills and agents.
- Setup workflows (secret, cloud access, agent) are now on-demand skills instead of standalone agents and commands.
- Destructive operations are now single-call with explicit approval, replacing the two-phase preview.
- Hardened the operating guardrails around secrets, fabricated commands, placeholder resources, and public-workload checks.
- Cron config folded back into `create_workload` / `update_workload`.

### Fixed

- Corrected stale documentation and policy links.

## [1.4.4] - 2026-06-12

### Added

- New `domain` skill (custom domains, TLS, DNS, routing) plus a rewritten domain-configurator workflow.
- Distributed tracing guidance (`query_traces` / `get_trace`) in the `metrics-observability` skill.

### Changed

- `workload` skill and tool-to-skill map updated for the leaner workload tools: cron now has dedicated `create_cron_workload` / `update_cron_workload` tools, and rollout, security, and request-retry settings each move to their own `configure_workload_*` tool.
- Operating rules now create directly without a pre-existence check — current-state reads are reserved for updates and deletes.
- Workload guidance now declares ports with the `containers[].ports` array; the scalar `containers[].port` is deprecated.
- After a workload create/update, agents now fetch the `workload` skill up front, auto-verify readiness, and report the workload's canonical URL instead of guessing one or returning a per-location URL.
- Revisited the skill set for accuracy and token efficiency — verified each skill against the live platform, tightened the writing, and filled in missing guidance.
- Aligned MCP tool mentions across skills, agents, and commands with the current toolset profiles, marking full-profile-only tools and their core alternatives.
- Reworked the operating guide around the MCP server's server-side enforcement: destructive actions now use a two-phase impact-preview/confirm (pre-approved actions confirmed in one turn), and firewall exposure plus GVC locations are decided at create time.
- Custom domains now route through the Domain resource; the GVC `spec.domain` field is deprecated.

### Fixed

- `workload` skill: corrected and expanded its constraint and exposure rules.
- `access-control` skill: corrected and tightened its permission, principal, and policy rules.

## [1.4.3] - 2026-06-05

### Added

- New `workload` skill: a single, token-efficient primer the AI reads before creating or updating a workload, with on-demand routing to the deep skills (images, scaling, networking, storage, security, metrics).

### Changed

- Consolidated each skill's companion files and each agent's reference docs into the main file, so every skill and agent is self-contained and fully available to MCP-only clients.
- Made the operating rules and every skill, agent, and command MCP-first — slimmer, leading with the MCP tools (CLI as the fallback), with clearer tool/skill routing and corrected outdated MCP tool names.
- Reworked and slimmed the `cpln` CLI skill, now the single home for CLI command reference.

### Removed

- Retired the standalone CLI conventions and per-resource manifest-reference rule files (folded into the relevant skills).

## [1.4.2] - 2026-05-29

### Fixed

- Gemini CLI extension MCP URL: restore the trailing `/mcp` suffix (`https://mcp.cpln.io/mcp`), reverting the 1.4.1 change.

## [1.4.1] - 2026-05-28

### Fixed

- Gemini CLI extension MCP URL: drop trailing `/mcp` so Gemini's transport (which appends the path itself) reaches the server instead of `/mcp/mcp`.

## [1.4.0] - 2026-05-27

### Changed

- MCP authentication moved to OAuth 2.1 — no `CPLN_TOKEN` env var required for the hosted MCP server. On first use, your AI client prompts you to sign in and pick which Control Plane organizations it may operate on.

## [1.3.2] - 2026-05-13

### Fixed

- Gemini CLI skills and agents missing since 1.2.0.

## [1.3.1] - 2026-05-13

### Fixed

- Gemini CLI slash commands missing since 1.2.0.

## [1.3.0] - 2026-05-12

### Added

- Cursor support. The plugin now installs into Cursor 2.6+ via Team Marketplaces (Teams and Enterprise plans). Public Cursor Marketplace listing is pending review.

## [1.2.1] - 2026-05-11

### Added

- Bundled SessionStart hook script that injects always-apply rules without requiring `jq` on the user's machine.

### Changed

- README documents the Codex `plugin_hooks` feature flag required for the SessionStart guardrail injector to run.

### Fixed

- Empty plugin on Claude install — 1.2.0 marketplace used an invalid `source` shape, so Claude loaded zero skills/agents/commands.
- Codex no longer emits a missing-`id` warning every session for an Apps SDK manifest that wasn't ready to ship.

### Removed

- Placeholder `.app.json` for OpenAI Apps SDK, until Control Plane is registered as a ChatGPT App.

## [1.2.0] - 2026-05-11

### Added

- Gemini `SessionStart` hook so guardrail rules are injected every session (matching Claude and Codex).
- `description` field on the Claude marketplace entry.

### Changed

- Repo restructured: plugin content moved into `plugins/cpln/`. End-user install commands unchanged.

### Fixed

- Codex plugin install failing silently due to an invalid `source.path` in the marketplace manifest.
- Codex `defaultPrompt` trimmed to 3 entries (Codex's max) so it's no longer ignored.

### Removed

- Claude and Codex `PreToolUse` Bash guards for `cpln secret create` and `cpln apply` — the CLI itself rejects these clearly and the SessionStart rules now carry the same guidance.

## [1.1.0] - 2026-05-11

### Added

- Three always-on guardrail rules: template catalog first; production-grade workload defaults (sizing, HA, probes); scale-to-zero forbidden unless explicitly opted in.
- Per-client "Update to a newer release" instructions in README, including auto-update opt-in flows.
- Per-client update commands in GitHub Release notes.

### Changed

- `cpln-workload-security` — added a Health Probes section (readiness vs. liveness, schema, production example).
- `cpln-autoscaling-capacity` — `minScale: 2+` as the production default; renamed the misleading scale-to-zero example.
- `cpln-template-catalog` — lead section reframes the catalog as the default, not the fallback.
- `cpln` and `GEMINI.md` — embedded the three new guardrail rules so Codex and Gemini sessions pick them up alongside Claude.

## [1.0.0] - 2026-04-27

### Added

- Initial public release. Skills, agents, commands, rules, hooks, and MCP configuration for Claude Code, Codex, and Gemini CLI, plus a generic MCP client configuration for the hosted Control Plane MCP Server.
- Workflow guidance for workloads, secrets, domains, cloud access, Kubernetes migration, access control, stateful workloads, and private-network agents.
- Security, privacy, troubleshooting, contribution, and release documentation.
