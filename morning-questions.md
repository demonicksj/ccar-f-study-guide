# CCAR-F 아침 영문 문제 35 (2026-12-13 ~ 12-19)

2026-12-13부터 12-19까지 매일 아침 Claude Duet이 영어로 낸 연습문제 35문항입니다. Duet이 직접 만든 문제이며 **실제 시험 문항이 아닙니다.** 정답은 공식 검증을 받지 않았습니다.

난이도: 12-13 기본, 12-14 어려움, 12-15부터 매우 어려움.

## 2026-12-13

1. A research system built on the Claude Agent SDK has a coordinator agent that must gather information on four independent subtopics, each handled by a dedicated subagent. Runs take too long because the coordinator waits for each subagent to finish before delegating the next. What is the most effective change?
A. Keep delegating one subagent per turn, but shorten each subagent's system prompt
B. Merge the four subagents into one subagent with all tools so only one delegation is needed
C. Have the coordinator emit multiple Task tool calls in a single response so the independent subagents run in parallel
D. Let each subagent spawn the next subagent when it finishes its own subtopic

2. A customer support agent uses an MCP tool, check_inventory, to look up stock levels. When the inventory database times out, the tool currently returns an empty list as a normal result, and the agent tells customers the item is out of stock. What is the best fix?
A. Keep returning an empty list but add "results may be incomplete" to the tool description
B. Return an error result (isError) that states the failure category, such as a transient timeout, and whether the call can be retried
C. Add a system prompt rule telling the agent to never say an item is out of stock
D. Have the tool retry silently forever until the database responds

3. A team uses Claude Code in a monorepo. They want specific testing conventions applied whenever Claude edits test files, but test files live in many directories alongside the code they test. The conventions should not load when Claude works on non-test files. What is the best approach?
A. Add the conventions to the root CLAUDE.md so they are always available
B. Create a CLAUDE.md in every directory that contains test files
C. Create a custom slash command that developers run before editing tests
D. Put the conventions in a file under .claude/rules/ with YAML frontmatter whose paths glob matches the test files

4. An engineering team runs two Claude workloads: a pre-merge check that blocks pull requests until Claude's review returns, and a nightly audit of 10,000 documents whose results are read the next morning. They want to cut costs with the Message Batches API. What should they do?
A. Move only the nightly audit to the Message Batches API and keep the pre-merge check on synchronous calls
B. Move only the pre-merge check to the Message Batches API, since it runs more often
C. Move both workloads to the Message Batches API to get the discount everywhere
D. Keep both on synchronous calls, because batch requests cannot use tools or system prompts

5. A customer writes to a support agent: "I want to talk to a real person, please." The issue looks simple, and the agent believes it could resolve it within one or two turns. What should the agent do?
A. Try to resolve the issue first, and offer a human only if the customer is still unhappy
B. Escalate to a human agent right away, honoring the customer's explicit request
C. Escalate only if a sentiment score of the customer's message passes a set threshold
D. Ask the customer to rate their frustration from 1 to 10 before deciding

### Answer key (Korean)

1. D1 Task 1.2 (코디네이터-서브에이전트) — 정답 C. Agent SDK에서 서로 독립적인 서브에이전트는 코디네이터가 한 응답 안에서 Task 도구 호출을 여러 개 내보내면 병렬로 실행됨. A(한 턴에 하나씩 순차 위임)는 독립 작업인데도 지연만 늘림.
2. D2 Tool Design & MCP — 정답 B. 타임아웃 같은 실패는 isError와 함께 오류 종류(일시적 타임아웃)와 재시도 가능 여부를 담아 돌려줘야 에이전트가 재시도할지, 고객에게 사실대로 안내할지 판단할 수 있음. A(빈 목록을 성공으로 반환)는 실패를 "결과 없음"으로 감춰서 지금처럼 '재고 없음'이라는 틀린 답을 만듦.
3. D3 Claude Code Configuration — 정답 D. .claude/rules/ 아래 파일에 YAML frontmatter의 paths 글롭(예: **/*.test.ts)을 지정하면 테스트 파일이 어느 디렉터리에 있든 해당 파일을 다룰 때만 규칙이 적용됨. B(디렉터리마다 CLAUDE.md)는 테스트가 여러 곳에 흩어져 있어 중복·누락이 생기고 관리가 어려움.
4. D4 Prompt Engineering & Structured Output — 정답 A. Message Batches API는 비용이 약 50% 저렴하지만 처리에 최대 24시간이 걸리고 지연 보장이 없으므로, 기다릴 수 있는 야간 감사에만 맞음. C(둘 다 배치로)는 개발자가 결과를 기다리는 병합 전 차단 검사에는 맞지 않음.
5. D5 Context Management & Reliability — 정답 B. 고객이 사람 상담원을 명시적으로 요청하면 먼저 해결을 시도하지 말고 바로 에스컬레이션해야 함. C(감정 점수 기준)는 고객의 명시적 요청과 무관하고 실제 사례 복잡도를 잘 반영하지 못하는 대리 지표임.

## 2026-12-14

1. A market research system built on the Claude Agent SDK runs on Claude Opus. A coordinator spawns five subagents in parallel, each researching one competitor by reading 10–15 web pages. Each subagent returns its findings along with the full text of every page it read so the coordinator can "verify sources." After the third research run of a session, the coordinator starts omitting competitors from the final report, and logs show its context at 92% capacity when synthesis begins. Latency is acceptable, but the team wants to keep the final report traceable to sources.
A) Move the coordinator to a model with a larger context window so all five full returns fit with headroom.
B) Have the coordinator summarize each subagent's return as soon as it arrives, then discard the raw text.
C) Run the subagents sequentially so the coordinator processes one return at a time before the next arrives.
D) Have each subagent return condensed structured findings with source URLs and key quotes, not full page text.

2. Your team owns an internal MCP server whose search_logs tool returns every matching log line for a query. An on-call agent uses it during incidents; a typical call returns 30,000–40,000 tokens. Engineers notice that after two or three searches the agent stops following the runbook steps given at the start of the session. The server runs in the same region as the agent, so tool latency is under 200 ms. A teammate has proposed wrapping every log query in its own subagent.
A) Add severity, service, and time-range filters plus limit and cursor parameters, returning a match count and a page of results.
B) Repeat the runbook steps in the system prompt and remind the agent of them after every tool result.
C) Truncate each tool result to the first 5,000 characters on the server before returning it to the agent.
D) Route each log query through a subagent that reads the full output and returns a short summary to the main agent.

3. A platform team adds Claude Code to a GitHub Actions workflow to review pull requests and post a JSON summary that a later step parses. The job starts Claude Code with the review prompt, and the review text appears in the logs, but the job then runs until the 30-minute timeout. Logs show the session waiting at an input prompt after the first response. The repository's CLAUDE.md already lists the review criteria, and the runner has the API key set correctly.
A) Add an instruction to CLAUDE.md telling Claude to finish without asking follow-up questions in CI.
B) Pipe a newline into the process's standard input so the session receives an empty reply and exits.
C) Run Claude Code with the -p flag and the prompt, using --output-format json for the parsing step.
D) Start the session with --dangerously-skip-permissions so it no longer stops for any confirmation.

4. An insurance company extracts data from claim forms using a tool whose input_schema defines 14 fields, all marked required, and tool_choice forces that tool. About 20% of forms are older versions that have no "policy_rider" or "secondary_contact" section. On those forms, the output always passes schema validation, yet reviewers find plausible but invented values in those two fields. The forms are processed overnight in batches, and the prompt already includes two worked examples of complete forms.
A) Make those fields nullable and optional in the schema, and instruct the model to return null when a section is absent.
B) Add few-shot examples of older forms to the prompt so the model sees what those documents look like.
C) Add a validation step that re-sends the form to the model with the error whenever the output fails validation.
D) Lower the temperature to 0 for extraction calls so the model produces more deterministic field values.

5. A telecom support agent has tools for verify_customer, lookup_account, and process_refund. The system prompt says refunds may only be issued after identity is verified, and an audit of 2,000 conversations found the rule followed 97% of the time. Regulators require that no refund is ever processed for an unverified caller. The agent handles about 15,000 conversations a day, and average handling time is already within target. The refund tool calls a billing system that cannot reverse refunds automatically.
A) Rewrite the rule in capitals near the end of the system prompt and add examples of the agent refusing to refund unverified callers.
B) Add a programmatic gate that blocks process_refund calls until verify_customer has succeeded in the current conversation.
C) Fine-tune the agent's behavior with few-shot examples showing verify_customer always called before any account tool.
D) Add a reviewer subagent that checks each completed conversation and flags refunds issued without verification.

### Answer key (Korean)

1. D1 Task 1.2 + D5 (서브에이전트 결과 반환 + 컨텍스트) — 정답 D. 코디네이터 컨텍스트가 차는 원인은 서브에이전트가 원문 전체를 돌려주기 때문이므로, 서브에이전트가 핵심 발견과 출처 참조만 담은 구조화된 요약을 반환하게 하는 것이 맞음. B(코디네이터가 받은 뒤 요약)는 원문이 이미 코디네이터 컨텍스트에 들어온 뒤라 토큰 소모와 '중간 내용 누락'을 막지 못함. Opus 사용은 무관한 정보.
2. D2 + D5 (MCP 도구 설계 + 컨텍스트) — 정답 A. 팀이 MCP 서버를 직접 소유하므로, 도구에 필터(심각도·서비스·시간 범위)와 limit/cursor 페이지네이션을 넣어 필요한 만큼만 반환하게 하는 것이 근본 해결. C(5,000자에서 잘라 반환)는 에이전트가 잘린 사실을 몰라 잘못된 결론을 낼 수 있음. D(서브에이전트에서 처리)도 가능하지만 매 조회마다 비용·지연이 늘고 원인(과도한 반환)은 그대로.
3. D3 Claude Code (CI/headless) — 정답 C. CI에서는 -p(print, 비대화형) 플래그로 실행해야 첫 응답 후 입력을 기다리지 않고 종료되며, --output-format json으로 결과를 파싱할 수 있음. D(--dangerously-skip-permissions)는 권한 확인을 건너뛸 뿐 대화형 세션이 다음 입력을 기다리는 문제는 그대로임. A(CLAUDE.md 지시)는 실행 모드를 바꾸지 못함.
4. D4 구조화 출력 — 정답 A. 원문에 없는 필드를 모델이 지어내는 이유는 스키마가 해당 필드를 필수로 요구하기 때문이므로, nullable/선택 필드로 바꾸고 없으면 null을 쓰라고 지시해야 함. C(검증 실패 시 재시도)는 지어낸 값도 스키마상 유효해서 검증을 통과하므로 잡지 못함. B(few-shot)는 도움은 되지만 필수 필드 제약이 남아 있음.
5. D1 (워크플로 강제) — 정답 B. 규정상 100% 준수가 필요하면 프롬프트(확률적)가 아니라 코드로 강제해야 함: verify_customer 성공 전에는 process_refund 호출을 막는 사전조건 게이트/훅. A(프롬프트 강화+예시)는 97%를 높일 수는 있어도 보장하지 못함. D(사후 검토 서브에이전트)는 환불이 이미 실행된 뒤라 되돌리기 어려움.

## 2026-12-15

1. A platform team rolls out Claude Code to 600 engineers at a bank. Security distributes a managed-settings.json through MDM that includes a deny rule for Bash(curl:*). A developer on the payments service, who uses Opus and a custom status line, needs curl to reach a local mock server at localhost:8080 during tests. They added "Bash(curl:*)" to the allow list in .claude/settings.local.json and restarted, but curl is still refused. A teammate suspects the monorepo layout with 40 services is confusing the settings lookup. The security team owns the MDM profile and reviews exception requests weekly. What is the right course of action?
A. Add the allow rule to the shared .claude/settings.json and commit it, so the project-level rule applies to everyone on the service.
B. Start the session with --allowedTools "Bash(curl:*)", since command-line arguments override the settings files for that session.
C. Request an exception from the security team that owns the managed policy, and use an approved route to the mock server until then.
D. Move the allow rule into ~/.claude/settings.json, so the user-level rule applies in every repository the developer opens.

2. A support team built its own agent loop on the Messages API (not the Agent SDK), running Sonnet at temperature 0 on about 2,000 tickets a day. The loop ended when response.content[0].type was "text" and otherwise ran the tool_use blocks. Users reported the agent sometimes stopped right after saying "Let me look up your order" without looking anything up. An engineer changed the check to continue whenever any content block has type "tool_use", which fixed that. Logs now show occasional tool calls failing with JSON parse errors on long refund-summary turns, and every one of those responses has stop_reason "max_tokens". The loop is also capped at 15 iterations. Which loop design should they adopt?
A. Keep the any-tool_use check, and catch parse failures in each tool call, returning the error to Claude as an is_error tool_result.
B. Give Claude a finish tool and set tool_choice to "any" on every turn, so the loop ends only when Claude calls finish.
C. End the loop when the text contains a closing phrase such as "Anything else?", and otherwise keep running tool calls.
D. Branch on stop_reason: run tools on "tool_use", stop on "end_turn", and on "max_tokens" retry with a higher limit without running tools.

3. A team owns an internal MCP server that gives a Claude Code-based developer assistant access to 1,400 internal API reference pages. Today one tool, get_api_docs, returns the whole catalog (about 80k tokens), and the agent calls it at the start of most sessions. Last sprint they added page and page_size parameters, but logs show the agent calling page=1 through page=14 in a row, because it can't tell which section holds what it needs. An earlier keyword-search tool was dropped because developers describe features in words that don't match the doc text, so it often returned nothing. The server runs on Kubernetes with three replicas, docs are regenerated nightly from OpenAPI files, and developers say the assistant feels slow. What change best fits?
A. Expose the docs as MCP resources with a browsable index of service, endpoint and summary, so the agent reads only the pages it needs.
B. Add filters such as service name and keyword to get_api_docs, and lower page_size so each call returns a smaller slice of the catalog.
C. Have a docs subagent call get_api_docs in its own context and return a short answer to the main agent for each developer question.
D. Put a condensed summary of all 1,400 pages into the project CLAUDE.md, so the agent already knows the catalog when a session starts.

4. A legal-tech company runs a nightly job that extracts 22 fields from 180,000 contracts, forcing an extraction tool through tool_choice. Finance set a hard cap: the job may cost no more than half of what synchronous calls would cost. Last night they sent all 180,000 requests in one Message Batch, and the submission was rejected. In an earlier smaller trial, they matched results to contracts by row number in the results file, and a QA sample found fields from one contract attached to another. The contracts live in S3 and average 9 pages, and the system prompt is 3,000 tokens. What must they change before tonight's run?
A. Send the requests as synchronous calls with high concurrency, so each response stays tied to the contract that produced it.
B. Split the job into at least two batches within the per-batch request limit, and match each result to its contract by custom_id.
C. Split the job into at least two batches within the per-batch request limit, and keep row-number matching inside each batch.
D. Keep a single batch, but cache the 3,000-token system prompt so the submission fits the size limit and each request costs less.

5. An infrastructure team uses Claude Code to edit Terraform in a monorepo. Compliance requires that the agent never changes files under infra/prod/, and that every attempted change there is sent, with the target path, to the company's audit API. The team wrote a PostToolUse hook on Write|Edit that runs git checkout on any prod file the agent touched and posts to the audit API. Last week a CI file watcher picked up a prod change in the second between the write and the revert. The team runs Claude Code in auto-accept edits mode on Opus, and most sessions finish in under two minutes. Which change meets both requirements?
A. Add a deny rule Edit(infra/prod/**) to the shared project settings, and keep the PostToolUse hook only for posting to the audit API.
B. Keep the PostToolUse hook, and add a lock file the CI watcher checks so it ignores prod files until the hook has reverted them.
C. Move the check to a PreToolUse hook on Write|Edit that posts the attempt to the audit API and blocks the call, giving Claude the reason.
D. Switch from auto-accept edits to the default permission mode, so a developer must approve every edit, including ones under infra/prod/.

### Answer key (Korean)

1. D3 설정 우선순위 + 권한 — 정답 C. managed settings(MDM 배포 정책)는 최상위라 CLI 인자·로컬·프로젝트·사용자 설정 어느 것으로도 덮어쓸 수 없고, deny는 allow보다 우선함. 정책 소유자가 보안팀이므로 예외 요청이 맞는 길. B(--allowedTools)는 CLI 인자가 파일 설정보다 우선하긴 하지만 managed 정책보다는 아래라 막힘. 모노레포 40개 서비스, Opus, 상태줄은 무관한 정보.
2. D1 에이전트 루프 + D5 신뢰성 (stop_reason) — 정답 D. 루프는 stop_reason으로 제어해야 함: tool_use면 도구 실행, end_turn이면 종료. 로그의 실패는 모두 stop_reason "max_tokens"인데, 이때 잘린 tool_use 블록은 입력 JSON이 불완전하므로 실행하지 말고 max_tokens를 올려 재요청해야 함(문서에 명시). A(파싱 오류를 is_error로 반환)는 원인(잘린 응답)을 그대로 두고 매번 헛도는 턴을 만듦. B(finish 도구+tool_choice any)는 종료 판단은 되지만 max_tokens 잘림은 해결 못 함.
3. D2 MCP 리소스 vs 도구 + D5 컨텍스트 — 정답 A. 에이전트가 무엇이 있는지 모르는 게 문제이므로, 문서를 MCP 리소스로 노출하고 서비스·엔드포인트·요약 인덱스를 주면 필요한 페이지만 골라 읽음(탐색용 도구 호출 감소). B(검색 필터 추가)가 가장 그럴듯하지만, 예전에 키워드 검색 도구를 써 봤다가 개발자 표현과 문서 단어가 달라 결과가 안 나와 폐기했다는 문장이 결정적. C(서브에이전트)는 질문마다 왕복이 늘어 '느리다'는 불만을 키움.
4. D4 Message Batches + 구조화 출력 — 정답 B. 배치 하나는 요청 100,000개(또는 256MB)까지라 180,000개는 나눠야 하고, 배치 결과는 순서가 보장되지 않으므로 custom_id로 매칭해야 함(QA에서 다른 계약 필드가 붙은 원인). C(나누되 행 번호 매칭 유지)는 한도 문제만 고치고 순서 문제는 그대로. A(동기 호출)는 배치 50% 할인을 잃어 비용 상한을 어김.
5. D1 Task 1.5 훅 + D3 권한 — 정답 C. PostToolUse는 도구가 이미 실행된 뒤라 막을 수 없음; PreToolUse 훅은 실행 전에 차단(exit 2 또는 permissionDecision deny)하고 이유를 Claude에 돌려주며, 시도를 감사 API로 보낼 수 있음. A(deny 권한 규칙)도 쓰기는 막지만 거부된 호출은 실행되지 않아 PostToolUse가 안 돌므로 '모든 시도 기록' 요건을 못 채움. D는 사람 승인에 의존해 차단을 보장하지 못하고 기록도 없음.

## 2026-12-16

1. A fact-checking pipeline built on the Claude Agent SDK runs on Claude Opus and processes about 2,000 articles per night. A coordinator agent searches the web, extracts 15–30 claims per article, and then spawns a "verifier" subagent through the Task tool with the prompt "Verify the claims gathered above against their sources." Logs show the verifier calling web_search again for every article and returning verdicts whose claim IDs do not match the coordinator's list. Compliance requires that the verifier must not see the coordinator's reasoning or draft conclusions, so its judgment stays independent. The team already raised the verifier's max turns from 10 to 25, which only increased cost. The articles are stored in an S3 bucket with versioning enabled. What change best fixes the problem?
A. Resume the coordinator's session with session forking for each verification so the verifier inherits the claims and sources it already gathered.
B. Add the coordinator's claim list to a shared CLAUDE.md file before each spawn so the verifier loads it as project memory on startup.
C. Give the verifier a read-only tool that queries the coordinator's transcript store, filtered to tool results, so it can look up claims on demand.
D. Pass the claim IDs, claim text, and the source excerpts directly in the Task prompt, and leave the coordinator's analysis out of it.

2. An insurance claims agent handles 9,000 conversations a day and escalates about 7% to human adjusters. Escalation currently calls create_ticket(customer_id, reason), and adjusters complain they spend the first five minutes re-asking customers what already happened. The adjusters work for an outsourced firm whose staff are not granted access to the insurer's internal systems, including the conversation log viewer. The ticketing field that adjusters see is plain text capped at 4,000 characters, while median transcripts run about 11,000 characters. The agent uses Claude Sonnet with a 200k context window, and average latency is 2.1 seconds. Which change best addresses the complaint?
A. Add a transcript_url parameter to create_ticket so each ticket links to the full conversation in the internal log viewer.
B. Extend create_ticket with required fields for the claim facts, steps already taken, open questions, and the recommended next action.
C. Append the last 4,000 characters of the transcript to the ticket so adjusters see the most recent and relevant exchange.
D. Have the agent ask the customer to summarize the issue once more so that summary can be copied into the ticket's reason field.

3. A 120-engineer team keeps its test conventions in the repository's root CLAUDE.md, and Claude Code follows them for everyone except one engineer who joined last week. In that engineer's sessions, Claude keeps writing Jest tests with snapshot files, which the root CLAUDE.md explicitly forbids. The engineer uses the same branch and the same managed laptop image as teammates, and a teammate reproduced the correct behavior on the engineer's checkout from the teammate's own account. The engineer already tried /clear and restarting the terminal. The team is also migrating from Jest to Vitest next quarter. What should be done FIRST?
A. Run /memory in the engineer's session to see which memory files are loaded and whether a user-level file adds a conflicting instruction.
B. Move the testing rules into .claude/rules/testing.md with a paths glob for test files so they load whenever test files are touched.
C. Add the testing rules to the engineer's CLAUDE.local.md so they are applied with higher priority than the shared project file.
D. Restate the no-snapshot rule in emphatic wording at the top of the root CLAUDE.md and ask the engineer to restart the session.

4. A claims-extraction service calls the Messages API synchronously with a 5-second p95 latency budget at about 30 requests per minute, all day. Each request has the same three tool definitions, a system prompt that starts with "Request received at {ISO timestamp}" followed by a 60,000-token policy manual, and then the claim document in the user turn. A cache_control breakpoint is set on the last system block, and tool_choice forces the extract_claim tool. Usage logs show cache_creation_input_tokens near 60,000 on every call and cache_read_input_tokens always 0. Last week the team switched to the 1-hour cache TTL, which raised write cost without changing the hit rate. Which change best fixes the problem?
A. Move the claims to the Message Batches API so the shared policy manual is processed at the discounted batch rate instead.
B. Add a second cache_control breakpoint on the tool definitions so the tools are cached even when the system prompt misses.
C. Move the timestamp out of the system prompt into the user turn so the prefix up to the breakpoint is identical on every call.
D. Switch back to the 5-minute TTL, since a steady 30 requests per minute keeps the default cache warm without extra write cost.

5. A document intake agent receives invoices, purchase orders, and delivery notes, and has three extraction tools: extract_invoice, extract_po, and extract_delivery_note. With tool_choice set to auto, about 6% of responses return plain-text summaries instead of a tool call, and the downstream parser drops those documents. The team tried a Claude Haiku pre-classifier that picks the document type and then forces that one tool, but it added 1.2 seconds and broke the 3-second latency budget. Each tool's required fields are validated by a finance-platform team that owns those contracts and will not change them this quarter. The documents arrive as PDFs averaging four pages, and the service runs in two regions. What change best ensures every response produces a valid extraction?
A. Merge the three tools into one extract_document tool with a doc_type enum, and force it with tool_choice set to that tool.
B. Set tool_choice to any so the model must call one of the three tools while still choosing which one fits the document.
C. Keep auto, and when a response has no tool_use block, resend it with a user message instructing the model to call a tool.
D. Force extract_invoice by default with tool_choice, and let the validator reroute documents that fail its required-field checks.

### Answer key (Korean)

1. D1 Task 1.3 서브에이전트 컨텍스트 전달 + D5 독립 검토 — 정답 D. 서브에이전트는 코디네이터의 대화 기록을 물려받지 않으므로 "위에서 모은 주장"이라는 프롬프트로는 아무것도 전달되지 않음. 필요한 주장 ID·본문·출처 발췌를 Task 프롬프트에 직접 넣고, 규정상 코디네이터의 분석은 빼야 함. A(세션 fork)는 코디네이터의 추론까지 통째로 넘어가 '추론을 보면 안 된다'는 컴플라이언스 문장을 어김. C는 tool 결과만 필터하므로 코디네이터가 만든 주장 ID가 들어 있지 않고 호출만 늘어남. S3 버전 관리, max turns 25는 무관.
2. D1 Task 1.4 핸드오프 + D2 도구 스키마 — 정답 B. 사람에게 넘길 때는 대화 기록을 못 보는 사람을 위해 사실, 이미 한 조치, 남은 질문, 권장 다음 단계를 담은 구조화된 요약을 넘겨야 하고, 이를 도구의 필수 필드로 강제하면 빠지지 않음. A(기록 링크)가 가장 그럴듯하지만 외주 조정인은 내부 시스템(로그 뷰어 포함)에 접근 권한이 없다는 문장이 결정적. C는 4,000자 제한은 맞추지만 앞부분의 핵심 사실이 잘림.
3. D3 CLAUDE.md 계층 + 진단 순서 (FIRST) — 정답 A. 같은 체크아웃에서 동료 계정으로는 정상 동작하므로 차이는 사용자 수준(~/.claude/CLAUDE.md 등)에 있을 가능성이 큼. 먼저 /memory로 로드된 메모리 파일을 확인해 원인을 찾는 게 첫 단계. B(.claude/rules + paths)는 좋은 구조지만 원인 확인 전의 조치이고, 사용자 파일의 충돌 지시가 남아 있으면 그대로 문제가 생길 수 있음. Jest→Vitest 이전은 무관.
4. D5 프롬프트 캐싱 + D4 구조화 출력 — 정답 C. 캐시는 접두사(tools → system → messages)가 정확히 같아야 적중하는데, 시스템 프롬프트 맨 앞의 타임스탬프가 매 요청 바뀌어 적중률이 0임. 타임스탬프를 user 턴으로 옮기면 6만 토큰 매뉴얼까지 캐시됨. D(5분 TTL 복귀)는 비용은 줄여도 적중률 0은 그대로라는 점(이미 1시간 TTL로 바꿔도 변화 없었음)이 결정적. A(Batches)는 5초 p95 지연 예산을 어김. B는 도구만 캐시되고 큰 매뉴얼은 여전히 미스.
5. D2 tool_choice + D4 구조화 출력 — 정답 B. tool_choice "any"는 반드시 도구 하나를 호출하게 하면서 어떤 도구인지는 모델이 고르게 함. 문서 유형을 미리 알 수 없고 사전 분류기는 지연 예산 때문에 이미 실패했으므로 특정 도구 강제({"type":"tool"})는 맞지 않음. A(도구 하나로 합치기)는 그럴듯하지만 각 도구의 필수 필드 계약을 다른 팀이 소유하고 이번 분기에 안 바꾼다는 문장이 결정적. C(재요청)는 6%에 왕복이 추가되고 보장도 안 됨.

## 2026-12-17

1. A support-ops agent built on the Claude Agent SDK answers "which accounts are affected by incident X?" by calling an internal MCP tool, query_accounts, which your team owns and deploys. The service runs on Claude Opus and handles about 1,200 queries a day from on-call engineers in three regions. Last week a post-mortem found the agent told an engineer "no accounts are affected" while 340 were affected; the logs show query_accounts returned HTTP 200 with an empty list because the agent's service token lacked read access to the EU shard. Timeouts on the US shard also come back as an empty list after 30 seconds. The team already added a system prompt line, "If results look suspiciously empty, retry once," which doubled call volume without changing the wrong answers. The on-call lead requires that the agent tell the engineer when an answer is incomplete and why, and not loop on failures it cannot fix. The tool's JSON is also pretty-printed, which adds about 8% to token usage.
Which change best meets the requirement?
A. Add a PostToolUse hook that detects empty lists from query_accounts and re-runs the call up to two times with backoff before passing the result to the model.
B. Keep the empty list for every failure but add a top-level "warning" string to the result, and tell the agent in the system prompt to mention warnings to the user.
C. Return failures with isError set and structured fields for error category, retryable flag and affected shard, keeping true empty results as successful empty lists.
D. Route every query_accounts call through a subagent that checks each shard separately and returns a merged list with a per-shard count to the coordinator.

2. A retail company's customer agent (Claude Agent SDK, single agent, Claude Sonnet) has 6 tools, including get_order_status and search_help_center. Both tool descriptions are one line: "Retrieves information for the customer." Logs over 30,000 chats show that for order questions the agent calls search_help_center first 22% of the time, then recovers with get_order_status on the next turn. The team added three few-shot examples of order questions to the system prompt; the misroute rate dropped only to 19%. Product requires p95 response under 3 seconds, and one extra model round trip costs about 1.4 seconds. 58% of order questions contain no order ID ("where is my package?"), so the customer is identified from the session. The help center moved to a new CMS in October, and the chat widget's color theme is being refreshed.
What is the most effective next change?
A. Rewrite both tool descriptions to state what each returns, the expected inputs, sample questions, and when to use the other tool instead.
B. Split the agent into a router and two specialist subagents, each holding only the tools for order questions or help-center questions.
C. Detect an order ID pattern in the user message in code and set tool_choice to force get_order_status whenever one is present.
D. Merge the two tools into one lookup tool that queries orders first and falls back to the help center when no order is found.

3. A platform team wants every engineer on a 90-person monorepo to run the same /security-review workflow in Claude Code. The workflow runs git diff and a 600-line static analysis script whose output is very long; engineers say that after running an earlier version, the rest of their session "got dumb" and kept citing scanner noise. The workflow must be available to new hires as soon as they clone the repo, with no manual setup, and it must run git diff and the scanner without a permission prompt each time. One senior engineer currently keeps a working version in ~/.claude/commands/ on their laptop. The repo also has a 4,000-line CLAUDE.md, and the team recently moved CI from Jenkins to GitHub Actions.
Which setup meets all of these needs?
A. Commit the command to .claude/commands/security-review.md and add allow rules for the git diff and scanner commands in the project's .claude/settings.json.
B. Ask each engineer to copy the senior engineer's version into ~/.claude/skills/ with context: fork and allowed-tools set in its frontmatter.
C. Add a section to CLAUDE.md that tells Claude to run security reviews inside a subagent and to summarize the scanner output in under 20 lines.
D. Commit it as a skill in .claude/skills/security-review/SKILL.md with frontmatter that sets context: fork and allowed-tools for the git and scanner commands.

4. An engineer is using Claude Code for a two-day investigation of a 1.2M-line Java payments codebase to map every place that writes to the ledger table. After about four hours the context is near full, and Claude has started saying things like "the usual repository pattern handles this" instead of naming the specific classes it found earlier, such as LedgerWriterV2 and SettlementBatchJob. Yesterday the engineer ran /compact at a similar point and lost the exact class and file names, so the afternoon went to re-discovering them. The repo's CLAUDE.md is checked in, and changes to it need a tech lead's review. Company policy caps this team at the standard context window, the engineer prefers dark mode in the terminal, and the repo contains a deprecated Kotlin module nobody uses. The engineer plans to compact again and then send the remaining module scans to Explore subagents.
What should happen BEFORE the engineer runs /compact?
A. Run /clear instead, then restart with a prompt that lists the modules still left to scan so the new session begins with a clean context.
B. Have Claude write the confirmed findings, with class names, file paths and remaining open questions, to a scratchpad file in the repo.
C. Start the Explore subagents first for the remaining modules so their verbose output never enters the main session's context window.
D. Add the specific class names and file paths to CLAUDE.md so they are reloaded automatically at the start of every later session.

5. An accounts-payable pipeline uses Claude with a forced extraction tool (tool_choice set to that tool) to pull vendor, line items and total from 18,000 supplier invoices a month; schema validation passes on 100% of outputs. Downstream code finds that in 4% of invoices the line items do not add up to the stated total. The team added a retry that resends the document with "Your line items don't sum to the total, please fix," and only 10% of the mismatches were corrected. An audit of 200 mismatches showed that 71% come from scanned PDFs where the supplier's second page was never uploaded, so those line items are not in the input at all. Finance requires that no invoice with an unresolved mismatch is posted automatically. The scans are 300 dpi, and most vendors are in Germany and Poland.
Which change best fits these findings?
A. Make the retry message specific, including the computed sum, the stated total and the difference, and allow up to three retries per invoice before failing.
B. Switch mismatched invoices to Claude Opus with extended thinking so the model can reason more carefully over the line items before answering.
C. Add few-shot examples showing correct line-item extraction from multi-page invoices, including one where a line item wraps across a page break.
D. Extract both the stated total and a calculated total plus a flag for incomplete line items, and route mismatches to a human review queue.

### Answer key (Korean)

1. D2 도구 오류 처리 + D5 부분 결과 보고 — 정답 C. 권한 실패·타임아웃이 성공한 빈 목록으로 돌아와서 에이전트가 "해당 없음"과 "조회 실패"를 구분하지 못하는 게 원인. isError와 오류 유형·재시도 가능 여부·실패한 샤드를 구조화해 돌려주면, 고칠 수 없는 실패(권한)는 반복하지 않고 엔지니어에게 불완전하다고 알릴 수 있음. B(warning 문자열)가 그럴듯하지만 여전히 성공 결과이고 재시도 가능 여부가 없어 '고칠 수 없는 실패에서 반복하지 말 것' 요건을 못 채움. A는 권한 실패를 헛되이 재시도함. pretty-print 8%, 3개 지역은 무관.
2. D2 도구 설명 + D1 에이전트 구성 — 정답 A. 두 도구 설명이 똑같이 "정보를 조회한다" 한 줄이라 모델이 고를 근거가 없음. 반환 내용·입력·예시 질문·다른 도구를 써야 할 때를 적는 게 도구 선택의 1차 수단. B(라우터+전문 서브에이전트)는 좋은 구조지만 왕복 1회가 1.4초 늘어 p95 3초 예산을 어김. C는 주문 질문의 58%에 주문 ID가 없어 대부분 못 잡음. CMS 이전, 위젯 색상은 무관.
3. D3 Claude Code 스킬 + D1 컨텍스트 격리 — 정답 D. 프로젝트 스킬(.claude/skills/…/SKILL.md)은 저장소에 커밋되어 클론만으로 공유되고, frontmatter의 context: fork로 긴 스캐너 출력을 별도 컨텍스트에서 처리하며, allowed-tools로 해당 명령을 프롬프트 없이 실행함. A는 공유와 권한은 해결하지만 긴 출력이 메인 세션에 그대로 들어가 "세션이 둔해지는" 문제가 남음. B는 사용자 수준(~/.claude)이라 신규 입사자가 클론만으로 받지 못함. C는 확률적 지시일 뿐. Jenkins→GitHub Actions, 4,000줄 CLAUDE.md는 무관.
4. D5 컨텍스트 관리 + D3 (BEFORE) — 정답 B. /compact 요약은 구체적인 클래스·파일 이름을 잃는다는 걸 어제 이미 겪었으므로, 압축 전에 확인된 발견(클래스명·경로·남은 질문)을 스크래치패드 파일로 남겨야 압축 뒤에도 정확히 이어갈 수 있음. D(CLAUDE.md에 추가)가 그럴듯하지만 CLAUDE.md는 체크인되어 팀 공유이고 변경에 테크 리드 리뷰가 필요하다는 문장이 결정적이며, 조사 메모는 프로젝트 규칙이 아님. C는 앞으로의 출력만 막을 뿐 지금 쌓인 발견은 압축 때 그대로 잃음. 다크 모드, Kotlin 모듈은 무관.
5. D4 검증·재시도 + D5 사람 검토 라우팅 — 정답 D. 불일치의 71%는 2페이지가 아예 업로드되지 않아 정보가 입력에 없는 경우라, 재시도로는 고칠 수 없음. 명시 총액과 계산 총액, 항목 불완전 플래그를 함께 추출하고 불일치는 사람 검토로 보내야 '미해결 불일치는 자동 전기 금지' 요건을 지킴. A(구체적 오류 피드백 재시도)는 보통 정답 패턴이지만, 원문에 없는 정보는 재시도로 복구할 수 없다는 감사 결과가 결정적. B(Opus+사고)도 없는 정보를 만들어낼 수 없음. 300dpi, 독일·폴란드 공급사는 무관.

## 2026-12-18

1. A competitive-intelligence system built on the Claude Agent SDK uses an Opus coordinator and four Sonnet subagents, and recently moved its report output from PDF to Notion. For the query "How are regional banks in Southeast Asia adopting generative AI?", analysts say the report covers Singapore and Indonesia in depth but says nothing about Vietnam, Thailand, Malaysia or the Philippines. Logs show the coordinator created four subtasks, all about Singapore or Indonesia, and each subagent returned well-sourced findings and ended with stop_reason "end_turn". The team has already rewritten the coordinator's decomposition instructions twice, raised subagent max turns from 15 to 30, and switched vector databases; about 30% of queries still miss scope because relevant entities only show up after first findings (for example, a Singapore result mentions a Thai partner bank). A run costs about $4 today, and finance allows at most $6 per run. What change best addresses the gaps?
A. Have the coordinator spawn ten parallel subagents up front, one per country plus regulators and partnerships, for every regional query.
B. After synthesis, have the coordinator check coverage against the original question's scope and delegate targeted subtasks only for the gaps it finds.
C. Let each subagent widen its own search beyond its assigned subtask whenever its findings mention related entities in other countries.
D. Add a reviewer subagent that lists missing countries at the end of the report so analysts can rerun the query with narrower wording.

2. A GitHub Actions job on Ubuntu 22.04 runners uses Claude Code in two steps for a pnpm monorepo: step 1 generates a fix for a failing test, and step 2 runs claude --resume <session-id> with the prompt "Now review your change for bugs." Since the team moved this from a developer's laptop script into CI, nearly every run hangs until the 45-minute job timeout, and the last log line shows Claude Code waiting on terminal input. When developers ran the same two steps locally, the review step approved 9 of 10 deliberately seeded bugs. The security team forbids any permission-bypass mode in CI. Which change fixes both problems?
A. Add -p to both steps and keep --resume, so the reviewer sees the full reasoning that led to the fix.
B. Run both steps with --permission-mode bypassPermissions so nothing blocks, and start the review in a fresh session.
C. Combine both steps into one -p call whose prompt asks Claude to write the fix and then critically review it before it finishes.
D. Run each step with -p, and start the review as a new session without --resume, passing it the diff and the failing test output.

3. A report pipeline on Kubernetes has a coordinator, research subagents and a synthesis subagent that writes Markdown reports. During drafting, the synthesis agent sends every fact check back through the coordinator, which adds about 40% to end-to-end latency. Logs show 85% of these checks are single-fact lookups (a date, a revenue figure) and 15% need multi-source investigation. The team tried giving the synthesis agent the full research toolset (web_search, fetch_url and 12 other tools); it began open-ended research, picked the wrong tools often, and token use tripled. The synthesis drafts compute growth rates and comparisons directly from verified values, and on large runs the coordinator's context is already about 70% full. What is the best design?
A. Return the full research toolset to the synthesis agent, with a system prompt rule that it may use those tools only for single-fact checks.
B. Keep routing checks through the coordinator, but have the synthesis agent collect them and send them together after the draft is complete.
C. Give the synthesis agent one narrowly scoped verify_fact tool for simple lookups, and keep sending complex checks back to the coordinator.
D. Merge the synthesis role into the coordinator, so it can verify facts directly with the research tools it already holds.

4. An insurer extracts fields from about 30,000 claim forms a day across nine form types, and 12 reviewers currently check every extraction in a Looker-backed queue. The model outputs a per-field confidence score, and product managers want to auto-approve any extraction whose fields are all at 0.9 or above, which would cover 78% of volume. Accuracy on last month's reviewed sample is 97.4% overall. Handwritten supplemental forms are 6% of volume, and the OCR vendor contract renews next quarter. What should the team do FIRST, before reducing human review?
A. Measure accuracy by form type and by field on a labeled validation set, and check whether 0.9 confidence really means correct in each segment.
B. Start auto-approval at 0.9, and send a stratified random sample of auto-approved extractions to reviewers to catch new error patterns.
C. Raise the threshold to 0.97 so it matches overall accuracy, and auto-approve only extractions that clear it across every form type.
D. Add a validation-retry loop with specific error feedback for fields that fail schema checks before confidence is computed.

5. A platform team runs two Claude workflows on a Go and TypeScript codebase. A pre-merge check blocks PR merges while developers wait, with a p95 budget of 4 minutes. A nightly tech-debt audit of 3,000 modules starts at 1:00 AM and must reach the Grafana dashboard by 7:00 AM; it is an agent loop that calls read_file and grep_repo for 3 to 5 rounds per module. Finance requires at least a 40% cost cut on the audit, and the shared system prompt and tool definitions are about 2,000 of the roughly 25,000 input tokens per module. In a prototype, the team submitted the audit requests with tool definitions as a Message Batch, and most results came back with stop_reason "tool_use" and no audit. What should the team do?
A. Move both workflows to batches, and for the audit submit each round of tool results as a follow-up batch until every module reaches end_turn.
B. Keep both workflows synchronous, and enable prompt caching on the shared system prompt and tool definitions to cut the audit's cost.
C. Keep the pre-merge check synchronous; for the audit, gather each module's relevant files first into a single-turn request and submit those as a batch.
D. Move the audit to batches as it is, but set tool_choice to none so each request finishes in a single turn without calling tools.

### Answer key (Korean)

1. D1 작업 분해 + 반복 보완(iterative refinement) — 정답 B. 서브에이전트는 맡은 일을 제대로 끝냈고(end_turn, 출처 충실), 빈 곳은 코디네이터의 분해가 좁아서 생김. 그런데 분해 지시를 이미 두 번 고쳤는데도, 관련 대상(태국 파트너 등)이 첫 결과를 본 뒤에야 드러나 첫 계획만으로는 범위를 못 잡는다는 문장이 결정적이라, 종합 뒤 원래 질문 범위와 대조해 빈 곳만 추가 위임하는 루프가 맞음. A(처음부터 국가별 10개 병렬)는 실행당 $6 상한을 넘음. C(서브에이전트가 스스로 범위 확대)는 역할 경계를 깨고 중복·비용이 늘어남. Notion 출력, 벡터 DB 교체, max turns 15→30은 무관.
2. D3 비대화형 -p + D4 독립 검토 — 정답 D. CI에서 멈추는 이유는 대화형 모드라 터미널 입력을 기다리기 때문이고, -p(print 모드)로 해결됨. 또 로컬 테스트에서 --resume으로 같은 세션을 이어 검토하니 심어 둔 버그 10개 중 9개를 통과시켰음 — 생성 추론을 가진 세션은 자기 결정을 잘 의심하지 못하므로 diff와 실패 테스트만 넘긴 새 세션으로 검토해야 함. A는 멈춤은 고치지만 --resume 유지로 독립성 문제가 그대로. B는 보안팀이 권한 우회 모드를 금지했다는 문장 때문에 탈락. C도 같은 세션 자기 검토. Ubuntu 22.04, pnpm은 무관.
3. D1/D2 도구 배분(scoped tool) — 정답 C. 검증의 85%가 단순 사실 조회이므로 종합 에이전트에 범위가 좁은 verify_fact 도구 하나만 주고, 15%의 복잡한 검증은 코디네이터로 돌려보내는 게 지연과 역할 경계를 함께 잡음. B(끝에 모아서 코디네이터로)가 그럴듯하지만, 종합 초안이 검증된 값(성장률 계산 등)에 바로 의존한다는 문장이 결정적. A는 이미 전체 도구를 줬다가 잘못된 도구 선택·토큰 3배를 겪었고 프롬프트 규칙은 확률적. D는 코디네이터 컨텍스트가 대형 실행에서 이미 약 70%라 더 부풀림. Markdown, Kubernetes는 무관.
4. D5 신뢰도 보정 + 사람 검토 축소 (FIRST) — 정답 A. 검토를 줄이기 전에 먼저 라벨된 검증 세트로 양식 유형·필드별 정확도를 재고, 0.9 신뢰도가 각 구간에서 실제로 맞는지(보정) 확인해야 함. 전체 97.4%는 손글씨 보충 양식(6%) 같은 구간의 낮은 정확도를 가릴 수 있음. B(층화 무작위 샘플링)도 문서화된 좋은 관행이지만 자동 승인을 시작한 뒤의 지속 점검이라 "먼저"가 아님. C는 전체 정확도 기준이라 구간 차이를 그대로 놓침. D는 형식 오류 대응일 뿐. OCR 계약, Looker는 무관.
5. D5/D4 Message Batches 제약 + 비용 — 정답 C. 배치 요청 안에서는 우리 도구를 실행할 수 없어 tool_use에서 멈추고, 도구 결과를 넣은 다음 턴마다 새 배치가 필요한데 배치는 최대 24시간까지 걸릴 수 있어 3~5회 왕복이면 오전 7시 마감을 보장 못 함(A 탈락). 그래서 파일 내용을 미리 모아 한 번에 끝나는 요청으로 만들어 배치하고, 개발자가 기다리는 머지 전 검사는 동기로 둠. B(프롬프트 캐싱)가 그럴듯하지만 공유 접두사가 모듈당 약 2만5천 토큰 중 2천 토큰뿐이라 '감사 비용 40% 이상 절감' 요건을 못 채움. D(tool_choice none)는 파일을 못 보고 답해 근거 없는 감사가 됨. Go/TypeScript, Grafana는 무관.

## 2026-12-19

1. An incident-triage agent built on the Claude Agent SDK runs on Sonnet in three AWS regions and pulls data from three MCP servers: a paging tool, a deploy tracker and a log store. Each server returns timestamps and status codes in a different format (epoch ms, ISO 8601 with offsets, "SEV-2" vs numeric 2), and the log store returns about 6,000 tokens of verbose JSON per call. All three servers are owned by other platform teams and are under a change freeze this quarter. The team already added a conversion table with few-shot examples to the system prompt, but 9% of triage summaries still misorder events across sources. Adding a normalizer subagent was prototyped, but it pushed p95 latency past the 20-second budget the on-call team requires. Dashboards are in Grafana. What should the team do?
A. Expand the system-prompt conversion table with more edge-case examples and add a self-check step
B. Ask the three owning teams to adopt one shared timestamp and severity format in their servers
C. Route every tool result through a lightweight normalizer subagent that returns a compact summary
D. Add a PostToolUse hook that normalizes formats and trims verbose fields before results reach the model

2. A data-analyst agent connects to an internal MCP server exposing 22 tools over a warehouse of about 1,800 tables. Logs show roughly 40% of all tool calls are list_schemas and describe_table calls the agent makes just to discover which tables exist before answering. The full schema catalog is about 400,000 tokens. When the team previously split tools into finer-grained versions, tool-selection errors rose noticeably. The warehouse is moving from Postgres 15 to Snowflake next year. The team wants to cut token spend on exploratory calls without hurting tool selection. Which change best fits?
A. Expose the schema catalog as an MCP resource so the agent can see available data without exploratory tool calls
B. Add server-side caching to list_schemas and describe_table so repeated discovery calls return faster
C. Load the full schema catalog into the system prompt and mark it for prompt caching across sessions
D. Replace list_schemas with domain-specific discovery tools so each call returns a smaller result set

3. A team uses Claude Code to migrate a payments service from a deprecated HTTP client, a change that touches about 45 files. Two valid designs are still on the table: an adapter layer that wraps the new client, or rewriting every call site directly, and the team has not decided. Last week a developer ran the migration in normal mode, Claude edited 12 files with the rewrite approach, and the work had to be reverted after review chose neither design yet. Exploring the codebase produces long grep and file-read output that previously filled the session. The repo uses ESLint, and developers work on macOS laptops. What should the developer do FIRST?
A. Start in normal mode with checkpoints enabled, so each batch of file edits can be rewound if review rejects it
B. Start in plan mode and use an Explore subagent for discovery, then bring both designs to the team for a decision
C. Run one claude -p session per file in a script, so each file's change stays small and independently reviewable
D. Add migration rules to the project CLAUDE.md describing the target client, then let Claude apply them across files

4. A PR-review agent built on the Claude API reviews about 300 PRs a week in a Go 1.22 monorepo and posts findings to Slack. Large PRs of around 38 files are reviewed in a single pass, and engineers report inconsistent results: an unchecked error is flagged in file 4 but the identical pattern in file 29 is not, and some comments contradict each other. Switching to a model with a 1M-token context window made no measurable difference. A postmortem found that 31% of bugs that escaped review last quarter were data-flow problems spanning several modules. Review cost may rise moderately, but consistency and cross-module coverage are the priorities. Which design should the team adopt?
A. Split the review into independent per-file passes, each with the same explicit criteria and examples
B. Keep one pass but move to a larger context window with extended thinking enabled for big PRs
C. Run per-file local passes for consistency, plus a separate cross-file pass focused on data flow
D. Keep one pass and append a final step asking the model to recheck its findings for consistency

5. A market-research system built on the Claude Agent SDK uses a coordinator and four Haiku search subagents, and renders its final reports to PDF. Each subagent returns a prose summary paragraph to the coordinator, and the synthesis step writes the report. In one report, two sources gave 12% and 19% growth for the same market; the report stated 19% with no mention of the other figure. The team already told the synthesis step to prefer the most recent source, but it kept choosing inconsistently because the summaries carried no dates. The client's research policy requires that conflicting figures both appear with their sources, and that analysts, not the system, decide between them. Subagent responses end with stop_reason end_turn. What is the best change?
A. Have subagents return structured claim, source and publication-date records, and have synthesis show conflicting values with sources
B. Strengthen the synthesis instruction to prefer the most recent and most authoritative source, with examples of how to rank them
C. Add a verification subagent that checks each conflicting statistic and passes only the most authoritative value to synthesis
D. Raise max_tokens for the subagents so their summaries can include fuller detail on every figure and its origin

### Answer key (Korean)

1. D1 Task 1.5 훅(PostToolUse) + D5 컨텍스트 크기 — 정답 D. 세 MCP 서버의 날짜·상태 코드 형식이 제각각이고 출력이 장황한데, 서버는 다른 팀 소유이며 이번 분기 변경 동결이라 B(서버 수정 요청)는 탈락. 시스템 프롬프트 변환표는 이미 써 봤는데 9%가 여전히 틀렸으므로 A는 확률적. C(정규화 서브에이전트)는 왕복이 늘어 p95 예산을 어김. PostToolUse 훅으로 결과가 모델 컨텍스트에 들어가기 전에 결정적으로 정규화·축약하는 게 맞음. Grafana, 3개 리전은 무관.
2. D2 Task 2.4 MCP 리소스 vs 도구 + 비용 — 정답 A. 도구 호출의 약 40%가 어떤 테이블이 있는지 알아보려는 탐색용 list_schemas 호출. 스키마 카탈로그를 MCP 리소스로 노출하면 탐색용 도구 호출 없이 무엇이 있는지 보여 줄 수 있음. C(카탈로그 전체를 시스템 프롬프트에)는 카탈로그가 약 40만 토큰이라 컨텍스트에 안 들어감. D(도구 세분화)는 도구가 이미 22개이고 늘렸을 때 선택 오류가 늘었다는 문장 때문에 탈락. B(서버 쪽 캐싱)는 응답 속도만 줄일 뿐 호출 횟수·토큰은 그대로. Postgres 15, Snowflake 이전은 무관.
3. D3 플랜 모드 + Explore 서브에이전트 (FIRST) — 정답 B. 두 가지 타당한 설계(어댑터 계층 vs 호출부 직접 수정)가 아직 결정되지 않았고, 지난번 직접 실행으로 12개 파일을 고쳤다가 되돌린 적이 있으므로 먼저 플랜 모드에서 탐색·계획을 세워야 함. 장황한 탐색 결과는 Explore 서브에이전트로 메인 컨텍스트 밖에 둠. A(직접 실행+체크포인트)는 되돌리기는 쉽지만 설계 결정 전에 코드를 바꾸는 실수를 반복함. C(-p로 파일별 세션)는 설계가 정해진 뒤의 실행 방식. D(CLAUDE.md 규칙)는 정할 설계가 아직 없음. ESLint, macOS 노트북은 무관.
4. D4 Task 4.6 다중 패스 리뷰 + 주의 분산 — 정답 C. 38개 파일을 한 번에 보면 앞뒤 파일에서 같은 패턴을 다르게 판단함(주의 분산). 파일별 로컬 패스로 일관성을 잡고, 별도 교차 파일 통합 패스로 데이터 흐름 문제를 잡아야 함. A(파일별 패스만)가 가장 그럴듯하지만 지난 분기 놓친 버그의 31%가 모듈 간 문제였다는 문장이 결정적. B(1M 컨텍스트 모델)는 이미 시도해서 변화 없음. D(같은 세션 자기 점검)는 자기 판단을 의심하지 못함. Go 1.22, Slack 알림은 무관.
5. D5 Task 5.6 출처 보존 + 상충 데이터 — 정답 A. 서브에이전트가 요약 문장만 돌려줘서 주장-출처 연결과 날짜가 사라지고, 종합 단계는 12%와 19% 중 하나를 말없이 고름. 서브에이전트가 주장·출처·발행일을 구조화해 돌려주게 하고, 종합은 상충 값을 출처와 함께 모두 표시해야 함. C(검증 서브에이전트가 권위 있는 값 하나 선택)는 그럴듯하지만 '상충 수치는 둘 다 보여 주고 판단은 애널리스트가 한다'는 규정 문장이 결정적. B(최신 출처 우선 지시)는 이미 시도했고 날짜가 결과에 없어 실패함. D는 잘림 문제가 아님(stop_reason이 end_turn). PDF 출력, Haiku 서브에이전트 수는 무관.
