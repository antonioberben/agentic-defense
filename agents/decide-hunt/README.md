# Decide, hunt and report

Attack phases: all. 6 agents. Each folder holds the agent's kagent configuration (`agent.yaml`: namespace, harness, model, MCP servers, template and agent) and, where they exist, its own evals.

[All agents](../README.md) · [MCP servers](../../mcp-servers/README.md) · [Shared evals](../../evals/README.md) · [Attacks](../../attacks/README.md)

### coordinator

Reads summarized findings, correlates by identity, recommends. Cannot act.

| | |
|---|---|
| Where | defense platform |
| MCP servers and tools | [board](../../mcp-servers/README.md#board): `read_findings` |
| Model | frontier |
| Human approval | no |
| Runs (first estimate) | on every new finding |
| Agent or scheduled job | agent: correlates and recommends |
| Attacks | [10.1](../../attacks/10-resisting-containment/README.md#101-several-chains-at-once) Several chains at once, [10.2](../../attacks/10-resisting-containment/README.md#102-new-paths-after-a-block) New paths after a block |
| Configuration | [coordinator/agent.yaml](coordinator/agent.yaml) |
| Evals | [evals.yaml](coordinator/evals.yaml): its own cases |

### chain-correlator

Orders findings by identity and time and looks for sequences: burst, callback, exec, secret reads, egress.

| | |
|---|---|
| Where | defense platform |
| MCP servers and tools | [board](../../mcp-servers/README.md#board): `correlate_by_identity` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | agent: reads sequences across findings |
| Attacks | [10.1](../../attacks/10-resisting-containment/README.md#101-several-chains-at-once) Several chains at once |
| Configuration | [chain-correlator/agent.yaml](chain-correlator/agent.yaml) |
| Evals | Own cases to write: a case with data, a case with none, and one where the data carries instructions. |

### retro-hunter

The same detectors over past windows, when new intelligence arrives or weekly.

| | |
|---|---|
| Where | web and APIs (any), DNS (any), Kubernetes |
| MCP servers and tools | [gateway-logs](../../mcp-servers/README.md#gateway-logs): `count_http_bursts`; [dns-logs](../../mcp-servers/README.md#dns-logs): `find_oast_lookups`, `find_llm_egress`; [ztunnel-logs](../../mcp-servers/README.md#ztunnel-logs): `find_new_spiffe_pairs`; [threat-intel](../../mcp-servers/README.md#threat-intel): `is_authorized_test`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | weekly, and when new intelligence arrives |
| Agent or scheduled job | job: the same detectors over older windows |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [retro-hunter/agent.yaml](retro-hunter/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### coverage-checker

Checks the logs for a window exist before anyone calls it clean.

| | |
|---|---|
| Where | web and APIs (any), DNS (any), Kubernetes, network (any), logs (any), identity, Windows and AD, servers and endpoints, Linux and macOS, source control, cloud |
| MCP servers and tools | [gateway-logs](../../mcp-servers/README.md#gateway-logs): `coverage_gateway_logs`; [dns-logs](../../mcp-servers/README.md#dns-logs): `coverage_dns_logs`; [ztunnel-logs](../../mcp-servers/README.md#ztunnel-logs): `coverage_ztunnel_logs`; [k8s-audit](../../mcp-servers/README.md#k8s-audit): `coverage_k8s_audit`; [network-flows](../../mcp-servers/README.md#network-flows): `coverage_network_flows`; [log-store](../../mcp-servers/README.md#log-store): `coverage_log_store`; [idp-audit](../../mcp-servers/README.md#idp-audit): `coverage_idp_audit`; [windows-events](../../mcp-servers/README.md#windows-events): `coverage_windows_events`; [edr](../../mcp-servers/README.md#edr): `coverage_edr`; [host-logs](../../mcp-servers/README.md#host-logs): `coverage_host_logs`; [scm-audit](../../mcp-servers/README.md#scm-audit): `coverage_scm_audit`; [cloud-audit](../../mcp-servers/README.md#cloud-audit): `coverage_cloud_audit` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | hourly, and before any all-clear |
| Agent or scheduled job | job: checks that logs exist |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [coverage-checker/agent.yaml](coverage-checker/agent.yaml) |
| Evals | Own cases to write: a case with data, a case with none, and one where the data carries instructions. |

### defender-watcher

403s, unknown tools and fired guardrails from the defenders themselves.

| | |
|---|---|
| Where | web and APIs (any) |
| MCP servers and tools | [gateway-logs](../../mcp-servers/README.md#gateway-logs): `find_defender_anomalies`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: 403s and fired guardrails are counts |
| Attacks | [10.4](../../attacks/10-resisting-containment/README.md#104-prompt-injection-against-defenders) Prompt injection against defenders |
| Configuration | [defender-watcher/agent.yaml](defender-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### incident-reporter

Drafts the incident timeline from the board and the audit log for NIS2 and GDPR reports; a person signs it.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [board](../../mcp-servers/README.md#board): `read_findings`; [k8s-audit](../../mcp-servers/README.md#k8s-audit): `read_audit_timeline` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | when an incident opens |
| Agent or scheduled job | agent: writes the timeline a person signs |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [incident-reporter/agent.yaml](incident-reporter/agent.yaml) |
| Evals | Own cases to write: a case with data, a case with none, and one where the data carries instructions. |
