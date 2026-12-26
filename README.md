# Agentic defense against AI-driven attacks

Use AI agents to watch, check and validate the whole infrastructure, and to cut an attacker's path phase by phase. The agents run on Kubernetes, with kagent and agentgateway; what they watch and act on is everything: web applications and APIs, DNS, the network, logs, the identity provider and Active Directory, Windows, Linux and macOS, the cloud, the secrets vault, source control and Kubernetes itself.

This repository is the reference behind two articles:

- **[The LinkedIn article](https://www.linkedin.com/in/antonio-berben/recent-activity/articles/)**: how AI-driven offensive frameworks such as ARTEX attack any infrastructure, the most documented attack in each phase, and the defense strategy.
- **[The how-to on dev.to](https://dev.to/antonioberben/build-an-agentic-defense-against-ai-driven-attacks-with-kagent-and-agentgateway-40m7)**: the architecture, and a hands-on guide to configure the platform, build the first agents and test them.

## How it is organized

Read it in this order:

| Folder | What it holds |
|---|---|
| [architecture/](architecture/README.md) | Start here: the ten phases of an intrusion, and why the team of agents has this shape and these groups |
| [attacks/](attacks/README.md) | 78 attacks in ten phases. For each: what it is, how it is blocked, and who sees it, an agent or a control in another system |
| [agents/](agents/README.md) | The 53 agents by group. For each: what it watches, its MCP servers and tools, its model, its approval, the attacks it covers, its kagent configuration and its evals |
| [mcp-servers/](mcp-servers/README.md) | The 26 MCP servers: the data each reads or the action it takes, the access it needs, the agents that use it, and the agentgateway configuration |
| [controls/](controls/README.md) | What is not an agent: the settings in the WAF, the identity provider, Active Directory, the EDR or the cloud that block each attack |
| [evals/](evals/README.md) | The evals shared by every agent of one kind |
| [install/](install/README.md) | How to install Istio ambient, agentgateway and kagent, and the platform configuration |
| [lifecycle/](lifecycle/README.md) | How the agents stay certified over time |

## Status: a first design for an MVP

- Every YAML file validates against the CRD schemas of kagent v1.1.0 and agentgateway v1.8.1. The MCP tools are specified by name and signature; each one still has to be implemented against your own sources, with its threshold in code.
- Six agents have their own evals: burst-watcher, oast-watcher, egress-watcher, lateral-watcher, coordinator and containment. The others list the shared evals that apply and the cases still to write.
- How often each agent runs, and whether it should stay an agent or become a scheduled job, are first estimates to tune with real data.

## Open source only

Everything here uses open source capabilities of [agentgateway](https://agentgateway.dev) (a project of the Agentic AI Foundation), [kagent](https://kagent.dev) and [Istio](https://istio.io) (CNCF projects). Every attack that comes from a report links to its public source; the few design risks of my own are marked as such.

## Feedback

If you build on this, or find a place where the docs and this repository disagree, open an issue.

*Author: Antonio Berbén · [linkedin.com/in/antonio-berben](https://www.linkedin.com/in/antonio-berben)*
