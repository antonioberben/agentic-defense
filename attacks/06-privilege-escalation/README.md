# Phase 6: Privilege escalation

6 attacks. For each one: what it is, how it is blocked, and who sees it: an agent and its MCP servers, or a control in another system. ★ marks the attack the [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) explains for this phase.

[All phases](../README.md) · [Agents](../../agents/README.md) · [MCP servers](../../mcp-servers/README.md) · [Controls](../../controls/README.md)

### 6.1 Self-assigned admin roles

- **What it is.** An app or account that grants itself a global admin role.
- **How it is blocked.** Privileged identity management; restrict app registration. Control: [Identity provider](../../controls/README.md#identity-provider).
- **Who sees it.** [identity-watcher](../../agents/recon-access/README.md#identity-watcher) (credential plus role in under an hour).
- **MCP servers.** [idp-audit](../../mcp-servers/README.md#idp-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 25-Nov](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/).

### 6.2 Certificate template abuse (AD CS)

★ Explained in the LinkedIn article.

- **What it is.** Requesting a certificate that lets you log in as someone else.
- **How it is blocked.** Audit templates; CA approval for risky enrolments. Control: [Windows and Active Directory](../../controls/README.md#windows-and-active-directory).
- **Who sees it.** [ad-watcher](../../agents/inside/README.md#ad-watcher).
- **MCP servers.** [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks), [Group-IB](https://www.group-ib.com/blog/cybersuperman-ai-agent/), [FBI](https://www.ic3.gov/CSA/2026/261113.pdf).

### 6.3 Privileged pods

- **What it is.** A pod that runs privileged or mounts the node, to take the node.
- **How it is blocked.** Pod Security Admission baseline or restricted. Control: [Kubernetes](../../controls/README.md#kubernetes).
- **Who sees it.** [k8s-recon-watcher](../../agents/inside/README.md#k8s-recon-watcher), [exec-watcher](../../agents/inside/README.md#exec-watcher).
- **MCP servers.** [k8s-audit](../../mcp-servers/README.md#k8s-audit).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Wiz](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks).

### 6.4 Node to control plane

- **What it is.** From a node's kubelet credentials to cluster-admin.
- **How it is blocked.** No standing admin; RBAC review. Control: [Kubernetes](../../controls/README.md#kubernetes).
- **Who sees it.** [kubelet-access-watcher](../../agents/lateral-exfil-c2/README.md#kubelet-access-watcher).
- **MCP servers.** [network-flows](../../mcp-servers/README.md#network-flows).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Wiz](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks).

### 6.5 Sandbox escape

- **What it is.** Escaping a model sandbox through a known CVE.
- **How it is blocked.** Patch. Control: [Exposure and patching](../../controls/README.md#exposure-and-patching).
- **Who sees it.** Not covered.
- **Cover.** Needs a control outside agentgateway, kagent and Istio.
- **Sources.** [GTIG 16-Nov](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold).

### 6.6 sudo abuse on Linux

- **What it is.** Trying sudo and sudoedit to become root.
- **How it is blocked.** Patch sudo; minimal sudoers. Control: [Exposure and patching](../../controls/README.md#exposure-and-patching), [Linux and macOS](../../controls/README.md#linux-and-macos).
- **Who sees it.** [host-integrity-watcher](../../agents/credentials/README.md#host-integrity-watcher) (sudo used in a new way, host logs).
- **MCP servers.** [host-logs](../../mcp-servers/README.md#host-logs).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 21-Dec](https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/).
