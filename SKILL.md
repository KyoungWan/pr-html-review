---
name: pr-html-review
description: Generate two-view HTML review pages for a GitHub PR — a Section View (before/after code comparison grouped by topic) and a Commit Timeline (commit-by-commit changes with "변경의 본질" summaries + collapsible before/after snippets). Use when the user wants to visually review or share a PR's changes without scrolling through GitHub's diff page.
---

# pr-html-review

GitHub PR의 변경 사항을 **두 가지 view**의 HTML 문서로 시각화합니다. 두 파일은 서로 상단 toggle 버튼으로 navigation됩니다.

| 파일 | 용도 | 강점 |
| --- | --- | --- |
| `<repo>-pr-<N>-review.html` | **Section View** — topic별 BEFORE/AFTER 코드 비교 | "이 PR이 무엇을 바꿨나" 한눈에 |
| `<repo>-pr-<N>-commits.html` | **Commit Timeline** — commit별 본질 설명 + 핵심 snippet | "어떤 순서로 작업이 진행됐나" + 각 commit의 의도 |

## When to invoke

User가 다음과 같이 말할 때:
- "이 PR(`#214` / URL) 리뷰용 HTML 만들어줘"
- "PR 변경사항을 보기 좋게 시각화해줘"
- "이 PR을 동료에게 공유할 HTML로 정리해줘"
- "before/after 비교 HTML로 보여줘"
- "/pr-html-review #214" 또는 "/pr-html-review https://github.com/owner/repo/pull/214"

## Inputs

1. **PR 번호** (`#214` 또는 `214`) — 현재 working dir의 git remote 기준
2. **PR URL** (`https://github.com/owner/repo/pull/214`) — 명시적 owner/repo
3. **인자 없음** — 현재 branch의 PR을 `gh pr view --json url,number` 로 auto-detect

## Workflow

### 1. PR 식별

```bash
# 인자가 URL이면 parse:
#   https://github.com/<owner>/<repo>/pull/<N>
# 인자가 #N 또는 N이면 현재 repo:
gh repo view --json owner,name -q '.owner.login + "/" + .name'
# 인자 없으면 현재 branch의 PR:
gh pr view --json number,url
```

`OWNER`, `REPO`, `N` 변수로 확보.

### 2. 정보 수집 (병렬 실행)

```bash
# (a) PR metadata + commit list + file list
gh pr view N --repo OWNER/REPO \
  --json title,body,author,baseRefName,headRefName,state,additions,deletions,changedFiles,commits,files

# (b) Full diff — 큰 출력은 file로 저장 (Read tool로 부분 읽기)
gh pr diff N --repo OWNER/REPO > /tmp/pr-N-diff.txt
```

각 commit의 message body + stats:

```bash
# Local checkout이라면:
for sha in $(echo $commits_oids); do
  git log -1 --format='SHA: %h%nAUTHOR: %an%nDATE: %ai%nSUBJECT: %s%nBODY:%n%b' "$sha"
  git show --stat --format='' "$sha"
done

# Remote-only이면:
gh api repos/OWNER/REPO/commits/SHA  # message + stats
```

**중요:** 큰 diff/log는 file로 저장한 뒤 `Read` tool로 offset/limit으로 부분 읽기. 한 번에 모두 conversation에 올리지 말 것.

### 3. PR description 파악

PR body에서 다음을 추출:
- **배경/의도** — 이 PR이 왜 존재하나
- **핵심 변경** — author가 직접 강조한 항목 (보통 sections로 정리됨)
- **Design notes / Test plan / Follow-up** — context

### 4. Phase 그룹화 추론 (Commit Timeline용)

19개씩 큰 PR이면 logical phase 5~8개로 묶음:

| Signal | Phase로 묶기 |
| --- | --- |
| 같은 ticket/feature의 연속 commits | 하나의 phase |
| `Merge` commit | 그 자체가 하나의 phase 또는 phase boundary |
| post-merge의 작은 chore/refactor 다발 | 한 phase ("Post-merge polish") |
| `test:` 또는 `docs:` 시리즈 | 별도 phase로 분리 |

각 phase에 short label (이모지 + 1줄 의도) 부여.

### 5. Section View용 변경 사이트 식별

PR diff를 훑어서 **8~10개의 representative한 변경**을 고름. 너무 많으면 산만해짐. 우선순위:

1. **Architectural shift** (있다면) — overview diagram으로 첫 섹션
2. **Behavior change** — public API / handler / boot orchestration 변경
3. **Data model 변경** — struct/enum 필드 추가/삭제
4. **Migration / config 변경**
5. **Test scaffolding 변경** (있고 의미 있다면)

각 사이트에서 BEFORE/AFTER 코드 추출 시:
- 15~25줄 내외로 자르기
- irrelevant detail은 `/* ... */`로 elide
- 변경의 본질이 드러나는 부분만 남기기

### 6. 각 commit의 "변경의 본질" 작성

각 commit 카드에 1~3 문단의 평이한 설명. 형식 예시:

> "기존 X라는 로직이 Y라는 helper로 추출되고, 그걸 두 가지 방식(live worker, boot drainer)으로 재사용하게 됨. 동작 변경 없음 — '같은 로직, 두 caller를 위해 모양만 정리'."

작성 원칙:
- **"무엇이 어떻게 바뀌었나"가 아니라 "왜 그렇게 바뀌었나"** 강조
- 가능하면 flow diagram (ASCII)으로 시각화
- "이전 commit에서 X 했고, 이 commit은 Y로 마무리" 같은 연결 강조
- code identifier는 `<code>` 로 marup

### 7. HTML 생성

`templates/example-section-view.html` 과 `templates/example-commits.html` 을 **베이스로 사용**. CSS와 구조는 그대로 유지, **내용만 새 PR에 맞게 교체**.

매번 처음부터 CSS를 작성하지 말 것. 기존 CSS variable/token이 디자인 일관성을 보장.

### 8. 출력 + 확인

```bash
# 출력 경로
/tmp/<repo>-pr-<N>-review.html
/tmp/<repo>-pr-<N>-commits.html

# macOS에서 브라우저로 열기
open /tmp/<repo>-pr-<N>-review.html
```

두 파일이 서로 navigation 가능해야 함 — 상단의 `📊 Section View` / `📅 Commit Timeline` toggle 버튼이 상대 경로로 서로 link.

## 디자인 규칙 (반드시 지킬 것)

### 공통
- 다크 테마 (GitHub-like)
- CSS variables: `--bg: #0d1117`, `--panel: #161b22`, `--accent: #58a6ff`, `--del-bg: #67060c33`, `--add-bg: #04361433`
- Monospace stack: `ui-monospace, SFMono-Regular, Menlo`
- Prism.js (CDN)으로 syntax highlighting
- 좁은 화면(<1100~1200px)에서 sidebar 숨김 + single-column reflow
- 두 파일 상단에 toggle 버튼 (`📊 Section View` ↔ `📅 Commit Timeline`)

### Section View (`example-section-view.html` 참조)
- 좌측 sticky sidebar — section 목차
- 첫 섹션은 **Architectural Shift diagram** (배경 다이어그램 + before/after flow)
- 각 섹션은 `.split` (좌/우) BEFORE/AFTER pane
- `pane-header.before` 빨간 톤, `pane-header.after` 초록 톤
- 각 섹션은 `<section class="diff-section" id="...">` 으로 anchor 가능

### Commit Timeline (`example-commits.html` 참조)
- 좌측 sidebar에 phase 목차 + **toolbar (Expand all / Collapse all)** 버튼
- 각 commit은 `<details class="commit-card" open>` — header 클릭으로 토글
- header에 SHA (GitHub commit URL 링크, `onclick="event.stopPropagation()"`로 토글 분리) + 날짜 + type badge + scope + subject
- 카드 본문 구조 (3단):
  1. `.change-summary` (파란 배경) — **"변경의 본질"** 1~3 문단, "Why" 강조
  2. `.diff-snippets` — 핵심 BEFORE/AFTER snippet (1~3개의 `.split`)
  3. `<details class="files">` — 변경 파일 목록 (펼치기)
- **모든 코드 snippet 위에 `.snippet-title`로 파일 경로 명시**
  - 형식: `📄 file #N · server/path/to/file.rs · function_name`
  - `.label-prefix`(회색 라벨) + `.path`(파란색 강조)
- 스니펫이 없는 작은 chore commit은 `.change-summary` 끝에 `<span class="file-tag">path/to/file.rs</span>` 로 파일명만이라도 표시
- Timeline dot 색상: feat 초록, fix 오렌지, refactor 보라, docs 파랑, chore 회색, test 초록, Merge 청색

### Phase grouping in sidebar
Phase별 emoji + commit count:
```
🏗️ Feature work        4
🧹 Cleanup             2
🔀 Merge               1
🧪 Tests               1
📚 Docs                2
🪒 Post-merge polish   8
```

## Type badge color mapping

| Commit type | Badge color | Timeline dot |
| --- | --- | --- |
| `feat` | green (`var(--feat)`) | green |
| `fix` | orange (`var(--fix)`) | orange |
| `refactor` | purple (`var(--refactor)`) | purple |
| `docs` | blue (`var(--docs)`) | blue |
| `chore` | gray (`var(--chore)`) | gray |
| `test` | green (`var(--test)`) | green |
| `Merge` | cyan (`var(--merge)`) | cyan filled |

## Language

User가 한국어 환경(CLAUDE.md, 시스템 언어 설정 등)이면:
- 본질 설명, 요약, UI 라벨은 **한국어**
- Code identifier, file path, commit subject, technical term은 **원문 그대로** (영어 → 영어, code → code)
- 혼용 시 자연스러운 한국어 기술 문서 스타일 ("merge", "rollback", "deploy" 같은 단어는 그대로)

User가 영어 환경이면 모두 영어로.

## Don'ts

- 매번 CSS를 처음부터 작성하지 말 것 — template 베이스를 유지
- Diff의 모든 변경을 보여주려 하지 말 것 — 8~10개의 의미 있는 사이트만
- Commit body를 그대로 옮기지 말 것 — 사용자가 한 번에 이해할 수 있게 재구성
- 코드 snippet을 30줄 이상으로 만들지 말 것 — 무조건 핵심만, `/* ... */`로 elide
- "이 줄을 보세요" 같은 hand-wavy 코멘트 금지 — 변경 부분이 코드 안에 명시적으로 보이도록

## References

이 skill의 모범 결과물이 templates에 저장되어 있음. **새 PR 작업 전 두 파일을 반드시 한 번 훑어볼 것**:

- `templates/example-section-view.html` — Section View baseline (withastro/astro PR [#16519](https://github.com/withastro/astro/pull/16519), image redirect 지원 feature)
- `templates/example-commits.html` — Commit Timeline baseline (같은 PR, 13개 commit, 8개 phase)

두 파일의 CSS / HTML 구조를 그대로 복사한 뒤 새 PR-specific 내용으로 교체하는 것이 가장 reliable한 reproduction 방법.
