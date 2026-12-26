# Phase 5: Credential theft

14 attacks. For each one: what it is, how it is blocked, and who sees it: an agent and its MCP servers, or a control in another system. ★ marks the attack the [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) explains for this phase.

[All phases](../README.md) · [Agents](../../agents/README.md) · [MCP servers](../../mcp-servers/README.md) · [Controls](../../controls/README.md)

### 5.1 Kerberoasting

★ Explained in the LinkedIn article.

- **What it is.** Asking a Windows domain for service tickets and cracking them offline.
- **How it is blocked.** gMSA and long passwords for service accounts; AES only. Control: [Windows and Active Directory](../../controls/README.md#windows-and-active-directory).
- **Who sees it.** [ad-watcher](../../agents/inside/README.md#ad-watcher) (event 4769 with RC4).
- **MCP servers.** [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks).

### 5.2 AS-REP roasting

- **What it is.** The same, against accounts without pre-authentication.
- **How it is blocked.** Require Kerberos pre-authentication. Control: [Windows and Active Directory](../../controls/README.md#windows-and-active-directory).
- **Who sees it.** [ad-watcher](../../agents/inside/README.md#ad-watcher).
- **MCP servers.** [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Group-IB](https://www.group-ib.com/blog/cybersuperman-ai-agent/), [ycode](https://github.com/2561769445/ycode-auto-pentest) (tool documentation).

### 5.3 DCSync

★ Explained in the LinkedIn article.

- **What it is.** Pretending to be a domain controller to copy every password hash.
- **How it is blocked.** Few accounts with replication rights. Control: [Windows and Active Directory](../../controls/README.md#windows-and-active-directory).
- **Who sees it.** [ad-watcher](../../agents/inside/README.md#ad-watcher) (replication from a non-DC).
- **MCP servers.** [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks).

### 5.4 Browser, DPAPI and Credential Manager

- **What it is.** Stealing saved logins and cookies from a workstation or server.
- **How it is blocked.** EDR; no saved credentials on servers. Control: [Endpoints (EDR)](../../controls/README.md#endpoints-edr).
- **Who sees it.** EDR ([supply-chain-watcher](../../agents/recon-access/README.md#supply-chain-watcher) family).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 14-Dec](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/).

### 5.5 Linux password file

- **What it is.** Copying `/etc/shadow` and cracking the hashes.
- **How it is blocked.** EDR on Linux; strong hashes; no password logins. Control: [Endpoints (EDR)](../../controls/README.md#endpoints-edr), [Linux and macOS](../../controls/README.md#linux-and-macos).
- **Who sees it.** [host-integrity-watcher](../../agents/credentials/README.md#host-integrity-watcher): the password file read (host logs); [host-lateral-watcher](../../agents/lateral-exfil-c2/README.md#host-lateral-watcher) for the reuse that follows.
- **MCP servers.** [edr](../../mcp-servers/README.md#edr), [host-logs](../../mcp-servers/README.md#host-logs), [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [MITRE ATT&CK S9069 (ARTEX)](https://attack.mitre.org/software/S9069/), [Microsoft 21-Dec](https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/).

### 5.6 SSH private keys

- **What it is.** Taking keys and the list of known hosts to log in elsewhere.
- **How it is blocked.** Short-lived SSH certificates instead of static keys. Control: [Linux and macOS](../../controls/README.md#linux-and-macos).
- **Who sees it.** [host-integrity-watcher](../../agents/credentials/README.md#host-integrity-watcher) (a new SSH key added); [host-lateral-watcher](../../agents/lateral-exfil-c2/README.md#host-lateral-watcher) (one key on many hosts).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr), [host-logs](../../mcp-servers/README.md#host-logs), [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 14-Dec](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/), [Wiz](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks).

### 5.7 SSH agent hijacking

- **What it is.** Using a logged-in user's SSH agent socket to reach other hosts.
- **How it is blocked.** No agent forwarding. Control: [Linux and macOS](../../controls/README.md#linux-and-macos).
- **Who sees it.** [host-lateral-watcher](../../agents/lateral-exfil-c2/README.md#host-lateral-watcher).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr), [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [MITRE T1563.001](https://attack.mitre.org/techniques/T1563/001/).

### 5.8 Kerberos tickets on Linux and macOS

- **What it is.** Stealing ticket caches or keytabs from machines joined to the domain.
- **How it is blocked.** Keytabs readable only by root; short ticket lifetimes. Control: [Linux and macOS](../../controls/README.md#linux-and-macos).
- **Who sees it.** [ad-watcher](../../agents/inside/README.md#ad-watcher) (use of the ticket).
- **MCP servers.** [windows-events](../../mcp-servers/README.md#windows-events).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [MITRE T1558.005](https://attack.mitre.org/techniques/T1558/005/), [Mandiant](https://cloud.google.com/blog/topics/threat-intelligence/kerberos-tickets-on-linux-red-teams).

### 5.9 macOS Keychain

- **What it is.** Dumping the Keychain with a captured password.
- **How it is blocked.** EDR; no shared admin passwords. Control: [Endpoints (EDR)](../../controls/README.md#endpoints-edr).
- **Who sees it.** EDR on Macs.
- **Cover.** Needs a control outside agentgateway, kagent and Istio.
- **Sources.** [Microsoft 16-Apr (human campaign)](https://www.microsoft.com/en-us/security/blog/2026/04/16/dissecting-sapphire-sleets-macos-intrusion-from-lure-to-compromise/).

### 5.10 Cloud metadata credentials

- **What it is.** SSRF or a shell reads the instance's credentials from the metadata service.
- **How it is blocked.** IMDSv2; block metadata from pods; cloud-credential-revoker disables the stolen key. Control: [Cloud](../../controls/README.md#cloud).
- **Who sees it.** [cloud-watcher](../../agents/inside/README.md#cloud-watcher) (credentials used outside the cloud).
- **MCP servers.** [cloud-actions](../../mcp-servers/README.md#cloud-actions), [cloud-audit](../../mcp-servers/README.md#cloud-audit).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Microsoft 25-Nov](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/), [Wiz](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks).

### 5.11 Service account tokens

- **What it is.** A token copied from one pod and used from another place.
- **How it is blocked.** Bound, short-lived tokens; no token when the pod does not need it. Control: [Kubernetes](../../controls/README.md#kubernetes).
- **Who sees it.** [token-misuse-watcher](../../agents/credentials/README.md#token-misuse-watcher) (audit: the token names its pod).
- **MCP servers.** [k8s-audit](../../mcp-servers/README.md#k8s-audit).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Darkmoon](https://github.com/ASCIT31/Dark-Moon) (tool documentation), [Wiz](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks).

### 5.12 Mass key vault reads

- **What it is.** Hundreds of secret reads in minutes.
- **How it is blocked.** Least privilege on vaults. Control: [Cloud](../../controls/README.md#cloud).
- **Who sees it.** [cloud-watcher](../../agents/inside/README.md#cloud-watcher); [secrets-sweep-watcher](../../agents/credentials/README.md#secrets-sweep-watcher) in Kubernetes.
- **MCP servers.** [cloud-audit](../../mcp-servers/README.md#cloud-audit), [k8s-audit](../../mcp-servers/README.md#k8s-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 21-Oct](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/).

### 5.13 Secrets in logs

- **What it is.** Passwords and tokens an application wrote into its logs.
- **How it is blocked.** Mask secrets in the log collector; rotate. Control: [Logs](../../controls/README.md#logs).
- **Who sees it.** [log-secrets-watcher](../../agents/credentials/README.md#log-secrets-watcher).
- **MCP servers.** [log-store](../../mcp-servers/README.md#log-store).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** design (no report).

### 5.14 Model provider keys

- **What it is.** Stealing an API key for a model from a workload.
- **How it is blocked.** Keys only inside the gateway. Control: [AI endpoints and models](../../controls/README.md#ai-endpoints-and-models).
- **Who sees it.** Nothing to steal: agents hold no key.
- **Cover.** Blocked by the platform with nobody watching.
- **Sources.** design (no report).
