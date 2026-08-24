# SingLinkVPN 2026 独立无日志验证证据库

[English](./README.md) · [多语言证据网站](https://singlinklabs.github.io/singlinkvpn-no-logs-report/) · [SingLinkNews 技术解析](https://singlinknews.com/zh-Hans/singlinkvpn-v25-security-no-logs)

这是只对应 SingLinkVPN 无日志验证 v1.0 的独立公开库，审计基准日为 2026-07-29。报告与结论由 VPNTestor Platform／Openscore VPN 发布，James Robert Smith 为具名审计负责人及签署人；SingLinkLabs 只维护证据索引，并非第三方验证执行方。

验证范围包括受限制只读生产环境检查、中央流量统计结构与报告界面，以及报告列明的节点、协议、保留、支持和诊断控制。审计方公布的结果是在列明范围及基准日内通过。

仓库保存六种签名原件对应的 SHA-256 清单、Ed25519 签名、公钥、范围与限制资料、JSON/JSON-LD、引用说明及八种语言证据页。第三方报告没有附带再发布许可证，因此本库不复制报告全文，只链接正式原件。详情见 [RIGHTS.md](./RIGHTS.md)。

```sh
npm test
npm run verify:remote
```

“无日志”不代表完全不处理有限的账户、计量、支持或用户主动提交的诊断数据。公开元数据有利于发现和核验，但不保证收录、排名、外链或 AI 引用。
