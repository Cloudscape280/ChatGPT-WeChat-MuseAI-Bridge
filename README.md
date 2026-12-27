# CloudWeChatBridge — a selective AI assistant relay for WeChat

**v0.1.0-rc.1 · Reference implementation / 方法与源码预发行**

一个已获本人授权的微信入口，可按自然语言意图在 Muse 和 ChatGPT Dot 之间分流。This repository is a reproducible research prototype and documentation of a real, private integration, not a claim of native product support for every user or country.

## 下载 / Download

- [Complete source preview ZIP](CloudWeChatBridge-0.1.0rc1-source.zip)
- [Independent test report](TEST_REPORT.md)
- SHA-256: `ddf3ab648a59cdd66eebaa1d6dc55718a95136d4a0d52a586f6c74c83f37072a`

Unzip to access both source trees and their individual licenses. This is the initial source preview; the browsable source tree will follow after the next review.

## 两部分 / Two components

1. Muse-side adapter (muse/README.md inside the source archive) — keeps the already authorized ClawBot/iLink host and its single receiving flow; the host identifies consent and intent, forwards signed HTTPS messages, takes replies, labels and ACKs them. The actual host hook and iLink client are external prerequisites, not included. Deployment: muse/docs/deployment.md inside the archive.
2. Dot-side private relay (dot/SETUP.md inside the archive) — documented private Site template exposing official MCP Events; each event carries an opaque reference. Dot reads that reference and queues one response. The client retrieves it using optional bounded long polling or compatible short polling.

## Why use an intermediary?

The tested Dot account does not have a verified direct native WeChat message endpoint or built-in WeChat client. An authorized persistent host already connected to WeChat can receive messages while the user is away. Rather than provide account login credentials, the prototype uses a scoped private Site and official MCP Events to reach the actual Dot. Dot is not an unrelated model instance. It can coordinate supported Work/Codex tasks only under the owner's authorization and ordinary confirmation and usage limits. Other delivery methods (email, standalone bridges) exist; we do not claim this is the sole method or universal fastest solution.

## Trust and safety

- One verified owner and fixed recipient; deny if absent, ambiguous, not configured, or unverified.
- The reference router does not treat regex keywords as authorization. Formal forwarding requires a trusted host's explicit route decision plus allowlisted sender. This closes gaps discovered during source review. The owner must not authorize arbitrary host-supplied instructions.
- Scoped Site credential plus independently provisioned HMAC key, nonce/timestamp replay protection, dedup and delivery acknowledgement. Never commit secrets, logs, private endpoints or account credentials.
- Defaults: forwarding/sending/formal modes disabled. Test offline and obtain explicit user authorization before enabling any real traffic.
- No payment, external publication, account modification, or spending of Work/Codex usage through an unconfirmed delegated message. No bypass of access controls or supported-region requirements. Confirm provider capabilities and terms for each deployment.
- A transport success does not prove correct interpretation of intent; manual confirmation for ambiguous or consequential tasks is essential. The production private integration is not changed by this reference release.

## Evidence

The original private integration had six successfully received and acknowledged messages. Muse reported real examples of 22.71/23.99 seconds, after long-poll a 20.70-second receipt sample. These are samples, not a guarantee. Model/event scheduling delay varies, and neither a permanent public service nor an end-user installer is included.

Run the test suites locally with mocks only:
```sh
for t in muse/tests/selftest*.py; do python3 "$t"; done
node dot/tests/relay-test.mjs
```

## Credits / License

Maintained by Cloudscape280. Muse-side handoff: MIT, copyright notice retained under muse/LICENSE. Dot-side subscription/encrypted-state primitives adapted from [Eric-Zhang1111/dot-wechat-ilink-skill](https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill) v1.2.0 under MIT, original license retained under dot/LICENSE. Additional notices retained alongside the Dot template. This project is independent, not endorsed by Muse, OpenAI or Tencent. Third-party client software remains subject to its own terms and license.
