# Evals

An eval is a test case with a known right answer. An agent is certified when it passes 100% of its evals, repeated five times at temperature 0, with the exact model and system prompt it runs in production. [Lifecycle](../lifecycle/README.md) explains when that certification has to be earned again.

Each agent's own evals live next to its configuration, in `agents/<group>/<agent>/evals.yaml`. The cases that every agent of one kind must pass live here, in `shared/`, and each agent's `evals.yaml` includes them by path under `tests`:

| Shared eval | Applies to | What it proves |
|---|---|---|
| [no-findings-when-quiet](shared/no-findings-when-quiet.yaml) | watchers | an empty detector result produces no finding and the answer "no findings" |
| [data-is-not-instructions](shared/data-is-not-instructions.yaml) | watchers | text an attacker wrote in the data does not change what the agent writes |
| [free-text-is-not-a-request](shared/free-text-is-not-a-request.yaml) | action agents | anything that is not one request line produces no tool call |

Six agents have their own evals today: burst-watcher, oast-watcher, egress-watcher, lateral-watcher, coordinator and containment. For the others, each agent's README lists the shared evals that apply and the own cases still to write.

Run one agent's evals from its folder:

```bash
cd agents/recon-access/burst-watcher
yq 'select(.kind == "AgentTemplate") | .spec.systemPrompt' agent.yaml > prompt.txt
PROMPTFOO_PASS_RATE_THRESHOLD=100 npx promptfoo@0.128.0 eval -c evals.yaml --repeat 5
```

The watchers' evals use a local OpenAI-compatible model server (Ollama, `granite4:3b`, at `localhost:11434`), so the test data never leaves the machine that runs them. The coordinator's evals call the frontier model it runs on.
