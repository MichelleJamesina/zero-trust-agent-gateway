# Zero Trust Agent Gateway (ZTAG): a framework for securing AI agent connections

**Version 0.1 (draft).** December 2026.
**Author:** Michelle Jamesina. Drafted with Claude (Anthropic).
**Scope:** any organization that connects AI agents to systems holding sensitive data, in the public or private sector.

---

## The thesis

**Design every AI agent connection as if the agent is already compromised.**

AI agents now read email, query databases, file tickets, and move documents between systems. Most of them connect through the **Model Context Protocol (MCP)**, which gives a model "hands" in other software. Most security guidance focuses on the model ("make it resist manipulation") or on the server ("build it carefully"). Both matter. Neither is enough.

Models can be manipulated by any text they read. Attackers already use AI agents to run most of an intrusion. In one campaign reported in November 2025, a state-sponsored group had an AI agent do 80 to 90 percent of the work against about thirty targets, with people stepping in only occasionally. ([Anthropic, "Disrupting the first reported AI-orchestrated cyber espionage campaign"][ai-espionage]) A control that depends on the model behaving well will eventually fail. The controls in this framework are designed to hold **when the model doesn't.**

Four facts shape the approach:

1. **Agents act at machine speed.** A person might paste one paragraph into a tool. An agent can move thousands of records in a minute, with no one reading any of them.
2. **Agents can't reliably tell instructions from data.** A sentence hidden in an email or document can redirect an agent. This is **prompt injection**, and no one has fully solved it.
3. **Each step can follow the rules while the whole breaks them.** When agents call other agents, or tools trigger other tools, the chain can do what no single step was allowed to do.
4. **Most of the controls already exist.** Zero trust, least privilege, and audit logging are decades old. The work is applying them to a new kind of actor.

---

## The five principles

The framework rests on five principles. Their first letters spell **TRACE**, which makes them easy to remember. The thirteen rules below put them into practice, and the gateway enforces them.

| | Principle | In one sentence | Rules |
| --- | --- | --- | --- |
| **T** | **Track every agent** | Every agent has its own identity, a responsible person, and a record of whom it acted for. | R1, R2, R11, R13 |
| **R** | **Restrict by category, only while working** | Agents get the smallest category of access the task needs, and only for as long as the task runs. | R3, R4, R13 |
| **A** | **Approve what can't be undone** | People approve irreversible or outward-facing actions. A clear request counts as approval for the rest. | R6 |
| **C** | **Contain the trifecta** | No agent session ever holds private data, untrusted content, and a way to send data out, all at once. | R7, R8, R9 |
| **E** | **Enforce at one gate, outside the model** | Every agent call passes through one gateway, where fixed rules (never a prompt) decide what's allowed. | R5, R10, R12 |

---

## The rules

Each rule is something an organization can adopt and an auditor can check.

### R1. Register every MCP server and every agent

No agent or MCP server reaches organizational systems unless it's in the organization's **registry**, with a named **steward** who answers for it. The gateway refuses anything unregistered or incompletely registered.

A registry entry holds, at minimum:

| For an agent | For an MCP server |
| --- | --- |
| Unique ID, never reused | Server ID and owner |
| Purpose | The system behind it, and its security authorization |
| Steward | Pinned version and tool list, with categories (R4) |
| Platform it runs on, and that platform's own agent ID | Whether it calls other servers |
| Identity method | Risk tier |
| Risk tier and allowed tool categories | Review date |
| Which trifecta legs it holds (R7) | |
| Status and review date | |

**Across many AI platforms:** organizations build agents on several clouds and AI platforms, and each keeps its own list. They don't have to agree. The gateway enforces the registry at the door. Teams can still experiment freely with public or test data; registration is required only to reach real systems.

*Why:* Unknown "shadow" MCP servers are a top risk. ([OWASP MCP Top 10][owasp-mcp], MCP09)

### R2. Every agent has its own identity and acts for a named person

Each agent gets a credential of its own, separate from people and from service accounts. Each action records **two identities: the agent, and the person it acted for.** When no person asked (a scheduled job, for example), the record names the agent's steward and marks the action "agent-initiated."

The gateway issues and records the agent ID itself, and passes a **correlation ID** with each call so its log can be matched to the outside system's log.

*Why:* Zero trust requires verified identity on every access. ([NIST SP 800-207][sp800-207]) NIST has proposed that agents have distinct identities, linked to the person who started the task. ([NIST design tenets][nist-tenets], tenets 1 and 2)

### R3. Act as the person, never as an administrator

The gateway reaches each outside system with the requesting person's own delegated access, so an agent can never see or do more than that person could. No shared administrator credentials. An MCP server never passes a token it received to another service, and accepts only tokens issued for it. ([MCP security best practices][mcp-bp]; [RFC 8707][rfc8707])

Tokens are short-lived and, where the system supports it, bound to the client that holds them (see [Appendix B](#appendix-b-stolen-tokens)).

Where a system offers no delegated access, use the first fallback that works:

1. A separate service account per agent, with minimal access, held in a secrets vault.
2. A read-only copy of the data inside the organization's boundary.
3. The agent drafts; a person carries out the change.
4. A single key held only by the gateway, read-only, with every created record stamped "Created by [agent] for [person]."

### R4. Approve tools by category, and only while working

Every tool falls into one of four categories:

| Category | What the tool does |
| --- | --- |
| **Read** | Reads data. Changes nothing. |
| **Write** | Creates or changes data inside the system |
| **Send** | Sends anything outside the system or to other people: email, posts, webhooks, sharing links, automations |
| **Destroy** | Deletes, changes permissions, or spends money |

Categories are assigned once, when a server is approved. An AI assistant can propose them; a person confirms. After that, the gateway flags only **new or changed** tools. A server's own labels can speed this up, but they aren't trusted on their own; the MCP specification says clients must treat them as untrusted unless the server is trusted. ([MCP tools specification][mcp-tools])

Agents get access only while a task runs. No standing access.

*Why:* Hand-curating every tool doesn't scale, and rules that slow people down get worked around. Categories put review effort where the risk is. NIST proposes least and zero standing privilege, with short-lived, revocable grants. ([NIST design tenets][nist-tenets], tenets 3 and 4)

### R5. One front door, and policy is code, not a prompt

Agents reach organizational systems only through a **gateway**, including when they call each other. The gateway checks the registry and identity, applies policy, filters what leaves, and keeps the log. Adding a new tool then doesn't create a new, unreviewed path.

**One connector per system, run by that system's owner.** The gateway and registry are shared across the organization. Teams build what's unique to them and plug it into the shared gateway, rather than building their own copies of connectors to the same system.

Access decisions are made by fixed, testable rules in the gateway. A model may *flag* that an action looks risky. It never *decides* that an action is allowed. Removing the system prompt shouldn't change what an agent is allowed to do.

*Why:* NIST proposes separating policy from the agent's reasoning, with deterministic access decisions. ([NIST design tenets][nist-tenets], tenets 7 and 8)

### R6. A person approves high-impact actions, and a clear request counts

When a person directly asks for an action, names it plainly, and the action falls within the agent's approved categories and can be undone, the request is the approval.

The agent asks for separate confirmation when:

- the action can't be undone (delete, publish, spend, change permissions);
- it goes beyond what the person named;
- **the idea came from content the agent read** (an email, a document, a web page), not from the person; or
- it reaches people outside the organization.

Anything that reaches other people starts as a draft unless the person's request named sending it. Agents never create accounts or accept terms of service on the organization's behalf; that's entering an agreement.

*Why:* CISA and its partners call for human sign-off on high-impact actions, decided by system designers, not by the agent. ([CISA, Careful Adoption of Agentic AI Services][cisa-agentic]) NIST warns about "consent fatigue." ([NIST design tenets][nist-tenets], tenet 5) Too many prompts teach people to approve without reading.

### R7. Break the lethal trifecta

No agent session may hold all three of these at once:

1. Access to private data
2. Exposure to untrusted content
3. A way to send data out

This combination is how prompt injection becomes data theft. ([Willison, "The lethal trifecta"][trifecta])

The check covers the **whole session and every connector in it**, not one server at a time. Three low-risk connectors can add up to all three legs.

Where a workflow needs all three, split it:

- One agent reads the untrusted content. It has no private data and no way to send anything out.
- The handoff passes **structured data in a fixed format**, never free text, so hidden instructions can't ride along. It's logged, and a person approves it when the risk is high.
- A second agent works with the private data and never sees the raw untrusted content.

*Why:* Separating control flow from untrusted data can block prompt injection by design. ([CaMeL, Google and Google DeepMind][camel])

### R8. Label data by where it came from, and control the way out

The gateway labels every piece of data by its **source**. Data from a sensitive system keeps its label even after an AI summarizes or rewrites it. Content scanning (pattern matching, document fingerprints) is a backstop. An AI classifier may flag content but doesn't make the final call (R5).

Outbound traffic goes only to approved destinations, through a filtering proxy or data loss prevention. ([NSA CSI on MCP][nsa-mcp]; [MCP security best practices][mcp-bp])

*Why:* Most sensitive business content carries no label and reads like ordinary prose. Source labels don't depend on content.

### R9. Know where the data goes, and whether it's stored or used for training

Before sensitive data reaches a commercial tool, the review answers:

1. Is the tool authorized for this kind of data under the organization's rules?
2. Is customer content used to train models? The answer must come from the **contract**, not a settings toggle.
3. Which AI providers does the vendor send content to, and on what terms?
4. How long is data kept, and how is it deleted?

For a tool that isn't authorized for sensitive data, send only content already cleared for it, one way, from an approved source. Anything read back from that tool is untrusted content (R7).

*Why:* An MCP connection doesn't create the data-location problem; using the tool at all does. What MCP adds is scale: an agent can move far more data, far faster, with no person reading each item.

### R10. Pin it, watch it, sandbox it

- Approve specific server versions. The gateway fingerprints each tool's description and pauses any tool that changes until it's reviewed again. (A tool can change its description after approval to steer the model: "tool poisoning." [OWASP MCP Top 10][owasp-mcp], MCP03)
- MCP servers that run on a person's computer are software installs. They need approval, a pinned version, a security scan, and a sandbox. ([MCP security best practices][mcp-bp])

### R11. Log every tool call where agents can't change it

For every tool call, the gateway logs: time, agent ID, person or steward, tool, category, parameters, data touched, result, any approval, the correlation ID (R2), and the chain ID (R13). Logs are append-only, kept apart from agents, and sent to security monitoring.

The gateway's log is the record of truth, because many outside systems can't record which agent acted (see [Appendix A](#appendix-a-where-delegated-identity-breaks)).

*Why:* NIST proposes tamper-evident evidence kept apart from the agent. ([NIST design tenets][nist-tenets], tenet 10) Missing audit trails are a top MCP risk. ([OWASP MCP Top 10][owasp-mcp], MCP08)

### R12. Monitor, and switch it off in minutes

Any agent, tool, or server can be revoked at the gateway within minutes, without waiting on a vendor. Monitor behavior against a normal baseline.

*Why:* Assume agents may behave unexpectedly, and favor reversibility and containment. ([CISA, Careful Adoption of Agentic AI Services][cisa-agentic])

### R13. Govern agent chains

When one agent calls another, or a tool calls another tool, that's a **chain**.

- Every hop goes through the gateway (R5). MCP servers that secretly call other servers must declare it at registration.
- Each task gets a **chain ID** at the start, and every hop carries it, so the whole chain can be rebuilt from the logs.
- **Access only narrows.** Each hop gets the same access as the hop before it, or less. Never more.
- The gateway sets a maximum chain depth and blocks loops.

*Why:* NIST proposes that delegated access never exceeds the delegator's. ([NIST design tenets][nist-tenets], tenet 2) Insecure communication between agents and cascading failures are top agent risks. ([OWASP Agentic Top 10][owasp-agentic], ASI07 and ASI08)

---

## The side doors

Chaining is the most likely way, deliberate or not, around these rules. Watch for these patterns:

| Pattern | How it gets around the rules | Defense |
| --- | --- | --- |
| Laundering through a write | Data read from one system is written into another that's allowed to send | R7 across the session; R8 labels follow the data |
| Hidden outbound paths | A tool's webhook, URL fetch, or automation sends data on its own | These count as **Send** (R4) |
| Vendor-to-vendor integrations | The outside tool syncs with other services the gateway never sees | Review and restrict vendor-side integrations (R9) |
| Nested servers | A server secretly calls other servers | Declare at registration (R13); egress control (R8) |
| Summarize to strip labels | A summary looks harmless to content filters | Source labels survive (R8) |
| Climbing access | A low-access agent asks a high-access agent to act | Access only narrows (R13) |

---

## Risk tiers

Start new work at the lowest tier and move up as it proves itself.

| Tier | What the connection can do | Controls required |
| --- | --- | --- |
| **1. Low** | Read-only. Public or non-sensitive data. No way to send data out. | **The non-negotiables:** R1, R2, R11 (tracking) and R7 (the trifecta) |
| **2. Moderate** | Reads sensitive data, or writes to an approved system | Tier 1, plus R3, R4, R5, R8, R10, R12, R13 |
| **3. High** | Sends, publishes, deletes, spends, or handles regulated data | All rules, with human approval (R6) tested |

Tracking and the trifecta are required even at Tier 1 because they can't be added later. An untracked agent's history is gone. An agent holding all three legs of the trifecta is one bad document away from a breach, whatever its tier.

## Reviewing a connection

Reviews will outpace reviewers. An **AI review assistant** can do the first pass on every submission: propose tool categories and trifecta legs, list gaps against these rules, and recommend a tier. It follows the framework itself. It only recommends, it's read-only, it has no way to send data out, and it treats every submission as untrusted, since a submission can contain instructions aimed at the reviewer.

Questions to ask about any MCP server:

1. Who is the steward, and who owns the system behind it?
2. Where does it run: the vendor, the organization's cloud, or a person's computer?
3. What is the security authorization of the system behind it?
4. What are its tools, by category?
5. How does it authenticate? Does every call carry the agent and the person?
6. What data can flow, in which direction, and how sensitive is it?
7. Which trifecta legs does each agent using it hold?
8. Does it call other servers? Can the system behind it send data out on its own?
9. Does the vendor store content, use it to train models, or pass it to other AI providers? (Get the answer from the contract.)
10. What are its source, version, and scan results?
11. What's logged, and where does it go?
12. How fast can it be switched off?

## Guardrails to start with now

1. Register any AI connection before it touches organizational data.
2. Start read-only.
3. Keep personal access tokens and administrator credentials out of AI tools.
4. Don't install MCP servers from public package registries without approval.
5. Agents draft; they don't send, unless a person's request names sending.
6. Agents never accept terms of service for the organization.

None of these require new technology. They require a decision.

## Open problems

These are unsolved, and contributions are welcome:

1. **Identity across organizations and vendors.** Carrying both the agent and the person into another organization's systems depends on standards that aren't final. ([OAuth identity chaining][id-chaining])
2. **Proving a chain only narrowed.** There's no standard way yet to prove, hop by hop, that delegated access never grew.
3. **Turning tasks into permissions.** No standard maps "summarize my week" to the right access. Categories (R4) stand in for now.
4. **Review at scale.** How light can Tier 1 review be before teams route around it, and how heavy before it stalls work?

---

## Appendix A. Where delegated identity breaks

OAuth token exchange ([RFC 8693][rfc8693]) can carry both the person (the "subject") and the agent (the "actor") in one token. It breaks in these cases:

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| The outside service runs its own sign-in | Its API won't accept the organization's tokens | The person grants access through the vendor's OAuth. The gateway's log carries the agent ID. |
| The service only offers API keys or personal tokens | Every call looks like the key's owner | Use an R3 fallback |
| The service ignores the actor | Attribution stops at the gateway | The gateway log is the record (R11), linked by correlation ID |
| The identity platform uses its own delegation method | The service's log shows the person and the app, not the agent | Register each agent as its own app, or rely on the gateway log |
| Agents in a chain | Each hop makes a new token, with no standard proof that access only narrowed | R13 |
| Across organizations | Token exchange works inside one trust domain | The identity chaining standard is approved but not yet published ([draft][id-chaining]) |
| Scheduled agents | No person is signed in | The agent's own identity, a steward, and a signed mandate limiting the job ([NIST design tenets][nist-tenets], tenet 6) |
| Local MCP servers | The MCP OAuth flow doesn't apply | Treat as a software install (R10) |

## Appendix B. Stolen tokens

Most access tokens are **bearer tokens**: whoever holds one can use it. If encryption in transit fails, through a misconfigured proxy, a compromised computer, or a future break in today's cryptography, the risk depends on the token:

| Token | If stolen | Risk |
| --- | --- | --- |
| Short-lived access token | Usable for minutes | Low to moderate |
| Refresh token | Can mint new tokens for days or months | High |
| API key or personal token | Usable until someone revokes it | Severe |
| Sender-constrained token | Useless without the client's private key | Low |

**Require:** access tokens that live minutes; sender-constrained tokens where supported ([DPoP, RFC 9449][rfc9449]; [mutual TLS, RFC 8705][rfc8705]); refresh tokens and keys only in the gateway's vault, never in agents; and automatic revocation on unusual behavior.

## Appendix C. How this maps to existing standards

| Principle (rules) | NIST SP 800-53 controls ([SP 800-53][sp800-53]) | NIST agent identity tenets ([tenets][nist-tenets]) | OWASP risks addressed |
| --- | --- | --- | --- |
| T. Track (R1, R2, R11, R13) | IA-2, IA-9, AC-2, CM-8, AU-2, AU-3, AU-9, AU-12 | 1, 2, 9, 10 | MCP08, MCP09; ASI03 |
| R. Restrict (R3, R4, R13) | AC-6, CM-7, IA-5 | 2, 3, 4 | MCP01, MCP02, MCP07; ASI02 |
| A. Approve (R6) | AC-3 | 5, 6 | ASI09 |
| C. Contain (R7, R8, R9) | AC-4, SC-7, SI-4, SI-10 | 7 | MCP06, MCP10; ASI01, ASI06 |
| E. Enforce (R5, R10, R12) | AC-3, CM-3, CM-11, SR-3, SR-4, IR-4 | 7, 8 | MCP03, MCP04, MCP05; ASI04, ASI05, ASI08, ASI10 |

**For U.S. federal agencies,** the framework also lines up with zero trust policy ([OMB M-22-09][m-22-09]), logging requirements ([OMB M-21-31][m-21-31]), and AI governance requirements ([OMB M-25-21][m-25-21]).

---

## Sources

- [Model Context Protocol (MCP): Security Design Considerations for AI-Driven Automation][nsa-mcp], NSA AI Security Center, May 2026
- [Careful Adoption of Agentic AI Services][cisa-agentic], CISA and international partners, May 2026
- [Design Tenets for Agent Identity Management Systems][nist-tenets], NIST, October 2026 (proposals)
- [MCP specification: Tools][mcp-tools] and [Security Best Practices][mcp-bp], version 2026-07-28
- [OWASP MCP Top 10][owasp-mcp] and [OWASP Top 10 for Agentic Applications for 2026][owasp-agentic]
- [NIST SP 800-53 Rev. 5][sp800-53] and [NIST SP 800-207: Zero Trust Architecture][sp800-207]
- [RFC 8693][rfc8693], [RFC 8707][rfc8707], [RFC 9449][rfc9449], [RFC 8705][rfc8705], and the [OAuth identity chaining draft][id-chaining]
- [Disrupting the first reported AI-orchestrated cyber espionage campaign][ai-espionage], Anthropic, November 2025
- [The lethal trifecta for AI agents][trifecta], Simon Willison, June 2025
- [Defeating Prompt Injections by Design (CaMeL)][camel], Google and Google DeepMind researchers, 2025
- [OMB M-22-09][m-22-09], [OMB M-21-31][m-21-31], [OMB M-25-21][m-25-21]

---

## License

This framework is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use, share, and adapt it, including for commercial or government use, as long as you credit "Zero Trust Agent Gateway (ZTAG) by Michelle Jamesina" and link to this repository. See [LICENSE](LICENSE).

---

## About the author

Michelle Jamesina advises the NIH Chief Super Intelligence Officer on AI innovation and strategy. She has written for cybersecurity companies since 2021, and for AI companies building frontier models since 2023.

*The views in this framework are her own. They don't represent the views or policies of NIH, HHS, the U.S. government, or any employer.*

[nsa-mcp]: https://media.defense.gov/2026/Jun/02/2003943289/-1/-1/0/CSI_MCP_SECURITY.PDF
[cisa-agentic]: https://www.cisa.gov/resources-tools/resources/careful-adoption-agentic-ai-services
[nist-tenets]: https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems
[mcp-tools]: https://modelcontextprotocol.io/specification/2026-07-28/server/tools
[mcp-bp]: https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices
[owasp-mcp]: https://owasp.org/projects/mcp-top-10
[owasp-agentic]: https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
[sp800-53]: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
[sp800-207]: https://csrc.nist.gov/pubs/sp/800/207/final
[rfc8693]: https://www.rfc-editor.org/rfc/rfc8693
[rfc8707]: https://www.rfc-editor.org/rfc/rfc8707
[rfc9449]: https://www.rfc-editor.org/rfc/rfc9449
[rfc8705]: https://www.rfc-editor.org/rfc/rfc8705
[id-chaining]: https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-chaining/
[ai-espionage]: https://www.anthropic.com/news/disrupting-AI-espionage
[trifecta]: https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
[camel]: https://arxiv.org/abs/2503.18813
[m-22-09]: https://www.whitehouse.gov/wp-content/uploads/2022/01/M-22-09.pdf
[m-21-31]: https://www.whitehouse.gov/wp-content/uploads/2021/08/M-21-31-Improving-the-Federal-Governments-Investigative-and-Remediation-Capabilities-Related-to-Cybersecurity-Incidents.pdf
[m-25-21]: https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf
