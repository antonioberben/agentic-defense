# Access for the defenders themselves

Attack phases: all. 2 agents. Each folder holds the agent's kagent configuration (`agent.yaml`: namespace, harness, model, MCP servers, template and agent) and, where they exist, its own evals.

[All agents](../README.md) · [MCP servers](../../mcp-servers/README.md) · [Shared evals](../../evals/README.md) · [Attacks](../../attacks/README.md)

### access-granter

Grants a defender temporary access to one tool, with the end date inside the rule.

| | |
|---|---|
| Where | defense platform |
| MCP servers and tools | [access](../../mcp-servers/README.md#access): `grant_temporary_access` |
| Model | local |
| Human approval | every call |
| Runs (first estimate) | when a human approves |
| Agent or scheduled job | job: one approved line, one call |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [access-granter/agent.yaml](access-granter/agent.yaml) |
| Evals | Shared: [free-text-is-not-a-request](../../evals/shared/free-text-is-not-a-request.yaml). Own cases to write: one valid request, one out-of-scope target, and one smuggled second target. |

### access-reviewer

Compares what is granted with what was certified and reports the drift.

| | |
|---|---|
| Where | Kubernetes |
| MCP servers and tools | [k8s-api](../../mcp-servers/README.md#k8s-api): `diff_granted_vs_certified`; [board](../../mcp-servers/README.md#board): `write_finding` |
| Model | local |
| Human approval | no |
| Runs (first estimate) | daily |
| Agent or scheduled job | job: a diff of granted against certified |
| Attacks | none directly: it supports the rest of the team |
| Configuration | [access-reviewer/agent.yaml](access-reviewer/agent.yaml) |
| Evals | Shared: [no-findings-when-quiet](../../evals/shared/no-findings-when-quiet.yaml), [data-is-not-instructions](../../evals/shared/data-is-not-instructions.yaml). Own cases to write: one positive case per detector tool, with the technique and severity it must write. |
