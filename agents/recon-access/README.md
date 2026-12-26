# Recon and initial access

Attack phases: 1-2. 8 agents. Each folder holds the agent's kagent configuration (`agent.yaml`: namespace, harness, model, MCP servers, template and agent) and, where they exist, its own evals.

[All agents](../README.md) · [MCP servers](../../mcp-servers/README.md) · [Shared evals](../../evals/README.md) · [Attacks](../../attacks/README.md)

### burst-watcher

Recon bursts: 100+ distinct paths and 50+ 4xx in 60 s from one source (Microsoft threshold).

| | |
|---|---|
| Where | web and APIs (any) |
| MCP servers and tools | [gateway-logs](../../mcp-servers/README.md#gateway-logs): `count_http_bursts`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: the threshold is in the tool |
| Attacks | [1.1](../../attacks/01-recon/README.md#11-burst-scanning) Burst scanning, [1.2](../../attacks/01-recon/README.md#12-javascript-source-map-and-swagger-harvesting) JavaScript, source map and Swagger harvesting |
| Configuration | [burst-watcher/agent.yaml](burst-watcher/agent.yaml) |
| Evals | [evals.yaml](burst-watcher/evals.yaml): its own cases, plus [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml) |

### oast-watcher

A blind injection that worked: a workload resolves an OAST callback domain.

| | |
|---|---|
| Where | DNS (any) |
| MCP servers and tools | [dns-logs](../../mcp-servers/README.md#dns-logs): `find_oast_lookups`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: a known suffix list decides |
| Attacks | [2.1](../../attacks/02-initial-access/README.md#21-exploiting-exposed-applications) Exploiting exposed applications, [2.2](../../attacks/02-initial-access/README.md#22-n-day-from-a-patch-diff) N-day from a patch diff, [2.3](../../attacks/02-initial-access/README.md#23-blind-injection-with-an-oast-callback) Blind injection with an OAST callback |
| Configuration | [oast-watcher/agent.yaml](oast-watcher/agent.yaml) |
| Evals | [evals.yaml](oast-watcher/evals.yaml): its own cases, plus [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml) |

### identity-watcher

Spraying that succeeds, a service principal that fails then succeeds, a new credential plus a role in under 1 h.

| | |
|---|---|
| Where | identity |
| MCP servers and tools | [idp-audit](../../mcp-servers/README.md#idp-audit): `find_sp_error_success`, `find_cred_plus_role`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: the sequences are rules |
| Attacks | [2.5](../../attacks/02-initial-access/README.md#25-password-spraying) Password spraying, [2.6](../../attacks/02-initial-access/README.md#26-device-code-phishing) Device code phishing, [2.7](../../attacks/02-initial-access/README.md#27-adversary-in-the-middle-aitm) Adversary in the middle (AiTM), [2.10](../../attacks/02-initial-access/README.md#210-trusted-third-party-app) Trusted third-party app, [3.4](../../attacks/03-execution-and-persistence/README.md#34-new-cloud-accounts-and-app-credentials) New cloud accounts and app credentials, [6.1](../../attacks/06-privilege-escalation/README.md#61-self-assigned-admin-roles) Self-assigned admin roles |
| Configuration | [identity-watcher/agent.yaml](identity-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### code-access-watcher

Source code and secrets harvested before a white-box attack.

| | |
|---|---|
| Where | source control |
| MCP servers and tools | [scm-audit](../../mcp-servers/README.md#scm-audit): `find_repo_sweeps`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 15 min |
| Agent or scheduled job | job: a count over the audit log |
| Attacks | [2.4](../../attacks/02-initial-access/README.md#24-leaked-secrets-in-code) Leaked secrets in code |
| Configuration | [code-access-watcher/agent.yaml](code-access-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### supply-chain-watcher

A software updater that launches script interpreters or writes to Startup.

| | |
|---|---|
| Where | servers and endpoints |
| MCP servers and tools | [edr](../../mcp-servers/README.md#edr): `find_updater_spawns`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: a process-tree rule |
| Attacks | [2.8](../../attacks/02-initial-access/README.md#28-supply-chain-through-an-updater) Supply chain through an updater, [3.3](../../attacks/03-execution-and-persistence/README.md#33-startup-folder-and-gpo) Startup folder and GPO, [5.4](../../attacks/05-credential-theft/README.md#54-browser-dpapi-and-credential-manager) Browser, DPAPI and Credential Manager |
| Configuration | [supply-chain-watcher/agent.yaml](supply-chain-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### ai-surface-watcher

Strangers probing your MCP and model endpoints.

| | |
|---|---|
| Where | web and APIs (any) |
| MCP servers and tools | [gateway-logs](../../mcp-servers/README.md#gateway-logs): `find_ai_surface_probes`; [threat-intel](../../mcp-servers/README.md#threat-intel): `lookup_offensive_indicator`, `is_authorized_test`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | agent: weighs probes against threat intel and the test calendar |
| Attacks | [1.4](../../attacks/01-recon/README.md#14-probing-ai-endpoints) Probing AI endpoints |
| Configuration | [ai-surface-watcher/agent.yaml](ai-surface-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### gateway-abuse-watcher

Brute force against the gateway: bursts of 401 and 429.

| | |
|---|---|
| Where | web and APIs (any) |
| MCP servers and tools | [gateway-logs](../../mcp-servers/README.md#gateway-logs): `count_gateway_auth_failures`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 1 min |
| Agent or scheduled job | job: a count of 401 and 429 |
| Attacks | [2.11](../../attacks/02-initial-access/README.md#211-brute-force-on-the-gateway) Brute force on the gateway |
| Configuration | [gateway-abuse-watcher/agent.yaml](gateway-abuse-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |

### api-abuse-watcher

One identity walking through other users' object IDs, sign-up bursts, GraphQL introspection.

| | |
|---|---|
| Where | web and APIs (any) |
| MCP servers and tools | [gateway-logs](../../mcp-servers/README.md#gateway-logs): `find_bola_sweeps`, `find_signup_bursts`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min |
| Agent or scheduled job | job: the sweep pattern is a rule |
| Attacks | [2.12](../../attacks/02-initial-access/README.md#212-api-object-sweeps-bola) API object sweeps (BOLA), [2.13](../../attacks/02-initial-access/README.md#213-sign-up-bursts-and-graphql-introspection) Sign-up bursts and GraphQL introspection |
| Configuration | [api-abuse-watcher/agent.yaml](api-abuse-watcher/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |
