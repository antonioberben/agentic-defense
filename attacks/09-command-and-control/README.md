# Phase 9: Command and control

4 attacks. For each one: what it is, how it is blocked, and who sees it: an agent and its MCP servers, or a control in another system. ★ marks the attack the [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) explains for this phase.

[All phases](../README.md) · [Agents](../../agents/README.md) · [MCP servers](../../mcp-servers/README.md) · [Controls](../../controls/README.md)

### 9.1 C2 frameworks

- **What it is.** Cobalt Strike, Sliver, Havoc, AdaptixC2, VShell.
- **How it is blocked.** Egress closed by default. Control: [Network and egress](../../controls/README.md#network-and-egress).
- **Who sees it.** [beacon-watcher](../../agents/lateral-exfil-c2/README.md#beacon-watcher); [callback-watcher](../../agents/lateral-exfil-c2/README.md#callback-watcher).
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs), [edr](../../mcp-servers/README.md#edr), [network-flows](../../mcp-servers/README.md#network-flows), [threat-intel](../../mcp-servers/README.md#threat-intel).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [Talos](https://blog.talosintelligence.com/artex-and-beyond/), [Decepticon](https://github.com/BitterSecurity/Decepticon) (tool documentation).

### 9.2 Tunnels

★ Explained in the LinkedIn article.

- **What it is.** Chisel, ngrok, reverse SSH, SoftEther.
- **How it is blocked.** Egress closed; block tunnel services by DNS. Control: [Network and egress](../../controls/README.md#network-and-egress).
- **Who sees it.** [callback-watcher](../../agents/lateral-exfil-c2/README.md#callback-watcher) (tunnel process + blocked flow).
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs), [edr](../../mcp-servers/README.md#edr), [network-flows](../../mcp-servers/README.md#network-flows), [threat-intel](../../mcp-servers/README.md#threat-intel).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [FBI](https://www.ic3.gov/CSA/2026/261113.pdf), [CrowdStrike](https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/), [Group-IB](https://www.group-ib.com/blog/cybersuperman-ai-agent/).

### 9.3 Webhook and OAST services

- **What it is.** webhook.site and similar as a mailbox for orders and output.
- **How it is blocked.** Egress closed. Control: [Network and egress](../../controls/README.md#network-and-egress).
- **Who sees it.** [callback-watcher](../../agents/lateral-exfil-c2/README.md#callback-watcher) (names in DNS).
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs), [edr](../../mcp-servers/README.md#edr), [network-flows](../../mcp-servers/README.md#network-flows), [threat-intel](../../mcp-servers/README.md#threat-intel).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** [GTIG (491 webhook.site URLs)](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks).

### 9.4 Heartbeat lookups

- **What it is.** The same domain looked up at regular intervals.
- **How it is blocked.** Egress closed. Control: [Network and egress](../../controls/README.md#network-and-egress).
- **Who sees it.** [beacon-watcher](../../agents/lateral-exfil-c2/README.md#beacon-watcher) (DNS log).
- **MCP servers.** [dns-logs](../../mcp-servers/README.md#dns-logs).
- **Cover.** Blocked by the platform with nobody watching; seen by an agent.
- **Sources.** design (no report).
