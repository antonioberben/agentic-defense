# How this is organized: the phases and the team

This page explains the two ideas the rest of the repository is built on: the ten phases of an intrusion, which order the [attacks](../attacks/README.md), and the shape of the team of agents, which explains how the [agents](../agents/README.md) and the [MCP servers](../mcp-servers/README.md) are organized. The [LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/) tells the same story with figures; the [how-to on dev.to](https://dev.to/antonioberben/build-an-agentic-defense-against-ai-driven-attacks-with-kagent-and-agentgateway-40m7) builds the first agents.

## 1. The ten phases of an intrusion

Whatever the tool, an intrusion follows the same sequence, from the first scan to the moment the defenders try to throw the attacker out. None of these techniques is new. What is new is one AI-driven framework running all ten in hours: the FBI saw intrusions go from first target to privileged access in under three hours. That is why everything here is organized by phase: for each phase, what the attacker does, what stops it, and which agents notice it.

| Phase | What the attacker does | Attacks | Agents that watch it |
|---|---|---|---|
| [1. Recon](../attacks/01-recon/README.md) | The attacker maps what is exposed: web paths, APIs, AI endpoints, cloud permissions. Agents do it in bursts of seconds, far faster than a person. | 5 | [Recon and initial access](../agents/recon-access/README.md) |
| [2. Initial access](../attacks/02-initial-access/README.md) | The first way in: an exploited public application, a password spray, a stolen token, a poisoned software update. | 13 | [Recon and initial access](../agents/recon-access/README.md) |
| [3. Execution and persistence](../attacks/03-execution-and-persistence/README.md) | The attacker makes the access survive: a web shell, a new account or credential, a script that runs at startup, an object nobody deployed. | 7 | [Persistence, mapping and escalation](../agents/inside/README.md) |
| [4. Internal mapping](../attacks/04-internal-mapping/README.md) | From the first foothold, the attacker reads the directory, the permissions and the network to decide where to go next. | 6 | [Persistence, mapping and escalation](../agents/inside/README.md) |
| [5. Credential theft](../attacks/05-credential-theft/README.md) | The attacker collects credentials: Kerberos tickets and password hashes on Windows, SSH keys and password files on Linux, tokens and keys in the cloud, secrets in logs and vaults. | 14 | [Credentials](../agents/credentials/README.md) |
| [6. Privilege escalation](../attacks/06-privilege-escalation/README.md) | The attacker turns a normal account into an administrator: a self-assigned role, an abused certificate template, a privileged pod, sudo. | 6 | [Persistence, mapping and escalation](../agents/inside/README.md) |
| [7. Lateral movement](../attacks/07-lateral-movement/README.md) | The attacker moves from machine to machine with what it stole: pass-the-hash, reused SSH credentials, a stolen service identity, the cloud control plane. | 12 | [Lateral movement, exfiltration and C2](../agents/lateral-exfil-c2/README.md) |
| [8. Collection and exfiltration](../attacks/08-collection-and-exfiltration/README.md) | The attacker reads and gathers what it came for, then sends it out in small pieces that look like normal traffic. | 6 | [Lateral movement, exfiltration and C2](../agents/lateral-exfil-c2/README.md) |
| [9. Command and control](../attacks/09-command-and-control/README.md) | The compromised machines call home to receive orders: C2 frameworks, tunnels, webhook services and regular DNS heartbeats. | 4 | [Lateral movement, exfiltration and C2](../agents/lateral-exfil-c2/README.md) |
| [10. Resisting containment](../attacks/10-resisting-containment/README.md) | When the defenders react, the attacker keeps several paths alive, changes addresses and opens a new path when one is closed. | 5 | [Respond and evict](../agents/respond-evict/README.md) |

Read the table in two halves. Phases 1 and 2 are the edge: scans and a first way in, with no foothold yet, so prevention does most of the work there. From phase 3 the attacker is in, and what matters is seeing them and getting them out, which is what most of the 53 agents are for.

## 2. Three moves for every phase: prevent, notice, evict

Against a team of agents that works at machine speed, a defense that waits for a person to read an alert in the morning has already lost. So every phase gets three moves:

- **Prevent.** A control that makes the phase fail with nobody watching: closed outbound traffic, phishing-resistant MFA, endpoint protection, least privilege. Most of these are settings in other systems, listed in [controls](../controls/README.md).
- **Notice.** Narrow agents that detect what prevention cannot stop, each watching one signal.
- **Evict.** The same response for any phase from 3 on: find every foothold, freeze the attacker's identities, remove everything in one window, and report.

Every attack page says which of the three covers it: blocked by the platform, seen by an agent, or a control outside agentgateway, kagent and Istio.

## 3. Why the team has this shape

AI-driven offensive frameworks such as ARTEX are a team of agents: a planner, many workers that each do one task, and a shared memory of what they found. The defense has the same shape, pointed the other way.

| Attacker | Defender | In this repository |
|---|---|---|
| Workers that each run one technique | **Watchers** that each read one signal | 32 agents that write findings |
| A shared memory of what was found | The **findings board** | the `board` MCP server |
| A planner that decides the next step | The **coordinator**, which joins findings by identity and recommends | it has no action tool |
| Tools that change the target | **Action agents**, one tool each, after a person approves | 15 agents |

Each design choice answers a specific risk:

- **One agent per signal.** A narrow agent has a short prompt and one or two tools, so its evals can cover everything it can do, and a small local model is enough. Compromising it gives the attacker one read-only source.
- **The agents that read never act, and the agents that act never read.** An AI agent can be tricked by text it reads, and an attacker can write text into a log line, a domain name or a file. So the watchers and analysts, which read data the attacker can influence, have no action tool. The action agents receive only one line from a person, the identity to act on, and read no logs and no findings.
- **One MCP server per data source, and one per action.** Each server holds one narrow credential for one system. agentgateway decides, by the agent's identity, which tools it sees and with which arguments; a tool an agent may not use does not even appear in its list.
- **A board with an evidence guard.** A finding is accepted only if a detector returned that same identity and technique in the last minutes. In tests, a small model invented findings when there was nothing to find; the guard is what stops them. Findings carry identities and technique IDs, never raw logs or IP addresses.
- **Identities, not addresses.** The attacker's servers change faster than any blocklist, and from inside a compromised machine the attacker has a trusted address. So the defense names and cuts identities: a workload, an account, an access key, a host.
- **A person approves every change.** Freezing an identity is approved call by call. The eviction is one plan, approved once. No agent approves its own action or another agent's.
- **Freeze first, then evict everything at once.** Microsoft saw ARTEX keep two or three attack chains alive and open new paths after containment. A partial cleanup only tells the attacker what the defenders know. So the response freezes the identities first, which is cheap and reversible, and then removes every foothold in one coordinated window.
- **Sensitive data stays on the local model.** Watchers, actions and most analysts use a model inside the company. Only the coordinator may use a frontier model, and it only sees summaries. The gateway enforces it by identity, not the prompt.

## 4. The seven groups of agents

The agents are grouped by the phase of the attack they watch, so that for any phase there is one place to look. The last three groups are not tied to one phase: they decide, respond, and keep the defenders themselves in check.

| Group | Phases | Agents | What it does |
|---|---|---|---|
| [Recon and initial access](../agents/recon-access/README.md) | 1-2 | 8 | Sees the scans and the first way in, at the edge: web and API logs, DNS, the identity provider, source control and the endpoint sensor. |
| [Persistence, mapping and escalation](../agents/inside/README.md) | 3, 4, 6 | 6 | Sees an attacker who is already in and settles, maps and escalates: drift from what was deployed, unusual commands, directory and permission reads. |
| [Credentials](../agents/credentials/README.md) | 5 | 6 | Sees credentials being collected or used where they never were: Kerberos and hashes, SSH keys, tokens off their pod, decoys, secrets in logs. |
| [Lateral movement, exfiltration and C2](../agents/lateral-exfil-c2/README.md) | 7-9 | 8 | Sees movement between machines, mass reads and calls home: new identity pairs, internal scans, logons, outbound lookups and tunnels. |
| [Decide, hunt and report](../agents/decide-hunt/README.md) | all | 6 | The coordinator, plus the agents that hunt in older logs, join findings into sequences, check that the logs exist, watch the defenders and draft the report. |
| [Respond and evict](../agents/respond-evict/README.md) | 10 | 17 | The only agents that change anything: freeze an identity in each environment, measure how far it got, plan and run the eviction, verify, release. |
| [Access for the defenders themselves](../agents/access/README.md) | all | 2 | Grants a defender temporary extra access on approval, and checks that no defender holds more than was approved. |

## 5. One case, end to end

1. A watcher's detector returns an identity and a technique; the watcher writes a finding to the board, and the board checks the evidence.
2. The coordinator reads the board, joins the findings about the same identity across phases, and recommends one identity with its evidence.
3. A person decides. A job saves the evidence before anything changes.
4. The person passes one line to the action agent for wherever that identity lives: Kubernetes, the identity provider or Active Directory, a server, a cloud key, the network. The call waits for approval.
5. Analysts measure what the identity could reach and write one eviction plan. A person approves it once, and it runs in one window.
6. The presence detectors keep watching for 72 hours with fresh decoys. A different agent lifts the isolation. The report is drafted from the board, and a person signs it.

## 6. Where to start

Nobody deploys 53 agents on day one. A sensible order:

1. List the sources you already collect, and read [mcp-servers](../mcp-servers/README.md) to see which servers they map to.
2. Install the platform from [install](../install/README.md), then coverage-checker, so you know which logs actually arrive.
3. Add the watchers for those sources, the coordinator, and one action agent for the environment you can act on today.
4. Write the evals for each agent before it ships, and follow [lifecycle](../lifecycle/README.md) to keep them certified.
5. Grow phase by phase, using the [attacks](../attacks/README.md) to see what is still uncovered.
