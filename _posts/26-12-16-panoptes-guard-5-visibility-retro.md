---
layout: single
title: "[웹 탐지] panoptes-guard 5 — 자동 대응도 감시 대상이다: 가시성과 v1 회고"
excerpt: "상한 보류(defer rate_cap)는 공격이 계속되는데 차단되지 않은 상태다. 지금까지 이 사실은 guard 기록 파일에만 남아 운영자가 알 수 없었다. guard 기록을 Wazuh로 수집해 룰 100400번대로 분류하고, 상한 보류와 실행 오류를 level 12로 올렸다. Wazuh 정적 필드와 이름이 겹치는 action 키는 조건에서 쓰지 않았다. logtest 11줄과 E2E 알림 6종이 기대와 일치했다. 마지막으로 v1에서 검증된 것과 검증되지 않은 것을 나눠 적는다."
date: 2026-12-16
categories: ["Security", "웹 탐지"]
permalink: "/infra/security/panoptes-guard-5-visibility-retro/"
tags: [Wazuh, OpenSearch-Dashboards, 자동대응, 가시성, logtest, Playbook, 회고, 실측]
---

[4편](/infra/security/panoptes-guard-4-account-suspension/)까지 guard는 IP를 차단하고 계정을 정지했다. 그런데 guard가 **차단하지 않은** 경우는 보이지 않았다. 이번 글은 guard의 판단과 오류를 Wazuh로 올린 2g 단계와, v1 전체를 돌아본 정리다.

> 요약
> - 상한 보류는 "탐지된 공격 출발지가 차단되지 않음"이라는 뜻이다. 지금까지는 guard 기록 파일에만 남았다.
> - guard 기록(`ar.jsonl`)을 Wazuh agent가 수집하고, 룰 100400~100409로 분류했다. 상한 보류(100403)와 실행 오류(100405·100406)는 level 12다.
> - 기록의 `action` 키는 Wazuh 정적 필드 이름과 같아 디코더 동작을 문서로 확정하지 못했다. 룰 조건에서 `action`을 쓰지 않고 다른 키로만 분류했다.
> - logtest 11줄과 E2E 알림 6종(100401 ×5, 100409, 100403 ×2, 100407, 100406, 100408 ×4)이 기대와 일치했다. guard 알림이 다시 AR을 실행하는 되먹임은 0건이었다.
> - v1의 한계: 증명된 것은 Lean 모델이고, 일부 알림(100402, 100404, 100405)은 실제 E2E 없이 logtest로만 확인했다.

## 1. 보이지 않던 상태

자동 대응 기록에는 결과가 여러 가지 있다.

| 결과 | 의미 | 2g 전 운영자가 아는 방법 |
|---|---|---|
| block | 차단됨 | 요청이 403이 됨 |
| skip allowlisted | 허용목록이라 차단 안 함 | 없음 |
| **defer rate_cap** | **탐지됐지만 상한 때문에 차단 안 함** | **없음** |
| defer clock_skew | 시계 차이로 판단 안 함 | 없음 |
| error | guard 실행 실패 (AR·sweep·해제) | 없음 |

상한 보류는 설계대로 동작한 결과지만, 운영 관점에서는 "공격이 진행 중인데 막지 않은 상태"다. 사람이 알아야 다음 조치(창이 지나기를 기다리거나 상한을 조정하거나 상위에서 막거나)를 할 수 있다. sweep 오류도 마찬가지다. reload가 실패하면 상태가 저장되지 않아 차단이 풀리지 않는 상태가 계속되는데, 그때까지는 launchd 로그(`sweep.log`)에만 남았다.

## 2. 기록 형식 바꾸기

guard 쪽 변경은 두 가지였고, 판단 코어·Lean·DRT에는 영향이 없다.

- 모든 기록 줄에 `"logger":"panoptes.guard"`를 넣었다. 앱 로그의 `logger: panoptes.app`과 같은 방식이고, 룰이 guard 기록을 고르는 기준이 된다.
- `guard sweep`이 만료 해제나 오류가 **있을 때만** 같은 파일에 기록하게 했다(`command: "sweep"`). 아무 일 없는 60초 주기 실행까지 남기면 알림 소음만 늘어난다.

상한 보류 기록은 대략 이런 모양이다(형식 설명용으로 줄인 예시이고, 값은 실제 기록이 아니다).

```json
{"logger":"panoptes.guard","command":"add","rule":"wazuh-100302","action":"defer","ip":"10.77.0.136","reason":"rate_cap","skew_secs":1}
```

## 3. 수집과 룰

agent 그룹 설정에 localfile을 하나 추가했다. 경로는 사용자 홈이 들어가지 않게 `/opt/panoptes/...`로 고정했고, `label`로 출처를 붙였다.

```xml
<localfile>
  <log_format>json</log_format>
  <location>/opt/panoptes/guard/log/ar.jsonl</location>
  <label key="panoptes_source">guard</label>
</localfile>
```

### `action` 키를 쓰지 않은 이유

guard 기록에서 결과를 가장 잘 나타내는 키는 `action`이다. 그런데 Wazuh는 `user`, `srcip`, `action`, `id`, `url`, `data`, `status` 등 14개를 정적 필드로 두고, 룰 문법에도 decoded `action` 값과 비교하는 `action` 옵션이 따로 있다. P3에서 정적 필드인 `user`가 `dstuser`로 매핑돼 `same_field`를 쓸 수 없었던 일이 있었다. json 디코더가 `action` 키를 어떻게 다루는지는 문서로 확정하지 못했다.

그래서 룰 조건에는 `action`을 쓰지 않고, 정적 필드 이름이 아닌 `command`·`reason`·`error`·`until`·`ip`·`account`로만 분류했다.

| ID | level | 조건 | 의미 |
|---|---|---|---|
| 100400 | 0 | `logger = panoptes.guard` | 기준 |
| 100401 | 5 | `command add` + `ip` + `until` | IP 자동 차단 |
| 100402 | 5 | `command add` + `account` + `until` | 계정 자동 정지 |
| **100403** | **12** | `reason rate_cap` | **상한 보류: 차단되지 않음** |
| 100404 | 10 | `reason clock_skew` | 시계 차이로 판단 보류 |
| **100405** | **12** | `error` 있음 | guard 실행 오류 |
| **100406** | **12** | 100405 + `invalid_account`로 시작 | 계정 이름 검증 실패 (주입 시도 가능성) |
| 100407 | 5 | `command unblock` + `reason manual` | 수동 해제 (감사 기록) |
| 100408 | 3 | `command sweep` + `reason expired` | 만료 해제 |
| 100409 | 5 | `reason allowlisted` | 허용목록이라 차단 안 함 |

```xml
<rule id="100403" level="12">
  <if_sid>100400</if_sid>
  <field name="reason">^rate_cap$</field>
  <description>panoptes-guard: response deferred by rate cap, NOT blocked: $(ip)$(account) ($(rule))</description>
</rule>
```

`already_blocked`, `not_blocked`, `delete_not_used`는 100400(level 0)에 머물러 알림이 되지 않는다. level 12 룰은 기존 대시보드의 "고위험 알림(level ≥ 10)" 검색에 자동으로 포함된다. MITRE 매핑은 넣지 않았다. 공격 탐지 룰이 아니라 대응 상태 룰이기 때문이다.

### 되먹임을 막는 조건

guard 기록을 다시 Wazuh로 넣으면 루프가 생길 수 있다. guard 기록 알림이 AR을 실행하고, 그 실행이 또 기록되는 식이다. 두 가지로 막았다.

- 1004xx 룰은 AR `rules_id`에 넣지 않는다.
- guard 기록의 키(`ip`, `account`, `rule`)는 `srcip`·`user`가 아니다. 그래서 기존 상관 룰(`same_srcip`, `same_user`)에 섞이지 않는다.

## 4. 검증

### 4.1 logtest

각 룰의 양성 입력 9줄, `already_blocked` 음성 1줄, sweep 오류 1줄을 매니저의 `wazuh-logtest`에 넣었다.

```
기대: 100401, 100402, 100403, 100404, 100405, 100406, 100407, 100408, 100409, 100400, 100405
결과: 100401, 100402, 100403, 100404, 100405, 100406, 100407, 100408, 100409, 100400, 100405
```

`action` 없이 9개 룰이 모두 구분됐다.

### 4.2 E2E (TTL 120초로 낮춰 실측)

| 동작 | 기대 | 결과 |
|---|---|---|
| 1편 재생(`--same-user`) 66건 | 100401 ×5, 100409 ×1, 100403 ×2 | 100401 ×5 (.110, .131~.134), 100409 ×1 (.120), **100403 ×2 (.135, .136)** |
| `guard unblock --ip 10.77.0.110` | 100407 | 100407 ×1 |
| 계정 대상 AR에 dstuser `bob alice` 입력 | 100406 | 100406 ×1 |
| TTL 120초 후 launchd sweep | 100408 | 100408 ×4 (.131~.134) |

E2E가 끝난 뒤 `grep -c 'wazuh-1004' ar.jsonl`은 0이었다. guard 기록 알림으로 AR이 실행된 적이 없다는 뜻이다. 측정 후 운영 정책(TTL 600초)으로 되돌렸다.

처음 결과 조회는 비어 있었다. 집계 스크립트(`alert_summary.py`)가 1002xx·1003xx 룰만 고르고 있었다. 1004xx를 포함하고 guard 기록의 ip·account를 함께 보이게 고쳤다.

### 4.3 대시보드

P4에서 만든 방식(저장 객체 NDJSON을 스크립트로 생성 → 가져오기)에 패널 3개를 더했다. 기존 객체 7개는 바이트 단위로 같았고 배치만 바뀌었다.

| 패널 | 표시 결과 |
|---|---|
| guard: 대응 결과 추이 (1004xx별 시간축 누적 막대) | 14건 |
| guard: 보류·오류 / 자동 차단·정지 (숫자 타일) | 상한 보류 2 / guard 오류 1 / 자동 차단·정지 5 |
| guard: 최근 대응 기록 (저장 검색) | 14건, data.ip·data.account·data.rule 열 |

설명문 변수는 없는 필드를 빈 값으로 표시해서 `NOT blocked: 10.77.0.136 (wazuh-100302)`처럼 IP나 계정 중 있는 쪽만 보였다. 의도한 표시다.

Playbook에는 "자동 대응 상태" 절을 추가했다. 100403을 받으면 공격이 계속되는지 확인하고, 창(60초)이 지나면 다음 알림에서 자동으로 차단된다는 것과, 출발지가 많으면 상한 상향이나 상위 단계 차단을 검토하라는 절차다.

## 5. v1 회고

### 5.1 단계별로 한 것

| 단계 | 내용 | 확인 방법 |
|---|---|---|
| 1 | 판단 코어, 성질 P1~P4, 오프라인 재생 | proptest, 변형 4종, 실측 로그 재생 |
| 2a~2d | 차단 목록·만료, AR 입력, Mac 연동, 대상 룰 4개 | 단위·통합 테스트, PC·Mac 실측 |
| 3 | Lean 모델, D0·E1~E4·P1~P4 증명, DRT | `lake build`, `#print axioms`, DRT 10만 건, 변형 3종 |
| 2e | 수동 해제, R0~R5 | 증명 8개, DRT, 변형 m4, Mac 실측 |
| 2f | 계정 정지, 키 일반화, 100309 | DRT 두 모드, Mac 실측 |
| 2g | 가시성, 1004xx, 대시보드 | logtest, E2E, 대시보드 |
| 2h | 가입 계정 이름 제한 | Mac 실측 |

intent에 후보로 올렸던 "WAF·앱 이벤트를 request_id로 묶은 판단"은 하지 않았다. 100330이 이미 `srcip`로 WAF와 앱을 묶고 있고, WAF가 차단한 요청은 앱에 닿지 않아 request_id로 묶이는 경우가 탐지 전용 룰(100220)뿐이었다. 효용이 낮아 보류했다.

### 5.2 검증된 것과 검증되지 않은 것

"검증을 다 했다"고 말하기 전에 구분해 둔다.

| 항목 | 상태 |
|---|---|
| 판단 코어의 성질 | Lean **모델**에 대해 증명. Rust 코드와의 일치는 DRT(표본 검사) |
| P4 상한 | Lean에서는 한 번의 판단에 대한 불변식으로만 증명. 여러 판단에 걸친 형태는 Rust proptest로만 확인 |
| 계정 키 | Lean 모델 변경 없이 DRT 계정 모드와 순서 보존 proptest로 대응 확인 |
| 100302 vs 100311, 100305 vs 100309 경합 | 실측 사실만 있음. 평가 순서 규칙은 문서로 확인하지 못함 |
| 100402 (계정 자동 정지 알림) | logtest로만 확인. 2f 실측은 2g 이전이라 실제 알림으로는 보지 못함 |
| 100404 (시계 차이), 100405 (실제 sweep 실패) | 단위 테스트와 logtest로만 확인 |
| `uninstall.sh` | 실행하지 않음 |
| 부하·장애 상황 | 시험하지 않음 (동시 다수 알림, 상태 파일 손상 등) |
| 반영 시점 | nginx reload(0.5초 이내), 정지 목록 파일 공유 캐시(해제 직후 1건)는 관측만 하고 정밀 측정은 하지 않음 |

100402와 100405의 실제 E2E는 다음 실측 때 하기로 남겨 두었다.

### 5.3 남긴 것

- 계획보다 실측에서 배운 것이 많았다. 시계 역행, XFF 조작, 룰 경합, 발화 이벤트의 필드, reload 지연, 파일 공유 캐시는 모두 설계 단계에서 예측하지 못했다.
- 예측이 틀린 곳은 지우지 않고 기록했다. 대부분 앞 단계의 상태나 처리 지연을 빼고 계산한 탓이었다.
- 형식 검증은 판단의 정확성을 보장하지만, 입력(출발지 IP)과 집행 시점(reload)은 보장하지 않는다. 자동 대응의 사고는 오히려 그쪽에서 났다.
- 자동 대응은 그 자체로 감시 대상이다. 차단한 것보다 차단하지 않은 것(상한 보류)과 실패한 것(오류)을 먼저 보이게 해야 한다.

## 참고

- [Wazuh — localfile (label)](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/localfile.html)
- [Wazuh — Rules syntax](https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html)
- [Wazuh — wazuh-logtest](https://documentation.wazuh.com/current/user-manual/reference/tools/wazuh-logtest.html)
