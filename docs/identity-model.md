# Whose identity is the agent using?

An AI agent is only as attributable as the identity it acts under. This page compares how Microsoft's agent types handle identity, then maps every identity in this lab to what it runs and what the logs can prove.

Scope: the lab in my personal Azure tenant (Parts 1 and 2). The agent types section is a summary of Microsoft's public documentation. I've built a declarative agent in Microsoft 365 Copilot at work and the Foundry agent in this repo, so those are the two types I've worked with hands on.

## Agent types and whose identity they use

| Agent type | Runs on | Acts as | What that means |
|---|---|---|---|
| Declarative agent (Microsoft 365 Copilot) | Copilot's own orchestrator and models | The signed in user. Actions can sign in on the user's behalf (OAuth or Entra SSO) or send a stored API key | It can't reach more than the user can, and it works when a user is there to ask. An API key action is the exception: every user shares the same key |
| Custom engine agent (Copilot Studio, Agents SDK, Foundry) | Your own orchestration and models | Depends on how each tool is set up: the end user, the maker's stored credentials, or the agent's own identity | Maker credentials mean every user borrows the maker's access. Agents that run on a schedule need stored credentials because no one is there to sign in |
| Foundry agent with an Entra agent identity | Foundry Agent Service | Its own agent identity, created from a blueprint that holds the credentials | Permissions and logs can be scoped to one agent, but only for the tools that actually authenticate as that identity |

The rule underneath all three: the identity on the token decides what the agent can reach and what the logs can prove.

## Every identity in this lab

| Identity | Type | Used by | Access | How it shows up in logs | Evidence |
|---|---|---|---|---|---|
| Agent identity | Entra agent identity from a blueprint with a federated credential, no secrets | The published agent | Created on publish; the storage tool didn't authenticate as it | Foundry traces record each run and tool call | [22a](../evidence/22a-agent-identity-created.png), [22b](../evidence/22b-blueprint-federated-no-secrets.png), [21c](../evidence/21c-tool-call-trace.png) |
| Shared Foundry resource identity | Managed identity | The OpenAPI storage tool | Read access to the snapshots container only | Storage logs show this identity for every agent's reads | [18](../evidence/18-tool-spec.png), [19](../evidence/19-agent-denied-403.png), [24a](../evidence/24a-storage-read-log.png) |
| Project managed identity | Managed identity | Tracing | Monitoring Metrics Publisher on one Application Insights resource | Sends the traces | [06a](../evidence/06a-tracing-managed-identity.png), [06c](../evidence/06c-tracing-role.png) |
| Collector identity | System assigned managed identity | The Logic App collector | Three Graph read permissions, Security Reader, write to the snapshots container only | Storage logs separate its writes from human writes | [10](../evidence/10-collector-identity.png), [11a](../evidence/11a-collector-storage-role.png), [12](../evidence/12-graph-permissions.png), [15](../evidence/15-attribution-kql.png) |
| APIM identity | System assigned managed identity | The gateway | A role on the Foundry resource | Foundry sees APIM, not the caller | [P2-01](../images/part2/P2-01-apim-system-mi-on.png), [P2-05](../images/part2/P2-05-foundry-role-apim-mi.png) |
| Client app | App registration with a certificate, no secret | The test client calling the gateway | The Gateway.invoke app role | Gateway logs record its verified app ID | [P2-03](../images/part2/P2-03-appreg-cert-no-secret.png), [P2-04](../images/part2/P2-04-token-claims-cert.png), [P2-10](../images/part2/P2-10-kql-denials.png) |
| Analyst and admin | Entra users with MFA | People | The admin's temporary data role was removed after the build | Storage logs and sign in logs | [01](../evidence/01-security-defaults.png), [16](../evidence/16-temp-role-removed.png) |

No identity in the lab uses a client secret or an API key.

## Finding: an agent identity existing doesn't mean every tool uses it

Publishing gave the agent its own identity. The storage tool still reached storage as the shared Foundry resource identity, so storage logs couldn't tell one agent from another. Attribution came from matching Foundry traces to storage logs on file and time ([24a](../evidence/24a-storage-read-log.png), [24b](../evidence/24b-trace-tool-output.png)).

Microsoft's agent identity docs describe the same split: some tool connections authenticate with a managed identity instead of the agent identity. The fix is a tool that supports agent identity authentication, with access granted to the agent identity itself, or one agent per Foundry resource until then. It's logged in the [exception register](Exception-register.md).

## Questions to ask before approving any agent

1. Does it act as the user, the maker, or itself?
2. For each tool, which identity does the call actually use? Check the downstream log, not the setting.
3. Can it run with no user present? If so, it holds standing credentials. Govern it like a service account.
4. Are its credentials secrets, certificates, or federated? Prefer federated or managed.
5. Can the logs tie every action to one agent?

## Sources

- [Compare declarative and custom engine agents](https://learn.microsoft.com/en-us/plugins/agents-overview)
- [Microsoft 365 Copilot extensibility FAQ](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/faq)
- [Plugin authentication for agents in Microsoft 365 Copilot](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-authentication)
- [Control maker provided credentials in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-no-maker-authentication)
- [Agent identities in Microsoft Entra Agent ID](https://learn.microsoft.com/entra/agent-id/agent-identities)
- [Agent identity in Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity)
