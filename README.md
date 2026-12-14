# Interview AiMate MCP (`interview-aimate-agent`)

[![MCP Protocol](https://img.shields.io/badge/MCP-2025--03--26_Streamable_HTTP-10B981?style=flat-square)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/Tools-20_Typed_Tools-0EA5E9?style=flat-square)](#20-typed-mcp-tools--least-privilege-scopes)
[![Website](https://img.shields.io/badge/Website-interviewaimate.com-6366F1?style=flat-square)](https://interviewaimate.com/en?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate?style=flat-square)](./LICENSE)

**English** | **[简体中文](./README.zh-CN.md)** | **[日本語](./README.ja.md)** | **[한국어](./README.ko.md)**

Connect **Claude Code**, **OpenAI Codex CLI**, **Cursor**, or any **Streamable HTTP Model Context Protocol (MCP)** client directly to your **[Interview AiMate](https://interviewaimate.com/en?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix)** workspace—including your verified Resumes, target Job Descriptions, Hybrid RAG Knowledge Collections, Interview Plans, and Post-Interview Scorecards.

- **Endpoint**: `https://api.interviewaimate.com/api/agent/mcp` (JSON-RPC `2.0` Streamable HTTP, protocol `2025-03-26`)
- **Zero Plaintext Secrets on Disk**: Your scoped `iam_live_...` Agent API Key stays in `INTERVIEW_AIMATE_AGENT_API_KEY` and is never hardcoded into config files by the initializer.
- **Least-Privilege by Design**: 11 granular permission scopes + per-tenant PostgreSQL `FORCE ROW LEVEL SECURITY` + idempotent write protection (`idempotency_key` & `expected_revision`).

---

## 🚀 Quick Start

### 1. Issue a Scoped Agent API Key
1. Sign in at **[interviewaimate.com](https://interviewaimate.com/en?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix)** (Free plan included) → **Settings → Agent API Keys**.
2. Create a key with only the scopes your workflow needs (e.g., `resumes:read`, `job_descriptions:read`, `knowledge:read`, `plans:read`, `interviews:read`).
3. Export it in your shell profile:
   ```bash
   export INTERVIEW_AIMATE_AGENT_API_KEY="iam_live_your_key_here"
   ```

### 2. Configure Your Coding Agent

#### Claude Code
```bash
claude mcp add --transport http interview-aimate-agent https://api.interviewaimate.com/api/agent/mcp \
  --header "Authorization: Bearer \${INTERVIEW_AIMATE_AGENT_API_KEY}"
```

#### OpenAI Codex CLI (One-Command Safe Initializer)
```bash
git clone https://github.com/interviewaimate/interview-aimate-mcp.git
node interview-aimate-mcp/bin/setup-agent-mcp.mjs
```

#### Cursor (`.cursor/mcp.json`)
See [`examples/cursor-mcp.json`](./examples/cursor-mcp.json).

---

## 🧰 20 Typed MCP Tools & Least-Privilege Scopes

| Tool Name | Scope Required | Mode | Description |
| :--- | :--- | :---: | :--- |
| `interview_aimate_account_get` | `account:read` | Read | Read authenticated candidate account summary |
| `interview_aimate_usage_summary` | `usage:read` | Read | Read current plan tier and quota usage summary |
| `interview_aimate_resume_list` | `resumes:read` | Read | List owned structured resumes (`limit`, `cursor`) |
| `interview_aimate_resume_get` | `resumes:read` | Read | Read a specific resume profile (`resume_id`, `include`) |
| `interview_aimate_job_description_list` | `job_descriptions:read` | Read | List saved target job descriptions |
| `interview_aimate_job_description_get` | `job_descriptions:read` | Read | Read a specific target JD (`job_description_id`) |
| `interview_aimate_knowledge_collection_list` | `knowledge:read` | Read | List active Cloud RAG knowledge collections |
| `interview_aimate_knowledge_source_list` | `knowledge:read` | Read | List ready published sources in a collection |
| `interview_aimate_knowledge_source_get` | `knowledge:read` | Read | Read a published knowledge cheatsheet/source |
| `interview_aimate_plan_list` | `plans:read` | Read | List scheduled interview plans |
| `interview_aimate_plan_get` | `plans:read` | Read | Read an interview plan and linked resume/JD/knowledge |
| `interview_aimate_plan_create` | `plans:write` | Write | Create a new interview plan and link prep materials |
| `interview_aimate_plan_update` | `plans:write` | Write | Update an interview plan (`expected_revision`) |
| `interview_aimate_interview_list` | `interviews:read` | Read | List interview session archives (`q`, `status`, `from`, `to`) |
| `interview_aimate_interview_get` | `interviews:read` | Read | Read full merged transcript & review of an interview |
| `interview_aimate_interview_create` | `interviews:write` | Write | Create an interview session archive |
| `interview_aimate_interview_update` | `interviews:write` | Write | Update interview metadata |
| `interview_aimate_interview_restore` | `interviews:write` | Write | Restore an archived interview |
| `interview_aimate_interview_archive` | `interviews:delete` | Destructive | Soft-archive an interview (`confirm: true` required) |
| `interview_aimate_interview_analyze` | `interviews:analyze` | Write | Trigger evidence-grounded post-interview scoring & review |

---

## 🔗 Related Resources

- 🌐 **Official Website & Desktop Client (macOS / Windows)**: [interviewaimate.com](https://interviewaimate.com/en/download?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix)
- 📖 **552 Quad-Lingual Tech Interview Cheat Sheets**: [`interviewaimate/tech-interview-handbook`](https://github.com/interviewaimate/tech-interview-handbook)
- 🧩 **2,808 Free LeetCode Solving Patterns**: [interviewaimate.com/en/leetcode/patterns](https://interviewaimate.com/en/leetcode/patterns?utm_source=github&utm_medium=mcp_repo&utm_campaign=gh_matrix)
