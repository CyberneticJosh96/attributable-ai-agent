# MITRE ATLAS: Technique Mapping

## Scope
This is a lab system in my personal Azure tenant, built for learning and demonstration. It contains no employer data; the test files are synthetic. The system and its data flows are in [architecture.md](architecture.md).

This file maps three MITRE ATLAS techniques to this system: what the attacker does, which control stops it, and the evidence behind it. The last column points to the matching rows in [owasp-llm.md](owasp-llm.md) and [stride.md](stride.md).

## What MITRE ATLAS is
ATLAS is MITRE's knowledge base of how attackers go after AI systems. It's built like ATT&CK: tactics are the attacker's goal, techniques are how they reach it, and each technique has an AML ID, linked mitigations and real case studies.

**How it differs from OWASP.** The OWASP Top 10 lists risks in an application. ATLAS describes attacker behavior, so it's the view a red team or a detection engineer works from. The two answer different questions: OWASP asks what could go wrong, ATLAS asks what the attacker would actually do.

## Why these three
Together they cover one full attack on an agent: how the attacker gets in, what they do once inside, and how they cause damage.

1. **Get in:** indirect prompt injection. It's the agent's main untrusted input, since the agent reads snapshot files it didn't write. Prompt injection also shows up in more ATLAS case studies than almost any other technique.
2. **Act:** AI agent tool invocation. Once an injected instruction lands, the tools decide what it can do.
3. **Cause damage:** cost harvesting. This system runs on a pay as you go model, and ATLAS lists a more specific version of it (AML.T0034.002, Agentic Resource Consumption) where injected instructions push an agent into wasteful tool calls.

## Mapping

| ID | Technique | Tactic | What the attacker does | Control | Evidence | Also in | Status |
|---|---|---|---|---|---|---|---|
| AML.T0051.001 | LLM Prompt Injection: Indirect | Execution | Hides instructions in data the agent reads, so the model treats them as commands | Indirect prompt injection guardrail set to block. A snapshot with planted instructions was blocked on the tool response, and the storage log shows the file was read | [Guardrails](../evidence/05a-guardrail-controls.png), [Injection blocked](../evidence/23c-injection-blocked.png), [Injection file read](../evidence/23d-injection-file-read-log.png) | LLM01, STRIDE T‑04 | Covered |
| AML.T0053 | AI Agent Tool Invocation | Execution, Privilege Escalation | Uses its access to the agent to call the agent's tools | The only tool is GET only, its identity can read one container and nothing else, write requests were refused, and immutability refuses overwrite and delete even if the tool were changed | [Tool spec](../agent/snapshot-reader.openapi.json), [Read denied (403)](../evidence/19-agent-denied-403.png), [Write refused](../evidence/23a-write-refused.png), [Overwrite blocked](../evidence/08-immutable-overwrite-blocked.png), [Delete blocked](../evidence/09-immutable-delete-blocked.png) | LLM03, STRIDE E‑02, T‑03, I‑03 | Covered |
| AML.T0034 | Cost Harvesting | Impact | Drives up usage on purpose to run up the bill | Per caller rate and token limits on the gateway path returned 429 when exceeded; budget alerts on the subscription. The agent path has no per caller limit | [Limits policy](../images/part2/P2-09-limits-policy.png), [Token limit: 429](../images/part2/P2-09-token-limit-429.png), [Budget alerts](../evidence/02-budget-alerts.png) | LLM06, STRIDE D‑02, D‑03, D‑07 | Partial |

### Other techniques considered

| ID | Technique | Result |
|---|---|---|
| AML.T0086 | Exfiltration via AI Agent Tool Invocation | No path. The agent's only tool reads one storage container and can't send data anywhere |
| AML.T0081 | Modify AI Agent Configuration | Gap. Nothing alerts on changes to the agent's instructions or tools (STRIDE T‑02) |

## Findings

**3 techniques mapped: 2 Covered, 1 Partial.**

1. **The controls break the attack at every step, and the weakest step is the last one.** The guardrail stops the injection. If it didn't, the read only tool means the injected instruction still can't change or remove anything. But an injected instruction that only wants to burn money has room on the agent path, where nothing limits usage per caller.
2. **Guardrails are probabilistic, so the identity boundary is the real control.** One blocked file proves the guardrail worked once, not that it always will. The read only role on a single container holds no matter how the prompt is worded, which is why AML.T0053 is Covered on permissions, not on the guardrail.
3. **The same gap keeps showing up.** No usage limit on the agent path appears here as cost harvesting, in OWASP as LLM06 and in STRIDE as D-02. Three views of the system flagged it, so it's first on the fix list.

**What would close each open item**
- **AML.T0034 Cost Harvesting:** Put a per user limit on the agent path or route it through the gateway, and alert when token use spikes.
- **AML.T0081 Modify AI Agent Configuration:** Alert on changes to the agent from the Activity log, and keep the instructions and tool spec in source control as the approved baseline.
- **AML.T0051.001 Prompt Injection: Indirect:** Covered by one test. Run a larger set of injection files with varied wording and record how many are blocked.
