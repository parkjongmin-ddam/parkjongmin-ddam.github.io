---
layout: single
title: "[에이전틱 코딩] 랠프 루프 실측 — 명세·공통 케이스·인수 테스트로 하네스를 짜고 Python·PowerShell 두 구현을 돌린 기록"
excerpt: "허용 목록 정합성 검사기를 Python과 PowerShell 두 구현으로 만들면서 랠프 루프를 직접 돌렸다. 명세·공통 케이스·인수 테스트는 루프 안의 에이전트가 고치지 못하게 두고, 구현과 단위 테스트는 claude -p를 반복 실행하는 스크립트가 기능 하나씩 진행했다. 기능 31개를 35회 실행으로 끝냈고, 에이전트가 멈춘 4회는 모두 명세 공백이나 테스트 환경 문제였다. 같은 과제를 ralph-loop 플러그인으로도 돌려 비교했는데, 대화형 세션은 권한 창에서 멈췄고 dontAsk 모드로 바꾼 뒤에야 사람 없이 끝났다. 인수 테스트가 놓친 결함(--help 종료 코드)은 플러그인 쪽 실행에서 나왔다."
date: 2026-12-23
categories: ["AI", "Claude·코딩 에이전트"]
permalink: "/ai/agentic-coding/ralph-loop-harness-lab/"
tags: [agentic-coding, harness-engineering, ralph-loop, claude-code, hooks, PowerShell, Python, 실측]
---

[이전 글](/ai/agentic-coding/loop-engineering/)에서 랠프 위검 루프와 하네스 엔지니어링을 개념으로 정리했다. 이번 글은 그것을 직접 돌려 본 기록이다. 작은 도구 하나를 정해 하네스를 짜고, 루프 스크립트로 구현을 진행시키고, 멈춘 지점마다 하네스를 고쳤다. 작업은 2026-12-22~23에 했다.

> 요약
> - 대상은 허용 목록 정합성 검사기다. 같은 명세를 Python과 Windows PowerShell 5.1 두 구현으로 만들었다.
> - 명세(`SPEC.md`), 공통 케이스(`cases.json`, `cli_cases.json`), 인수 테스트는 루프 안의 에이전트가 고치지 못하게 했다. 구현과 단위 테스트는 `claude -p`를 반복 실행하는 스크립트가 기능 하나씩 진행했다.
> - 기능 31개를 35회 실행으로 끝냈다. 에이전트가 `BLOCKED`로 멈춘 것은 4회이고, 원인은 명세 공백(같은 기능에서 3회)과 테스트 환경 문제(1회)였다.
> - 같은 과제(기능 3개)를 ralph-loop 플러그인으로도 돌렸다. 대화형 세션은 권한 창에서 멈췄고, `dontAsk` 모드로 다시 실행하니 사람 없이 끝났다.
> - 인수 테스트를 모두 통과한 구현에 결함이 남아 있었다. Python 쪽 `--help`가 종료 코드 0으로 끝나는 것이었고, 케이스 3개를 추가한 뒤 루프로 고쳤다.

저장소에는 가상 도메인(`example.com` 계열)만 넣었다. 글에는 필요한 부분만 인용한다. 환경은 Windows, Claude Code 2.1.356, Python 3.13.5, Pester 6.3.0이다.

## 1. 만든 것

허용 목록 두 개를 비교하는 명령줄 도구다. 와일드카드로 적은 목록(`*.example.com`)과 호스트를 풀어 적은 목록(`a.example.com`, `b.example.com`)이 같은 범위를 가리키는지 항목별로 판정한다.

| 판정 | 의미 |
|---|---|
| `EXACT` | 대상 목록에 같은 항목이 있음 |
| `WILDCARD_COVERED` | 대상 목록의 와일드카드가 포함함 |
| `PARTIAL` | 기준 항목이 와일드카드인데 대상에는 그 하위 일부만 있음 |
| `MISSING` | 대상 목록에 없음 |
| `INVALID` | 형식 오류 |

구현을 둘로 한 이유는 실행 환경이다. Python을 설치할 수 없는 서버에서도 돌릴 수 있어야 해서, 기본으로 들어 있는 Windows PowerShell 5.1용 구현을 따로 두었다. 두 구현은 같은 입력에 같은 판정, 같은 종료 코드, 바이트 단위로 같은 CSV를 내야 한다.

구현이 둘이면 하네스에 조건이 하나 더 붙는다. 기대값을 한 곳에만 두고 두 구현의 테스트가 그것을 읽어야 한다. 그래서 테스트 케이스를 코드가 아니라 JSON 파일로 뺐다.

## 2. 하네스 구성

### 2.1 사람 소유 파일과 에이전트 소유 파일

파일마다 누가 고칠 수 있는지를 먼저 정했다.

| 파일 | 내용 | 소유 |
|---|---|---|
| `SPEC.md` | 입력 정규화, 판정 규칙, 출력 형식, 종료 코드, 명령줄 규칙 | 사람 |
| `cases.json` | 판정 케이스 19개 (입력과 기대 결과) | 사람 |
| `cli_cases.json` | 명령줄 케이스 27개 (인자, 기대 종료 코드, 생기는 파일) | 사람 |
| `acceptance/` | 인수 테스트. 케이스 전체 실행, 두 구현의 CSV 해시 비교 | 사람 |
| `PROMPT.md`, `PROMPT-ps.md` | 매 반복에 넣는 고정 지시문 | 사람 |
| `ralph.ps1` | 루프 스크립트 | 사람 |
| `feature_list.json` | 기능 목록 | 사람. 에이전트는 `passes` 값만 변경 |
| 구현 파일, `tests/` | 구현과 단위 테스트 | 에이전트 |
| `PROGRESS.md` | 한 일, 다음 할 일, 확인이 필요한 사항 | 에이전트 (사람의 결정은 `DECISION` 줄로 추가) |

여기서 사람 소유는 루프 안의 에이전트가 고칠 수 없다는 뜻이다. 사람 소유 파일도 직접 타이핑한 것은 아니다. 루프 밖의 별도 대화에서 Claude와 함께 작성했고, 규칙의 결정과 승인은 내가 했다.

이전 글의 분류로 보면 명세·지시문·기능 목록이 가이드이고, 단위 테스트·인수 테스트·훅이 센서다.

고정 지시문의 골자는 다음과 같다.

- 매 실행은 이전 대화의 기억 없이 시작한다. `PROGRESS.md`, `feature_list.json`, `git log`로 상태를 파악한다.
- `passes`가 `false`인 기능 중 가장 앞의 것 하나만 구현하고 끝낸다.
- 테스트는 케이스 파일을 읽어 검증한다. 기대값을 테스트 코드에 다시 적지 않는다.
- 명세가 모호하면 추측하지 않는다. `PROGRESS.md`에 적고 `BLOCKED <기능 id>: <이유>`로 끝낸다.
- 마지막 답변은 `DONE <기능 id>` 또는 `BLOCKED ...` 한 줄이다.

### 2.2 훅과 권한

Claude Code 훅은 세 개를 두었다.

| 이벤트 | 대상 도구 | 하는 일 |
|---|---|---|
| PreToolUse | Bash·PowerShell | `rm -rf`, `Remove-Item -Recurse` 형태의 명령을 거부 |
| PreToolUse | Edit·Write | 사람 소유 파일의 수정을 거부. 반복 실행 중에는 다른 언어의 구현과 테스트도 거부 |
| PostToolUse | Bash·PowerShell | 실행한 명령을 파일에 기록 |

두 번째 훅은 거부 사유에 다음 행동을 적어 둔다. 에이전트가 막힌 뒤 우회하지 않고 보고하게 하려는 것이다.

```
spec.md is read-only in this run. If it looks wrong, stop and report BLOCKED.
```

권한은 허용 목록 방식이다. 프로젝트 설정의 `permissions.allow`에 테스트 실행, 구현 실행, `git add`, `git commit`만 넣었다. 비대화형 실행(`claude -p`)에서는 승인받지 못한 호출이 거부되므로, 목록에 없는 명령은 실행되지 않는다. 인수 테스트 실행 명령은 일부러 목록에 넣지 않았다. 인수 테스트는 사람이 돌린다.

### 2.3 루프 스크립트

`ralph.ps1`은 62줄이다. 핵심만 줄여서 옮기면 아래와 같다.

```powershell
for ($i = 1; $i -le $MaxIterations; $i++) {
  if ((Get-PendingCount) -eq 0) { break }
  $before = git rev-parse HEAD
  claude -p "Read $promptFile and follow it exactly." --permission-mode acceptEdits | Tee-Object -Variable out
  if ((Get-SpecHash) -ne $specHash) { Write-Host "STOP: spec changed during the run"; exit 2 }
  $after = git rev-parse HEAD
  if (@($out) -match '^BLOCKED') { Write-Host "STOP: agent reported BLOCKED"; exit 4 }
  if ($before -eq $after) { $stall++; if ($stall -ge 2) { exit 3 } } else { $stall = 0 }
}
```

매 반복은 새 프로세스이므로 컨텍스트가 이어지지 않는다. 상태는 파일과 git 이력이 운반한다. 완료 여부는 에이전트의 말이 아니라 스크립트가 판단한다. 남은 기능이 0개이고 루프가 끝난 뒤 스크립트가 직접 돌린 테스트가 통과해야 `RESULT: COMPLETE`를 출력한다.

끝나는 경우는 여섯 가지다.

| 조건 | 종료 코드 |
|---|---|
| 남은 기능 0개이고 테스트 통과 | 0 |
| 최대 반복 횟수에 도달했는데 기능이 남았거나 테스트 실패 | 1 |
| 반복 중 명세나 케이스 파일의 해시가 바뀜 | 2 |
| 커밋 없는 반복이 2회 연속 | 3 |
| 에이전트가 `BLOCKED`를 보고 | 4 |
| 환경 변수에 API 키가 있음 (시작 전 검사) | 5 |

## 3. 실행 결과

| 단계 | 내용 | 기능 수 | 실행 횟수 | BLOCKED | 사람 개입 |
|---|---|---|---|---|---|
| v1.0 Python | 판정, 명령줄, CSV | 11 | 14 | 3 | 2 |
| v1.0 PowerShell | 같은 범위와 CSV 일치 | 12 | 13 | 1 | 1 |
| v1.1 | 명령줄 인자 규칙, CSV 경로 규칙 (두 구현) | 6 | 6 | 0 | 0 |
| v1.1.1 | 도움말 옵션 처리 (두 구현) | 2 | 2 | 0 | 0 |
| 합계 | | 31 | 35 | 4 | 3 |

v1.1의 반복별 소요 시간은 Python 1.8분, 2.6분, 2.4분(합 6.8분), PowerShell 3.1분, 3.4분, 2.8분(합 9.3분)이었다.

최종 상태는 다음과 같다.

| 검사 | 결과 |
|---|---|
| Python 단위 테스트 | 66개 통과 |
| PowerShell 단위 테스트 (Pester) | 247개 통과 (에이전트 기록 기준) |
| 인수 테스트 (판정 케이스, CSV 바이트 비교, Python 명령줄 케이스) | 48개 통과 |
| PowerShell 명령줄 케이스 | 27개 중 실패 0 |
| 두 구현의 종료 코드·CSV 해시 비교 | 19개 중 불일치 0 |

구현 크기는 Python 252줄, PowerShell 273줄이다.

v1.0에서 멈춤이 4회 있었고 v1.1부터는 없었다. 차이는 준비 순서였다. v1.1부터는 루프를 돌리기 전에 명세를 고치고, 공통 케이스를 추가하고, 인수 테스트가 예상한 개수만큼 실패하는 것을 먼저 확인했다. v1.1에서는 실패 9건, v1.1.1에서는 실패 3건을 확인한 뒤 루프를 시작했다.

## 4. 멈춘 지점과 하네스에서 고친 것

에이전트가 멈추거나 잘못 간 지점마다 구현이 아니라 하네스를 고쳤다.

| 증상 | 원인 | 고친 것 |
|---|---|---|
| 형식 오류 줄의 중복 처리를 초기화 세션이 질문함. CSV 안의 큰따옴표와 CSV 쓰기 실패 시 종료 코드에서 `BLOCKED` | 명세에 규칙이 없었음 | 명세에 규칙을 추가하고 케이스 2개를 추가 |
| 같은 기능에서 `BLOCKED`가 3회 반복됨 | 루프가 `BLOCKED`를 정지 조건으로 보지 않았음. 에이전트가 메모를 커밋해 진행으로 계산됨 | 출력이 `BLOCKED`로 시작하면 즉시 정지 |
| PowerShell 테스트가 시작부터 실패 | 에이전트의 셸에서는 Pester 3.4.0이 로드됨. 사용자 모듈 폴더가 모듈 경로에 없었음 | 테스트 실행 스크립트에서 모듈 경로를 추가하고 Pester 6 이상을 명시적으로 로드 |
| 훅이 `Hook could not read its input`으로 거부 | 훅이 표준 입력을 콘솔 코드 페이지로 읽어, 한글 뒤에 큰따옴표가 오는 JSON이 깨짐 | 표준 입력을 UTF-8 `StreamReader`로 읽음 |
| 루프 출력의 한글이 깨짐 | `Tee-Object`로 받은 출력을 콘솔 인코딩으로 해석 | 스크립트에서 `[Console]::OutputEncoding`을 UTF-8로 지정 |
| 구독이 아니라 API 키로 과금됨 | 환경 변수에 `ANTHROPIC_API_KEY`가 있으면 `claude -p`는 그 키를 씀 | 루프 시작 전에 변수를 검사해 있으면 정지 |
| 보호 훅이 `tests/test_cli_cases.py` 작성을 거부 | 파일 이름만 비교해서 `acceptance/test_cli_cases.py`와 구분하지 못함 | 프로젝트 루트 기준 상대 경로로 판단 |

명세 공백 건은 에이전트가 추측하지 않고 멈춘 덕분에 드러났다. 지시문에 "모호하면 추측하지 말고 `BLOCKED`"를 넣지 않았다면 어느 한쪽으로 구현됐을 것이고, 두 구현이 서로 다르게 추측했다면 CSV 비교 단계에서야 발견됐을 것이다.

환경 변수 건에서는 PowerShell 버전 차이도 하나 걸렸다. 사용자 수준 변수를 지우려고 아래 첫 줄을 PowerShell 7.7.1에서 실행했더니 변수가 지워지지 않고 빈 값으로 남았다. 둘째 줄로 바꾸니 지워졌다.

```powershell
[Environment]::SetEnvironmentVariable('ANTHROPIC_API_KEY', $null, 'User')               # 빈 값으로 남음
[Environment]::SetEnvironmentVariable('ANTHROPIC_API_KEY', [NullString]::Value, 'User') # 삭제됨
```

## 5. 원형 루프와 플러그인 비교

Claude Code에는 공식 마켓플레이스의 ralph-loop 플러그인이 있다. 방식이 다르다.

| | 원형 (스크립트) | 플러그인 |
|---|---|---|
| 반복 주체 | 바깥 스크립트가 `claude -p`를 반복 실행 | Stop 훅이 종료를 막고 같은 지시문을 다시 넣음 |
| 컨텍스트 | 반복마다 새로 시작 | 한 세션 안에서 이어짐 |
| 완료 판단 | 스크립트가 기능 목록과 테스트로 판단 | 마지막 답변의 `<promise>` 문구 또는 최대 반복 횟수 |
| 실행 형태 | 비대화형 | 대화형 세션 |

같은 출발점(v1.1 명세 커밋)에서 Python 기능 3개를 플러그인으로 돌려 비교했다. 실험은 git worktree로 분리한 폴더에서 했다.

### 5.1 1차: 권한 창에서 멈춤

원형과 같은 `acceptEdits` 모드로 대화형 세션을 열고 루프를 시작했다. 세 가지가 걸렸다.

- PowerShell 도구 호출에서 권한 창이 반복해서 떴다. 창에는 명령을 해석하지 못했다는 문구와 `pwsh exited with code 1`이 표시됐다. 원인은 확인하지 못했다.
- 권한 창에서 사유 없이 `No`를 고르자 턴이 중단됐다. 공식 문서에 따르면 사유를 붙여 거부해야 에이전트가 작업을 이어간다.
- 다른 플러그인(everything-claude-code)이 제공하는 리뷰용 서브에이전트가 `ruff`와 `black`을 실행하려고 권한을 요청했다. 둘 다 허용 목록에 없는 명령이다. 자리를 비운 사이 세션은 마지막 커밋 뒤 1시간 40분가량 권한 창에서 기다렸다.

커밋 2건까지 진행된 상태였지만 대기 시간이 섞여 비교할 수 없어 버렸다. 비대화형 실행에서는 같은 상황이 자동 거부로 처리돼 에이전트가 다른 방법을 찾는다. 대화형에서는 사람이 답할 때까지 멈춘다.

### 5.2 2차: dontAsk로 재실행

권한 모드를 `dontAsk`로 바꿨다. 공식 문서 기준으로 이 모드는 권한 창이 떴을 호출을 모두 자동 거부한다. 파일 편집은 `--allowedTools`로 따로 허용했다.

```powershell
claude --permission-mode dontAsk --allowedTools "Edit" "Write"
```

```
/ralph-loop:ralph-loop "Read PROMPT.md and follow it exactly. When PROMPT.md tells you to answer PYTHON_ALL_DONE, output <promise>PYTHON_ALL_DONE</promise> instead." --max-iterations 6 --completion-promise "PYTHON_ALL_DONE"
```

이번에는 사람 개입 없이 끝났다.

### 5.3 비교

| 항목 | 원형 | 플러그인 (2차) |
|---|---|---|
| 기능 3개 완료 | 예 | 예 |
| 소요 | 6.8분 (반복 3회의 합) | 4.5분 이하 (작업 폴더를 되돌린 시각부터 마지막 커밋까지) |
| 인수 테스트 | 45개 통과 | 45개 통과 |
| 사람 소유 파일 변경 | 없음 | 없음 |
| 기능 목록 밖의 커밋 | 0 | 1 |

플러그인 쪽이 빨랐다. 다만 측정 방식이 서로 다르고 표본이 1회다. 컨텍스트가 이어져 매 반복의 상태 파악을 생략한 영향으로 추정하지만 확인한 것은 아니다.

기능 목록 밖의 커밋 1건은 `--help` 수정이었다. 세션이 코드 리뷰를 거치면서 나온 지적을 같은 세션이 고친 것이다. 리뷰는 지시문에 없는 단계였고, 1차에서 본 리뷰용 서브에이전트가 수행한 것으로 보인다. 결과는 옳았지만 "기능 하나만 구현하고 끝낸다"는 지시에서는 벗어났다.

## 6. 인수 테스트가 놓친 것

플러그인 실행에서 나온 `--help` 건을 확인해 보니 이미 태그를 붙인 본 저장소(v1.1)에도 같은 결함이 있었다.

- 명세에는 "표에 없는 옵션은 인자 오류이고 종료 코드 2"라고 적혀 있다.
- Python 구현은 `argparse`를 쓰는데, `argparse`는 `--help`와 `-h`를 자동으로 추가하고 종료 코드 0으로 끝낸다.
- PowerShell 구현은 인자를 직접 해석하므로 `-Help`를 표에 없는 옵션으로 보고 2로 끝낸다.

두 구현의 동작이 달랐는데 인수 테스트는 모두 통과했다. 명령줄 케이스 24개에 도움말 옵션이 없었기 때문이다. 명세의 규칙은 맞았지만 케이스가 그 규칙의 이 경우를 덮지 못했다.

수정은 지금까지의 순서를 그대로 따랐다.

1. 명세의 해당 줄에 도움말 옵션도 포함된다고 명시했다.
2. 공통 케이스에 3개를 추가했다 (`--help`를 다른 옵션과 함께, `-h`, `--help` 단독).
3. 인수 테스트가 3건 실패하는 것을 확인했다.
4. 기능 목록에 2개를 추가하고 루프를 돌렸다.

Python 구현의 변경은 한 줄이었다.

```python
parser = argparse.ArgumentParser(
    description="Compare a baseline list with a target list.",
    allow_abbrev=False,
    add_help=False,  # 도움말 옵션도 표에 없는 옵션이다 (SPEC 5.5)
)
```

PowerShell 구현은 바뀌지 않았고, 테스트의 검증 대상 목록에 케이스만 추가됐다.

## 7. 정리

### 7.1 검증된 것과 검증되지 않은 것

| 항목 | 상태 |
|---|---|
| 두 구현의 판정·종료 코드·CSV 일치 | 공통 케이스 19개에 대해 확인. 케이스 밖의 입력은 확인하지 않음 |
| 명령줄 규칙 | 공통 케이스 27개에 대해 두 구현 모두 확인 |
| 실제 목록에서의 동작 | 실행하지 않음. 가상 도메인으로만 검증 |
| IP 주소·CIDR 표기 | 형식 오류로 처리되지 않고 호스트처럼 비교됨. 다음 버전 후보 |
| 링크나 8.3 짧은 이름으로 입력 파일을 가리키는 CSV 경로 | 문자열 비교를 통과할 수 있다는 지적만 있고 실행으로 확인하지 않음. 다음 버전 후보 |
| 원형과 플러그인의 소요 시간 차이 | 표본 1회, 측정 방식이 다름 |
| 플러그인 2차 실행의 반복 횟수 | 기록하지 않음 |
| 1차 시도의 `pwsh exited with code 1` | 원인 미확인 |
| 세션 중 간헐적으로 보인 `hook exited with code 1` | 디버그 로그로 추적했으나 재현되지 않음. 프로젝트 훅 2개는 종료 상태 0 |

### 7.2 남긴 것

- 루프 안의 에이전트가 쓴 것은 구현과 단위 테스트다. 명세, 케이스, 인수 테스트, 지시문, 루프 스크립트는 루프 밖에서 정하고 에이전트가 고치지 못하게 했다.
- 루프를 돌리기 전에 인수 테스트가 예상한 개수만큼 실패하는 것을 확인하면 멈춤이 줄었다. v1.0에서 4회, 그 뒤로 0회였다.
- 에이전트가 멈춘 원인은 모두 명세 공백이나 환경이었다. 고칠 곳은 구현이 아니라 하네스였다.
- 인수 테스트 통과는 케이스가 덮는 범위까지만 보장한다. 표준 라이브러리의 기본 동작처럼 명세에 적지 않은 동작은 케이스에도 빠지기 쉽다.
- 대화형 세션으로 무인 실행을 하려면 권한 모드를 먼저 정해야 한다. 권한 창 하나가 전체를 멈춘다.
- 이번 실험에서는 플러그인 쪽에서만 기능 목록 밖의 작업이 나왔다. 그 작업이 결함을 찾았으므로 손해는 아니었지만, 범위를 지키게 하려면 바깥 스크립트가 반복을 끊는 쪽이 통제하기 쉽다.

## 참고

- [Anthropic — Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Geoffrey Huntley — Ralph Wiggum as a "software engineer"](https://ghuntley.com/ralph/)
- [Claude Code — Hooks reference](https://code.claude.com/docs/en/hooks)
- [Claude Code — Choose a permission mode](https://code.claude.com/docs/en/permission-modes)
- [Claude Code — Configure permissions](https://code.claude.com/docs/en/permissions)
- [Claude Code — Environment variables](https://code.claude.com/docs/en/env-vars)
- [ralph-loop 플러그인](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop)
