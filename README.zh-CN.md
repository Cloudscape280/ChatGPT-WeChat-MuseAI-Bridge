# CloudWeChatBridge：微信连接 ChatGPT Dot 与 Muse AI（中文说明）

[English](README.md) · [完整英文技术展望与路线图](VISION_AND_ROADMAP.md)

## 最新离线开发候选版：v0.2.0-rc.2

[下载候选源码](CloudWeChatBridge-0.2.0-rc.2-source.zip) · [版本说明与 SHA-256](RELEASE_NOTES_0.2.0-rc.2.md)。全新解压后的独立核验通过：124 项参考断言、86 项新增 Python 测试、Worker 回归、构建及离线演示。本版加固配对撤销、旧进程失效、历史待投递隔离及已有转写文本明确授权。可选共享状态研究使用确定性执行者完成 48 次隔离 Git 运行，并非外部模型协作。完整源码树仍封装在 ZIP 中，尚未在 main 逐文件展开。新账号实机安装、手机投递、附件、跨厂商真实协作和成本节省尚未验收。

解压后，在具备 Python 3.11+、Node.js 24、Bash 和 Git 的环境中运行 `python3 -IB examples/demo.py`、`python3 -IB tools/verify.py`，无需账户或额外模型 API。当前核心是个人微信连接 Dot 的文字桥接与可控延迟优化；多 Agent 等扩展方向属于探索。下文历史实测与本离线候选版分开，不代表新版已进行真实部署。



> **v0.1.0-rc.1 · 开源源码预览 / Reference pre-release**  
> 通过一个经过本人授权的微信入口，自然语言选择 Muse AI、ChatGPT Dot 或两个助手协作。使用官方 MCP Events，不向 Muse 交付 ChatGPT 登录凭据。不是官方产品，也不是一键安装的成熟成品。

## 这个项目解决什么问题？

当你已经使用 Muse AI 并将它连接到微信，又希望在同一个微信对话里向自己的 ChatGPT Dot 提问、查看任务进度、协调 Codex 或 Work，该项目提供经过真实联调验证的中转架构。无需为两个助手分别建立新的接收流程；只转发明确指定的任务，两边的回复注明来源。

例如：
- “Muse，帮我整理一下这个问题。” → Muse: …
- “让我的豆子解释什么是梯度下降。” → Dot: …
- “你们两个分别看看这个问题。” → 两个助手独立回复（由已授权的宿主判断意图）。
- 仅仅提到 ChatGPT、否定指令或表达不清时，不得自动调用；应先确认。
- 如果需要启动 Codex、Work、发布内容或其他有实质后果的操作，仍遵循 ChatGPT 正常权限与确认流程。本项目不赋予宿主无限操作权限。

## 项目定位：从远程编程到多项目协调 / Beyond one coding session

已有微信远程编程桥接工具（如 [wechat-acp](https://github.com/formulahendry/wechat-acp)、[cli-in-wechat](https://github.com/sgaofen/cli-in-wechat)、[cc-weixin](https://github.com/qufei1993/cc-weixin)）能将微信消息交给 Codex CLI、Claude Code、Gemini CLI 等编程代理，在其工作目录内执行任务并回传结果。

同一 ClawBot 绑定应只有一个收信消费者，避免游标竞争和重复处理；这**不等于一个微信入口只能管理一个项目**。部分桥接默认关联固定会话或目录，而具备路由能力的工具（例如 [cc-connect](https://github.com/chenhg5/cc-connect)）可以管理多个工作区。[Codex App Server](https://developers.openai.com/blog/codex-as-a-platform) 本身也支持多会话、事件和审批。常驻编程代理可能具有更低的消息延迟，不能断言所有远程编程都会经历二十多秒唤醒，也不能断言本项目最快。

我们的目标是让个人 AI 助手担任协调者，而不必为每一个项目重新绑定微信：

- 一个已授权的微信入口，按明确的自然语言意图选择 Muse、ChatGPT Dot 或二者。
- 由协调助手在授权范围内识别既有项目，查看各自进度，将任务交给正确的 Work/Codex 会话并汇总结果。例如“看看翻译软件和另一个开发项目的进度”，或“继续翻译软件的测试；其他项目保持原状”。
- 保持项目上下文、权限与文件隔离；敏感操作和实际开发派发仍由原平台确认，不能通过微信扩大权限。
- 目前已实测 Muse 与 Dot 的文字往返；多项目开发任务的端到端派发和状态监测仍是待验收的目标，不宣称已完整实现。

### 未来扩展 / Extensibility

微信只是已验证的消息入口。可将消息通道、分流逻辑及助手适配器独立设计，未来研究 QQ、飞书、Slack、Telegram 等提供合适官方接口的应用，复用签名、去重、队列、明确本人授权和回执机制。每个应用仍需单独核实许可、地区、功能、文件大小及权限，不承诺所有应用均可接入。

助手端也可研究 [Claude Code Channels](https://code.claude.com/docs/en/channels)、[Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) 和 [Gemini agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)。Claude Code 渠道支持运行中会话，Cowork 和 Gemini 拥有各自任务能力；尚未验证这些个人助手能通过同一接口协调已有开发项目，Gemini CLI/Antigravity 等也需独立适配。只使用各平台正式支持的公开接口与本人授权，不共享账户凭据、不绕过限制。


## 愿景与开源贡献邀请 / Vision & Call for Contributors

我们致力于与全球开源社区一起探索跨厂商、跨消息平台的多 Agent 协作，让用户不必为了每次协作都默认拼接多个按量计费的模型 API。优先复用用户已经合法订阅、正式授权的个人助手、工具、工作环境与上下文，以更低的增量成本协调研究、开发、审查与交付；API 仍可按需作为正式授权的补充。需要遵守各服务会员额度、地区、权限与条款，不承诺免费无限使用。

我们希望吸收 [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/multi_agent/)、[LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)、[ACP](https://agentclientprotocol.com/get-started/introduction) 等成熟框架的任务编排、故障恢复和审查机制；也参考 [bud-relay](https://pypi.org/project/bud-relay/) 的跨助手通信实践。Claude Duet 已支持在授权范围内协调 Claude Code/Cowork，但尚未核实到对应的公开即时外部唤醒入口。Kimi Claw、MaxClaw、扣子、WorkBuddy、Gemini 等均是未来研究候选，并非已经接入的产品。项目当前最优先的是稳定、可复现、安全的基础桥接和多项目任务验收。

**诚挚邀请中国及世界各地的开发者、研究者和开源爱好者共同参与维护。** 无论你擅长通信协议、Agent 编排、应用接入、性能测试、隐私安全、产品设计，还是文档和真实使用案例，都欢迎在 [Issues](https://github.com/Cloudscape280/ChatGPT-WeChat-MuseAI-Bridge/issues) 中讨论建议，或提交针对性 Pull Request。请提供可复现的测试证据、尊重上游许可和用户权限，不提交任何真实密钥、私人数据或绕过服务限制的代码。我们希望一步步打造值得长期使用和维护的开放协作项目。






## 实现条件与技术展望

只有当用户的合法订阅拥有相应的 Agent 任务能力、平台允许正式授权的外部任务及结果接口，并且实时工作时提供经过核实的事件唤醒机制，才能以本项目的方式实时协作。Claude Duet 尚未核实到类似 Dot MCP Events 的公开唤醒入口，不能把 Claude Code 的常驻会话接口与 Duet 混为一谈。其他厂商均是未来研究候选。

为减少成本，未来将研究复用现有订阅、程序化任务状态与版本管理、共享成果索引、依赖图、并行调度、变更传播、权限与有界重试。参考 Happy、orchestmux、bot-relay-mcp、bud-relay 等既有实现及 A2A、LangGraph、Temporal。具体竞品对比、工程方案、局限与同等任务成本/质量/延迟验收标准见 [完整技术展望](VISION_AND_ROADMAP.md)。

## 下载与内容

- [完整源码 ZIP / Source preview](CloudWeChatBridge-0.1.0rc1-source.zip) — 33 个文件，两端源码、测试、部署说明、各自许可证及脱敏配置示例。
- [独立测试报告 / Test report](TEST_REPORT.md)
- SHA-256: `ddf3ab648a59cdd66eebaa1d6dc55718a95136d4a0d52a586f6c74c83f37072a`（校验下载文件）

解压后包含 `muse/` 和 `dot/` 两部分。首次预发行保存在 ZIP 中，后续将整理成可直接浏览的源码目录和更完善的安装流程。

## 一、Muse AI 如何连接微信？

Muse 侧通过用户本人授权的现有 ClawBot/iLink 连接接收微信新消息。具有常驻能力的宿主维护一个唯一接收流程；通过授权白名单、语义判断、去重和消息状态记录来决定由 Muse 回复还是把任务交给 Dot。适配器代码位于 `muse/src/`，部署说明位于 `muse/docs/deployment.md`。本仓库不打包 Muse 本体、用户微信凭据、专有宿主 hook 或 iLink 客户端；需要按各服务支持的正式方式配置。

## 二、为什么 ChatGPT Dot 不直接连接微信？

在实际测试的个人账号中，没有验证到 Dot 内置的原生微信接收入口，也没有验证到可供外部程序直接向当前热会话发送微信消息的公开接口。但它并非没有外部接口：私人 ChatGPT Site 可以提供 MCP 工具和官方 MCP Events 事件触发，外部服务提交事件后，实际 Dot 可以被唤醒，读取对应任务并回覆。这个区别就是方案的出发点。其他官方或开源连接方案可能存在，不宣称所有直连方式都不可能。

## 三、我们的连接方法与工作原理


```mermaid
graph TD
 U[WeChat / 微信本人] --> H[Muse AI authorized host]
 H -->|Muse only| M[Muse: 回复]
 H -->|Dot or both, explicit user intent| S[Private signed relay]
 S --> E[Official MCP Events]
 E --> D[Same ChatGPT Dot]
 D -->|Authorized only| W[Work / Codex]
 D --> O[Reply outbox]
 O -->|Bounded long poll or fallback| H
 H -->|Dot: labelled reply then ACK| U
```

同一个入口无需再绑定一个竞争收信的机器人。私有桥接协议使用签名 HTTPS POST inbox/outbox/ack。经授权的宿主发送一条消息，Dot 通过官方事件取得不含正文的引用，再读取该引用对应的消息，完成回复入队；Muse 有待回复时长轮询，失败则回退短轮询，真正送达后 ACK。不能用重复触发代替回执重试。

## 四、如何开始（开发者参考）

1. 准备有正式授权微信连接及常驻能力的 Muse AI 宿主；确认个人账号已经能正常使用该连接。
2. 确认 ChatGPT Dot、私有 Site、MCP 工具和 MCP Events 在你自己的账号、计划与地区中确实可用。
3. 下载源码包，阅读 `muse/docs/deployment.md` 以及 `dot/SETUP.md`。独立创建自己的 owner-private relay Site，按官方文档配置；不要复用其他人的生产地址。
4. 在各自安全配置中设置专用随机 HMAC 签名密钥、Site scoped access credential 和本人白名单。不要在聊天中粘贴原始凭据，更不能提供 ChatGPT 密码或设备登录码。
5. 先运行离线 mock 测试，再由本人授权用非敏感文字做一条实际测试；检查白名单、签名、重复消息、错误后的回退和回执。正式转发默认关闭；只有验证通过并获得本人授权后才启用。
6. 保持敏感和高后果的操作在 ChatGPT 内进行直接确认。仅在允许的服务和地区使用，遵守服务条款。

官方资料：[MCP Events](https://developers.openai.com/plugins/build/mcp-events) · [About ChatGPT plugins](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) · [Sites data and connections](https://learn.chatgpt.com/docs/sites/data-and-connections)

## 五、现有成果和真实限制

| 项目 | 状态 |
| --- | --- |
| 单微信入口、自然语言选择和来源标注 | 原私人配置真实联调通过 |
| 预览版 Muse 测试 | 124/124 离线断言通过（含6项新增安全断言） |
| Dot 回归测试 | 事件订阅、签名、去重、加密存储、回执和长轮询通过 |
| 真实消息样本 | 6 条已接收和确认回执 |
| 实测延迟 | 原短轮询 22.71/23.99s；一次长轮询 20.70s 至回执（非性能保证） |
| 其他用户的干净安装、完整宿主 hook 适配 | 尚待独立验收 |

预览版改进了一项重要安全问题：原关键词分类器可能误判否定、假设或语音转写；现在正式转发必须同时有已验证的发送者和可信宿主明确语义路由决策，关键词仅供提示。这是预发行参考代码的改动，并未对当前私人运行环境部署该改动。真实延迟样本从 Muse 已收到微信消息开始计时，不含前置收信轮询；仅代表实际配置，不保证所有用户与地区可用，也不是统一竞品排名。

## 六、后续计划 / Roadmap

- 整理可直接浏览的源代码目录及完整中英文部署教程，核对第三方依赖与许可证。
- 完善新用户的两端交接方式、安全配置指引、环境检查、可撤销配对与异常恢复。
- 深入测试语音转写、模糊意图、错误转发、超时、长轮询、有条件的 Dot→Muse 消息，以及连接稳定性。
- 继续测量平台唤醒、模型处理、网络传输和回执各阶段；重点减少可控延迟，不绕过平台调度和限额。
- 真实端到端测试、开源贡献指南和版本化更新。只有可验证功能才声明完成。

## Credits / License

Maintained by **Cloudscape280**. Muse-side handoff MIT license and copyright retained in `muse/LICENSE`; Dot-side event subscription and encrypted-state primitives adapted from [Eric-Zhang1111/dot-wechat-ilink-skill](https://github.com/Eric-Zhang1111/dot-wechat-ilink-skill) v1.2.0, original MIT notice retained in `dot/LICENSE`, with additional notices alongside the template. Third-party software remains subject to its own licenses and terms. Neither OpenAI, Muse AI nor Tencent endorses this independent project.
