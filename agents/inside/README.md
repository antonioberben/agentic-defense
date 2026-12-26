# Persistence, mapping and escalation

Attack phases: 3, 4, 6. 6 agents. Each folder holds the agent's kagent configuration (`agent.yaml`: namespace, harness, model, MCP servers, template and agent) and, where they exist, its own evals.

[All agents](../README.md) · [MCP servers](../../mcp-servers/README.md) · [Shared evals](../../evals/README.md) · [Attacks](../../attacks/README.md)

### drift-watcher

Anything in the cluster that is not in Git: RoleBindings, service accounts, CronJobs, webhooks, policies.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [k8s-api](../../mcp-servers/README.md#k8s-api): `diff_cluster_vs_git`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 15 min |
| Agent or scheduled job | job: a diff against Git |
| Attacks | [3.4](../../attacks/03-execution-and-persistence/README.md#34-new-cloud-accounts-and-app-credentials) New cloud accounts and app credentials, [3.5](../../attacks/03-execution-and-persistence/README.md#35-objects-that-are-not-in-git) Objects that are not in Git |
| Configuration | [drift-watcher/agent.yaml](drift-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### exec-watcher

pods/exec and hostPath pods created by non-system identities.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [k8s-audit](../../mcp-servers/README.md#k8s-audit): `find_exec_and_hostpath`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: an audit-log rule |
| Attacks | [3.2](../../attacks/03-execution-and-persistence/README.md#32-admin-apis-and-consoles) Admin APIs and consoles, [3.7](../../attacks/03-execution-and-persistence/README.md#37-exec-into-a-pod) Exec into a pod, [6.3](../../attacks/06-privilege-escalation/README.md#63-privileged-pods) Privileged pods |
| Configuration | [exec-watcher/agent.yaml](exec-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### k8s-recon-watcher

Permission enumeration bursts, privileged or docker.sock pods.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [k8s-audit](../../mcp-servers/README.md#k8s-audit): `count_rbac_probes`, `find_risky_pods`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: counts and a pod spec check |
| Attacks | [4.3](../../attacks/04-internal-mapping/README.md#43-kubernetes-permission-enumeration) Kubernetes permission enumeration, [6.3](../../attacks/06-privilege-escalation/README.md#63-privileged-pods) Privileged pods |
| Configuration | [k8s-recon-watcher/agent.yaml](k8s-recon-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### ad-watcher

Kerberoasting, DCSync and certificate template abuse in Active Directory.

| | |
|---|---|
| Where | Windows and AD |
| MCP servers and tools | [windows-events](../../mcp-servers/README.md#windows-events): `find_kerberoast`, `find_dcsync`, `find_adcs_abuse`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: event-ID rules |
| Attacks | [4.1](../../attacks/04-internal-mapping/README.md#41-active-directory-enumeration) Active Directory enumeration, [4.2](../../attacks/04-internal-mapping/README.md#42-hosts-without-edr) Hosts without EDR, [5.1](../../attacks/05-credential-theft/README.md#51-kerberoasting) Kerberoasting, [5.2](../../attacks/05-credential-theft/README.md#52-as-rep-roasting) AS-REP roasting, [5.3](../../attacks/05-credential-theft/README.md#53-dcsync) DCSync, [5.8](../../attacks/05-credential-theft/README.md#58-kerberos-tickets-on-linux-and-macos) Kerberos tickets on Linux and macOS, [6.2](../../attacks/06-privilege-escalation/README.md#62-certificate-template-abuse-ad-cs) Certificate template abuse (AD CS), [7.3](../../attacks/07-lateral-movement/README.md#73-golden-ticket) Golden ticket, [7.4](../../attacks/07-lateral-movement/README.md#74-kerberos-and-ntlm-relay) Kerberos and NTLM relay |
| Configuration | [ad-watcher/agent.yaml](ad-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### cloud-watcher

Mass secret reads across key vaults, new cloud accounts and role grants.

| | |
|---|---|
| Where | cloud |
| MCP servers and tools | [cloud-audit](../../mcp-servers/README.md#cloud-audit): `find_vault_sweeps`, `find_iam_changes`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: counts over the cloud audit |
| Attacks | [1.5](../../attacks/01-recon/README.md#15-cloud-permission-mapping) Cloud permission mapping, [2.4](../../attacks/02-initial-access/README.md#24-leaked-secrets-in-code) Leaked secrets in code, [3.2](../../attacks/03-execution-and-persistence/README.md#32-admin-apis-and-consoles) Admin APIs and consoles, [5.10](../../attacks/05-credential-theft/README.md#510-cloud-metadata-credentials) Cloud metadata credentials, [5.12](../../attacks/05-credential-theft/README.md#512-mass-key-vault-reads) Mass key vault reads, [7.11](../../attacks/07-lateral-movement/README.md#711-cloud-control-plane) Cloud control plane, [8.2](../../attacks/08-collection-and-exfiltration/README.md#82-mailbox-and-blob-reads) Mailbox and blob reads |
| Configuration | [cloud-watcher/agent.yaml](cloud-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### webshell-watcher

A web server process that starts a shell or writes scripts to the web root.

| | |
|---|---|
| Where | servers and endpoints |
| MCP servers and tools | [edr](../../mcp-servers/README.md#edr): `find_webserver_spawns`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: a process-tree rule |
| Attacks | [2.1](../../attacks/02-initial-access/README.md#21-exploiting-exposed-applications) Exploiting exposed applications, [3.1](../../attacks/03-execution-and-persistence/README.md#31-web-shells-in-series) Web shells in series |
| Configuration | [webshell-watcher/agent.yaml](webshell-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |
