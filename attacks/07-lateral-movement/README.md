# Phase 7: Lateral movement

12 attacks. For each one: what it is, how it is blocked, and who sees it: an agent and its MCP servers, or a control in another system. ★ marks the attack the [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) explains for this phase.

[All phases](../README.md) · [Agents](../../agents/README.md) · [MCP servers](../../mcp-servers/README.md) · [Controls](../../controls/README.md)

### 7.1 Pass-the-hash

- **What it is.** Logging in with a stolen password hash, without the password.
- **How it is blocked.** EDR (it blocked ARTEX at the domain controllers); less NTLM; host-isolator and account-disabler, approved by a person. Control: [Endpoints (EDR)](../../controls/README.md#endpoints-edr).
- **Who sees it.** [host-lateral-watcher](../../agents/lateral-exfil-c2/README.md#host-lateral-watcher) (Windows logons).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr), [endpoint-actions](../../mcp-servers/README.md#endpoint-actions), [identity-actions](../../mcp-servers/README.md#identity-actions), [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), [FBI](https://www.ic3.gov/CSA/2026/261113.pdf).

### 7.2 Pass-the-ticket

- **What it is.** The same with a stolen Kerberos ticket.
- **How it is blocked.** EDR; short ticket lifetimes. Control: [Endpoints (EDR)](../../controls/README.md#endpoints-edr).
- **Who sees it.** [host-lateral-watcher](../../agents/lateral-exfil-c2/README.md#host-lateral-watcher).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr), [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), [FBI](https://www.ic3.gov/CSA/2026/261113.pdf).

### 7.3 Golden ticket

- **What it is.** Forging tickets with the domain's master key (krbtgt).
- **How it is blocked.** Reset krbtgt twice after a suspected compromise. Control: [Windows and Active Directory](../../controls/README.md#windows-and-active-directory).
- **Who sees it.** [ad-watcher](../../agents/inside/README.md#ad-watcher).
- **MCP servers.** [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [CrowdStrike 10-Dec](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/).

### 7.4 Kerberos and NTLM relay

- **What it is.** Capturing an authentication and replaying it to another server.
- **How it is blocked.** SMB and LDAP signing enforced. Control: [Windows and Active Directory](../../controls/README.md#windows-and-active-directory).
- **Who sees it.** [ad-watcher](../../agents/inside/README.md#ad-watcher).
- **MCP servers.** [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), [Unit 42](https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks/).

### 7.5 WinRM and PsExec

- **What it is.** Remote command execution between Windows servers.
- **How it is blocked.** Segmentation; JIT access. Control: [Windows and Active Directory](../../controls/README.md#windows-and-active-directory), [Network and egress](../../controls/README.md#network-and-egress).
- **Who sees it.** [host-lateral-watcher](../../agents/lateral-exfil-c2/README.md#host-lateral-watcher).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr), [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 25-Nov](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), [ExtraHop](https://www.extrahop.com/blog/new-frameworks-familiar-tools-examining-agentic-offensive-framework-infrastructure).

### 7.6 SSH with reused credentials

★ Explained in the LinkedIn article.

- **What it is.** The same password or key opening many Linux servers.
- **How it is blocked.** Short-lived SSH certificates; no SSH out of application servers. Control: [Linux and macOS](../../controls/README.md#linux-and-macos), [Network and egress](../../controls/README.md#network-and-egress).
- **Who sees it.** [host-lateral-watcher](../../agents/lateral-exfil-c2/README.md#host-lateral-watcher) (SSH fan-out).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr), [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 25-Nov and 21-Dec](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/).

### 7.7 ProxyChains over SSH

- **What it is.** Chaining SSH hops to operate servers deep inside.
- **How it is blocked.** Bastion only; no SSH between application servers. Control: [Network and egress](../../controls/README.md#network-and-egress).
- **Who sees it.** [host-lateral-watcher](../../agents/lateral-exfil-c2/README.md#host-lateral-watcher).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr), [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [TrendAI](https://www.trendaisecurity.com/en-us/resources-insights/trendai-security-blog/vibe-hacking-two-ai-augmented-campaigns-target-government-and-financial-sectors-in-latin-america).

### 7.8 Service to service with a stolen identity

- **What it is.** A workload calling another it never called before.
- **How it is blocked.** Identity on every connection, deny by default (mesh). Control: [Kubernetes](../../controls/README.md#kubernetes).
- **Who sees it.** [lateral-watcher](../../agents/lateral-exfil-c2/README.md#lateral-watcher) (new identity pairs in the mesh log).
- **MCP servers.** [ztunnel-logs](../../mcp-servers/README.md#ztunnel-logs).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** design (no report).

### 7.9 Kubelet access

- **What it is.** Calling the node agent on port 10250.
- **How it is blocked.** Only the control plane reaches the kubelet. Control: [Kubernetes](../../controls/README.md#kubernetes).
- **Who sees it.** [kubelet-access-watcher](../../agents/lateral-exfil-c2/README.md#kubelet-access-watcher).
- **MCP servers.** [network-flows](../../mcp-servers/README.md#network-flows).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Darkmoon](https://github.com/ASCIT31/Dark-Moon) (tool documentation).

### 7.10 Database linked servers

- **What it is.** One database login reaching 16 of 23 linked servers with no new credentials.
- **How it is blocked.** Audit linked servers; least privilege on database logins. Control: [Databases](../../controls/README.md#databases).
- **Who sees it.** Not covered.
- **Cover.** Needs a control outside agentgateway, kagent and Istio.
- **Sources.** [Group-IB](https://www.group-ib.com/blog/cybersuperman-ai-agent/).

### 7.11 Cloud control plane

- **What it is.** Moving through cloud APIs (Run Command, SSM) instead of the network.
- **How it is blocked.** Limit command-execution permissions. Control: [Cloud](../../controls/README.md#cloud).
- **Who sees it.** [cloud-watcher](../../agents/inside/README.md#cloud-watcher).
- **MCP servers.** [cloud-audit](../../mcp-servers/README.md#cloud-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [CrowdStrike 10-Dec](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/).

### 7.12 A pod as a springboard

- **What it is.** A tunnel out of a compromised pod into the internal network.
- **How it is blocked.** Default-deny egress; allow-list to on-prem. Control: [Network and egress](../../controls/README.md#network-and-egress), [Kubernetes](../../controls/README.md#kubernetes).
- **Who sees it.** [callback-watcher](../../agents/lateral-exfil-c2/README.md#callback-watcher), [internal-scan-watcher](../../agents/lateral-exfil-c2/README.md#internal-scan-watcher).
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs), [edr](../../mcp-servers/README.md#edr), [network-flows](../../mcp-servers/README.md#network-flows), [threat-intel](../../mcp-servers/README.md#threat-intel).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Group-IB](https://www.group-ib.com/blog/cybersuperman-ai-agent/).
