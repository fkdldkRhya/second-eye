---
name: setup
description: Use when the user asks to set up Claude Code for the first time, to make Claude do only what was asked, to stop over-engineering, or to allow or block sending a project to Neon. 클로드 코드 초기 셋팅, 시킨 것만 하게, 오버엔지니어링 방지, second-eye 설정, Neon 전송 허용/차단.
---

# 초기 셋팅

사용자 설정은 **제안 → 승인 → 백업 → 추가** 순서로만 바꾼다. "셋팅해줘", "빨리"는 제안을 만들라는 요청이고, 승인은 아래 제안을 본 사용자의 답이다. 답을 받을 수 없으면 제안까지만 하고 끝낸다.

## 1. 읽기

- `~/.claude/CLAUDE.md`, `~/.claude/settings.json`의 `permissions`, 프로젝트의 `CLAUDE.md`와 `AGENTS.md`
- 이미 같은 뜻의 규칙이 있으면 그 항목은 제안에서 뺀다. `second-eye:start` 표시가 있으면 그 구간만 갱신한다.
- `settings.json`의 다른 값에는 비밀값이 있을 수 있으니 답변에 옮기지 않는다.

## 2. 한 메시지로 제안하기

아래 세 가지를 실제로 추가될 내용 그대로 보여주고, 항목별로 승인을 받는다.

**가. 범위 규칙**: `~/.claude/CLAUDE.md` 끝에 추가

```markdown
<!-- second-eye:start -->
## 작업 범위
- 요청한 것과 그것을 끝내는 데 꼭 필요한 것만 바꾼다. 다른 개선점은 고치지 말고 마지막에 한 줄로 알린다.
- 가장 단순한 방법을 쓴다. 요청 없는 추상화, 옵션, 폴백은 만들지 않는다.
- 요청에 없는 파일 삭제, 의존성 추가, 구조 변경은 먼저 물어본다.
- 계획을 세운 직후, 큰 단계를 끝낼 때, 완료를 알리기 전, 남이 읽을 한글을 썼을 때 `second-eye:check` 스킬을 쓴다.
<!-- second-eye:end -->
```

**나. 위험한 명령은 물어보기**: `~/.claude/settings.json`의 `permissions.ask`에 없는 것만 추가

```json
["Bash(rm -rf *)", "Bash(sudo *)", "Bash(git push --force *)", "Bash(git push -f *)", "Bash(git reset --hard *)", "Bash(git clean *)"]
```

`ask`는 `bypassPermissions`에서도 확인을 띄운다. 명령의 글자를 보고 거르므로 모든 우회를 막지는 못한다고 알린다.

`defaultMode`가 `bypassPermissions`이면 `auto`로 바꾸기를 별도 항목으로 제안한다. T3 Code처럼 앱이 대화마다 권한을 정하는 환경에서는 앱의 권한 설정도 직접 바꿔야 한다고 알린다.

**다. 이 프로젝트를 Neon에 보내도 되는지**: 점검할 때 요청 내용, 바뀐 코드, 한글 문서가 Google로 전송된다고 설명하고 허용할지 묻는다. 회사나 고객의 코드라면 외부 전송이 허용되는지 먼저 확인하라고 권한다.

## 3. 승인받은 것만 적용하기

1. 고칠 파일이 이미 있으면 `<파일>.bak-second-eye-<YYYYMMDD-HHMMSS>`로 복사한다.
2. Edit으로 추가한다. 기존 규칙, 훅, 권한은 그대로 둔다.
3. 전송 여부는 프로젝트 폴더에서 아래를 실행해 기록한다. 차단은 `allow` 대신 `deny`를 쓴다.

```bash
CHOICE=allow
KEY=$(git rev-parse --path-format=absolute --git-common-dir 2>/dev/null || pwd -P)
F=~/.claude/second-eye/projects.tsv
mkdir -p ~/.claude/second-eye && touch "$F"
awk -F '\t' -v k="$KEY" '$2 != k' "$F" > "$F.tmp" && printf '%s\t%s\n' "$CHOICE" "$KEY" >> "$F.tmp" && mv "$F.tmp" "$F"
```

4. `python3 -m json.tool ~/.claude/settings.json >/dev/null`로 형식을 확인하고, 백업과 비교해 승인받은 것만 바뀌었는지 본다.

끝나면 바꾼 것, 백업 위치, 되돌리는 방법을 짧게 알린다.
