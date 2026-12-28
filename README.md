# ChatGPT-WeChat-MuseAI-Bridge | CloudWeChatBridge

**A practical, owner-authorized WeChat bridge for Muse AI and ChatGPT Dot, with an exploratory roadmap for interoperable assistants.**

[中文文档](README.zh-CN.md) · [Detailed vision and roadmap](VISION_AND_ROADMAP.md) · [Test report](TEST_REPORT.md)

## Latest offline developer candidate: v0.2.0-rc.2

[Download candidate source](CloudWeChatBridge-0.2.0-rc.2-source.zip) · [Release notes and SHA-256](RELEASE_NOTES_0.2.0-rc.2.md). Independent clean-extraction verification passed: 124 reference assertions, 86 additional Python tests, Worker regressions, build, and offline demos. This candidate strengthens pairing revocation, stale-worker invalidation, historical delivery isolation and explicit authorization for existing transcript text. The optional shared-state prototype was tested in 48 isolated Git runs with deterministic executors, not external models. The source tree is packaged in the archive, not yet expanded on main. Live installation on another account, phone delivery, attachments, real cross-provider execution and cost savings remain unverified.

The project's immediate focus is the personal WeChat-to-Dot text bridge and reducing controllable latency. The broader roadmap is experimental. The historical live latency samples below are separate from this offline candidate.



> **v0.1.0-rc.1 — reference source preview.** The current implementation demonstrates an owner-authorized Muse–Dot text round trip. The broader multi-agent orchestration, shared project state, other assistants and messaging channels, and enterprise deployment described in the roadmap are not completed features. This is an independent open-source project, not an official OpenAI, Tencent, or Muse product.

## 1. Background: what problem are we solving?

People increasingly use several AI assistants for research, programming, everyday tasks, and long-running projects. Yet each assistant is often confined to its own application and workflow. Switching apps, manually forwarding context, and managing separate project conversations creates friction. We began with a practical question: can a person who already uses Muse AI in WeChat also reach their own ChatGPT Dot from the same conversation, without setting up a new bot for every task or sharing their ChatGPT account credentials?

Muse already had a persistent host and an owner-authorized WeChat ClawBot/iLink connection. ChatGPT Dot offers personal context and can coordinate eligible Work and Codex tasks under existing authorization. In the account we tested, we did not verify a native WeChat channel for Dot or a public endpoint for directly injecting messages into its main conversation. However, an eligible private plugin and [MCP Events](https://developers.openai.com/plugins/build/mcp-events) provide a supported way to notify Dot of an external event and let it read and handle a referenced message. This is the basis of the bridge.

## 2. What the current bridge does

One existing authorized WeChat receiver handles new messages. The host decides whether the owner explicitly intends Muse, Dot, or both to respond. The relay forwards a message to Dot only when the sender is verified and the user's intent is clear; mere mentions, negations, and hypothetical statements are not authorization. Responses are labeled with the assistant's identity.

Examples: ask Muse to research a topic; ask Dot to explain gradient descent; or explicitly ask both to compare a question. The bridge preserves each assistant's normal permissions. Requests to start development tasks, publish content, access sensitive information or change account settings remain subject to the platform's authorization and confirmation rules.

## 3. Architecture and implementation

```mermaid
graph TD
 U[Owner in WeChat] --> M[Muse authorized host - single receiver]
 M -->|Muse only| A[Muse response]
 M -->|Explicit Dot or both| S[Private signed relay]
 S --> E[Official MCP Events]
 E --> D[Owner's ChatGPT Dot]
 D -->|Authorized project work only| W[Work / Codex]
 D --> O[Reply outbox]
 O -->|Bounded long polling or fallback| M
 M -->|Labeled reply and ACK| U
```

Muse uses the owner's existing authorized iLink channel. It runs the receiving process and classifies explicit requests. The Dot-side private relay receives a signed HTTPS request, produces an event containing a reference rather than a full message payload, and lets Dot retrieve the appropriate task. Dot queues a response; Muse retrieves it using bounded long polling (with a short-poll fallback) and sends it to the original owner. Acknowledgments and message IDs prevent repeated dispatch and support delivery tracking. A transport ACK, queued reply, send acceptance and confirmed user-visible delivery are different states.

The two reference components are under `muse/` and `dot/` inside the source archive. Muse-side deployment notes are in `muse/docs/deployment.md`; Dot-side setup is in `dot/SETUP.md`. The project does not bundle Muse itself, proprietary host hooks, an iLink client, login credentials or a hosted multi-user service. The prerequisite host configuration remains account- and platform-dependent.

## 4. Download and verified status

- [Reference source archive](CloudWeChatBridge-0.1.0rc1-source.zip) — 33 files containing both source templates, tests, documentation, license notices and sanitized examples.
- [Independent test report](TEST_REPORT.md) — verification evidence and restrictions.
- SHA-256 of the source archive: `ddf3ab648a59cdd66eebaa1d6dc55718a95136d4a0d52a586f6c74c83f37072a`.

| Item | Verified status |
| --- | --- |
| Muse–Dot text round trip, selective routing and attribution | Demonstrated in the original private configuration |
| Muse-side reference tests | 124/124 offline assertions passed, including six additional authorization/intent safeguards |
| Dot-side reference regression | Signing, event subscription, deduplication, encrypted state, acknowledgment and bounded polling passed |
| Live event samples | Six received and acknowledged events |
| Observed latency | Two short-poll samples of 22.71 and 23.99 seconds; one long-poll sample of 20.70 seconds to receipt |
| Independent clean install on another account | Not yet verified |
| Full host integration, attachments, multi-project execution, enterprise security audit | Not yet verified or completed |

These are specific samples measured after Muse had already received the WeChat message; pre-receipt polling is excluded. They are not a speed guarantee or an industry-wide comparative benchmark. The stricter owner/intent safeguards in the public reference source were not deployed automatically to the existing private runtime. The source archive is a reference preview; a browsable source tree and a repeatable independent install are planned.

## 5. Prerequisites and setup (developer preview)

1. Have an authorized Muse AI host with a functioning owner-bound WeChat connection. Do not run a second consumer against the same binding.
2. Confirm that the intended ChatGPT account and workspace actually provide Dot, private Sites or a suitable private connector, MCP tools and MCP Events in the supported plan and region.
3. Download the source archive, review the setup documents, and prepare your own owner-private relay rather than reusing somebody else's deployment. Review applicable provider terms and upstream licenses.
4. Securely provision a fresh scoped service credential, dedicated signing key and owner allowlist. Never put raw credentials or private endpoints into chat, code, logs or Git history. Do not pass ChatGPT account passwords or device login codes to the relay.
5. Run the offline tests, then authorize a limited non-sensitive round trip. Verify identity checks, correct routing, rejection of duplicate requests, error handling and the actual receipt on the intended conversation. Only enable normal forwarding after the owner confirms the result.
6. Maintain explicit approval for consequential actions. Do not circumvent geographic availability, access controls, subscription limits, or platform safeguards.

Official references: [MCP Events](https://developers.openai.com/plugins/build/mcp-events) · [ChatGPT plugins](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [Sites data and connections](https://learn.chatgpt.com/docs/sites/data-and-connections) · [OpenAI terms](https://openai.com/policies/terms-of-use/).

## 6. Why not only connect a coding CLI to WeChat?

Existing projects already connect coding agents to messaging platforms and often support multiple sessions or workspaces. One ClawBot should have one message consumer, but this does not imply that one WeChat entry point can only manage one development project. The [Codex App Server](https://developers.openai.com/blog/codex-as-a-platform) has documented session and event interfaces; persistent coding runtimes may avoid the additional wake-up delay of a cloud personal assistant. We do not claim that all direct coding bridges are slower or single-project.

Our intended distinction is a personal coordination assistant serving a familiar messaging entry point. It should identify the requested existing project, look up its authorized status, arrange work on the appropriate execution agent, and return an attributed update. A request such as checking the progress of two projects or continuing only one project's testing should not require rebinding a bot. This complete multi-project workflow is an upcoming acceptance goal, not a proven present feature.

Related projects include [wechat-acp](https://github.com/formulahendry/wechat-acp), [cc-connect](https://github.com/chenhg5/cc-connect), [Happy](https://github.com/slopus/happy), [orchestmux](https://github.com/layl-labs/orchestmux), [bot-relay-mcp](https://github.com/Maxlumiere/bot-relay-mcp), and [bud-relay](https://pypi.org/project/bud-relay/). Subscription reuse and multi-agent orchestration already have active implementations. The [detailed vision and roadmap](VISION_AND_ROADMAP.md) compares them and identifies concrete opportunities to improve this project without claiming novelty or superiority that has not been demonstrated.

## 7. Long-term vision: subscription-first multi-agent collaboration

The next direction is to make authorized personal assistants and execution agents from different vendors work together on a goal. The user should define the desired outcome once, a coordination layer should assign independent and dependent work, and participating agents should contribute verifiable outputs to a shared project state. We want to reduce unnecessary API costs by using supported existing subscriptions and runtimes where eligible, rather than require a separate metered model API for every assistant. This is a cost-optimization strategy, not a way to evade billing, pooling restrictions or normal quota. API integration remains an optional authorized alternative. New subscriptions and infrastructure may cost more than a lightweight API workflow; evaluate actual total cost.

**Important eligibility condition:** a target subscription must provide the necessary personal assistant/task runtime and the provider must support the proposed external request and result interface. Real-time collaboration additionally needs a verified, authorized wake-up mechanism. Simply paying for a plan, connecting a tool, or having a coding CLI does not provide external access to a vendor's personal assistant. Where a supported event ingress is absent, that runtime is not eligible for guaranteed immediate dispatch. We will not substitute unofficial model or account interfaces. Only Muse and Dot have demonstrated the text bridge in this project so far.

The shared-state design is a *proposal*. It separates deterministic infrastructure from AI inference: a permission-checked task service, versioned artifact references, dependency graph, bounded retry, event notifications, per-project access, and audit logs. Agents receive only the latest relevant information they are authorized to read. Independent assignments run in parallel, and a change in an upstream requirement causes only affected downstream work to be re-planned or re-validated. We plan to study [A2A](https://a2a-protocol.org/latest/topics/key-concepts/), [ACP](https://agentclientprotocol.com/get-started/introduction), [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) and [Temporal durable execution](https://docs.temporal.io/durable-execution) rather than reinvent established protocols and workflow infrastructure.

Future channel or provider adapters need separate verification. Domestic candidates and international personal assistants are discussed in the detailed roadmap. We cannot assume their subscriptions permit external instant wake-up or multi-agent delegation. Broader compatibility remains a research direction.

## 8. Security, privacy, and limitations

This project uses a private relay, dedicated signing credentials, replay protection, matching owner identity, deduplication, encrypted pending state on the Dot side and bounded retention. It is not a completed external security audit or end-to-end encryption. Investigate host logs, credential rotation, failure recovery, attachment handling and data retention before broader deployment. Direct small-file delivery and owner-authorized private storage for larger deliverables are future improvements; do not delete original project files or treat upload acceptance as confirmed delivery.

Plan availability and terms, account eligibility, model usage and provider limitations remain applicable. All assistant interactions are subject to the underlying platforms' authorization requirements. Do not misrepresent the project as an official way to avoid regional restrictions, authentication, quota, or billing.

## 9. Roadmap and measurable value

- **P0:** Harden the real Muse–Dot bridge; publish a browsable source tree; verify independent clean installation, secret handling, send-state ledger, reconnect and three-stage acknowledgment, and subscription/permission continuity.
- **P1:** Validate one entry point managing multiple existing projects, including correct project selection, authorization, task dispatch, status, version-aware artifacts and notifications. Start with isolated mock workers and reproducible tests before real workflow validation.
- **P2:** Add opt-in attachment delivery, an adapter boundary and shared task state. Test parallel independent tasks, dependency changes, stale-result rejection, retries and recovery. Additional providers and channels require confirmed supported interfaces and consent.
- **P3:** Compare a single-agent workflow, a programmatic API workflow and the subscription-first workflow on the same task. Record actual subscription/infrastructure/API costs, observed usage, time to first result, P50/P95 where sample size permits, total completion time, quality, failure recovery, and rework. Do not claim a savings percentage until measured.

Each verified release should update the README, test evidence, changelog, source and third-party notices. The full technical architecture, competition analysis, limitations and contribution roadmap are in [VISION_AND_ROADMAP.md](VISION_AND_ROADMAP.md).

## 10. Call for contributors

We warmly invite developers and researchers from China and around the world to help build a reliable, affordable and interoperable approach to multi-agent collaboration. We welcome expertise in databases, distributed systems, secure messaging, task orchestration, provider integrations, reproducible benchmarks, accessibility, privacy and documentation. Start with a focused [issue](https://github.com/Cloudscape280/ChatGPT-WeChat-MuseAI-Bridge/issues) or pull request; share concrete problem statements and test evidence. A small verified improvement is more valuable than unsupported claims. Please respect provider terms, upstream licenses, and user privacy, and never include production keys or private messages in contributions.

## Credits and license

Maintained by **Cloudscape280**. Muse-side handoff MIT license and copyright retained in `muse/LICENSE`. Dot-side event subscription and encrypted-state primitives adapted from [Eric-Zhang1111/dot-wechat-ilink-skill](https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill) v1.2.0; its original MIT notice is retained in `dot/LICENSE`, with additional notices in the source template. Third-party software remains subject to its own license and terms. This project is independent and is not endorsed by OpenAI, Muse AI, or Tencent.
