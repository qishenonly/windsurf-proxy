<p align="center">
  <img src="./assets/icon.png" width="128" height="128" alt="Windsurf Proxy">
</p>

<h1 align="center">Windsurf Proxy</h1>

<p align="center">
  <strong>🌬️ 多账号管理 · OpenAI 兼容 API · 智能负载均衡</strong>
</p>

<p align="center">
  <a href="#功能特性">功能特性</a> •
  <a href="#下载安装">下载安装</a> •
  <a href="#快速开始">快速开始</a> •
  <a href="#兼容工具">兼容工具</a> •
  <a href="#常见问题">常见问题</a>
</p>

---

## 简介

**Windsurf Proxy** 是一款桌面工具，帮助你集中管理多个 Windsurf 账号，并将它们统一为一个标准的 **OpenAI 兼容 API** 接口，可在任意支持 OpenAI API 的应用中直接使用。

打开即用，无需复杂配置。

## 功能特性

### 🤖 多模型访问
- 支持 Claude、GPT、Gemini、DeepSeek、Llama、Qwen、Grok、Kimi 等 **70+ 主流 AI 模型**
- 完整的流式和非流式响应支持
- 精确的 Token 用量统计

### 👥 多账号管理
- 同时管理多个 Windsurf 账号
- 输入邮箱密码即可添加，全自动登录
- 可视化查看每个账号的健康状态和请求统计

### ⚖️ 智能负载均衡
- 多种调度策略：加权轮询、最少连接、普通轮询
- 自动健康检查，故障节点自动切换
- 请求失败自动重试，保证可用性

### 🖥️ 可视化管理
- **仪表盘**：运行状态、请求统计一目了然
- **账号管理**：添加 / 删除 / 查看实例状态
- **API 密钥**：创建密钥并设置速率限制和模型白名单
- **请求历史**：追踪每次请求的模型、耗时、Token 用量
- **实时日志**：运行日志实时推送
- **配置持久化**：所有设置自动保存，重启不丢失

### 🔐 安全控制
- API 密钥认证保护
- 按密钥设置可访问的模型范围
- 按密钥设置请求频率限制

## 下载安装

从 [Releases](../../releases) 页面下载最新版本：

| 平台 | 文件 | 说明 |
|------|------|------|
| **macOS (Apple Silicon)** | `Windsurf.Proxy_x.x.x_aarch64.dmg` | M1 / M2 / M3 / M4 芯片 |
| **macOS (Intel)** | `Windsurf.Proxy_x.x.x_x64.dmg` | Intel 芯片 |
| **Windows** | `Windsurf.Proxy_x.x.x_x64-setup.exe` | Windows 10/11 64 位 |
| **Windows (MSI)** | `Windsurf.Proxy_x.x.x_x64_en-US.msi` | 企业部署 |

下载后双击安装，打开即用。

## 快速开始

### 1. 安装并打开

下载安装包，安装后启动 **Windsurf Proxy**。软件会自动启动所有服务。

### 2. 添加账号

在管理界面点击「添加实例」，输入 Windsurf 账号的邮箱和密码，点击确认即可。

### 3. 使用 API

将以下地址配置到你常用的 AI 工具中：

```
API Base URL: http://localhost:8000/v1
```

然后在工具中选择任意支持的模型即可使用。

## 兼容工具

配置为 OpenAI 自定义端点即可在以下工具中使用：

- **[Cursor](https://cursor.sh)** — AI 编程编辑器
- **[ChatBox](https://chatboxai.app)** — AI 桌面聊天客户端
- **[Open WebUI](https://openwebui.com)** — 自托管 AI 聊天界面
- **[LobeChat](https://lobechat.com)** — 现代 AI 聊天应用
- **[沉浸式翻译](https://immersivetranslate.com)** — 网页翻译工具
- 其他任何支持自定义 OpenAI API 端点的工具

## 支持的模型

<details>
<summary>点击展开完整模型列表（70+）</summary>

**Claude** — `claude-3-opus` `claude-3.5-sonnet` `claude-3.5-haiku` `claude-3.7-sonnet`

**GPT** — `gpt-4` `gpt-4o` `gpt-4o-mini` `gpt-4.1` `gpt-4.1-mini` `gpt-4.1-nano`

**O-Series** — `o3` `o3-mini` `o4-mini`

**Gemini** — `gemini-2.0-flash` `gemini-2.5-pro`

**DeepSeek** — `deepseek-v3` `deepseek-r1`

**Llama** — `llama-3.1-8b` `llama-3.1-70b` `llama-3.1-405b` `llama-3.3-70b` `llama-4-scout` `llama-4-maverick`

**Qwen** — `qwen-2.5-7b` `qwen-2.5-72b` `qwen-2.5-coder-32b`

**Grok** — `grok-2` `grok-3` `grok-3-mini`

**其他** — `mistral-7b` `mistral-small` `kimi-1.5-thinking` `glm-4-flash` 等

</details>

## 截图

> _截图待补充_

## 常见问题

### Q: 支持哪些操作系统？
**A:** macOS（Apple Silicon 和 Intel）以及 Windows。

### Q: 需要先安装 Windsurf 吗？
**A:** 需要安装 Windsurf，但**不需要启动**。软件会自动调用所需组件，无需手动打开 Windsurf IDE。

### Q: 可以同时管理多少个账号？
**A:** 没有硬性限制，取决于系统资源。

### Q: 配置保存在哪里？
**A:** 自动保存在系统用户目录下，卸载软件不会丢失。

### Q: 如何更新？
**A:** 从 [Releases](../../releases) 下载最新版本覆盖安装，已有配置不受影响。

## 免责声明

本项目仅供学习和研究目的。使用者应遵守相关服务条款。作者不对任何滥用行为承担责任。

## License

[MIT](LICENSE)
