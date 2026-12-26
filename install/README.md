# Install the platform: Istio ambient, agentgateway and kagent

The agents run on one Kubernetes cluster for the defense. The infrastructure they watch can have none: they reach it through the MCP servers. Install each project with its own documentation; these are the versions this configuration was written and validated against.

| Component | Version | Install guide |
|---|---|---|
| Kubernetes | 1.37 or newer | kagent 1.x needs the pod certificate APIs that went GA in 1.37 |
| Istio, ambient profile | 1.32.2 | [Install ambient](https://istio.io/latest/docs/ambient/install/) |
| agentgateway | v1.8.1 | [Install with Helm](https://agentgateway.dev/docs/kubernetes/latest/documentation/install/helm/) |
| kagent | 1.1.0 | [Installation](https://kagent.dev/docs/kagent/latest/setup/installation/) |
| A local model server | any OpenAI-compatible server (Ollama or vLLM) | this configuration expects `granite4:3b` |

Install in this order: Istio, then agentgateway, then kagent. agentgateway's agent identity check needs a certificate that kagent creates.

## 1. Istio ambient

Istio gives every workload in the cluster a verified identity and encrypts every connection between workloads. The defense needs it for one thing above all: containment cuts a compromised workload by its identity, whatever IP address it gets next. Add each agent namespace, `defense-mcp` and your application namespaces to the mesh with the label `istio.io/dataplane-mode=ambient`.

## 2. agentgateway

agentgateway is the only way out to a model and the only way in to a tool. Install it with Helm, then apply:

| File | What it configures |
|---|---|
| [agentgateway-gateway.yaml](agentgateway-gateway.yaml) | The Gateway, reachable only inside the cluster; the check that every request carries a JWT minted by kagent for the running agent; and the access log with the caller of every call |
| [agentgateway-models.yaml](agentgateway-models.yaml) | The local and the frontier model behind the gateway, the guard on the only route that leaves the cluster, and which agent identity may reach which model |
| [../mcp-servers/agentgateway.yaml](../mcp-servers/agentgateway.yaml) | The 26 MCP servers behind the gateway, and the tools each agent identity may call |
| [../mcp-servers/action-guardrails.yaml](../mcp-servers/action-guardrails.yaml) | The argument checks on the action tools |

The frontier model needs a provider API key. Create its Secret from a prompt, never from a file or a command argument:

```bash
read -rsp 'Anthropic API key: ' K && echo
printf %s "$K" | kubectl -n agentgateway-system create secret generic anthropic-secret \
  --from-file=Authorization=/dev/stdin
unset K
```

## 3. kagent

kagent runs each agent in its own sandbox, with a short-lived identity token, and pauses a tool call until a person approves it. Install it with its CLI or its Helm chart and pass [kagent-values.yaml](kagent-values.yaml): it switches off the built-in tools (shell, file search, ask the user), so everything an agent does goes through an MCP tool the gateway can see and authorize.

Then apply the agents you want, one folder at a time: each `agents/<group>/<agent>/agent.yaml` creates the agent's namespace, its harness, its model, its MCP servers and the agent. Start with the watchers of the sources you already collect, the coordinator and one action agent; [agents](../agents/README.md) lists them all.

Before an agent goes to production, it passes its [evals](../evals/README.md).
