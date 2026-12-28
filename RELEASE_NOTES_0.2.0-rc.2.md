# CloudWeChatBridge 0.2.0-rc.2

**Offline developer candidate.** This release concentrates on a practical, owner-authorized WeChat → Muse → ChatGPT Dot text bridge. It uses Dot’s existing project capabilities rather than rebuilding its task manager. The public package is reproducible offline; the historical live configuration remains separate.

- Local pairing revocation, stale worker invalidation, and isolation of historical pending deliveries.
- Explicitly authorized forwarding of existing transcript text; no live audio or file transmission claim.
- 124 reference assertions and 86 additional Python tests, Worker regression and clean build. The optional shared-state research includes 48 isolated Git runs with no extra commits or unrelated rework; executors are deterministic, not external models.
- Start with `python3 -IB examples/demo.py` and `python3 -IB tools/verify.py` from the extracted root. Python 3.11+, Node.js 24, Bash and Git are needed. See the archive’s bilingual README, INSTALL, TEST_REPORT and VISION_AND_ROADMAP.
- Cross-provider collaboration, shared state and lower incremental API costs are future research, not shipped capabilities. Live availability, subscription terms and consent must be established for each provider; no cost-savings guarantee.

Source archive SHA-256: `d30befbf69b21a7e2118c7962c31d5cd9a74369d193ae31de9a2628ffd25c2b0`.

## 中文说明

本版本继续完善微信 → Muse → ChatGPT Dot 的本人授权文字桥接，保留 Dot 原生项目管理能力，不重复构建任务调度系统。加入本地撤销配对、旧进程失效、历史待办隔离和已有转写文本授权验证。124 项参考断言、86 项 Python 回归及 Worker 构建测试通过；可选跨平台研究中 48 次本地 Git 运行零额外提交、零无关返工，执行者不是外部 AI。解压源码后运行上述命令即可复现离线演示；新版尚未经过新手机或新账号的实机联调。真实附件、跨平台协作及实际成本节省仍是后续方向。欢迎社区参与、提供可复现的使用反馈和改进建议。
