# CCDV-F - Claude Certified Developer - Foundations

Direct examination blueprint, scoring specifications, and live-verified official documentation map for the **Claude Certified Developer - Foundations (`CCDV-F`)** certification (**Exam Guide Version 1.1, Effective December 7, 2026**).

---

## 1. Official Exam Specifications

| Parameter | Specification |
| :-- | :-- |
| **Credential** | Claude Certified Developer - Foundations |
| **Exam Code** | `CCDV-F` |
| **Issuer** | Anthropic (Claude Certification Program) |
| **Blueprint Version** | Version 1.1 (Effective December 7, 2026) |
| **Target Sitting Date** | Saturday, December 26, 2026 |
| **Question Count** | 70 items total (60 scored items and 10 unidentified unscored pretest items) |
| **Item Format** | Scenario-based multiple-choice items (each item states how many responses to select) |
| **Testing Time Limit** | 120 minutes (approximately 1.7 minutes per item) |
| **Passing Standard** | Criterion-referenced scaled score of 720 on a 100 to 1,000 scale |
| **Score Report Breakdown** | Pass/fail status, overall scaled score (100 to 1,000), and percent-correct by domain (pass/fail depends solely on total scaled score) |
| **Prerequisites** | None (awarded based on exam performance alone without mandatory course completion) |
| **Digital Credential** | Official digital certification badge issued via Credly |
| **Validity and Renewal** | 12 months from award date; renewable via a free non-proctored assessment on Anthropic Partner Academy before expiration (lapsed credentials require retaking the full proctored exam at full fee) |

---

## 2. Authoritative Primary Sources

- **Official Exam Guide PDF (Version 1.1, including 3 official sample questions and rationales)**: [Claude Certified Developer - Foundations Exam Guide (Updated Dec 7, 2026)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf)
- **Official Partner Prep Curriculum**: [Claude Certified Developer - Foundations Prep Course (Anthropic Partner Academy)](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations)
- **Official Certification Page**: [CCDV-F Certification Portal](https://anthropic-partners.skilljar.com/claude-certified-developer-foundations-certification)
- **Public Technical Courses Hub**: [Claude Academy](https://academy.claude.com/)

---

## 3. Official Version 1.1 Blueprint & Verified Reference Map

All 8 domains are ranked below by descending exam weight. The top four domains account for **64 percent** of scored questions, and the remaining four domains account for **36 percent**.

| Official Domain (Ranked by Weight) | Exam Weight | Tested Objectives (Version 1.1 Blueprint) | Verified Official References |
| :-- | --: | :-- | :-- |
| **Domain 2: Applications and Integration** | 20 percent | Messages API mechanics (streaming `message_delta` stop reasons and `message_stop` terminal events, tool use, vision, thinking, prompt caching, structured output, realtime versus batch), surface boundaries, SDLC configuration (`CLAUDE.md`, `settings.json`, model pinning, CI), Files API ingestion, and retry logic across API error classes (`rate_limit_error`, `overloaded_error`, `invalid_request_error`, timeout) | [Messages API](https://platform.claude.com/docs/en/api/messages), [Streaming](https://platform.claude.com/docs/en/build-with-claude/streaming), [Structured Outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs), [Files API](https://platform.claude.com/docs/en/build-with-claude/files), [API Errors](https://platform.claude.com/docs/en/api/errors), [Vision](https://platform.claude.com/docs/en/build-with-claude/vision) |
| **Domain 1: Agents and Workflows** | 17 percent | Choosing workflow versus agentic architectures, orchestrator and subagent decomposition, self-hosted harness versus managed sandboxed agent runtime, Claude Agent SDK definitions and deterministic hooks, and diagnosing misbehaving traces (loop termination, subagent isolation, memory, context management) | [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents), [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) |
| **Domain 6: Prompt and Context Engineering** | 15 percent | Long-session context management (compaction, tool-output pruning, subagent isolation, fresh-session criteria), prompt revision from regression evaluations (system versus user placement, zero/single/multi-shot, input sanitization), strict structured output with defensive parsing, and grounding with source citation (`not found`, full-context versus retrieval tradeoffs) | [Prompt Engineering](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview), [Context Windows](https://platform.claude.com/docs/en/build-with-claude/context-windows), [Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction), [Context Editing](https://platform.claude.com/docs/en/build-with-claude/context-editing), [Citations](https://platform.claude.com/docs/en/build-with-claude/citations) |
| **Domain 5: Model Selection and Optimization** | 12 percent | Tokens, context windows, sampling and non-determinism, adaptive thinking and effort levels, model tier tradeoffs (quality, latency, cost) with release regression planning, and cost optimization via prompt caching (single, layered, and rolling breakpoints), batch processing, and token budgets | [Models Overview](https://platform.claude.com/docs/en/models/overview), [Adaptive Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking/adaptive), [Effort](https://platform.claude.com/docs/en/build-with-claude/effort), [Prompt Caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [Batch Processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) |
| **Domain 4: Eval, Testing, and Debugging** | 10 percent | Calibrated LLM-as-judge harnesses against human-labeled data, golden sets, regression tests, behavioral checks, defensible metrics, and trace failure-mode diagnosis (hallucination, refusal, under-acting, context loss, format drift, inconsistent output) isolating integration-layer versus model-output causes | [Develop Tests and Evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) |
| **Domain 8: Tools and MCP** | 10 percent | Tool schema design, invocation descriptions, minimal actionable response shaping, structured errors, execution side and approval patterns, Model Context Protocol server integration (resources, tools, prompts; stdio versus HTTP transport; authentication), and choosing among built-in tools, custom tools, Skills, and Model Context Protocol servers | [Tool Use Overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), [MCP Connector](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector), [MCP Introduction](https://modelcontextprotocol.io/docs/getting-started/intro), [MCP Architecture](https://modelcontextprotocol.io/docs/learn/architecture), [MCP Specification](https://modelcontextprotocol.io/specification/latest) |
| **Domain 3: Claude Code** | 8 percent | Operating across CLI, desktop, IDE, web, and mobile surfaces, session management, `CLAUDE.md` hierarchy and precedence, `settings.json`, permission modes, headless and streaming modes, and choosing or packaging extensions (Skills, plugins, Rules files, hooks, subagents, slash commands) | [Claude Code Overview](https://code.claude.com/docs/en/overview), [Memory (`CLAUDE.md`)](https://code.claude.com/docs/en/memory), [Settings](https://code.claude.com/docs/en/settings), [Permissions](https://code.claude.com/docs/en/permissions), [Hooks](https://code.claude.com/docs/en/hooks), [Skills](https://code.claude.com/docs/en/skills), [Subagents](https://code.claude.com/docs/en/sub-agents), [Plugins](https://code.claude.com/docs/en/plugins/overview) |
| **Domain 7: Security and Safety** | 8 percent | Prompt-injection and jailbreak defenses on untrusted inputs, deterministic guardrail layering and least privilege via hooks against destructive actions, and API key handling (server-side proxy rather than client embedding, workspace-scoped versus Admin API keys, environment separation, rotation, access monitoring) | [Prompt Injection Defense](https://platform.claude.com/docs/en/build-with-claude/prompt-injection), [Mitigate Jailbreaks](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks), [Admin API](https://platform.claude.com/docs/en/manage-claude/admin-api) |

---

## 4. Official Sample Question Takeaways (Exam Guide Pages 9 to 11)

- **Streaming Terminal Events (Domain 2)**: `content_block_stop` closes only a single content block, not the entire message. Production streaming handlers must treat `message_stop` as the terminal event and inspect `stop_reason` in `message_delta` so output-limit truncations (`max_tokens`) are detected rather than displayed as complete.
- **Layered Prompt Cache Breakpoints (Domain 5)**: Prompt caching matches on exact prefix equality up to a breakpoint. Placing a single breakpoint after a per-request user question prevents reuse; layering breakpoints by change cadence (after static system/tool definitions, then after semi-static customer policy documents) maximizes cache reads without altering model behavior.
- **Tool Disambiguation and Recovery (Domain 8)**: Parameter validation failures belong in the tool definition itself (explicitly specifying expected identifier format, examples, and asking the user when missing) paired with structured error returns naming the expected format, rather than broad system prompts or expanding the tool surface with ambiguous lookup-by-name tools.

---

## 5. Study Preparation Checklist

- [ ] Read the [Official CCDV-F Exam Guide (Version 1.1)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf) in full and verify mastery of all three official sample questions (pages 9 to 11).
- [ ] Review priority modules in the [Claude Certified Developer - Foundations Prep Course](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations).
- [ ] Review **Domain 2** (Applications and Integration, 20 percent) using the Section 3 official documentation links.
- [ ] Review **Domain 1** (Agents and Workflows, 17 percent) using the Section 3 official documentation links.
- [ ] Review **Domain 6** (Prompt and Context Engineering, 15 percent) using the Section 3 official documentation links.
- [ ] Review **Domain 5** (Model Selection and Optimization, 12 percent) using the Section 3 official documentation links.
- [ ] Review **Domain 4** (Eval, Testing, and Debugging, 10 percent) and **Domain 8** (Tools and MCP, 10 percent) using the Section 3 official documentation links.
- [ ] Review **Domain 3** (Claude Code, 8 percent) and **Domain 7** (Security and Safety, 8 percent) using the Section 3 official documentation links.
