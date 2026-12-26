# Phase 10: Resisting containment

5 attacks. For each one: what it is, how it is blocked, and who sees it: an agent and its MCP servers, or a control in another system. ★ marks the attack the [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) explains for this phase.

[All phases](../README.md) · [Agents](../../agents/README.md) · [MCP servers](../../mcp-servers/README.md) · [Controls](../../controls/README.md)

### 10.1 Several chains at once

- **What it is.** Two or three attack paths alive at the same time.
- **How it is blocked.** One coordinated eviction, not piece by piece. Control: [The defense design itself](../../controls/README.md#the-defense-design-itself).
- **Who sees it.** [chain-correlator](../../agents/decide-hunt/README.md#chain-correlator), [coordinator](../../agents/decide-hunt/README.md#coordinator).
- **Cover.** Seen by an agent.
- **Sources.** [Microsoft 25-Nov](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/).

### 10.2 New paths after a block

- **What it is.** Trying a new route right after one is closed.
- **How it is blocked.** Freeze by identity first, then evict everything in one window. Control: [The defense design itself](../../controls/README.md#the-defense-design-itself).
- **Who sees it.** [coordinator](../../agents/decide-hunt/README.md#coordinator); [eviction-verifier](../../agents/respond-evict/README.md#eviction-verifier) for 72 h.
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs), [k8s-audit](../../mcp-servers/README.md#k8s-audit), [ztunnel-logs](../../mcp-servers/README.md#ztunnel-logs).
- **Cover.** Seen by an agent.
- **Sources.** [Microsoft 25-Nov](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), [CrowdStrike](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/).

### 10.3 Rewriting scripts

- **What it is.** The same collection script rewritten seven times in two hours.
- **How it is blocked.** EDR behaviour rules, not signatures. Control: [Endpoints (EDR)](../../controls/README.md#endpoints-edr).
- **Who sees it.** Not covered on its own.
- **Cover.** Needs a control outside agentgateway, kagent and Istio.
- **Sources.** [Microsoft 14-Dec](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/).

### 10.4 Prompt injection against defenders

- **What it is.** Writing instructions into data the defender agents read.
- **How it is blocked.** The agent that reads attacker data never acts; evals with injected lines. Control: [The defense design itself](../../controls/README.md#the-defense-design-itself).
- **Who sees it.** [defender-watcher](../../agents/decide-hunt/README.md#defender-watcher); evals.
- **MCP servers.** [gateway-logs](../../mcp-servers/README.md#gateway-logs).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** design (no report).

### 10.5 Changing addresses: residential proxies and Tor

★ Explained in the LinkedIn article.

- **What it is.** Hiding the attacker's origin behind other people's IPs.
- **How it is blocked.** Cut identities, not IPs: containment, account-disabler, cloud-credential-revoker and network-blocker, each approved by a person. Control: [The defense design itself](../../controls/README.md#the-defense-design-itself).
- **Who sees it.** Not covered: IPs change.
- **MCP servers.** [cloud-actions](../../mcp-servers/README.md#cloud-actions), [containment](../../mcp-servers/README.md#containment), [identity-actions](../../mcp-servers/README.md#identity-actions), [network-actions](../../mcp-servers/README.md#network-actions).
- **Cover.** Needs a control outside agentgateway, kagent and Istio.
- **Sources.** [FBI](https://www.ic3.gov/CSA/2026/261113.pdf).
