# pr-html-review

GitHub PR을 **두 가지 view의 HTML 문서**로 시각화하는 Claude Code skill. GitHub의 diff 페이지를 끝없이 스크롤하지 않고도 PR의 의도와 변경 흐름을 한눈에 파악할 수 있습니다.

| View | 강점 |
| --- | --- |
| **Section View** | Topic별 BEFORE/AFTER 코드 비교 — "이 PR이 무엇을 바꿨나" |
| **Commit Timeline** | Commit별 "변경의 본질" 요약 + 핵심 snippet — "어떤 순서로 진행됐나" |

두 파일은 상단 toggle 버튼으로 서로 navigation됩니다. 다크 테마, Prism.js syntax highlighting, commit type별 badge color.

## 미리보기

```bash
open templates/example-section-view.html
open templates/example-commits.html
```

## 설치

Claude Code는 `~/.claude/skills/<skill-name>/SKILL.md` 경로의 skill을 자동으로 인식합니다.

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/KyoungWan/pr-html-review.git ~/.claude/skills/pr-html-review
```

> 💡 디렉토리 이름이 skill `name` (frontmatter)과 일치해야 하므로 끝의 `pr-html-review` 부분을 바꾸지 마세요.

특정 프로젝트에서만 쓰려면 `~/.claude/skills/` 대신 `.claude/skills/` 에 clone하세요. 업데이트는 `cd ~/.claude/skills/pr-html-review && git pull`, 제거는 `rm -rf` 하면 됩니다.

설치 후 Claude Code를 재시작하고 `ls ~/.claude/skills/pr-html-review/SKILL.md` 가 보이면 OK.

## 사용 방법

Claude Code에서 자연어로 호출:

```
이 PR(#214) 리뷰용 HTML 만들어줘
https://github.com/owner/repo/pull/123 변경사항 시각화해줘
현재 branch의 PR을 동료에게 공유할 HTML로 정리해줘
```

| 입력 | 동작 |
| --- | --- |
| `#214` 또는 `214` | 현재 working dir의 git remote 기준 |
| `https://github.com/owner/repo/pull/214` | 명시적 owner/repo |
| 인자 없음 | `gh pr view` 로 현재 branch의 PR 자동 감지 |

**사전 요구사항**: [`gh` CLI](https://cli.github.com/) 설치 및 인증 (`gh auth login`), 대상 repo 접근 권한.

## 출력

```
/tmp/<repo>-pr-<N>-review.html      # Section View
/tmp/<repo>-pr-<N>-commits.html     # Commit Timeline
```

macOS에서는 자동으로 브라우저에서 열립니다. 자세한 동작 규칙은 [`SKILL.md`](./SKILL.md) 참조.

## 예시 컨텍스트

`templates/` 의 예시는 실제 OSS PR — [withastro/astro #16519](https://github.com/withastro/astro/pull/16519) "feat: Support redirects on external image URLs" (13 commits / 8 phases) — 의 데이터로 빌드되었습니다.

## License

[MIT](./LICENSE) © 2026 KyoungWan Kim
