# second-eye

Claude Opus가 요청받은 것보다 일을 크게 벌이지 않게 하는 Claude Code 스킬입니다. 작업은 Opus가 하고, 중간중간 Gemini 4 Neon이 한 번 더 봅니다.

| 스킬 | 언제 | 하는 일 |
|---|---|---|
| `/second-eye:setup` | 처음 한 번 | 범위 규칙과 위험한 명령 확인을 제안하고, 백업 후 승인한 것만 추가 |
| `/second-eye:check` | 작업할 때 | 요청에 없는 변경과 어색한 한글을 Neon에게 점검받음 |

## 설치

```bash
claude plugin marketplace add fkdldkRhya/second-eye
claude plugin install second-eye@second-eye
```

새 대화를 열고 `/second-eye:setup`을 실행하세요.

## 필요한 것

- Claude Code
- `check`를 쓰려면 T3 Code와 그 안에 연결된 Antigravity(Gemini 4 Neon)가 필요합니다. 없으면 Opus가 직접 점검하고 Neon 점검은 못 했다고 알립니다.

## 알아둘 점

- `check`는 요청 내용, 바뀐 코드, 한글 문서를 **Google로 보냅니다.** 프로젝트마다 처음에 허용할지 묻고, 답은 내 PC의 `~/.claude/second-eye/projects.tsv`에만 저장합니다.
- 비밀값이 든 파일은 빼도록 지시하지만 기계적으로 막는 장치는 아닙니다. 민감한 프로젝트는 차단으로 두세요.
- 점검 시점은 `CLAUDE.md` 규칙으로 정합니다. 강제가 아니라서 건너뛸 수 있으니, 중요한 작업은 `/second-eye:check`를 직접 실행하세요.

## 되돌리기

`~/.claude/CLAUDE.md`의 `second-eye:start`부터 `second-eye:end`까지 지우고, `settings.json`은 옆에 만들어진 `.bak-second-eye-날짜` 파일과 비교해 되돌리면 됩니다.
