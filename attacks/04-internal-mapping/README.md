# Phase 4: Internal mapping

6 attacks. For each one: what it is, how it is blocked, and who sees it: an agent and its MCP servers, or a control in another system. ★ marks the attack the [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) explains for this phase.

[All phases](../README.md) · [Agents](../../agents/README.md) · [MCP servers](../../mcp-servers/README.md) · [Controls](../../controls/README.md)

### 4.1 Active Directory enumeration

★ Explained in the LinkedIn article.

- **What it is.** Reading 110,000+ directory objects, LAPS and certificate templates.
- **How it is blocked.** Least privilege on directory reads; decoy accounts. Control: [Windows and Active Directory](../../controls/README.md#windows-and-active-directory).
- **Who sees it.** [canary-watcher](../../agents/credentials/README.md#canary-watcher) (decoy account logons) and [ad-watcher](../../agents/inside/README.md#ad-watcher) (what usually follows), from Windows events.
- **MCP servers.** [cloud-audit](../../mcp-servers/README.md#cloud-audit), [k8s-audit](../../mcp-servers/README.md#k8s-audit), [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), [FBI](https://www.ic3.gov/CSA/2026/261113.pdf).

### 4.2 Hosts without EDR

- **What it is.** Asking which machines have no endpoint sensor, to attack those.
- **How it is blocked.** EDR on 100% of servers; tamper protection. Control: [Endpoints (EDR)](../../controls/README.md#endpoints-edr).
- **Who sees it.** [ad-watcher](../../agents/inside/README.md#ad-watcher); coverage reports.
- **MCP servers.** [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [CrowdStrike 29-Oct and 10-Dec](https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/).

### 4.3 Kubernetes permission enumeration

- **What it is.** Asking the API what a token can do, in bursts.
- **How it is blocked.** Least privilege; decoys. Control: [Kubernetes](../../controls/README.md#kubernetes).
- **Who sees it.** [k8s-recon-watcher](../../agents/inside/README.md#k8s-recon-watcher) (Kubernetes audit).
- **MCP servers.** [k8s-audit](../../mcp-servers/README.md#k8s-audit).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Darkmoon](https://github.com/ASCIT31/Dark-Moon) (tool documentation).

### 4.4 Internal network scan

- **What it is.** Scanning an internal /24 from a foothold (264 seconds in one case).
- **How it is blocked.** Egress allow-list from workloads to internal networks; segmentation. Control: [Network and egress](../../controls/README.md#network-and-egress).
- **Who sees it.** [internal-scan-watcher](../../agents/lateral-exfil-c2/README.md#internal-scan-watcher) (flow logs).
- **MCP servers.** [network-flows](../../mcp-servers/README.md#network-flows).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Group-IB](https://www.group-ib.com/blog/cybersuperman-ai-agent/).

### 4.5 Reading logs that should not be read

- **What it is.** An identity that never reads logs queries them, looking for secrets.
- **How it is blocked.** RBAC on logs: only the pipeline and named people. Control: [Logs](../../controls/README.md#logs).
- **Who sees it.** [log-access-watcher](../../agents/credentials/README.md#log-access-watcher) (audit + log backend query audit).
- **MCP servers.** [k8s-audit](../../mcp-servers/README.md#k8s-audit), [log-store](../../mcp-servers/README.md#log-store).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** design (no report).

### 4.6 Touching decoys

- **What it is.** Reading a fake secret, key or MCP tool that nobody legitimate uses.
- **How it is blocked.** Plant decoys. Control: [The defense design itself](../../controls/README.md#the-defense-design-itself).
- **Who sees it.** [canary-watcher](../../agents/credentials/README.md#canary-watcher): decoy secrets in Kubernetes, decoy cloud keys and decoy domain accounts.
- **MCP servers.** [cloud-audit](../../mcp-servers/README.md#cloud-audit), [k8s-audit](../../mcp-servers/README.md#k8s-audit), [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), [CrowdStrike](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/).
