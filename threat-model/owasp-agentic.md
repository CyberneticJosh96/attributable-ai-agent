# OWASP Top 10 for Agentic Applications (2026): Risk Mapping

## Scope
This is a lab system in my personal Azure tenant, built for learning and demonstration. It contains no employer data; the test files are synthetic. The system and its data flows are in [architecture.md](architecture.md).

This file maps all 10 risks in the OWASP Top 10 for Agentic Applications to this system. Where a risk overlaps a file I've already written, the row points there instead of repeating it. Most of the new ground is identity (ASI03).

## What the OWASP Agentic Top 10 is
It's the OWASP GenAI Security Project's list of the ten most critical risks in AI agents: software that plans, calls tools, keeps memory and acts with delegated authority. It came out in December 2025 as the 2026 edition, built by more than 100 contributors.

**How it differs from the LLM Top 10.** The LLM list asks what goes wrong when a model gets a bad input. The Agentic list asks what goes wrong when that model can act: which tools it calls, whose identity it uses, and whether anyone can stop it. That's why this project's main finding, a shared identity on the agent's tool, finally has a category here.

## Mapping

### In scope

| ID | Risk | Why it applies | Control | Evidence | Also in | Status |
|---|---|---|---|---|---|---|
| ASI01 | Agent Goal Hijack | Text in a snapshot or a question could redirect what the agent is trying to do | Indirect prompt injection guardrail set to block; a snapshot with planted instructions was blocked on the tool response. Jailbreak guardrail set to block, but a jailbreak typed by a user wasn't tested | [Guardrails](../evidence/05a-guardrail-controls.png), [Injection blocked](../evidence/23c-injection-blocked.png), [Injection file read](../evidence/23d-injection-file-read-log.png) | LLM01, ATLAS AML.T0051.001, STRIDE T‑04, T‑10 | Partial |
| ASI02 | Tool Misuse and Exploitation | The agent can call a tool on its own | The only tool is GET only, its identity can read one container and nothing else, write requests were refused, and immutability refuses overwrite and delete even if the tool were changed | [Tool spec](../agent/snapshot-reader.openapi.json), [Read denied (403)](../evidence/19-agent-denied-403.png), [Write refused](../evidence/23a-write-refused.png), [Overwrite blocked](../evidence/08-immutable-overwrite-blocked.png), [Delete blocked](../evidence/09-immutable-delete-blocked.png) | LLM03, ATLAS AML.T0053, STRIDE E‑02, T‑03 | Covered |
| ASI03 | Identity and Privilege Abuse | Whose identity the agent acts under decides what it can reach and what the logs can prove | The published agent has its own Entra identity with a federated credential and no secrets. But its storage tool reached storage as the shared Foundry resource identity, so any agent in the same resource inherits that read access and storage logs can't tell agents apart. Attribution comes from matching traces to storage logs, and the gap is logged as an exception. On the gateway path, every call is tied to a verified app ID | [Agent identity](../evidence/22a-agent-identity-created.png), [No secrets](../evidence/22b-blueprint-federated-no-secrets.png), [Tool spec](../agent/snapshot-reader.openapi.json), [Storage read log](../evidence/24a-storage-read-log.png), [Trace](../evidence/24b-trace-tool-output.png), [Gateway caller log](../images/part2/P2-10-kql-denials.png), [Exception register](../docs/Exception-register.md), [Identity model](../docs/identity-model.md) | STRIDE S‑06, E‑03, R‑09 | Partial |
| ASI04 | Agentic Supply Chain Vulnerabilities | The model and the platform are third party components I don't control | The tool spec is my own and public in this repo. There's no record of the model's version, source or vendor review | None yet | LLM04, NIST‑12 | Gap |
| ASI06 | Memory and Context Poisoning | The agent keeps no memory between sessions, but the snapshots it reads are its context | The planted file proved poisoned context reaches the model. Only the collector can write now. False numbers with no instructions in them wouldn't trip the guardrail | [Injection blocked](../evidence/23c-injection-blocked.png), [Collector write role](../evidence/11a-collector-storage-role.png), [Temporary role removed](../evidence/16-temp-role-removed.png) | LLM05, STRIDE T‑07, T‑09 | Partial |
| ASI09 | Human-Agent Trust Exploitation | A user could trust a confident wrong answer | Every answer cites a snapshot file and timestamp, and questions outside the data get "not in the data" instead of a guess. Answers carry no warning to check the source, and accuracy wasn't measured | [Cited answer](../evidence/21a-grounded-answer.png), [Out of scope](../evidence/23b-out-of-scope.png) | LLM07, NIST‑02, NIST‑07 | Partial |
| ASI10 | Rogue Agents | An agent could drift from its purpose, or be changed to work against it | Read only permissions cap what a rogue agent could do, and every run and tool call is traced. Nothing alerts on changes to the agent's configuration or on unusual behavior | [Tool spec](../agent/snapshot-reader.openapi.json), [Tool call trace](../evidence/21c-tool-call-trace.png), [Trace](../evidence/24b-trace-tool-output.png) | ATLAS AML.T0081, STRIDE T‑02, R‑05 | Partial |

### Out of scope

| ID | Risk | Why it doesn't apply |
|---|---|---|
| ASI05 | Unexpected Code Execution | No code interpreter or execution tool; the only tool sends a GET request |
| ASI07 | Insecure Inter-Agent Communication | One agent; there's no agent to agent traffic |
| ASI08 | Cascading Failures | One agent, and its answers go to a person, not to another system |

## Findings

**7 of 10 risks apply: 1 Covered, 5 Partial, 1 Gap.**

| Status | Count | Risks |
|---|---|---|
| Covered | 1 | Tool Misuse and Exploitation (ASI02) |
| Partial | 5 | Agent Goal Hijack (ASI01), Identity and Privilege Abuse (ASI03), Memory and Context Poisoning (ASI06), Human-Agent Trust Exploitation (ASI09), Rogue Agents (ASI10) |
| Gap | 1 | Agentic Supply Chain Vulnerabilities (ASI04) |

1. **The project's main finding finally has a name: ASI03.** NIST AI 600-1 had no category for it. STRIDE reached it through per interaction analysis (R-09). The Agentic list names it directly. Across the project it went from a surprise in Part 1 testing, to solved for the gateway path in Part 2, to an open item on the agent path that every framework now agrees on.
2. **Permissions did more work than any AI specific control.** The one Covered risk is covered by a read only role on a single container, not by a guardrail. That matches what the [ATLAS mapping](atlas.md) found: guardrails are a second layer, and the identity boundary is what holds.
3. **The design keeps three risks out of scope, and that's a decision to revisit.** A second agent, a code execution tool or memory that persists across sessions would bring ASI05, ASI07 and ASI08 into scope. Any of those changes means redoing this threat model.

**What would close each open item**
- **ASI03 Identity and Privilege Abuse:** Use a tool that authenticates with the agent's own identity and grant storage access to that identity, or run one agent per Foundry resource until the platform supports it.
- **ASI10 Rogue Agents:** Alert on changes to the agent from the Activity log, and keep the approved instructions and tool spec in source control.
- **The rest:** each one is in the consolidated [open items list](README.md#open-items).
