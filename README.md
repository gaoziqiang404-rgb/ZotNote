# ZotNote

面向 Android 平板科研阅读的文献、手写笔记、思维框图和 AI 辅助问答工具。当前公开测试版 **0.27.54-beta.1** 优化了文库、阅读器与 AI 助读的界面，支持三种主题。

**免费、仅限非商业使用；软件自有源码不再公开。** 本下载入口提供官方安装包、图文教程和许可，不提供软件开发或二次分发授权。完整条件见 [使用许可](LICENSE) 和 [中文说明](docs/license-zh.md)。旧版已经合法取得的许可不因新版条款被追溯撤销；第三方组件继续按原许可使用。

## 从这里开始

1. [下载 0.27.54-beta.1 APK](https://github.com/gaoziqiang404-rgb/ZotNote/releases/tag/v0.27.54-beta.1)：多数较新安卓平板选 ARM64；不确定架构时选 universal，二选一。
2. [新手图文教程](docs/tutorial/README.md)：安装 → 先备份 → Zotero 连接 → 文件同步 → 阅读/记录 → DeepSeek → 恢复与排错。教程包含真实软件及官网配图。
3. **先完成已校验备份，再覆盖升级同一公开版，不要卸载。** [旧个人版迁移与重装恢复](docs/tutorial/08-migration.md) 需要按教程操作，应用之间不会自动迁移资料。
4. [数据、隐私与费用](docs/privacy.md)：AI 使用自己的 API Key；论文、历史和页面图像可能发送到你启用的 AI 服务。

GitHub 自动生成的 “Source code (zip/tar.gz)” 是本下载仓库的教程和许可归档，**不是 Android 软件源码，也不是安装包**。安装请下载名称以 `.apk` 结尾的附件。

## 主要能力

- Zotero 个人文库题录、集合、PDF 与批注同步，支持官方文件存储或自己的 WebDAV。
- PDF 阅读、手写、荧光笔、文字批注、随文笔记、插图、思维框图与本地手写本。
- 自动完整备份、内容校验与恢复。同步不等于备份，框图等本机内容应通过完整备份保护。
- 可选 DeepSeek 问答、论文读图、精读、证据折叠、引用预览及跳转、历史对话、资料检索和插入笔记/框图。
- 使用统计默认开启，可随时关闭或请求删除本安装记录；不上传论文或聊天。见 [统计说明](docs/tutorial/10-usage-statistics.md)。
- 打开软件时接收应用内公告，支持详情与公告中心；与统计开关独立。见 [公告说明](docs/tutorial/11-announcements.md)。

除你主动启用的 DeepSeek API 用量外，内置检索仅使用免费方案，免费权限或额度不足时跳过并提示，不自动切换付费服务。Zotero 官方存储额度外的费用或第三方自选服务，由对应服务方决定。

## 适用范围与反馈

最低 Android 8.0，主要面向安卓平板；不是 iPad 应用，不代表所有设备和手写笔都已实测。不是 Zotero、DeepSeek 或 Nature 的官方客户端或认证产品。

反馈请使用 [Issues](https://github.com/gaoziqiang404-rgb/ZotNote/issues)，附上版本、设备、复现步骤及打码后的截图。不要公开密钥、私人论文、完整备份或个人账户信息。业余维护，不承诺响应时限。

[本版更新说明](docs/RELEASE_NOTES-0.27.54-beta.1.md) · [历史分发与核验记录](docs/DISTRIBUTION_ACCEPTANCE.md) · [第三方许可和材料](THIRD_PARTY_NOTICES.md) · [中文使用许可](docs/license-zh.md)
