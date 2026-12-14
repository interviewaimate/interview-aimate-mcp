# 面试AI搭子 MCP 接入工具与 20 工具规范（`interview-aimate-agent`）

[![MCP 协议](https://img.shields.io/badge/MCP-2025--03--26_Streamable_HTTP-10B981?style=flat-square)](https://modelcontextprotocol.io)
[![标准工具](https://img.shields.io/badge/MCP_Tools-20_个类型化工具-0EA5E9?style=flat-square)](./README.md#20-typed-mcp-tools--least-privilege-scopes)
[![官网](https://img.shields.io/badge/面试AI搭子-interviewaimate.com-6366F1?style=flat-square)](https://interviewaimate.com/zh?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix)

**[English](./README.md)** | **简体中文** | **[日本語](./README.ja.md)** | **[한국어](./README.ko.md)**

将 **Claude Code**、**OpenAI Codex CLI**、**Cursor** 或任意支持 **Streamable HTTP MCP** 的 AI 智能体，直连到你的 **[面试AI搭子（Interview AiMate）](https://interviewaimate.com/zh?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix)** 求职工作区——直接在编辑器中检索你的结构化简历、目标岗位 JD、云端混合检索知识库、面试排期计划与面后评分复盘记录。

- **服务端点**：`https://api.interviewaimate.com/api/agent/mcp`（JSON-RPC `2.0` Streamable HTTP）
- **本地零明文密钥落盘**：初始化脚本仅在配置文件中登记环境变量名 `INTERVIEW_AIMATE_AGENT_API_KEY`，不将密钥写入磁盘。
- **最小权限与幂等保护**：细分为 11 类权限 Scope，写操作强制校验 `idempotency_key` 与乐观锁 `expected_revision`。

---

## 🚀 三步快速接入

1. 登录 **[interviewaimate.com](https://interviewaimate.com/zh?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix)**（注册即享免费版）→ **设置 → Agent API Keys**，按需勾选最小权限签发 `iam_live_...` 密钥：
   ```bash
   export INTERVIEW_AIMATE_AGENT_API_KEY="iam_live_你的密钥"
   ```
2. **Claude Code 一行命令接入**：
   ```bash
   claude mcp add --transport http interview-aimate-agent https://api.interviewaimate.com/api/agent/mcp \
     --header "Authorization: Bearer \${INTERVIEW_AIMATE_AGENT_API_KEY}"
   ```
3. **Codex CLI 自动安全写入（自动 `0600` 备份 `~/.codex/config.toml`）**：
   ```bash
   node bin/setup-agent-mcp.mjs
   ```

---

## 🔗 相关求职资源

- 🖥️ **下载 macOS / Windows 隐身桌面客户端**：[interviewaimate.com/zh/download](https://interviewaimate.com/zh/download?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix)
- 📚 **552 篇四语种技术面试速查手册**：[`interviewaimate/tech-interview-handbook`](https://github.com/interviewaimate/tech-interview-handbook)
- 🧩 **免费 2,808 道 LeetCode 解题模式库 & 530 道岗位真题**：[interviewaimate.com/zh/leetcode/patterns](https://interviewaimate.com/zh/leetcode/patterns?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix) · [interviewaimate.com/questions](https://interviewaimate.com/questions?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix)
