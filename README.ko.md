# Interview AiMate 공식 MCP 서버 & 설정 CLI (`interview-aimate-agent`)

[![MCP Protocol](https://img.shields.io/badge/MCP-2025--03--26_Streamable_HTTP-10B981?style=flat-square)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/Tools-20_Typed_Tools-0EA5E9?style=flat-square)](./README.md#20-typed-mcp-tools--least-privilege-scopes)
[![공식 웹사이트](https://img.shields.io/badge/Interview_AiMate-interviewaimate.com%2Fko-6366F1?style=flat-square)](https://interviewaimate.com/ko?utm_source=github&utm_medium=mcp_repo&utm_campaign=jp_kr_launch)

**[English](./README.md)** | **[简体中文](./README.zh-CN.md)** | **[日本語](./README.ja.md)** | **한국어**

**Claude Code**, **OpenAI Codex CLI**, **Cursor** 및 모든 **Streamable HTTP Model Context Protocol (MCP)** 클라이언트를 본인의 **[Interview AiMate](https://interviewaimate.com/ko?utm_source=github&utm_medium=mcp_repo&utm_campaign=jp_kr_launch)** 워크스페이스(구조화된 이력서, 목표 채용공고 JD, 하이브리드 RAG 지식 베이스, 면접 일정 플랜, 면접 후 AI 채점 복기 리포트)에 직접 연결합니다.

- **엔드포인트**: `https://api.interviewaimate.com/api/agent/mcp` (JSON-RPC `2.0` Streamable HTTP)
- **로컬 디스크 평문 키 저장 제로**: 설정 파일에는 환경변수 이름(`INTERVIEW_AIMATE_AGENT_API_KEY`)만 기록하며 API 키 원문을 하드코딩하지 않습니다.
- **최소 권한(Least-Privilege) & 멱등성 보장**: 11개 세분화 권한 스코프 + PostgreSQL `FORCE ROW LEVEL SECURITY` 테넌트 격리 + 쓰기 작업 낙관적 락(`expected_revision`)을 적용합니다.

---

## 🚀 3단계 빠른 연동

1. **[interviewaimate.com/ko](https://interviewaimate.com/ko?utm_source=github&utm_medium=mcp_repo&utm_campaign=jp_kr_launch)** 로그인(무료 플랜 포함) → **설정 → Agent API Keys**에서 필요한 최소 권한만 선택해 `iam_live_...` 키를 발급받습니다:
   ```bash
   export INTERVIEW_AIMATE_AGENT_API_KEY="iam_live_your_key_here"
   ```
2. **Claude Code 한 줄 등록**:
   ```bash
   claude mcp add --transport http interview-aimate-agent https://api.interviewaimate.com/api/agent/mcp \
     --header "Authorization: Bearer \${INTERVIEW_AIMATE_AGENT_API_KEY}"
   ```
3. **OpenAI Codex CLI 안전 초기화**:
   ```bash
   node bin/setup-agent-mcp.mjs
   ```

(전체 20개 타입드 MCP 도구 명세는 [English README](./README.md#20-typed-mcp-tools--least-privilege-scopes)를 참고하세요.)

---

## 🔗 관련 면접 대비 리소스

- 🖥️ **Interview AiMate 데스크톱 클라이언트 다운로드 (macOS / Windows)**: [interviewaimate.com/ko/download](https://interviewaimate.com/ko/download?utm_source=github&utm_medium=mcp_repo&utm_campaign=jp_kr_launch)
- 📚 **기술·영어 면접 실전 핸드북 (552편)**: [`interviewaimate/tech-interview-handbook`](https://github.com/interviewaimate/tech-interview-handbook/blob/main/README.ko.md)
- 🧩 **무료 2,808문제 LeetCode 한국어 풀이 패턴 허브**: [interviewaimate.com/ko/leetcode/patterns](https://interviewaimate.com/ko/leetcode/patterns?utm_source=github&utm_medium=mcp_repo&utm_campaign=jp_kr_launch)
