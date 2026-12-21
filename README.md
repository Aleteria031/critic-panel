# critic-panel — 반대 관점 5인 비판 패널 (Claude Code)

새 기능·도구·설계를 도입하기 **전에** 반대 관점 5인이 동시에 심판하는 Claude Code 스킬 + 서브에이전트 묶음임. 패널을 모르는 기준선 답과 나란히 놓아 「혼자 물어봤을 때 안 나온 지적」을 드러내는 것이 목적임.

> English summary is at the bottom.

| 에이전트 | 보는 것 |
|---|---|
| `critic-cost` | 3년 유지비용(토큰·시간·갱신 횟수) → 「월 OO짜리 결정」 |
| `critic-decay` | 의존 표면이 언제 낡는지, 낡았을 때 누가 알아채는지 |
| `critic-failures` | 같은 시도가 실제로 깨진 기록(프로젝트 이력 + 웹 후기) |
| `critic-alternatives` | 새로 안 만들고 되는 길(기존 자산·축소판·수작업·기다리기) |
| `critic-motive` | 도입 이유 자체의 반박, 만들고 안 쓰게 될 시나리오 |

`critic-panel` 스킬이 소집·종합을 맡음(메인 세션이 실행). 5인은 각자 반환 형식만 회신하고, 메인이 충돌·합의 대조표·형태별(전면·부분·흡수) 판정·결정 4지선다를 냄.

## 구성

```
.claude/
  skills/critic-panel/SKILL.md     소집·종합 절차 (강도 3단계 · 기준선 · 발행 · 정산)
  agents/critic-cost.md            반대 관점 1/5
  agents/critic-decay.md           반대 관점 2/5
  agents/critic-failures.md        반대 관점 3/5
  agents/critic-alternatives.md    반대 관점 4/5
  agents/critic-motive.md          반대 관점 5/5
```

강도 3단계

| 강도 | 구성 | 에이전트 호출 수 | 산출 |
|---|---|---|---|
| 경량 | 대안·동기 2인 | 2 | 응답 본문에 표 1행 (파일 없음) |
| 표준(기본) | 기준선 1 + 5인 | 6 | `<대상 폴더>/intent/YYYY-MM-DD_<슬러그>_비판패널.md` |
| 토론 | 표준 + 익명 되돌림 1라운드 | 11 | 위와 같음 + 철회·유지·추가 칸 |

## 1. 준비할 것

- **Claude Code** (CLI·데스크톱·IDE 확장 중 하나). 서브에이전트·스킬 기능 필요
- 모델: 5인 정의가 `model: opus`, `effort: medium` 을 지정함. 요금제에 Opus 가 없으면 각 파일의 `model:` 줄을 `sonnet` 으로 바꿈(품질 저하 가능)
- 표준 회차 1번 = 에이전트 6개 호출. 비용을 고려해 표준·토론은 주 1회 이하 권장
- `critic-decay`·`critic-failures` 는 웹 검색(WebSearch·WebFetch)을 씀. 웹 도구를 막아 두었으면 해당 항목은 「확인 불가」로 나옴
- `git` 이 있으면 이력 근거가 풍부해짐(없어도 동작함)

## 2. 설치 (복사만 · 전역 설정 변경 없음)

**한 프로젝트에만 쓸 때** — 이 저장소의 `.claude` 폴더를 프로젝트 루트에 합쳐 넣음.

```
<내 프로젝트>/.claude/agents/critic-*.md
<내 프로젝트>/.claude/skills/critic-panel/SKILL.md
```

**모든 프로젝트에서 쓸 때** — 같은 파일을 사용자 홈에 넣음.

```
~/.claude/agents/critic-*.md          (Windows: C:\Users\<이름>\.claude\agents\)
~/.claude/skills/critic-panel/SKILL.md
```

`README.md`·`LICENSE`·`.gitattributes`·`.git` 은 복사하지 않음. 같은 이름의 파일이 이미 있으면 덮어쓰기 전에 백업함. 설치 후 Claude Code 를 **새로 시작**해야 목록에 잡힘.

## 3. 설치 확인

새 세션에서 `/agents` 를 열어 `critic-` 5개가 보이는지 확인함. 스킬은 `/critic-panel` 입력 시 자동완성에 뜨면 정상임.

## 4. 첫 실행

```
/critic-panel 우리 팀 회의록을 자동 요약하는 슬랙 봇을 새로 만들려고 해. 패널 돌려줘.
```

또는 「이거 도입해도 될까」·「말려줘」·「반대 의견 좀」 같은 말로도 발동함.

기대 결과
1. 메인이 대상 자격(형태·무게·재심 여부)을 확인하고 입력 팩(안건·도입 형태·이유·범위·예산·대상 폴더·결정 시한·과거 교훈·강도)을 정리함
2. 기준선 에이전트 1개 → 5인 동시 호출
3. 충돌·합의 대조표, 형태별 판정, 「기준선에 없던 지적」 최대 3개, 제일 아픈 지적 1문장
4. `<대상 폴더>/intent/YYYY-MM-DD_<슬러그>_비판패널.md` 1파일 발행
5. 결정 4지선다(그대로 / 축소 / 조건부 / 중단·보류) — 결정은 사용자가 고름. 재확인일(기본 +90일)에 같은 파일 「정산」 절에 실제 결과를 추기함

가볍게 걸림돌만 보려면 「경량으로 돌려줘」라고 지정함.

## 5. 문제가 생기면

| 증상 | 원인·조치 |
|---|---|
| `/agents` 에 5인이 안 보임 | 파일 위치(`.claude/agents/` 바로 아래)·Claude Code 재시작 확인 |
| 5인이 순서대로 하나씩 돌음 | 동시 호출이 원칙임. 「5인을 한 메시지에 동시에 호출해」라고 다시 지시 |
| 결론이 「그래도 좋은 선택」으로 끝남 | 스킬 규율상 그 산출은 폐기·1회 재호출 대상임 |
| 모델 오류(opus 사용 불가) | 1절대로 `model:` 을 `sonnet` 으로 변경 |
| 「확인 불가」가 많음 | 웹 도구 차단 또는 git 이력 부재. 근거가 없다는 뜻이며 정상 동작임 |

## 6. Claude Code 가 아닌 AI 를 쓸 때

서브에이전트가 없는 환경에서는 각 에이전트 파일의 본문(`---` 아래)을 역할 지시로 씀.

1. 입력 팩을 한 번 작성함(`SKILL.md` 1절 양식)
2. 새 대화창 5개를 열어 각각 에이전트 본문 1개 + 입력 팩을 붙여넣음(창을 나눠야 앞사람 의견이 섞이지 않음)
3. 별도 창에서 패널 언급 없이 입력 팩만 주고 일반 의견을 받음(기준선)
4. 5개 답과 기준선을 한 창에 모아 `SKILL.md` 4절(종합) 지시대로 대조표를 만듦

이 방식은 동시 실행·도구 권한 제한(읽기 전용)·자동 파일 탐색이 빠짐. 파일·이력 근거는 직접 붙여넣어야 함.

## 한계

- 5인은 같은 모델 계열이라 다수 합의가 독립 근거가 아님. 스킬 4절은 몇/5 를 우선순위 참고치로만 씀
- 에이전트 지적은 오지적이 섞임. 치명·중대 지적은 메인이 원문을 재확인한 뒤에만 확정함
- 「읽기 전용」은 에이전트 정의의 `tools` 목록과 지시로 지키는 것이며, `Bash` 가 허용돼 있어 기술적 강제는 아님

## 라이선스

MIT — `LICENSE` 참조.

---

## English summary

**critic-panel** is a Claude Code skill plus five read-only subagents that argue *against* a proposal (a new tool, feature, design or workflow) before you build it.

- `critic-cost`: 3-year cost of ownership (tokens, time, sync effort)
- `critic-decay`: what the proposal depends on and how fast it goes stale
- `critic-failures`: recorded failures of similar attempts (project history and web reports)
- `critic-alternatives`: ways to reach the goal without building it
- `critic-motive`: rebuts the stated reasons and sketches how it ends up unused

The skill first gets a **baseline** opinion from a plain agent that does not know about the panel, then runs the five critics in parallel. It compares their findings with the baseline to surface objections the baseline missed. Verdicts are given separately for full adoption, partial adoption, and absorbing only the method into existing assets. Three intensities: light (2 agents), standard (6), debate (11, with one anonymous rebuttal round). Standard and debate runs write `<target>/intent/YYYY-MM-DD_<slug>_비판패널.md` and ask the user to pick one of four decisions.

**Install**: copy `.claude/agents/critic-*.md` and `.claude/skills/critic-panel/` into your project's `.claude/` or into `~/.claude/`, then restart Claude Code. Agents use `model: opus`; change it to `sonnet` if Opus is not available. The instructions are written in Korean, and the agents reply in Korean.

**License**: MIT.
