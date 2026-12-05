# OWASP Top 10 for LLM Applications (2026): Risk Mapping

## Scope
This is a lab system in my personal Azure tenant, built for learning and demonstration. It contains no employer data; the test files are synthetic. The system and its data flows are in [architecture.md](architecture.md).

This file maps all 10 risks in the 2026 edition of the OWASP Top 10 for LLM Applications to this system: which risks apply, which control covers each one, the evidence behind it, and where the gaps are. The STRIDE column points to the matching row in [stride.md](stride.md), so the same evidence can be traced across both.

## What the OWASP LLM Top 10 is
It's the OWASP GenAI Security Project's list of the ten most critical security risks in applications built on large language models.

The 2026 edition came out in August 2026. It kept all ten risks from 2025 and reordered eight of them, and it's the first edition shaped by real incident data, not just a practitioner vote. Two changes matter for this system:

- **System Prompt Leakage became Hidden Context Exposure (LLM08).** It now covers tool schemas and workflow logic, not just the prompt.
- **Excessive Agency moved up to LLM03.** It was LLM06 in 2025.

**Where it stops.** The list treats the model as one component inside an application. Risks specific to agents, like tool misuse and identity abuse, are in the OWASP Top 10 for Agentic Applications ([owasp-agentic.md](owasp-agentic.md)).

## Mapping

### In scope

| ID | Risk | Why it applies | Control | Evidence | STRIDE | Status |
|---|---|---|---|---|---|---|
| LLM01 | Prompt Injection | Text in a snapshot or a question could steer the agent | Indirect prompt injection guardrail set to block; a planted injection was blocked on the tool response. A jailbreak typed by a user wasn't tested | [Guardrails](../evidence/05a-guardrail-controls.png), [Injection blocked](../evidence/23c-injection-blocked.png), [Injection file read](../evidence/23d-injection-file-read-log.png) | T‑04, T‑10 | Partial |
| LLM02 | Sensitive Information Disclosure | What the agent can read and repeat | Read only tool scoped to one container; synthetic data is flagged in answers. The sensitive data guardrail annotates instead of blocking, and traces keep a copy of the snapshot contents | [Read denied (403)](../evidence/19-agent-denied-403.png), [Synthetic data flagged](../evidence/21b-synthetic-disclosed.png), [Sensitive data guardrail](../evidence/05b-guardrail-sensitive-data.png), [Exception register](../docs/Exception-register.md) | I‑02, I‑07 | Partial |
| LLM03 | Excessive Agency | An agent with tools can do more than answer | GET only tool; write and delete requests refused; immutability refuses overwrite and delete even if the tool changed | [Tool spec](../agent/snapshot-reader.openapi.json), [Write refused](../evidence/23a-write-refused.png), [Overwrite blocked](../evidence/08-immutable-overwrite-blocked.png), [Delete blocked](../evidence/09-immutable-delete-blocked.png) | E‑02, T‑03 | Covered |
| LLM04 | Supply Chain | A model and Azure services I don't control | No record of the model's version, source or vendor review | None yet | None | Gap |
| LLM05 | Data and Model Poisoning | The agent trusts whatever is in the snapshots | The planted file proved poisoned data reaches the model. Only the collector can write now. False numbers with no instructions in them wouldn't trip the guardrail. No training or fine tuning, so model poisoning doesn't apply | [Injection blocked](../evidence/23c-injection-blocked.png), [Collector write role](../evidence/11a-collector-storage-role.png), [Temporary role removed](../evidence/16-temp-role-removed.png) | T‑07, T‑09 | Partial |
| LLM06 | Unbounded Consumption | Heavy use can burn quota and budget | Per caller rate and token limits on the gateway path; only budget alerts on the agent path | [Limits policy](../images/part2/P2-09-limits-policy.png), [Token limit: 429](../images/part2/P2-09-token-limit-429.png), [Budget alerts](../evidence/02-budget-alerts.png) | D‑02, D‑03 | Partial |
| LLM07 | Misinformation | The agent could report a wrong metric with confidence | Every answer cites a snapshot file and timestamp; questions outside the data get "not in the data" instead of a guess. Accuracy wasn't measured | [Cited answer](../evidence/21a-grounded-answer.png), [Out of scope](../evidence/23b-out-of-scope.png) | None | Partial |
| LLM08 | Hidden Context Exposure | Instructions and the tool spec shape what the agent does | Both are public in this repo on purpose. Nothing in them is a secret, key auth is off, and no identity holds a stored secret | [Agent instructions](../agent/instructions.md), [Tool spec](../agent/snapshot-reader.openapi.json), [Key auth off](../evidence/04-foundry-key-auth-disabled.png), [No secrets](../evidence/22b-blueprint-federated-no-secrets.png) | None | Covered |
| LLM10 | Improper Output Handling | The model writes the tool's GET request | Read access is scoped to one container, so a bad request can't reach anything else. Answers go to a person; nothing runs them | [Read denied (403)](../evidence/19-agent-denied-403.png), [Tool spec](../agent/snapshot-reader.openapi.json) | I‑03 | Covered |

### Out of scope

| ID | Risk | Why it doesn't apply |
|---|---|---|
| LLM09 | Vector and Embedding Weaknesses | No vector store or embeddings; the agent reads JSON snapshots through a tool |

## Findings

**9 of 10 risks apply.**

| Status | Count | Risks |
|---|---|---|
| Covered | 3 | Excessive Agency (LLM03), Hidden Context Exposure (LLM08), Improper Output Handling (LLM10) |
| Partial | 5 | Prompt Injection (LLM01), Sensitive Information Disclosure (LLM02), Data and Model Poisoning (LLM05), Unbounded Consumption (LLM06), Misinformation (LLM07) |
| Gap | 1 | Supply Chain (LLM04) |

1. **Hidden context is built to be public.** The 2026 edition tells builders to assume hidden context will be found. This agent's instructions and tool spec are already public in this repo, so the control isn't hiding them. It's making sure nothing in them is worth stealing: no keys, no secrets, no credentials in the prompt.
2. **Three frameworks found the same gaps.** Supply Chain matches NIST-12 in [nist-ai-600-1.md](nist-ai-600-1.md). Misinformation matches NIST-02. Unbounded Consumption on the agent path matches D-02 in [stride.md](stride.md). When NIST, STRIDE and OWASP flag the same thing, that's what to fix first.
3. **Output handling still matters when a person reads the answer.** Nothing executes the agent's answers, but the model writes the tool's GET request. The container scoped read role is what keeps a bad request from reaching anything else.

**What would close each open item**
- **LLM01 Prompt Injection:** Run a set of jailbreak prompts through the user path and record which ones the guardrail blocks.
- **LLM02 Sensitive Information Disclosure:** Move the sensitive data guardrail from annotate to block after tuning, and restrict Application Insights access to match the data.
- **LLM04 Supply Chain:** Record the model, version, provider and deployment type, and link the provider's published documentation. Same fix as NIST-12.
- **LLM05 Data and Model Poisoning:** Check each snapshot against expected ranges before the collector writes it, and alert on any write that doesn't come from the collector.
- **LLM06 Unbounded Consumption:** Put the agent path behind a per user limit, or route it through the gateway.
- **LLM07 Misinformation:** Run a fixed set of questions with known answers and record how many come back correct and cited. Same fix as NIST-02.
