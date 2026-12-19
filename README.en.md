<p align="center">
  <img src="assets/badge.png" alt="Claude Certified Architect - Foundations" width="160" />
</p>

# CCAR-F: how I passed

[한국어](README.md)

I took the Claude Certified Architect – Foundations (CCAR-F) at a Pearson VUE test center on 2026-12-19 and passed.
It was harder than I expected. Here is how I studied.

Jump to: [35 morning questions](https://demonicksj.github.io/ccar-f-study-guide/morning/) / [practice quiz](https://demonicksj.github.io/ccar-f-study-guide/quiz/) / [domain summaries](#domain-summaries)

## About the exam

It keeps asking "what would you do in this situation?" about things built with the Claude API, Agent SDK, Claude Code, and MCP. The tables follow Exam Guide v1.0 (July 2026). Things change, so check again before you register.

| Item | Detail |
|---|---|
| Questions | 60, multiple choice and multiple response |
| Time | 120 minutes |
| Language | I took it in English |
| Structure | 4 scenarios drawn from 6 published ones |
| Passing score | 720 on a scaled range of 100–1,000 |
| Fee | 125 USD |
| Validity | 12 months |
| Delivery | Proctored, online (OnVUE) or at a test center |
| Registration | Anthropic Partner Academy, then Pearson VUE scheduling |

| Domain | Weight |
|---|---:|
| D1. Agentic Architecture & Orchestration | 27% |
| D2. Tool Design & MCP Integration | 18% |
| D3. Claude Code Configuration & Workflows | 20% |
| D4. Prompt Engineering & Structured Output | 20% |
| D5. Context Management & Reliability | 15% |

You could reschedule or cancel up to 1 hour before an online exam, or 48 hours before a test center exam ([Pearson VUE](https://www.pearsonvue.com/us/en/anthropic.html), checked 2026-12-12).

## How hard it was

It's like the AWS Certified Solutions Architect exams: you get a situation and pick the right solution or cause.
So knowing the terms isn't enough. All the options look reasonable, and you have to pick the one that fits the situation.

You also need the English vocabulary, such as probability and statistics terms or prompt engineering terms.
So I memorized English words on the side too.

## How I studied

From 2026-12-02 to 12-19.

- At the desk: about 22 hours 24 minutes (focus app)
- Commuting by car: around 5 hours (rough)

What I did:

1. Took the 30 Task Statements in the Exam Guide as the scope.
2. Went through each domain once with examples.
3. Solved 5 English questions every morning.
4. Took two mock exams.
5. For misses, reread the concept and tried a similar question.

### Morning questions in English (at the desk, written)

- From 2026-12-13 to 12-19, Claude Duet sent 5 questions in English every day at 9:13 a.m., 35 in total.
- The difficulty went up to "hard" on 12-14 and "very hard" from 12-15, and the question and option patterns were made more realistic.
- These are practice questions written by Duet, not real exam items.
- Questions and explanations (answer notes in Korean): [web page](https://demonicksj.github.io/ccar-f-study-guide/morning/) · [Markdown](morning-questions.md)
- Separately, I solved 8 questions (5 general, 3 on Task 1.1) during a chat lesson on the evening of 12-12.

#### What the questions covered

<details>
<summary>Topics by date</summary>

| Date | Level | Topics (5 a day, mixed across D1–D5) |
|---|---|---|
| 12-13 | Basic | parallel subagents, tool error results, `.claude/rules/`, Batch API, request for a human |
| 12-14 | Hard | size of subagent returns, paginating tool results, `-p` in CI, nullable fields, code gates |
| 12-15 | Very hard | managed settings, `max_tokens` stops, MCP resources, `custom_id`, PreToolUse hooks |
| 12-16 | Very hard | passing context to subagents, human handoff, `/memory`, prompt caching, `tool_choice: any` |
| 12-17 | Very hard | empty result vs. failure, tool descriptions, skill `context: fork`, notes before compacting, limits of retry |
| 12-18 | Very hard | iterative refinement, independent review, narrow tools, confidence calibration, multi-turn limits of Batch |
| 12-19 | Very hard | PostToolUse normalization, MCP resources, plan mode, multi-pass review, provenance |

</details>

Once I moved to "very hard," the scenarios got longer and picked up details that didn't matter. All four options made sense and one sentence decided it. Some asked what to do first.

<details>
<summary>Sample question (12-13, basic)</summary>

A research system built on the Claude Agent SDK has a coordinator agent that must gather information on four independent subtopics, each handled by a dedicated subagent. Runs take too long because the coordinator waits for each subagent to finish before delegating the next. What is the most effective change?

- A. Keep delegating one subagent per turn, but shorten each subagent's system prompt
- B. Merge the four subagents into one subagent with all tools so only one delegation is needed
- C. Have the coordinator emit multiple Task tool calls in a single response so the independent subagents run in parallel
- D. Let each subagent spawn the next subagent when it finishes its own subtopic

**Answer: C.** Independent subagents run in parallel when the coordinator calls them all in one response. Delegating one per turn (A) only adds latency.

</details>

### Audio study in the car (while commuting, spoken answers)

On my commute I studied by voice with Claude Duet. Claude explained the concepts domain by domain, asked questions in Korean, and I answered out loud. When we did it in English, I had it give the correct answer and also explain the wrong options and traps in English. These questions were not saved.

| Date | Topics |
|---|---|
| 12-13 | D5 (Tasks 5.2–5.6) |
| 12-14 | D4 core concepts, quick pass over D3 |
| 12-16 | D1 (Tasks 1.1–1.4) |
| 12-17 | D4 in depth (Tasks 4.1–4.4) |

### What I found out

When AI writes practice questions, the longest option is often the right one. I could guess by length alone, so I had the options rewritten. Check this first if you make your own.

My focus faded after about 20 questions. Sitting for 120 minutes takes practice too.

### Where I looked

- [Claude Code docs](https://code.claude.com/docs)
- [Claude API docs](https://platform.claude.com/docs)
- [MCP docs](https://modelcontextprotocol.io)
- [neyait's CCA series](https://neyait.tistory.com/93): a blog I kept going back to and got a lot of help from.

## Study tools I built with Claude

They open in a browser, on desktop or phone, with nothing to install. Your progress stays in that browser.

| Tool | What it is |
|---|---|
| [Practice quiz](https://demonicksj.github.io/ccar-f-study-guide/quiz/) | 360 questions with an English/Korean toggle and a 59-question, 120-minute mock mode (menus in Korean) |
| [English study reader](https://demonicksj.github.io/ccar-f-study-guide/reader/) | Concepts, examples, diagrams and anti-patterns per domain (English) |
| [Concept mindmap](https://demonicksj.github.io/ccar-f-study-guide/mindmap/) | The key concepts at a glance (Korean) |
| [Problem-response playbook](https://demonicksj.github.io/ccar-f-study-guide/playbook/) | Which fix fits which symptom |

The questions come from [utkarsh1agarwal/claude-architect-exam-guide](https://github.com/utkarsh1agarwal/claude-architect-exam-guide) (MIT License), with Korean translation added and the options rewritten ([license](docs/quiz/LICENSE.txt)). They are unofficial and the answers are not officially verified.

## Domain summaries

The Exam Guide scope cut down short, put together with Claude. Read each line as "what would I pick here?"

### D1. Agentic architecture and orchestration (27%)

- Loop: while `stop_reason` is `tool_use`, run the tool, return the result, and continue. Stop on `end_turn`. Don't detect completion by parsing the response text, and don't use an iteration cap as the main stopping rule.
- Coordinator and subagents: subagents do not inherit the parent conversation. Put what they need in the prompt. If the result has gaps, the coordinator delegates again.
- Parallelism: call several subagents in one response. The guide's `Task` tool is named `Agent` in current docs.
- Enforcement vs. guidance: block must-follow ordering (such as identity check before refund) with hooks or code gates. Prompt instructions can fail.
- Decomposition: fixed prompt chaining when the steps are predictable, dynamic decomposition when they depend on what you find.
- Sessions: `--resume` when earlier context is still valid, fork to compare approaches, start fresh with a summary when tool results are stale.

### D2. Tool design and MCP (18%)

- Descriptions drive tool selection. State input formats, examples, boundaries, and how similar tools differ. If they overlap, rename or split.
- Errors: signal with `isError` in MCP, and include the category (transient, validation, business, permission) and whether a retry makes sense.
- Separate "no results" from "lookup failed." Say what an empty result means in the tool description too.
- Tool count: give each agent only what its role needs.
- `tool_choice`: know `auto`, `any`, and forcing a specific tool.
- MCP configuration: `.mcp.json` for the team, `~/.claude.json` for yourself, secrets through environment variables.
- Built-in tools: Grep searches contents, Glob matches file names, Edit changes part of a file.

### D3. Claude Code configuration and workflows (20%)

- CLAUDE.md hierarchy: user (`~/.claude/`, not shared with the team), project, subdirectory. Split large files with `@import` or `.claude/rules/`. Check what loaded with `/memory`.
- Path-specific rules: `paths` globs in `.claude/rules/`, good for files spread across folders, such as tests.
- Commands and skills: `.claude/` to share, `~/.claude/` for yourself. Tell apart `context: fork`, `allowed-tools`, and `argument-hint` in skill frontmatter.
- CLAUDE.md vs. skill: always-on standards go in CLAUDE.md, on-demand workflows in skills.
- Plan mode vs. direct execution: plan for multi-file work, several valid approaches, or architecture decisions. Execute directly for small, clear changes.
- Iteration: input/output examples, tests first, let Claude ask you questions.
- CI/CD: `-p` (non-interactive), `--output-format json`, `--json-schema`. Review with a separate instance, not the session that wrote the code.
- `--bare`: a minimal mode that skips auto-discovery of hooks, skills, MCP servers, auto memory, CLAUDE.md, and more. It needs an API key instead of a claude.ai login, and you pass context explicitly with options such as `--append-system-prompt-file` ([docs](https://code.claude.com/docs/en/headless)).

### D4. Prompt engineering and structured output (20%)

- Explicit criteria: instead of "be careful," say what to report and what not to report.
- Few-shot: show 2–4 ambiguous cases, including examples that should not be flagged.
- Structured output: use tool use with a JSON schema. Make values that may be missing from the source nullable.
- A schema guarantees shape only. Check semantic errors, such as totals that don't add up, separately.
- Retry: say what was wrong and ask again. Retrying won't help if the information is not in the source.
- Batch API: for large jobs that can wait. Match results with `custom_id`. Not for work someone is waiting on.
- Review design: use a separate instance without the generator's context. Review per file, then run a separate cross-file pass.

### D5. Context management and reliability (15%)

- Long conversations: keep facts such as amounts, dates, and order numbers pinned separately instead of trusting summaries.
- Escalation: a request for a human, an exception the policy doesn't cover, or no progress. Sentiment and self-reported confidence are weak signals.
- Error propagation: subagents report the failure type, what was tried, and partial results. Don't silently return an empty result.
- Large codebases: scratchpad files, subagent delegation, `/compact`.
- Human review: look at accuracy by document type and field, not only overall. Calibrate confidence against labeled data.
- Provenance: pass claims together with their sources. When sources conflict, show both instead of picking one.
