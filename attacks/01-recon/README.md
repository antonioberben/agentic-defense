# Phase 1: Recon

5 attacks. For each one: what it is, how it is blocked, and who sees it: an agent and its MCP servers, or a control in another system. ★ marks the attack the [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) explains for this phase.

[All phases](../README.md) · [Agents](../../agents/README.md) · [MCP servers](../../mcp-servers/README.md) · [Controls](../../controls/README.md)

### 1.1 Burst scanning

★ Explained in the LinkedIn article.

- **What it is.** Hundreds of paths and ports probed in bursts of 2 to 25 seconds.
- **How it is blocked.** Publish nothing administrative; rate limits; errors without detail. Control: [Applications and APIs](../../controls/README.md#applications-and-apis).
- **Who sees it.** [burst-watcher](../../agents/recon-access/README.md#burst-watcher): 100+ distinct paths and 50+ errors in 60 s from one source (gateway log).
- **MCP servers.** [gateway-logs](../../mcp-servers/README.md#gateway-logs).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/).

### 1.2 JavaScript, source map and Swagger harvesting

- **What it is.** Downloading the front-end code and API docs to list every endpoint.
- **How it is blocked.** Do not publish source maps or API docs; authenticate the docs. Control: [Applications and APIs](../../controls/README.md#applications-and-apis).
- **Who sees it.** [burst-watcher](../../agents/recon-access/README.md#burst-watcher) (same burst pattern).
- **MCP servers.** [gateway-logs](../../mcp-servers/README.md#gateway-logs).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [ReversingLabs](https://www.reversinglabs.com/blog/threat-researchers-notebook-detection-strategies-for-artex-and-related-forks).

### 1.3 Asset search engines

- **What it is.** Shodan, Censys, FOFA and similar to find exposed services before touching them.
- **How it is blocked.** An inventory of everything exposed, partners and legacy included. Control: [Exposure and patching](../../controls/README.md#exposure-and-patching).
- **Who sees it.** Nothing to see: it happens outside.
- **Cover.** Needs a control outside agentgateway, kagent and Istio.
- **Sources.** [RedAmon](https://github.com/samugit83/redamon) (tool documentation), [ycode code](https://github.com/2561769445/ycode-auto-pentest) (tool documentation).

### 1.4 Probing AI endpoints

- **What it is.** Looking for MCP servers, model APIs and LLM gateway panels.
- **How it is blocked.** Admin interfaces on localhost; authentication on every AI endpoint. Control: [AI endpoints and models](../../controls/README.md#ai-endpoints-and-models).
- **Who sees it.** [ai-surface-watcher](../../agents/recon-access/README.md#ai-surface-watcher) (gateway log + threat intel).
- **MCP servers.** [gateway-logs](../../mcp-servers/README.md#gateway-logs), [threat-intel](../../mcp-servers/README.md#threat-intel).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [ReversingLabs](https://www.reversinglabs.com/blog/threat-researchers-notebook-detection-strategies-for-artex-and-related-forks), [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks).

### 1.5 Cloud permission mapping

- **What it is.** Listing what a found credential can do (prowler, pacu, ScoutSuite).
- **How it is blocked.** Least privilege on read permissions. Control: [Cloud](../../controls/README.md#cloud).
- **Who sees it.** [cloud-watcher](../../agents/inside/README.md#cloud-watcher) (cloud audit).
- **MCP servers.** [cloud-audit](../../mcp-servers/README.md#cloud-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [HexStrike](https://github.com/0x4m4/hexstrike-ai) (tool documentation), [Pentest-AI](https://github.com/0xSteph/pentest-ai) (tool documentation).
