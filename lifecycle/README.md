# Lifecycle: keeping the agents certified over time

An agent that passed its evals on the day it shipped can stop doing its job months later without anyone touching it. The model behind it gets a new version, a log changes format, attackers try a technique nobody wrote a case for, a decoy has been sitting in the same place for a year. The defense is only as good as the oldest agent nobody rechecked. This page describes what has to happen, and how often, so that the team keeps doing its work over time.

## What a certification covers

An agent is certified when it passes 100% of its [evals](../evals/README.md), its own and the shared ones for its kind, five times in a row at temperature 0. What is certified is a precise combination, and it only holds while none of its parts changes:

- the model, by exact version;
- the system prompt, as deployed in its `agent.yaml`;
- the tools the gateway lets it see, with their signatures;
- the format of the data those tools return.

Keep a record for each certification: the agent, the model version, a hash of the prompt, the eval results and the date. That record is what you show an auditor, and what you compare against when something looks wrong.

## When to recertify

**On every change.** Recertify before the change reaches production when any part of the combination above changes: a new model version or provider, a prompt edit, a tool added, removed or renamed, a new threshold in a detector, a new field in what an MCP server returns, an upgrade of kagent or agentgateway. Pin the model version in the agent's `ModelConfig` and in the gateway backend, so that a provider update is a change you decide, not one that happens to you.

**On a fixed cadence, even if nothing changed.** The infrastructure around the agent changes even when the agent does not. Rerun every agent's evals on a schedule; monthly is a reasonable first estimate, to tune with experience. An agent that fails is out of production until it passes again.

**After every real case.** Each false positive and each missed detection becomes a new eval case before the fix ships. Over time, the evals become the memory of everything the team has got wrong once.

**When new attacks are documented.** When a new report describes a technique for a phase, add the case to the agent that should see it, or write the agent that is missing. The [attack list](../attacks/README.md) says which agent covers each attack.

## What else has to stay true

Passing evals is necessary, not sufficient. An agent can be perfectly certified and still see nothing. These checks run all the time, most of them as agents or jobs of the team itself:

- **The data still arrives.** coverage-checker confirms that every source an agent reads still produces logs for the period. An agent watching an empty source passes its evals and finds nothing.
- **The decoys stay fresh.** decoy-planter plants and rotates the decoy passwords, keys and tools, and a new set goes in after every incident.
- **The defenders keep their access narrow.** Temporary access expires on its own (access-reaper), access-reviewer compares what each defender holds with what was approved, and defender-watcher looks at the defenders' own refused calls and fired guardrails, the first sign that an agent has drifted or been tampered with.
- **The detection still fires.** On a schedule, run an authorized test of the techniques each watcher covers, registered in the authorized-test calendar so that the team does not report it as an attack. The test proves the whole chain, from the log to the finding on the board.

## Ownership

Each agent has a named owner, who decides on its changes and signs its recertification. An agent with no owner is the one that silently stops working.

## Retire, demote or rewrite

The lifecycle also ends things. When an agent's evals show that the model adds nothing to the decision of its tool, turn it into a scheduled job, which is cheaper and has one less thing to certify. When its source disappears, retire it, with its access and its MCP server. When it keeps missing real cases, rewrite it rather than adding more exceptions to its prompt.

| Event | What to do |
|---|---|
| Model, prompt, tool or data format changes | Recertify before the change reaches production |
| Calendar (monthly, first estimate) | Rerun all evals; take failing agents out of production |
| False positive or missed detection | Add the case to the evals, then fix |
| New attack documented | Add the case to the agent that covers that phase, or write a new agent |
| A source stops producing logs | coverage-checker alerts; fix the source before trusting the agent |
| Incident closed | Plant new decoys |
| The model adds nothing | Demote the agent to a scheduled job |
| The source is gone | Retire the agent, its access and its MCP server |
