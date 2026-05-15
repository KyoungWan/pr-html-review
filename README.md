# pr-html-review

GitHub PR을 **두 가지 view의 HTML 문서**로 시각화하는 Claude Code skill입니다. GitHub의 diff 페이지를 끝없이 스크롤하지 않고도 PR의 의도와 변경 흐름을 한눈에 파악할 수 있습니다.

| View | 파일 | 강점 |
| --- | --- | --- |
| **Section View** | `<repo>-pr-<N>-review.html` | Topic별 BEFORE/AFTER 코드 비교 — "이 PR이 무엇을 바꿨나" |
| **Commit Timeline** | `<repo>-pr-<N>-commits.html` | Commit별 "변경의 본질" 요약 + 핵심 snippet — "어떤 순서로 작업이 진행됐나" |

두 파일은 상단 toggle 버튼으로 서로 navigation됩니다.

## 미리보기

`templates/` 디렉토리의 example 파일을 브라우저에서 열어보세요:

```bash
open templates/example-section-view.html
open templates/example-commits.html
```

- **다크 테마** (GitHub 색감)
- 좌측 sticky sidebar로 section/phase 목차
- Prism.js syntax highlighting
- Commit type별 badge color (`feat`/`fix`/`refactor`/`docs`/`chore`/`test`/`Merge`)
- 한국어 환경에서는 본질 설명을 한국어로, code identifier는 원문 그대로 유지

## 설치

Claude Code는 `~/.claude/skills/<skill-name>/SKILL.md` 경로의 skill을 자동으로 인식합니다. 이 repo를 그 위치에 두기만 하면 됩니다.

### 방법 1 — 한 줄로 끝내기 (Recommended)

`~/.claude/skills/` 디렉토리에 바로 clone합니다:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/KyoungWan/pr-html-review.git ~/.claude/skills/pr-html-review
```

> 💡 **디렉토리 이름이 중요합니다.** Skill `name` (frontmatter)과 디렉토리 이름이 일치해야 하므로 끝의 `pr-html-review` 부분을 바꾸지 마세요.

### 방법 2 — Symlink (업데이트 받기 쉬움)

별도 위치에 clone해두고 symlink만 거는 방식. `git pull`만 하면 skill도 같이 업데이트됩니다.

```bash
# 1. 원하는 위치에 clone
git clone https://github.com/KyoungWan/pr-html-review.git ~/code/pr-html-review

# 2. ~/.claude/skills/ 에 symlink
mkdir -p ~/.claude/skills
ln -s ~/code/pr-html-review ~/.claude/skills/pr-html-review

# 나중에 업데이트
cd ~/code/pr-html-review && git pull
```

### 방법 3 — 특정 프로젝트에서만 사용

해당 프로젝트의 `.claude/skills/` 에 설치하면 그 프로젝트에서만 활성화됩니다.

```bash
mkdir -p .claude/skills
git clone https://github.com/KyoungWan/pr-html-review.git .claude/skills/pr-html-review
```

### 설치 확인

1. **Claude Code를 재시작**합니다 (이미 실행 중이었다면).
2. 새 세션에서 다음과 같이 입력해 인식 여부를 확인:

   ```
   pr-html-review skill이 보이니?
   ```

   또는 직접 호출:

   ```
   /pr-html-review #16519
   ```

3. 인식되지 않으면 디렉토리 경로와 이름을 확인하세요:

   ```bash
   ls ~/.claude/skills/pr-html-review/SKILL.md
   # → 이 파일이 보이면 OK
   ```

### 업데이트 / 제거

```bash
# 업데이트 (방법 1, 2 공통)
cd ~/.claude/skills/pr-html-review && git pull

# 제거
rm -rf ~/.claude/skills/pr-html-review
```

## 사용 방법

Claude Code에서 자연어로 호출:

```
이 PR(#214) 리뷰용 HTML 만들어줘
```

```
https://github.com/owner/repo/pull/123 변경사항 시각화해줘
```

```
현재 branch의 PR을 동료에게 공유할 HTML로 정리해줘
```

### 입력 형식

| 입력 | 동작 |
| --- | --- |
| `#214` 또는 `214` | 현재 working dir의 git remote 기준 |
| `https://github.com/owner/repo/pull/214` | 명시적 owner/repo |
| 인자 없음 | `gh pr view` 로 현재 branch의 PR 자동 감지 |

### 사전 요구사항

- [`gh` CLI](https://cli.github.com/) 설치 및 인증 (`gh auth login`)
- 대상 repo에 접근 권한
- (선택) Local clone — commit body까지 보려면

## 출력 경로

```
/tmp/<repo>-pr-<N>-review.html      # Section View
/tmp/<repo>-pr-<N>-commits.html     # Commit Timeline
```

macOS에서는 자동으로 `open` 명령으로 브라우저에서 열립니다.

## 동작 원리

1. **PR 식별** — 인자 parse / `gh pr view`로 owner/repo/N 확보
2. **정보 수집** — `gh pr view --json`, `gh pr diff`, commit별 metadata 병렬 수집
3. **PR description 파싱** — 배경 / 핵심 변경 / Design notes 추출
4. **Phase 그룹화** — 19개 commit을 5~8개의 logical phase로 묶음
5. **변경 사이트 선별** — 의미 있는 8~10개 변경만 BEFORE/AFTER 비교에 포함
6. **"변경의 본질" 작성** — 각 commit에 1~3 문단의 평이한 설명 (Why 강조)
7. **HTML 생성** — `templates/` 의 CSS/구조를 베이스로 내용만 교체

자세한 동작 규칙은 [`SKILL.md`](./SKILL.md) 참조.

## 디자인 토큰

```css
--bg: #0d1117          /* page background */
--panel: #161b22       /* card background */
--accent: #58a6ff      /* primary blue */
--del-bg: #67060c33    /* BEFORE (red) */
--add-bg: #04361433    /* AFTER (green) */
```

Commit type별 색상은 `SKILL.md` 의 "Type badge color mapping" 표 참조.

## 예시 컨텍스트

`templates/` 에 포함된 예시는 **실제 open source PR — [withastro/astro #16519](https://github.com/withastro/astro/pull/16519) "feat: Support redirects on external image URLs"** 의 데이터로 빌드되었습니다. 13개 commit, 8개 phase, 외부 image URL의 redirect를 `image.remotePatterns`/`image.domains`로 검증하며 따라가는 새 helper(`fetchWithRedirects`) 도입.

## License

[MIT](./LICENSE) © 2026 KyoungWan Kim
