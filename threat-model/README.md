![Part 3: Threat Model](../images/covers/cover-part3.png)

# Part 3: Threat Model

Part 3 threat models the agent built in Parts 1 and 2 (Foundry Agent and its API Management gateway), mapping each threat and risk to the control that covers it, the evidence that proves it, or the gap that remains.

**Status: complete.** One system, five frameworks, every control tied to evidence. Complete means assessed and documented, not gap free: the open items below are where a production version would start.

| File | What it covers | Status |
|---|---|---|
| [architecture.md](architecture.md) | Data flow diagram with trust boundaries | Done |
| [nist-ai-600-1.md](nist-ai-600-1.md) | NIST AI 600-1 GenAI risk triage | Done |
| [stride.md](stride.md) | STRIDE threats per element and per interaction | Done |
| [owasp-llm.md](owasp-llm.md) | OWASP LLM Top 10 (2026) mapping | Done |
| [owasp-agentic.md](owasp-agentic.md) | OWASP Agentic Top 10 (2026) mapping | Done |
| [atlas.md](atlas.md) | MITRE ATLAS technique mapping | Done |
| [identity-model.md](../docs/identity-model.md) | Every identity in the lab, compared with Microsoft's agent types | Done |

## What the threat model found

1. **The method found what testing found.** The shared identity gap I found by hand in Part 1 came back through STRIDE per interaction analysis (R-09), and the OWASP Agentic list names it directly (ASI03).
2. **Permissions did more work than guardrails.** In every framework, the risks around tool misuse and excessive agency are covered by a read only role on one container. Guardrails blocked the planted injection, but they're a second layer, not the boundary.
3. **Gaps that repeat across frameworks come first.** No usage limit on the agent path, no record of the model supply chain, and unmeasured answer accuracy each showed up in three or more frameworks.
4. **The audit trail has a single point of failure.** Storage logs, agent traces and gateway logs all land in one Log Analytics workspace with no protected copy.

## Open items

The main open items across all five frameworks, each with the control or test that would close it.

| ID | Open item | Found in | What would close it |
|---|---|---|---|
| OI‑01 | The storage tool reaches data as the shared Foundry identity, not the agent's | STRIDE S‑06, E‑03, R‑09; Agentic ASI03 | A tool that authenticates with the agent identity, or one agent per Foundry resource |
| OI‑02 | No usage limit on the agent path | STRIDE D‑02, D‑03; LLM06; ATLAS AML.T0034 | A per user limit on the agent path, or route it through the gateway; alert on token spikes |
| OI‑03 | All attribution evidence sits in one log workspace with no protected copy | STRIDE R‑08, T‑08, D‑06 | Export logs to immutable storage, lock the workspace against deletion, and alert on missing logs |
| OI‑04 | No change control on the collector, the agent, the gateway policy or role grants | STRIDE T‑01, T‑02, T‑05, T‑09; ATLAS AML.T0081; Agentic ASI10 | Activity log alerts on changes and role grants, with the approved configuration kept in source control |
| OI‑05 | The gateway can be bypassed by anyone with a role on the Foundry resource | STRIDE S‑07 | Remove direct caller roles on the Foundry resource so the gateway is the only path |
| OI‑06 | No record of the model's version, source or vendor review | NIST‑12; LLM04; Agentic ASI04 | Record the model, version, provider and deployment type, and link the provider's documentation |
| OI‑07 | Answer accuracy hasn't been measured | NIST‑02, NIST‑07; LLM07; Agentic ASI09 | A fixed set of questions with known answers, scored for correct and cited |
| OI‑08 | A jailbreak typed by a user hasn't been tested | STRIDE T‑10; LLM01; Agentic ASI01 | Run a jailbreak set through the user path and record what the guardrail blocks |
| OI‑09 | Traces hold a second copy of the data, and their integrity isn't verified | STRIDE I‑07, T‑11; LLM02 | Restrict Application Insights access to match the data, and confirm it rejects ingestion with a connection string |
| OI‑10 | Collector failures go unnoticed, and false numbers in a snapshot wouldn't trip the guardrail | STRIDE D‑01; LLM05; Agentic ASI06 | Alert on failed runs, and check each snapshot against expected ranges before it's written |
| OI‑11 | The immutability policy is short and unlocked, and public network access is on | STRIDE T‑06, D‑05, I‑06 | A longer, locked immutability policy and private network access to storage |
| OI‑12 | The client app's private key is stored unencrypted on a laptop | STRIDE S‑03 | Move the certificate into a key vault or hardware backed store |
