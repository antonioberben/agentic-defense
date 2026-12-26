# Phase 8: Collection and exfiltration

6 attacks. For each one: what it is, how it is blocked, and who sees it: an agent and its MCP servers, or a control in another system. ★ marks the attack the [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) explains for this phase.

[All phases](../README.md) · [Agents](../../agents/README.md) · [MCP servers](../../mcp-servers/README.md) · [Controls](../../controls/README.md)

### 8.1 Mass reads

★ Explained in the LinkedIn article.

- **What it is.** One identity reading many more records than usual.
- **How it is blocked.** Least privilege on reads; authorization per object. Control: [Applications and APIs](../../controls/README.md#applications-and-apis).
- **Who sees it.** [collection-watcher](../../agents/lateral-exfil-c2/README.md#collection-watcher) (gateway log).
- **MCP servers.** [gateway-logs](../../mcp-servers/README.md#gateway-logs).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks).

### 8.2 Mailbox and blob reads

- **What it is.** Bulk reads of mail and storage.
- **How it is blocked.** Least privilege; DLP. Control: [Cloud](../../controls/README.md#cloud).
- **Who sees it.** [cloud-watcher](../../agents/inside/README.md#cloud-watcher).
- **MCP servers.** [cloud-audit](../../mcp-servers/README.md#cloud-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [CrowdStrike 29-Oct](https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/).

### 8.3 Staging

- **What it is.** Gathering files in one folder before sending them.
- **How it is blocked.** EDR. Control: [Endpoints (EDR)](../../controls/README.md#endpoints-edr).
- **Who sees it.** EDR.
- **Cover.** Needs a control outside agentgateway, kagent and Istio.
- **Sources.** [Microsoft 14-Dec](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/).

### 8.4 Chunked HTTPS POST

- **What it is.** Sending data out in pieces of up to 100,000 characters.
- **How it is blocked.** Egress closed by default. Control: [Network and egress](../../controls/README.md#network-and-egress).
- **Who sees it.** [callback-watcher](../../agents/lateral-exfil-c2/README.md#callback-watcher) (blocked flows).
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs), [edr](../../mcp-servers/README.md#edr), [network-flows](../../mcp-servers/README.md#network-flows), [threat-intel](../../mcp-servers/README.md#threat-intel).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Microsoft 14-Dec](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/).

### 8.5 Volumes and snapshots

- **What it is.** Copying disks or snapshots to read them elsewhere.
- **How it is blocked.** No volumes or snapshots outside IaC. Control: [Cloud](../../controls/README.md#cloud).
- **Who sees it.** Not covered.
- **Cover.** Needs a control outside agentgateway, kagent and Istio.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), [FBI](https://www.ic3.gov/CSA/2026/261113.pdf).

### 8.6 Calling an LLM from inside

- **What it is.** The attacker's agent calls its own model from the victim's network.
- **How it is blocked.** Egress closed; model traffic only through the gateway. Control: [Network and egress](../../controls/README.md#network-and-egress), [AI endpoints and models](../../controls/README.md#ai-endpoints-and-models).
- **Who sees it.** [egress-watcher](../../agents/lateral-exfil-c2/README.md#egress-watcher) (a workload that is not AI resolving an LLM API).
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [FBI indicator](https://www.ic3.gov/CSA/2026/261113.pdf).
