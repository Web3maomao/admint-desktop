# AdMint 桌面客户端：在同一编程会话中切换 AI 模型

[English](README.md) · 简体中文 · [Bahasa Indonesia](README.id.md)

[下载 Windows / macOS 版](https://www.admint.si/desktop#download) · [观看 30 秒演示](https://www.admint.si/guides/zh-cn/desktop-video.html) · [自带密钥接入指南](https://www.admint.si/guides/zh-cn/byok-ai-client.html)

AdMint Desktop 是一款多模型 AI 编程助手。可以自带 API Key（BYOK），也可以使用 AdMint 网关。比如先让一个模型分析函数，再让另一个模型根据分析结果补测试，不必另开会话。

[![AdMint 工作区中的模型选择器](https://www.admint.si/media/showcase/zh-CN/workspace-switcher.png)](https://www.admint.si/guides/zh-cn/desktop-video.html)

## 安装后试一遍

1. 从官网下载 Windows x64 安装包，或根据 Mac 芯片选择可用的 Apple 芯片（arm64）或 Intel（x64）版 DMG。查看更新说明，核对已公布的校验值。若系统提示发布者不受信任，请先确认安装包来源。
2. 使用官方网关时，在应用内发起登录，在浏览器确认设备。使用自定义供应商时，请配对使用该供应商的接口地址和密钥。发送前先确认计费方式。
3. 打开测试项目，输入 `@` 引用一个不含敏感信息的文件，预览本地脱敏结果。提问：**哪些输入会让这个函数出错？先不要修改文件。**
4. 在同一会话切换模型，继续问：**请为第一种情况写一个测试，只展示差异。** 应用前检查改动。不同模型的上下文和工具支持有差异，随请求附带的历史也可能发送给新供应商。

## 常见任务

- [切换模型](https://www.admint.si/guides/zh-cn/switch-models.html)：接近上下文上限时，先整理任务摘要。
- [导入 Claude Code 或 Codex App 会话](https://www.admint.si/guides/zh-cn/session-import.html)：先导入一条本地记录，核对工作目录。
- [通过 SSH 和 SFTP 操作远程项目](https://www.admint.si/guides/zh-cn/ai-ssh.html)：先用只读操作确认主机和路径，再决定是否允许写入。
- [直接接入 API](https://github.com/Web3maomao/admint-api-examples)：六种语言的示例及离线费用计算器。

## 反馈与仓库范围

本仓库只用于产品介绍、文档和公开反馈，**不包含客户端源码或安装包**。独立 API 示例仓库的 MIT 许可不适用于客户端。

[提交问题](https://github.com/Web3maomao/admint-desktop/issues/new)时请注明版本、系统、芯片架构、复现步骤、预期和实际结果。反馈公开可见，不要粘贴密钥、服务器地址、私有代码或原始日志。账号与安全问题请[私下联系支持](mailto:support@admint.ai)。
