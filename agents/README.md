# The 53 agents

The agents run on Kubernetes with kagent, and every call they make goes through agentgateway. What they watch and act on is the whole infrastructure: web and APIs, DNS, the network, logs, the identity provider, Windows and Active Directory, Linux and macOS, servers and endpoints, the cloud, the secrets vault, source control and Kubernetes.

Three kinds of agent, and one rule between them:

- **Watchers** read one source through a read-only MCP server and write findings to the board. They never act.
- **Analysts** read findings or several sources: the coordinator joins findings by identity and recommends; others hunt in older logs, map the reach of an identity, plan the eviction or draft the report. They never act either.
- **Action agents** have one tool each, read no attacker data, and act only on one line a person approves, or on one step of a plan a person approved once.

**A first MVP.** For 45 of the 53, the decision already lives in the tool (a threshold, a list, a diff), so once their evals show the model adds nothing, they can run as a scheduled job. Cadences are first estimates. The configuration validates against the CRD schemas of kagent v1.1.0 and agentgateway v1.8.1; the MCP tools are specified by name and signature and are yours to implement.

Why the team has this shape and these groups is explained in [architecture](../architecture/README.md).

| Group | Phases | Agents |
|---|---|---|
| [Recon and initial access](recon-access/README.md) | 1-2 | [burst-watcher](recon-access/README.md#burst-watcher), [oast-watcher](recon-access/README.md#oast-watcher), [identity-watcher](recon-access/README.md#identity-watcher), [code-access-watcher](recon-access/README.md#code-access-watcher), [supply-chain-watcher](recon-access/README.md#supply-chain-watcher), [ai-surface-watcher](recon-access/README.md#ai-surface-watcher), [gateway-abuse-watcher](recon-access/README.md#gateway-abuse-watcher), [api-abuse-watcher](recon-access/README.md#api-abuse-watcher) |
| [Persistence, mapping and escalation](inside/README.md) | 3, 4, 6 | [drift-watcher](inside/README.md#drift-watcher), [exec-watcher](inside/README.md#exec-watcher), [k8s-recon-watcher](inside/README.md#k8s-recon-watcher), [ad-watcher](inside/README.md#ad-watcher), [cloud-watcher](inside/README.md#cloud-watcher), [webshell-watcher](inside/README.md#webshell-watcher) |
| [Credentials](credentials/README.md) | 5 | [secrets-sweep-watcher](credentials/README.md#secrets-sweep-watcher), [token-misuse-watcher](credentials/README.md#token-misuse-watcher), [canary-watcher](credentials/README.md#canary-watcher), [host-integrity-watcher](credentials/README.md#host-integrity-watcher), [log-access-watcher](credentials/README.md#log-access-watcher), [log-secrets-watcher](credentials/README.md#log-secrets-watcher) |
| [Lateral movement, exfiltration and C2](lateral-exfil-c2/README.md) | 7-9 | [lateral-watcher](lateral-exfil-c2/README.md#lateral-watcher), [kubelet-access-watcher](lateral-exfil-c2/README.md#kubelet-access-watcher), [internal-scan-watcher](lateral-exfil-c2/README.md#internal-scan-watcher), [host-lateral-watcher](lateral-exfil-c2/README.md#host-lateral-watcher), [egress-watcher](lateral-exfil-c2/README.md#egress-watcher), [callback-watcher](lateral-exfil-c2/README.md#callback-watcher), [beacon-watcher](lateral-exfil-c2/README.md#beacon-watcher), [collection-watcher](lateral-exfil-c2/README.md#collection-watcher) |
| [Decide, hunt and report](decide-hunt/README.md) | all | [coordinator](decide-hunt/README.md#coordinator), [chain-correlator](decide-hunt/README.md#chain-correlator), [retro-hunter](decide-hunt/README.md#retro-hunter), [coverage-checker](decide-hunt/README.md#coverage-checker), [defender-watcher](decide-hunt/README.md#defender-watcher), [incident-reporter](decide-hunt/README.md#incident-reporter) |
| [Respond and evict](respond-evict/README.md) | 10 | [containment](respond-evict/README.md#containment), [pod-isolator](respond-evict/README.md#pod-isolator), [credential-revoker](respond-evict/README.md#credential-revoker), [agent-kill-switch](respond-evict/README.md#agent-kill-switch), [release](respond-evict/README.md#release), [account-disabler](respond-evict/README.md#account-disabler), [host-isolator](respond-evict/README.md#host-isolator), [cloud-credential-revoker](respond-evict/README.md#cloud-credential-revoker), [network-blocker](respond-evict/README.md#network-blocker), [vault-rotator](respond-evict/README.md#vault-rotator), [log-redaction-proposer](respond-evict/README.md#log-redaction-proposer), [blast-radius-mapper](respond-evict/README.md#blast-radius-mapper), [eviction-planner](respond-evict/README.md#eviction-planner), [credential-rotator](respond-evict/README.md#credential-rotator), [persistence-remover](respond-evict/README.md#persistence-remover), [redeployer](respond-evict/README.md#redeployer), [eviction-verifier](respond-evict/README.md#eviction-verifier) |
| [Access for the defenders themselves](access/README.md) | all | [access-granter](access/README.md#access-granter), [access-reviewer](access/README.md#access-reviewer) |

## What is deliberately not an agent

| Component | What it is |
|---|---|
| scheduler | Runs the watchers on a schedule (kagent schedules) |
| evidence-keeper | Job: saves pod spec, logs, audit window and the board before any action |
| eviction-runner | Job: executes the approved plan in one window, calling the one-tool agents |
| decoy-planter | CronJob: plants and rotates decoy secrets, tools and keys |
| access-reaper | CronJob: deletes grants whose end date has passed |
| certify | CI: evals at a 100% pass rate before any agent ships |

How each agent stays certified over time is in [lifecycle](../lifecycle/README.md).
