# Lateral movement, exfiltration and C2

Attack phases: 7-9. 8 agents. Each folder holds the agent's kagent configuration (`agent.yaml`: namespace, harness, model, MCP servers, template and agent) and, where they exist, its own evals.

[All agents](../README.md) · [MCP servers](../../mcp-servers/README.md) · [Shared evals](../../evals/README.md) · [Attacks](../../attacks/README.md)

### lateral-watcher

A pair of workload identities that never talked before.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [ztunnel-logs](../../mcp-servers/README.md#ztunnel-logs): `find_new_spiffe_pairs`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: a new pair is a set difference; a model later, to triage pairs against deploys |
| Attacks | [7.8](../../attacks/07-lateral-movement/README.md#78-service-to-service-with-a-stolen-identity) Service to service with a stolen identity |
| Configuration | [lateral-watcher/agent.yaml](lateral-watcher/agent.yaml) |
| Evals | [evals.yaml](lateral-watcher/evals.yaml): its own cases, plus [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml) |

### kubelet-access-watcher

Calls to the kubelet port 10250 from anything that is not the control plane.

| | |
|---|---|
| Where | network (any) |
| MCP servers and tools | [network-flows](../../mcp-servers/README.md#network-flows): `find_kubelet_access`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: a port and source rule |
| Attacks | [6.4](../../attacks/06-privilege-escalation/README.md#64-node-to-control-plane) Node to control plane, [7.9](../../attacks/07-lateral-movement/README.md#79-kubelet-access) Kubelet access |
| Configuration | [kubelet-access-watcher/agent.yaml](kubelet-access-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### internal-scan-watcher

One pod or host touching many internal addresses on SMB, RDP, SSH or database ports within minutes.

| | |
|---|---|
| Where | network (any) |
| MCP servers and tools | [network-flows](../../mcp-servers/README.md#network-flows): `find_internal_fanout`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: a fan-out count |
| Attacks | [4.4](../../attacks/04-internal-mapping/README.md#44-internal-network-scan) Internal network scan, [7.12](../../attacks/07-lateral-movement/README.md#712-a-pod-as-a-springboard) A pod as a springboard |
| Configuration | [internal-scan-watcher/agent.yaml](internal-scan-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### host-lateral-watcher

Server-to-server logons the hosts never had before: WinRM, PsExec, NTLM, or one SSH key used on many hosts.

| | |
|---|---|
| Where | Windows and AD, servers and endpoints |
| MCP servers and tools | [windows-events](../../mcp-servers/README.md#windows-events): `find_remote_logons`; [edr](../../mcp-servers/README.md#edr): `find_ssh_fanout`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: a baseline of logon pairs |
| Attacks | [5.5](../../attacks/05-credential-theft/README.md#55-linux-password-file) Linux password file, [5.6](../../attacks/05-credential-theft/README.md#56-ssh-private-keys) SSH private keys, [5.7](../../attacks/05-credential-theft/README.md#57-ssh-agent-hijacking) SSH agent hijacking, [7.1](../../attacks/07-lateral-movement/README.md#71-pass-the-hash) Pass-the-hash, [7.2](../../attacks/07-lateral-movement/README.md#72-pass-the-ticket) Pass-the-ticket, [7.5](../../attacks/07-lateral-movement/README.md#75-winrm-and-psexec) WinRM and PsExec, [7.6](../../attacks/07-lateral-movement/README.md#76-ssh-with-reused-credentials) SSH with reused credentials, [7.7](../../attacks/07-lateral-movement/README.md#77-proxychains-over-ssh) ProxyChains over SSH |
| Configuration | [host-lateral-watcher/agent.yaml](host-lateral-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### egress-watcher

A workload that is not AI resolving an LLM API.

| | |
|---|---|
| Where | DNS (any) |
| MCP servers and tools | [dns-logs](../../mcp-servers/README.md#dns-logs): `find_llm_egress`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: a list of LLM API hosts |
| Attacks | [8.6](../../attacks/08-collection-and-exfiltration/README.md#86-calling-an-llm-from-inside) Calling an LLM from inside |
| Configuration | [egress-watcher/agent.yaml](egress-watcher/agent.yaml) |
| Evals | [evals.yaml](egress-watcher/evals.yaml): its own cases, plus [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml) |

### callback-watcher

Tunnel, OAST and webhook names in DNS; blocked flows to raw IPs and high ports; tunnel tools such as Chisel or a reverse SSH session on a host or pod.

| | |
|---|---|
| Where | DNS (any), network (any), servers and endpoints |
| MCP servers and tools | [dns-logs](../../mcp-servers/README.md#dns-logs): `find_callback_lookups`; [network-flows](../../mcp-servers/README.md#network-flows): `find_blocked_flows`; [edr](../../mcp-servers/README.md#edr): `find_tunnel_processes`; [threat-intel](../../mcp-servers/README.md#threat-intel): `lookup_offensive_indicator`, `is_authorized_test`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | agent: joins DNS, flows, processes and threat intel |
| Attacks | [7.12](../../attacks/07-lateral-movement/README.md#712-a-pod-as-a-springboard) A pod as a springboard, [8.4](../../attacks/08-collection-and-exfiltration/README.md#84-chunked-https-post) Chunked HTTPS POST, [9.1](../../attacks/09-command-and-control/README.md#91-c2-frameworks) C2 frameworks, [9.2](../../attacks/09-command-and-control/README.md#92-tunnels) Tunnels, [9.3](../../attacks/09-command-and-control/README.md#93-webhook-and-oast-services) Webhook and OAST services |
| Configuration | [callback-watcher/agent.yaml](callback-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### beacon-watcher

The same domain looked up at regular intervals, like a heartbeat.

| | |
|---|---|
| Where | DNS (any) |
| MCP servers and tools | [dns-logs](../../mcp-servers/README.md#dns-logs): `find_dns_beacons`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 15 min |
| Agent or scheduled job | job: periodicity is statistics |
| Attacks | [9.1](../../attacks/09-command-and-control/README.md#91-c2-frameworks) C2 frameworks, [9.4](../../attacks/09-command-and-control/README.md#94-heartbeat-lookups) Heartbeat lookups |
| Configuration | [beacon-watcher/agent.yaml](beacon-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### collection-watcher

One identity reading far more distinct records than usual.

| | |
|---|---|
| Where | web and APIs (any) |
| MCP servers and tools | [gateway-logs](../../mcp-servers/README.md#gateway-logs): `count_distinct_reads_by_identity`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 15 min |
| Agent or scheduled job | job: a baseline per identity |
| Attacks | [8.1](../../attacks/08-collection-and-exfiltration/README.md#81-mass-reads) Mass reads |
| Configuration | [collection-watcher/agent.yaml](collection-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |
