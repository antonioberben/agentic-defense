# Credentials

Attack phases: 5. 6 agents. Each folder holds the agent's kagent configuration (`agent.yaml`: namespace, harness, model, MCP servers, template and agent) and, where they exist, its own evals.

[All agents](../README.md) · [MCP servers](../../mcp-servers/README.md) · [Shared evals](../../evals/README.md) · [Attacks](../../attacks/README.md)

### secrets-sweep-watcher

One identity reading secrets in 10+ namespaces in 30 min.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [k8s-audit](../../mcp-servers/README.md#k8s-audit): `count_secret_reads`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: a count across namespaces |
| Attacks | [5.12](../../attacks/05-credential-theft/README.md#512-mass-key-vault-reads) Mass key vault reads |
| Configuration | [secrets-sweep-watcher/agent.yaml](secrets-sweep-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### token-misuse-watcher

A service account token used outside its pod.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [k8s-audit](../../mcp-servers/README.md#k8s-audit): `find_token_misuse`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: the token says which pod it belongs to |
| Attacks | [5.11](../../attacks/05-credential-theft/README.md#511-service-account-tokens) Service account tokens |
| Configuration | [token-misuse-watcher/agent.yaml](token-misuse-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### canary-watcher

Anyone touching a decoy: a fake secret, API key, cloud key, domain account or MCP tool.

| | |
|---|---|
| Where | Kubernetes, cloud, Windows and AD |
| MCP servers and tools | [k8s-audit](../../mcp-servers/README.md#k8s-audit): `find_decoy_hits`; [cloud-audit](../../mcp-servers/README.md#cloud-audit): `find_decoy_key_use`; [windows-events](../../mcp-servers/README.md#windows-events): `find_decoy_account_logons`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: any touch of a decoy is the alert |
| Attacks | [4.1](../../attacks/04-internal-mapping/README.md#41-active-directory-enumeration) Active Directory enumeration, [4.6](../../attacks/04-internal-mapping/README.md#46-touching-decoys) Touching decoys |
| Configuration | [canary-watcher/agent.yaml](canary-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### host-integrity-watcher

On Linux: a read of /etc/shadow (auditd). On Linux and macOS: a new SSH key added, sudo used in a way it never was.

| | |
|---|---|
| Where | Linux and macOS |
| MCP servers and tools | [host-logs](../../mcp-servers/README.md#host-logs): `find_shadow_reads`, `find_new_ssh_keys`, `find_sudo_abuse`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: file and command rules over the host logs |
| Attacks | [5.5](../../attacks/05-credential-theft/README.md#55-linux-password-file) Linux password file, [5.6](../../attacks/05-credential-theft/README.md#56-ssh-private-keys) SSH private keys, [6.6](../../attacks/06-privilege-escalation/README.md#66-sudo-abuse-on-linux) sudo abuse on Linux |
| Configuration | [host-integrity-watcher/agent.yaml](host-integrity-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### log-access-watcher

Someone reading logs who never did: pods/log from an unexpected identity, or unusual queries on the log backend.

| | |
|---|---|
| Where | Kubernetes, logs (any) |
| MCP servers and tools | [k8s-audit](../../mcp-servers/README.md#k8s-audit): `find_log_reads`; [log-store](../../mcp-servers/README.md#log-store): `find_unusual_log_queries`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: an allow-list of who reads logs |
| Attacks | [4.5](../../attacks/04-internal-mapping/README.md#45-reading-logs-that-should-not-be-read) Reading logs that should not be read |
| Configuration | [log-access-watcher/agent.yaml](log-access-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### log-secrets-watcher

Passwords, tokens and keys written into logs, found before an attacker reads them.

| | |
|---|---|
| Where | logs (any) |
| MCP servers and tools | [log-store](../../mcp-servers/README.md#log-store): `find_secrets_in_logs`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: secret scanners exist; a model only to drop test values |
| Attacks | [5.13](../../attacks/05-credential-theft/README.md#513-secrets-in-logs) Secrets in logs |
| Configuration | [log-secrets-watcher/agent.yaml](log-secrets-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |
