# Interview AiMate 公式 MCP サーバー＆セットアップ CLI（`interview-aimate-agent`）

[![MCP Protocol](https://img.shields.io/badge/MCP-2025--03--26_Streamable_HTTP-10B981?style=flat-square)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/Tools-20_Typed_Tools-0EA5E9?style=flat-square)](./README.md#20-typed-mcp-tools--least-privilege-scopes)
[![公式サイト](https://img.shields.io/badge/Interview_AiMate-interviewaimate.com%2Fja-6366F1?style=flat-square)](https://interviewaimate.com/ja?utm_source=github&utm_medium=mcp_repo&utm_campaign=jp_kr_launch)

**[English](./README.md)** | **[简体中文](./README.zh-CN.md)** | **日本語** | **[한국어](./README.ko.md)**

**Claude Code**、**OpenAI Codex CLI**、**Cursor** などの **Streamable HTTP Model Context Protocol (MCP)** 対応エージェントを、あなたの **[Interview AiMate](https://interviewaimate.com/ja?utm_source=github&utm_medium=mcp_repo&utm_campaign=jp_kr_launch)** ワークスペース（職務経歴書、応募先JD、ハイブリッドRAG知識ベース、面接計画、面接後スコアカード）へ直接接続できます。

- **エンドポイント**：`https://api.interviewaimate.com/api/agent/mcp`（JSON-RPC `2.0` Streamable HTTP）
- **ローカル設定ファイルへの平文キー保存ゼロ**：環境変数 `INTERVIEW_AIMATE_AGENT_API_KEY` のみを参照し、シークレットをディスク上の設定ファイルに直書きしません。
- **最小権限（Least-Privilege）＆べき等性保護**：11種類の細粒度スコープ＋PostgreSQL `FORCE ROW LEVEL SECURITY` により安全にデータ分離されています。

---

## 🚀 3ステップで接続

1. **[interviewaimate.com/ja](https://interviewaimate.com/ja?utm_source=github&utm_medium=mcp_repo&utm_campaign=jp_kr_launch)** にサインイン（無料プラン利用可）→ **設定 → Agent API Keys** から必要なスコープのみを選択して `iam_live_...` キーを発行します：
   ```bash
   export INTERVIEW_AIMATE_AGENT_API_KEY="iam_live_your_key_here"
   ```
2. **Claude Code に1行で追加**：
   ```bash
   claude mcp add --transport http interview-aimate-agent https://api.interviewaimate.com/api/agent/mcp \
     --header "Authorization: Bearer \${INTERVIEW_AIMATE_AGENT_API_KEY}"
   ```
3. **OpenAI Codex CLI セーフセットアップ**：
   ```bash
   node bin/setup-agent-mcp.mjs
   ```

（全20ツールのスキーマ一覧は [English README](./README.md#20-typed-mcp-tools--least-privilege-scopes) を参照してください。）

---

## 🔗 関連リソース

- 🖥️ **Interview AiMate デスクトップ版ダウンロード（macOS / Windows）**：[interviewaimate.com/ja/download](https://interviewaimate.com/ja/download?utm_source=github&utm_medium=mcp_repo&utm_campaign=jp_kr_launch)
- 📚 **技術・英語面接チートシート集（552編）**：[`interviewaimate/tech-interview-handbook`](https://github.com/interviewaimate/tech-interview-handbook/blob/main/README.ja.md)
- 🧩 **無料 2,808問 LeetCode 日本語解法パターン集**：[interviewaimate.com/ja/leetcode/patterns](https://interviewaimate.com/ja/leetcode/patterns?utm_source=github&utm_medium=mcp_repo&utm_campaign=jp_kr_launch)
