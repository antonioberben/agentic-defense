# Phase 2: Initial access

13 attacks. For each one: what it is, how it is blocked, and who sees it: an agent and its MCP servers, or a control in another system. ★ marks the attack the [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) explains for this phase.

[All phases](../README.md) · [Agents](../../agents/README.md) · [MCP servers](../../mcp-servers/README.md) · [Controls](../../controls/README.md)

### 2.1 Exploiting exposed applications

★ Explained in the LinkedIn article.

- **What it is.** Injection, file upload, SSRF, XXE or unsigned SAML on a public app.
- **How it is blocked.** Patching by exposure; WAF; no admin APIs on the internet. Control: [Applications and APIs](../../controls/README.md#applications-and-apis), [Exposure and patching](../../controls/README.md#exposure-and-patching).
- **Who sees it.** [oast-watcher](../../agents/recon-access/README.md#oast-watcher) when the exploit calls back; [webshell-watcher](../../agents/inside/README.md#webshell-watcher) after.
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs), [edr](../../mcp-servers/README.md#edr).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [FBI](https://www.ic3.gov/CSA/2026/261113.pdf), [CrowdStrike (83% of its ARTEX incidents)](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/).

### 2.2 N-day from a patch diff

- **What it is.** The agent compares the patched and vulnerable versions and writes the exploit.
- **How it is blocked.** Patch fast; virtual patching in the WAF. Control: [Applications and APIs](../../controls/README.md#applications-and-apis), [Exposure and patching](../../controls/README.md#exposure-and-patching).
- **Who sees it.** [oast-watcher](../../agents/recon-access/README.md#oast-watcher) (callback); the exploit itself looks like 2.1.
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [GTIG 16-Nov](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold).

### 2.3 Blind injection with an OAST callback

- **What it is.** A unique hostname planted in a payload; if the server resolves it, the attack worked.
- **How it is blocked.** Egress closed by default stops the HTTP callback; DNS lookups are logged. Control: [Network and egress](../../controls/README.md#network-and-egress).
- **Who sees it.** [oast-watcher](../../agents/recon-access/README.md#oast-watcher): the company's own resolver looks up `*.oast.me`.
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/).

### 2.4 Leaked secrets in code

- **What it is.** Keys found in public repos, CI logs or buckets and used within minutes.
- **How it is blocked.** Secret scanning with push protection; short-lived credentials. Control: [Source control and supply chain](../../controls/README.md#source-control-and-supply-chain).
- **Who sees it.** [code-access-watcher](../../agents/recon-access/README.md#code-access-watcher); [cloud-watcher](../../agents/inside/README.md#cloud-watcher) when the key is used.
- **MCP servers.** [cloud-audit](../../mcp-servers/README.md#cloud-audit), [scm-audit](../../mcp-servers/README.md#scm-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 5-Nov (5 minutes from GitHub to Key Vault)](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/).

### 2.5 Password spraying

- **What it is.** A few common passwords against many accounts.
- **How it is blocked.** Account lockout (it stopped ARTEX: 98% lockouts, no access); phishing-resistant MFA. Control: [Identity provider](../../controls/README.md#identity-provider).
- **Who sees it.** [identity-watcher](../../agents/recon-access/README.md#identity-watcher) (spraying that succeeds).
- **MCP servers.** [idp-audit](../../mcp-servers/README.md#idp-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 21-Oct](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/).

### 2.6 Device code phishing

- **What it is.** Tricking a user into approving a device login for the attacker.
- **How it is blocked.** Block device code flow with Conditional Access. Control: [Identity provider](../../controls/README.md#identity-provider).
- **Who sees it.** [identity-watcher](../../agents/recon-access/README.md#identity-watcher) (IdP audit).
- **MCP servers.** [idp-audit](../../mcp-servers/README.md#idp-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [CrowdStrike 10-Dec](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/).

### 2.7 Adversary in the middle (AiTM)

- **What it is.** A proxy that steals the session cookie after MFA.
- **How it is blocked.** Phishing-resistant MFA (FIDO2). Control: [Identity provider](../../controls/README.md#identity-provider).
- **Who sees it.** [identity-watcher](../../agents/recon-access/README.md#identity-watcher) (session from a new place).
- **MCP servers.** [idp-audit](../../mcp-servers/README.md#idp-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Decepticon (evilginx2)](https://github.com/BitterSecurity/Decepticon) (tool documentation).

### 2.8 Supply chain through an updater

- **What it is.** A vendor's software updater used to push payloads to many customers.
- **How it is blocked.** Signed and verified updaters; allowlisting of what they run. Control: [Source control and supply chain](../../controls/README.md#source-control-and-supply-chain).
- **Who sees it.** [supply-chain-watcher](../../agents/recon-access/README.md#supply-chain-watcher): an updater that starts script interpreters (EDR).
- **MCP servers.** [edr](../../mcp-servers/README.md#edr).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 14-Dec (1,000+ devices)](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/).

### 2.9 Hijacked AI backends

- **What it is.** Using someone else's exposed Ollama or LLM server as the attacker's engine.
- **How it is blocked.** Never expose model servers without auth. Control: [AI endpoints and models](../../controls/README.md#ai-endpoints-and-models).
- **Who sees it.** Not covered (it is the victim's server being used).
- **Cover.** Needs a control outside agentgateway, kagent and Istio.
- **Sources.** [Zenity](https://labs.zenity.io/post/bring-your-own-agent-hijacking-exposed-ai-backends-to-power-offensive-operations).

### 2.10 Trusted third-party app

- **What it is.** A multi-tenant OAuth app of a supplier used to reach many tenants.
- **How it is blocked.** Least privilege for third-party apps; review consents. Control: [Identity provider](../../controls/README.md#identity-provider).
- **Who sees it.** [identity-watcher](../../agents/recon-access/README.md#identity-watcher).
- **MCP servers.** [idp-audit](../../mcp-servers/README.md#idp-audit).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Microsoft 21-Oct](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/).

### 2.11 Brute force on the gateway

- **What it is.** Bursts of logins against an API or AI gateway.
- **How it is blocked.** Rate limits and API keys at the gateway. Control: [Applications and APIs](../../controls/README.md#applications-and-apis).
- **Who sees it.** [gateway-abuse-watcher](../../agents/recon-access/README.md#gateway-abuse-watcher) (401 and 429 counts).
- **MCP servers.** [gateway-logs](../../mcp-servers/README.md#gateway-logs).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [ReversingLabs](https://www.reversinglabs.com/blog/threat-researchers-notebook-detection-strategies-for-artex-and-related-forks).

### 2.12 API object sweeps (BOLA)

- **What it is.** One identity walking through other users' object IDs.
- **How it is blocked.** Authorization per object in the application. Control: [Applications and APIs](../../controls/README.md#applications-and-apis).
- **Who sees it.** [api-abuse-watcher](../../agents/recon-access/README.md#api-abuse-watcher) (gateway log).
- **MCP servers.** [gateway-logs](../../mcp-servers/README.md#gateway-logs).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [OWASP API1](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/), [Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI) (tool documentation).

### 2.13 Sign-up bursts and GraphQL introspection

- **What it is.** Mass account creation and asking an API to describe itself.
- **How it is blocked.** Rate limits; introspection off in production. Control: [Applications and APIs](../../controls/README.md#applications-and-apis).
- **Who sees it.** [api-abuse-watcher](../../agents/recon-access/README.md#api-abuse-watcher).
- **MCP servers.** [gateway-logs](../../mcp-servers/README.md#gateway-logs).
- **Cover.** Needs a control outside agentgateway, kagent and Istio; seen by an agent.
- **Sources.** [Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI) (tool documentation).
