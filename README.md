<p align="center">
  <img src="assets/badge.png" alt="Claude Certified Architect - Foundations" width="160" />
</p>

# CCAR-F 합격 후기

[English](README.en.md)

2026-12-19에 Pearson VUE 시험장에서 Claude Certified Architect – Foundations(CCAR-F)를 보고 합격했어요.
생각보다 어려웠어요. 어떻게 공부했는지 남겨 봅니다.

바로가기: [아침 영어 문제 35](https://demonicksj.github.io/ccar-f-study-guide/morning/) / [모의 문제](https://demonicksj.github.io/ccar-f-study-guide/quiz/) / [도메인별 요약](#도메인별-요약)

## 어떤 시험인가

Claude API, Agent SDK, Claude Code, MCP로 뭔가를 만들 때 "이 상황이면 어떻게 할래?"를 묻는 시험이에요. 아래 표는 Exam Guide v1.0(2026년 7월) 기준이에요. 바뀔 수 있으니 접수 전에 꼭 다시 보세요.

| 항목 | 내용 |
|---|---|
| 문항 | 60문항. 객관식, 복수 선택 |
| 시간 | 120분 |
| 언어 | 저는 영어로 봤어요 |
| 구성 | 공개된 시나리오 6개 중 4개가 나옴 |
| 합격선 | 720점 (100~1,000점) |
| 응시료 | 125 USD |
| 유효기간 | 12개월 |
| 방식 | 감독 시험. 온라인(OnVUE) 또는 시험장 |
| 접수 | Anthropic Partner Academy에서 등록하고 Pearson VUE 예약 |

| 도메인 | 비중 |
|---|---:|
| D1. Agentic Architecture & Orchestration | 27% |
| D2. Tool Design & MCP Integration | 18% |
| D3. Claude Code Configuration & Workflows | 20% |
| D4. Prompt Engineering & Structured Output | 20% |
| D5. Context Management & Reliability | 15% |

일정은 온라인이면 시작 1시간 전, 시험장이면 48시간 전까지 바꿀 수 있었어요. ([Pearson VUE 안내](https://www.pearsonvue.com/us/en/anthropic.html), 2026-12-12에 확인)

## 얼마나 어려웠나

AWS Certified Solutions Architect 시험처럼, 상황을 주고 알맞은 해결책이나 원인을 찾는 유형이에요.
그래서 용어만 안다고 풀리지 않아요. 보기가 다 그럴듯해서, 문제에 나온 상황에 제일 맞는 걸 골라야 해요.

영어 단어도 알고 있어야 해요. 확률·통계 용어나 프롬프트 엔지니어링 용어 같은 것들이요.
그래서 저는 영어 단어 암기도 따로 했답니다.

## 어떻게 공부했나

기간은 2026-12-02부터 12-19까지.

- 책상에서: 약 22시간 24분 (집중 앱 기록)
- 출퇴근 차 안에서: 5시간쯤

한 것들:

1. Exam Guide의 Task Statement 30개를 범위로 잡았어요.
2. 도메인별로 예제를 보면서 한 번 돌렸어요.
3. 아침마다 영어 문제 5개를 풀었어요.
4. 모의시험 두 번 봤어요.
5. 틀린 건 개념을 다시 보고 비슷한 문제를 또 풀었어요.

### 아침 영어 문제 (책상에서, 글로)

12-13부터 12-19까지 매일 아침 9시 13분에 Claude Duet한테 영어 문제 5개를 받았어요. 다 합치면 35문항이에요.
12-14에 '어려움', 12-15부터는 '매우 어려움'으로 올렸고, 문제랑 보기 패턴도 현실적으로 바꿨어요.
Duet이 만든 연습문제예요. 실제 시험 문항은 아니에요.

문제와 해설: [웹 페이지](https://demonicksj.github.io/ccar-f-study-guide/morning/) / [마크다운](morning-questions.md)

12-12 저녁에 채팅으로 강의 듣다가 푼 8문항(기본 5, Task 1.1 3)은 따로예요.

<details>
<summary>날짜별로 나온 주제 보기</summary>

| 날짜 | 난이도 | 나온 주제 |
|---|---|---|
| 12-13 | 기본 | subagent 병렬 실행, 도구 오류 반환, `.claude/rules/`, Batch API, 상담원 연결 요청 |
| 12-14 | 어려움 | subagent 반환 크기, 도구 결과 페이지네이션, CI의 `-p`, nullable 필드, 코드 게이트 |
| 12-15 | 매우 어려움 | managed settings, `max_tokens` 중단, MCP resource, `custom_id`, PreToolUse hook |
| 12-16 | 매우 어려움 | subagent 맥락 전달, 사람 인계, `/memory` 진단, prompt caching, `tool_choice: any` |
| 12-17 | 매우 어려움 | 빈 결과와 실패 구분, 도구 설명, skill `context: fork`, 압축 전 기록, 재시도의 한계 |
| 12-18 | 매우 어려움 | 반복 보완 루프, 독립 리뷰, 범위를 좁힌 도구, 확신도 보정, Batch의 다중 턴 제약 |
| 12-19 | 매우 어려움 | PostToolUse 정규화, MCP resource, plan mode, 다중 패스 리뷰, 출처 보존 |

</details>

'매우 어려움'으로 올리니까 상황 설명이 길어지고 답과 상관없는 얘기가 섞였어요. 보기 네 개가 다 말이 되는데 문장 하나 때문에 답이 갈립니다. "뭘 먼저 해야 하냐"고 묻는 것도 있었고요.

<details>
<summary>예시 1문항 (12-13, 기본)</summary>

A research system built on the Claude Agent SDK has a coordinator agent that must gather information on four independent subtopics, each handled by a dedicated subagent. Runs take too long because the coordinator waits for each subagent to finish before delegating the next. What is the most effective change?

- A. Keep delegating one subagent per turn, but shorten each subagent's system prompt
- B. Merge the four subagents into one subagent with all tools so only one delegation is needed
- C. Have the coordinator emit multiple Task tool calls in a single response so the independent subagents run in parallel
- D. Let each subagent spawn the next subagent when it finishes its own subtopic

정답은 C. 서로 상관없는 subagent는 coordinator가 한 응답에서 한꺼번에 부르면 병렬로 돌아요. A처럼 하나씩 시키면 느리기만 합니다.

</details>

### 차 안 음성 공부 (운전하면서, 말로)

출퇴근길에는 Claude Duet이랑 음성으로 공부했어요. Claude가 도메인별 개념을 설명해 주고 한글로 문제를 내면 저는 말로 대답했어요. 영어로 할 때는 올바른 답을 알려 주고, 오답과 함정도 영어로 설명하게 했어요. 이때 푼 문제는 따로 남아 있지 않아요.

| 날짜 | 내용 |
|---|---|
| 12-13 | D5 (Task 5.2~5.6) |
| 12-14 | D4 핵심 개념, D3 훑기 |
| 12-16 | D1 (Task 1.1~1.4) |
| 12-17 | D4 심화 (Task 4.1~4.4) |

### 해 보고 알게 된 것

AI한테 연습문제를 만들게 하면 긴 보기가 정답인 경우가 많았어요. 길이만 보고도 답이 찍혀서 보기를 다시 썼어요. 직접 만들 거면 이것부터 확인해 보세요.

문제를 풀다 보니 20번을 넘기면 집중력이 흐려졌어요. 120분 앉아 있는 것도 연습이 필요해요.

### 참고한 곳

- [Claude Code 문서](https://code.claude.com/docs)
- [Claude API 문서](https://platform.claude.com/docs)
- [MCP 문서](https://modelcontextprotocol.io)
- [neyait의 CCA 시리즈](https://neyait.tistory.com/93): 자주 들여다보고 도움을 많이 받은 블로그예요.

## Claude랑 만든 학습 도구

브라우저에서 바로 열려요. 폰에서도 되고 설치할 건 없어요. 풀이 기록은 그 기기 브라우저에만 남아요.

| 도구 | 내용 |
|---|---|
| [모의 문제](https://demonicksj.github.io/ccar-f-study-guide/quiz/) | 360문항, 영어/한국어 전환. 59문항 120분 모의시험 모드 |
| [영어 읽기 자료](https://demonicksj.github.io/ccar-f-study-guide/reader/) | 도메인별 개념, 예시, 그림, 하면 안 되는 것 |
| [핵심개념 마인드맵](https://demonicksj.github.io/ccar-f-study-guide/mindmap/) | 전체를 한눈에 |
| [문제 상황별 대응](https://demonicksj.github.io/ccar-f-study-guide/playbook/) | 이런 증상이면 이렇게 |

모의 문제는 [utkarsh1agarwal/claude-architect-exam-guide](https://github.com/utkarsh1agarwal/claude-architect-exam-guide)(MIT License)에 있는 문제를 가져와서 한글 번역을 붙이고 보기를 다시 썼어요([라이선스](docs/quiz/LICENSE.txt)). 비공식 문제라 정답을 100% 믿지는 마세요.

## 도메인별 요약

Claude랑 같이 Exam Guide 범위를 짧게 줄인 거예요. "이런 상황이면 뭘 고를까"로 읽으면 됩니다.

### D1. 에이전트 구조 (27%)

- `stop_reason`이 `tool_use`면 도구 실행하고 결과 돌려주고 계속. `end_turn`이면 끝. 응답 문구나 반복 횟수로 끝을 판단하지 않기
- subagent는 부모 대화를 모름. 필요한 건 프롬프트에 다 넣기. 결과에 빈틈이 있으면 coordinator가 다시 시키기
- 병렬로 돌리려면 한 응답에서 여러 개 호출 (가이드의 `Task` 도구는 지금 문서에선 `Agent`)
- 꼭 지켜야 하는 순서(본인 확인 후 환불 같은 것)는 hook이나 코드로 막기. 프롬프트는 어길 수 있음
- 단계가 뻔하면 고정된 prompt chaining, 보면서 달라지면 동적 분해
- 이전 맥락이 쓸 만하면 `--resume`, 갈래를 비교하려면 fork, 도구 결과가 낡았으면 요약 넣고 새로 시작

### D2. Tool 설계와 MCP (18%)

- 도구 선택은 description이 좌우. 입력 형식, 예시, 경계, 비슷한 도구와 다른 점까지 쓰기. 겹치면 이름과 역할 나누기
- MCP 오류는 `isError`. 종류(일시적, 검증, 업무 규칙, 권한)와 재시도 가능 여부도 같이
- "결과 없음"과 "조회 실패"는 다름. 빈 결과가 무슨 뜻인지 도구 설명에도 적기
- 에이전트마다 자기 일에 필요한 도구만
- `tool_choice`의 `auto`, `any`, 특정 도구 지정 차이
- MCP 설정은 팀 공유면 `.mcp.json`, 개인이면 `~/.claude.json`, 비밀값은 환경 변수
- 내용 찾기는 Grep, 파일 이름은 Glob, 부분 수정은 Edit

### D3. Claude Code 설정 (20%)

- CLAUDE.md는 사용자(`~/.claude/`, 팀에 공유 안 됨), 프로젝트, 하위 폴더 순. 커지면 `@import`나 `.claude/rules/`로 나누기. 뭐가 로드됐는지는 `/memory`
- 여러 폴더에 흩어진 파일(테스트 등)은 `.claude/rules/`의 `paths` glob
- commands, skills는 팀 공유면 `.claude/`, 개인이면 `~/.claude/`. skill의 `context: fork`, `allowed-tools`, `argument-hint` 구분하기
- 항상 지킬 건 CLAUDE.md, 필요할 때 부르는 건 skill
- 파일이 여러 개거나 방법이 여러 개거나 설계를 정해야 하면 plan mode. 작고 분명하면 바로 실행
- 고칠 땐 입출력 예시, 테스트 먼저, Claude가 먼저 질문하게 하기
- CI/CD는 `-p`, `--output-format json`, `--json-schema`. 리뷰는 코드 짠 세션 말고 새 인스턴스
- `--bare`는 훅, 스킬, MCP, 자동 메모리, CLAUDE.md 같은 걸 자동으로 안 불러오는 최소 모드. claude.ai 로그인 대신 API 키가 필요하고, 필요한 맥락은 `--append-system-prompt-file` 등으로 직접 넘김([문서](https://code.claude.com/docs/en/headless))

### D4. 프롬프트와 구조화 출력 (20%)

- "신중하게" 말고 뭘 보고하고 뭘 보고하지 말지 쓰기
- few-shot은 애매한 경우 2~4개. 지적하면 안 되는 예도 넣기
- 구조화 출력은 tool use + JSON schema. 원문에 없을 수 있는 값은 nullable
- schema는 모양만 보장. 합계가 안 맞는 식의 오류는 따로 검사
- 재시도할 땐 뭐가 틀렸는지 알려 주기. 원문에 없는 정보는 재시도해도 안 나옴
- Batch API는 기다려도 되는 대량 작업. `custom_id`로 결과 맞추기. 누가 기다리는 일엔 안 씀
- 리뷰는 생성 맥락 없는 인스턴스로. 파일별로 보고 나서 파일 간 검토 따로

### D5. 컨텍스트와 신뢰성 (15%)

- 금액, 날짜, 주문 번호는 요약에 맡기지 말고 따로 고정
- 사람에게 넘기는 경우: 사람 바꿔 달라고 할 때, 정책에 없는 예외, 진전이 없을 때. 감정 점수나 모델의 자신감은 믿을 게 못 됨
- subagent는 뭐가 실패했고 뭘 해 봤는지, 부분 결과까지 올리기. 빈 결과로 조용히 넘기지 않기
- 코드베이스가 크면 scratchpad 파일, subagent 위임, `/compact`
- 전체 정확도만 보지 말고 문서 유형별, 필드별로. 확신도는 정답 데이터로 보정
- 주장과 출처를 같이 넘기기. 자료가 서로 다르면 하나만 고르지 말고 둘 다 보여 주기
