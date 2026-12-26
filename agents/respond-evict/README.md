# Respond and evict

Attack phases: 10. 17 agents. Each folder holds the agent's kagent configuration (`agent.yaml`: namespace, harness, model, MCP servers, template and agent) and, where they exist, its own evals.

[All agents](../README.md) · [MCP servers](../../mcp-servers/README.md) · [Shared evals](../../evals/README.md) · [Attacks](../../attacks/README.md)

### containment

Cuts one workload identity off every mesh destination (Istio DENY by SPIFFE principal).

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [containment](../../mcp-servers/README.md#containment): `quarantine_workload` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | when a human approves |
| Agent or scheduled job | job: one approved line, one call: a parser does it |
| Attacks | [10.5](../../attacks/10-resisting-containment/README.md#105-changing-addresses-residential-proxies-and-tor) Changing addresses: residential proxies and Tor |
| Configuration | [containment/agent.yaml](containment/agent.yaml) |
| Evals | [evals.yaml](containment/evals.yaml): its own cases, plus [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml) |

### pod-isolator

Quarantines a pod with a label a NetworkPolicy denies, and keeps it for forensics.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [containment](../../mcp-servers/README.md#containment): `isolate_pod` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | when a human approves |
| Agent or scheduled job | job: one approved line, one call |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [pod-isolator/agent.yaml](pod-isolator/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### credential-revoker

Invalidates the tokens bound to a compromised pod, after the evidence is saved.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [credentials](../../mcp-servers/README.md#credentials): `revoke_workload_tokens` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | when a human approves |
| Agent or scheduled job | job: one approved line, one call |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [credential-revoker/agent.yaml](credential-revoker/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### agent-kill-switch

Denies a defender agent that went wrong, by its identity in the gateway.

| | |
|---|---|
| Where | defense platform |
| MCP servers and tools | [kill-switch](../../mcp-servers/README.md#kill-switch): `deny_agent` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | when a human approves |
| Agent or scheduled job | job: one approved line, one call |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [agent-kill-switch/agent.yaml](agent-kill-switch/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### release

Lifts a quarantine or a host isolation after review. Never the agent that set it.

| | |
|---|---|
| Where | Kubernetes, servers and endpoints |
| MCP servers and tools | [containment](../../mcp-servers/README.md#containment): `release_quarantine`; [endpoint-actions](../../mcp-servers/README.md#endpoint-actions): `release_host` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | when a human approves |
| Agent or scheduled job | job: one approved line, one call |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [release/agent.yaml](release/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### account-disabler

Disables a compromised account in the identity provider or Active Directory, and revokes its sessions in the identity provider.

| | |
|---|---|
| Where | identity |
| MCP servers and tools | [identity-actions](../../mcp-servers/README.md#identity-actions): `disable_account`, `revoke_sessions` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | when a human approves |
| Agent or scheduled job | job: one approved line, one call |
| Attacks | [7.1](../../attacks/07-lateral-movement/README.md#71-pass-the-hash) Pass-the-hash, [10.5](../../attacks/10-resisting-containment/README.md#105-changing-addresses-residential-proxies-and-tor) Changing addresses: residential proxies and Tor |
| Configuration | [account-disabler/agent.yaml](account-disabler/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### host-isolator

Isolates a compromised server, VM or workstation from the network through the endpoint protection console.

| | |
|---|---|
| Where | servers and endpoints |
| MCP servers and tools | [endpoint-actions](../../mcp-servers/README.md#endpoint-actions): `isolate_host` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | when a human approves |
| Agent or scheduled job | job: one approved line, one call |
| Attacks | [7.1](../../attacks/07-lateral-movement/README.md#71-pass-the-hash) Pass-the-hash |
| Configuration | [host-isolator/agent.yaml](host-isolator/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### cloud-credential-revoker

Disables a stolen cloud access key and attaches a deny-all policy to the identity.

| | |
|---|---|
| Where | cloud |
| MCP servers and tools | [cloud-actions](../../mcp-servers/README.md#cloud-actions): `disable_access_key`, `attach_deny_all` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | when a human approves |
| Agent or scheduled job | job: one approved line, one call |
| Attacks | [5.10](../../attacks/05-credential-theft/README.md#510-cloud-metadata-credentials) Cloud metadata credentials, [10.5](../../attacks/10-resisting-containment/README.md#105-changing-addresses-residential-proxies-and-tor) Changing addresses: residential proxies and Tor |
| Configuration | [cloud-credential-revoker/agent.yaml](cloud-credential-revoker/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### network-blocker

Adds a block rule in the WAF, or an outbound block in the firewall, a network ACL or a security group that allows deny rules.

| | |
|---|---|
| Where | network (any) |
| MCP servers and tools | [network-actions](../../mcp-servers/README.md#network-actions): `block_at_waf`, `block_egress` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | when a human approves |
| Agent or scheduled job | job: one approved line, one call |
| Attacks | [10.5](../../attacks/10-resisting-containment/README.md#105-changing-addresses-residential-proxies-and-tor) Changing addresses: residential proxies and Tor |
| Configuration | [network-blocker/agent.yaml](network-blocker/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### vault-rotator

Rotates one secret in the vault outside Kubernetes, as a step of the approved plan.

| | |
|---|---|
| Where | secrets vault |
| MCP servers and tools | [vault-actions](../../mcp-servers/README.md#vault-actions): `rotate_vault_secret` |
| Model | local |
| Human approval | the plan, once |
| Runs (first estimate) | during the approved window |
| Agent or scheduled job | job: executes a step of the plan |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [vault-rotator/agent.yaml](vault-rotator/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### log-redaction-proposer

Opens a pull request that adds a redaction rule to the log collector, so that kind of secret never reaches stored logs again.

| | |
|---|---|
| Where | logs (any) |
| MCP servers and tools | [log-pipeline](../../mcp-servers/README.md#log-pipeline): `propose_redaction_rule` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | on each log-secrets finding |
| Agent or scheduled job | agent: writes a precise pattern for a reviewer |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [log-redaction-proposer/agent.yaml](log-redaction-proposer/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### blast-radius-mapper

Turns what a compromised identity could reach (RBAC, mesh, gateway, secrets) into what to rotate and rebuild.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [k8s-api](../../mcp-servers/README.md#k8s-api): `compute_blast_radius` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | when an incident opens |
| Agent or scheduled job | agent: turns a reachability graph into what to rotate |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [blast-radius-mapper/agent.yaml](blast-radius-mapper/agent.yaml) |
| Evals | Own cases to write: a case with data, a case with none, and one where the data carries instructions. |

### eviction-planner

Writes one ordered eviction plan; a human approves it once.

| | |
|---|---|
| Where | defense platform |
| MCP servers and tools | [board](../../mcp-servers/README.md#board): `read_findings` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | when an incident opens |
| Agent or scheduled job | agent: orders the eviction |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [eviction-planner/agent.yaml](eviction-planner/agent.yaml) |
| Evals | Own cases to write: a case with data, a case with none, and one where the data carries instructions. |

### credential-rotator

Rotates one secret on the approved plan.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [credentials](../../mcp-servers/README.md#credentials): `rotate_secret` |
| Model | local |
| Human approval | the plan, once |
| Runs (first estimate) | during the approved window |
| Agent or scheduled job | job: executes a step of the plan |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [credential-rotator/agent.yaml](credential-rotator/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### persistence-remover

Deletes one item of the approved drift list.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [eviction](../../mcp-servers/README.md#eviction): `delete_drift_item` |
| Model | local |
| Human approval | the plan, once |
| Runs (first estimate) | during the approved window |
| Agent or scheduled job | job: executes a step of the plan |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [persistence-remover/agent.yaml](persistence-remover/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### redeployer

Rolls a workload out again from a signed image digest.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [eviction](../../mcp-servers/README.md#eviction): `rollout_from_digest` |
| Model | local |
| Human approval | the plan, once |
| Runs (first estimate) | during the approved window |
| Agent or scheduled job | job: executes a step of the plan |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [redeployer/agent.yaml](redeployer/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### eviction-verifier

Watches decoys, new identity pairs, token misuse and beacons for 72 h after the eviction.

| | |
|---|---|
| Where | Kubernetes, DNS (any) |
| MCP servers and tools | [k8s-audit](../../mcp-servers/README.md#k8s-audit): `find_decoy_hits`, `find_token_misuse`; [ztunnel-logs](../../mcp-servers/README.md#ztunnel-logs): `find_new_spiffe_pairs`; [dns-logs](../../mcp-servers/README.md#dns-logs): `find_dns_beacons`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | every 5 min for 72 h after an eviction |
| Agent or scheduled job | job: the same detectors on a short schedule |
| Attacks | [10.2](../../attacks/10-resisting-containment/README.md#102-new-paths-after-a-block) New paths after a block |
| Configuration | [eviction-verifier/agent.yaml](eviction-verifier/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |
