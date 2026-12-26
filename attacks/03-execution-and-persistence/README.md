# Phase 3: Execution and persistence

7 attacks. For each one: what it is, how it is blocked, and who sees it: an agent and its MCP servers, or a control in another system. ★ marks the attack the [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) explains for this phase.

[All phases](../README.md) · [Agents](../../agents/README.md) · [MCP servers](../../mcp-servers/README.md) · [Controls](../../controls/README.md)

### 3.1 Web shells in series

★ Explained in the LinkedIn article.

- **What it is.** Writing scripts to the web root until one runs.
- **How it is blocked.** Read-only web roots; EDR in block mode. Control: [Applications and APIs](../../controls/README.md#applications-and-apis), [Endpoints (EDR)](../../controls/README.md#endpoints-edr).
- **Who sees it.** [webshell-watcher](../../agents/inside/README.md#webshell-watcher): a web server process that starts a shell (EDR).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks).

### 3.2 Admin APIs and consoles

- **What it is.** Running commands through Kudu, SCM or the victim's own management console.
- **How it is blocked.** Admin APIs only from trusted networks. Control: [Applications and APIs](../../controls/README.md#applications-and-apis).
- **Who sees it.** [exec-watcher](../../agents/inside/README.md#exec-watcher) (in Kubernetes); [cloud-watcher](../../agents/inside/README.md#cloud-watcher).
- **MCP servers.** [cloud-audit](../../mcp-servers/README.md#cloud-audit), [k8s-audit](../../mcp-servers/README.md#k8s-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [FBI](https://www.ic3.gov/CSA/2026/261113.pdf), [CrowdStrike 10-Dec](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/).

### 3.3 Startup folder and GPO

- **What it is.** A script in every user's Startup or a GPO path that runs at logon.
- **How it is blocked.** Script allowlisting in user-writable paths. Control: [Windows and Active Directory](../../controls/README.md#windows-and-active-directory).
- **Who sees it.** [supply-chain-watcher](../../agents/recon-access/README.md#supply-chain-watcher), drift on endpoints (EDR).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 14-Dec](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/).

### 3.4 New cloud accounts and app credentials

- **What it is.** An IAM user or a new secret on an app, valid for years.
- **How it is blocked.** Privileged identity management; alerts on new credentials. Control: [Identity provider](../../controls/README.md#identity-provider).
- **Who sees it.** [identity-watcher](../../agents/recon-access/README.md#identity-watcher); [drift-watcher](../../agents/inside/README.md#drift-watcher) in Kubernetes.
- **MCP servers.** [idp-audit](../../mcp-servers/README.md#idp-audit), [k8s-api](../../mcp-servers/README.md#k8s-api).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG 16-Nov](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold).

### 3.5 Objects that are not in Git

- **What it is.** A RoleBinding, CronJob, webhook or service account created by hand.
- **How it is blocked.** GitOps; least-privilege RBAC. Control: [Kubernetes](../../controls/README.md#kubernetes).
- **Who sees it.** [drift-watcher](../../agents/inside/README.md#drift-watcher) (cluster against Git).
- **MCP servers.** [k8s-api](../../mcp-servers/README.md#k8s-api).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** design (no report).

### 3.6 Removing other attackers' shells

- **What it is.** Cleaning up competitors to keep the host.
- **How it is blocked.** Same as 3.1. Control: [Applications and APIs](../../controls/README.md#applications-and-apis), [Endpoints (EDR)](../../controls/README.md#endpoints-edr).
- **Who sees it.** Not covered on its own.
- **Cover.** Needs a control outside agentgateway, kagent and Istio.
- **Sources.** [GTIG 16-Nov](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold).

### 3.7 Exec into a pod

- **What it is.** `pods/exec` or a pod with the node's filesystem mounted.
- **How it is blocked.** Pod Security Admission; RBAC without exec. Control: [Kubernetes](../../controls/README.md#kubernetes).
- **Who sees it.** [exec-watcher](../../agents/inside/README.md#exec-watcher) (Kubernetes audit).
- **MCP servers.** [k8s-audit](../../mcp-servers/README.md#k8s-audit).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Darkmoon playbook](https://github.com/ASCIT31/Dark-Moon) (tool documentation), [Wiz](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks).
