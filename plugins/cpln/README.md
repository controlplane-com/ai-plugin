# Control Plane

One platform to deploy and run apps, containers, virtual machines, databases, scheduled jobs, AI agents, and managed Kubernetes on AWS, GCP, Azure, Oracle Cloud, and your own hardware, from your assistant.

## Before you install

- A Control Plane account. Sign up at [console.cpln.io](https://console.cpln.io).
- Optional: the [`cpln` CLI](https://docs.controlplane.com/cli-reference/installation), for building from a local folder and for CI/CD.

After installing, sign in through your client's MCP settings. Your browser opens Control Plane, where you choose which organizations the assistant can reach. No API key is stored in the plugin.

## What it includes

- **MCP server** (`https://mcp.cpln.io/mcp`): deploy apps, add databases and domains, read logs and metrics, diagnose failures, and roll back.
- **Skills**: Control Plane knowledge for workloads, scaling, networking, secrets, storage, access control, CI/CD, and migration, loaded when a task needs them.
- **Agents**: one that troubleshoots workloads and one that migrates from Kubernetes, Docker Compose, or Helm.
- **Core rules**: the assistant says what a destructive action removes and waits for your approval, and never asks for secret values in the chat.

## Try it

- Build and deploy a simple web app for me on Control Plane.
- Why is my workload not starting? Check its logs and events.
- Add a Postgres database my app can connect to.

## Links

- [Documentation](https://docs.controlplane.com/ai/plugin)
- [Source and changelog](https://github.com/controlplane-com/ai-plugin)
- [Privacy policy](https://controlplane.com/privacy-policy) and [terms of use](https://controlplane.com/terms-of-use)
- Support: support@controlplane.com
