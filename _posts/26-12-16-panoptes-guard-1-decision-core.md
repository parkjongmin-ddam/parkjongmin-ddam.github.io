---
layout: single
title: "[웹 탐지] panoptes-guard 1 — 탐지 다음은 차단: 판단 엔진을 따로 만든 이유"
excerpt: "panoptes-detect가 공격을 잡아도 대응은 사람이 했다. Wazuh Active Response가 이미 허용목록·만료·반복 공격자 가중을 제공하므로 같은 것을 다시 만들지 않고, Wazuh에 없는 판단(시간 창당 차단 수 상한, 판단 기록)만 Rust로 만들었다. 판단은 파일·네트워크·시계에 손대지 않는 순수 함수 decide 하나로 두고, 지켜야 할 성질 P1~P4를 proptest로 고정했다. 실측 로그를 재생하니 앱 시계가 2초 거꾸로 가는 것과 X-Forwarded-For 조작으로 남의 IP를 차단시킬 수 있다는 것이 드러났다."
date: 2026-12-16
categories: ["Security", "웹 탐지"]
permalink: "/infra/security/panoptes-guard-1-decision-core/"
tags: [Rust, proptest, Wazuh, Active-Response, 자동대응, 순수함수, 성질테스트, X-Forwarded-For, 실측]
---

[panoptes-detect](/infra/security/panoptes-p4-p5-report-automation/)는 P5까지 "잡고, 보고, 판단 절차를 쓰는" 데서 끝났다. 크리덴셜 스터핑 상관 룰(100302)이 울려도 차단은 사람이 했다. 이번 연재는 그다음, **알림을 받아 차단할지 정하고 실제로 막는** 도구 panoptes-guard를 다룬다. 작업은 2026-12-14에 했다.

연재 구성

1. 판단 엔진을 따로 만든 이유 (이 글)
2. [자동 차단 루프 — Wazuh AR에서 WAF 차단 목록까지](/infra/security/panoptes-guard-2-auto-block-loop/)
3. [Lean으로 증명하고 DRT로 맞춰 보기](/infra/security/panoptes-guard-3-lean-drt/)
4. [IP에서 계정으로 — 계정 정지와 이중 방어](/infra/security/panoptes-guard-4-account-suspension/)
5. [자동 대응도 감시 대상이다 — 가시성과 v1 회고](/infra/security/panoptes-guard-5-visibility-retro/)

> 요약
> - Wazuh Active Response(AR)에 이미 있는 허용목록·만료·반복 공격자 가중은 다시 만들지 않았다. 범위는 Wazuh에 없는 판단: 시간 창당 차단 수 상한과 판단 기록이다.
> - 판단은 I/O 없는 순수 함수 `decide` 하나다. 같은 입력이면 같은 출력이 나오므로 테스트와 (3편의) 증명 대상이 된다.
> - 성질 P1~P4(허용목록, 만료, 멱등, 상한)를 proptest로 고정하고, 일부러 버그 4개를 넣어 테스트가 모두 잡는지 확인했다.
> - 실측 로그 재생에서 두 가지가 드러났다. 앱 로그 시각이 약 2초 거꾸로 가면서 이후 판단이 전부 멈췄고, 클라이언트가 넣은 `X-Forwarded-For`가 그대로 출발지 IP로 기록되고 있었다.

판단 엔진 저장소는 공개하지 않았다. 글에는 필요한 코드만 일부 인용한다.

## 1. 왜 따로 만드나

처음 생각은 "탐지 결과를 받아 IP를 막는 Rust 도구"였다. 만들기 전에 Wazuh AR 문서를 다시 읽었다.

| Wazuh AR이 이미 하는 것 | 내용 |
|---|---|
| 허용목록 | `white_list` |
| 차단 만료 | `timeout` |
| 반복 공격자 가중 | `repeated_offenders` |

탐지와 IP 차단 자체를 다시 만드는 것은 중복이다. 그래서 범위를 **Wazuh에 없는 판단**으로 좁혔다.

- 시간 창당 차단 수 상한: 대량 차단으로 서비스 전체가 막히는 사고를 막는다
- 차단 전 판단 기록(dry-run 포함)

상한이 왜 필요한지는 당일 실측에서 바로 나왔다. PC의 Docker Desktop 환경에서 WAF·앱 로그의 `client_ip`가 모두 게이트웨이 주소(172.22.0.1)로 찍혔다. 이 상태에서 IP 기준으로 차단하면 사용자 전체를 차단하는 것과 같다. 출발지 판정이 한 번 어긋나면 자동 차단은 곧바로 장애가 된다. 상한은 그런 사고의 크기를 제한하는 장치다.

## 2. 판단을 순수 함수 하나로

구조는 둘로 나눴다.

| crate | 역할 | 제약 |
|---|---|---|
| `guard-core` | 판단 (`decide`) | 파일·네트워크·시계 접근 없음, `#![forbid(unsafe_code)]`, 외부 의존성 없음 |
| `guard-cli` | 로그 파싱, 재현 탐지, 입출력 | 판단은 core에 맡김 |

`decide`는 현재 상태, 탐지 1건, 정책, 현재 시각을 받아 다음 상태와 Action 목록을 돌려준다. 시각도 인자로 받는다. 함수 안에서 시계를 읽지 않으므로 같은 입력이면 항상 같은 출력이다.

판단 순서는 이렇다.

| 순서 | 조건 | 결과 |
|---|---|---|
| 0 | `now`가 이전 판단 시각보다 이르다 | `Defer(ClockRegression)`, 상태 변경 없음 |
| 1 | 만료된 차단이 있다 | `Unblock` |
| 2 | 대상이 허용목록에 있다 | `Skip(Allowlisted)` |
| 3 | 이미 차단 중이다 | `Skip(AlreadyBlocked)` |
| 4 | 최근 시간 창 안 차단 수가 상한 이상이다 | `Defer(RateCap)` |
| 5 | 그 외 | `Block(until = now + ttl)`. u64를 넘으면 `Defer(TimeOverflow)` |

코드는 판단 순서를 그대로 옮긴 형태다. 4·5번 부분만 인용한다.

```rust
    // 4. 시간 창당 차단 수 상한
    if next.recent_blocks.len() >= policy.max_blocks_per_window {
        actions.push(Action::Defer {
            key: key.clone(),
            reason: DeferReason::RateCap,
        });
        return (next, actions);
    }

    // 5. 차단
    match now.checked_add(policy.ttl_secs) {
        Some(until) => {
            next.blocked.insert(key.clone(), until);
            next.recent_blocks.push(now);
            actions.push(Action::Block { key: key.clone(), until });
        }
        None => actions.push(Action::Defer {
            key: key.clone(),
            reason: DeferReason::TimeOverflow,
        }),
    }
```

(4편에서 키 타입을 IP와 계정 양쪽으로 일반화하면서 필드 이름이 `ip`에서 `key`로 바뀌었다. 인용은 현재 코드다.)

처음 설계에서 바뀐 것이 세 가지 있다.

- **0번(시계 역행) 추가**: 시각이 거꾸로 들어오면 "창 안 차단 수"를 셀 수 없어 상한 성질을 지킬 수 없다. 그래서 판단하지 않는다.
- **TimeOverflow 추가**: `now + ttl`이 넘치면 만료 성질을 지킬 수 없다.
- **탐지에서 시각 제거**: 처음에는 탐지(`Finding`)에도 `ts`가 있었다. 시각이 두 군데에 있으면 값이 갈릴 수 있어서 `now` 하나로만 받게 했다.

## 3. 성질을 먼저 정하고 테스트로 고정

단위 테스트는 "이 입력에 이 출력"을 확인한다. 자동 차단에서 더 중요한 것은 "어떤 입력이 와도 깨지면 안 되는 것"이다. 네 가지를 정했다.

| ID | 성질 |
|---|---|
| P1 허용목록 | 허용목록 대상에 대해 `Block`이 나오지 않는다 |
| P2 만료 | 모든 `Block`의 `until`은 `now`보다 크고 `now + ttl` 이하다 |
| P3 멱등 | 같은 탐지를 같은 `now`로 두 번 넣으면 두 번째 상태는 첫 번째와 같고 `Block`이 다시 나오지 않는다 |
| P4 상한 | 어떤 시간 창에서도 `Block` 수가 상한을 넘지 않는다 |

proptest로 무작위 상태·탐지·정책·시각을 만들어 확인한다. P1은 이렇게 생겼다.

```rust
proptest! {
    /// P1 허용목록: 허용목록 IP에 대해 Block이 나오지 않는다.
    #[test]
    fn p1_allowlist_never_blocked((state, finding, policy, now) in input_strategy()) {
        let (_, actions) = decide(&state, &finding, &policy, now);
        for (ip, _) in blocks(&actions) {
            prop_assert!(!policy.allowlist().contains(&ip));
        }
    }
```

테스트가 통과했다는 것만으로는 테스트가 제 역할을 하는지 알 수 없다. 그래서 일부러 버그를 넣어 봤다.

| 넣은 버그 | 결과 |
|---|---|
| 허용목록 검사 제거 | 성질 테스트 실패 |
| 상한 비교 `>=` → `>` | 실패 |
| `until`을 1초 늘림 | 실패 |
| 차단 기록을 저장하지 않음 | 실패 |

4개 모두 성질 테스트가 잡았다. 이 시점 guard-core 테스트는 단위 9건, 성질 5건(P1~P4 + 상한 0)이고 `PROPTEST_CASES=2000`에서도 통과했다. `cargo clippy --all-targets -- -D warnings` 경고는 0건이었다.

## 4. 오프라인 재생 CLI

1단계는 실제로 막지 않는다. 앱 보안 로그를 읽어 판단만 하고 결과를 JSON 줄로 남긴다(dry-run).

```
guard replay --log <app.log> --policy <policy.toml> --out <actions.jsonl>
```

입력은 ModSecurity 감사 로그가 아니라 앱 보안 로그(`app.log`)로 정했다. 감사 로그의 `time_stamp`에는 시간대 정보가 없고, 앱 로그는 `ts`가 ISO 8601 UTC이고 `event`·`request_id`가 있다.

Wazuh 100302(같은 IP의 로그인 실패 8회/120초)를 CLI 안에서 재현해 탐지를 만든다. 이 재현은 테스트 입력 생성용일 뿐이고, 2단계에서 Wazuh 알림 입력으로 바뀐다.

정책은 시험용 값으로 시작했다. 허용목록에는 재생 시나리오 B에 쓸 IP(203.0.113.20)를 함께 넣었다.

```toml
allowlist = ["127.0.0.1", "203.0.113.20"]
ttl_secs = 600
window_secs = 60
max_blocks_per_window = 5
```

## 5. 실측 재생에서 드러난 두 가지

PC의 panoptes-detect 스택에 로그인 실패 요청을 보내고, 그 로그를 재생했다. 시나리오는 셋이다: IP 1개 반복 실패(차단 대상), 허용목록 IP 반복 실패(Skip), IP 여러 개 반복 실패(상한 Defer).

첫 결과는 기대와 달랐다.

```
block 2 (203.0.113.10, 198.51.100.1)
skip 1  (203.0.113.20)
defer 5 (198.51.100.2~6, 사유 clock_regression)
```

### 5.1 앱 시계 역행

요청은 순서대로 보냈는데(25번 → 26번) 로그 `ts`가 `00:26:38.573` → `00:26:36.595`로 약 2초 뒤로 갔다. 그 뒤 판단은 모두 판단 순서 0번(ClockRegression)으로 보류됐다. 설계대로 동작했지만, 2초 역행에 그 시간만큼 판단이 멈추는 것은 실용적이지 않다.

판단 코어를 느슨하게 바꾸지는 않았다. 대신 **입력 단계에서 보정**했다. 지금까지 본 가장 늦은 시각보다 허용 범위(`clock_tolerance_secs`) 이내로 이르면 그 시각으로 끌어올리고, 범위를 넘으면 손대지 않고 코어가 보류하게 둔다. 보정에도 성질 C1~C4(보정량 상한, 늦추는 방향만, 범위 밖은 그대로, 범위 이내 역행만 있으면 출력이 줄지 않음)를 두고 같은 방식으로 버그 3개를 넣어 확인했다.

허용 범위를 5초로 두니 같은 로그에서 block 5, skip 1, defer 2(rate_cap)가 나왔다. 상한(60초에 5건)이 의도대로 동작한 결과다. 허용 범위 0초로 돌리면 처음 결과(block 2, skip 1, defer 5)가 그대로 재현된다. 역행 원인은 확인하지 않았다.

### 5.2 X-Forwarded-For 조작

더 큰 문제는 두 번째였다. 재생 스크립트는 문서 예시 대역 IP(203.0.113.x, 198.51.100.x)를 `X-Forwarded-For`에 넣어 출발지를 흉내 냈다. 그 값이 앱 로그 `client_ip`에 **그대로** 기록됐다.

자동 차단이 붙으면 이건 공격 수단이 된다. 공격자가 헤더에 아무 IP나 넣고 로그인 실패를 만들면, 그 IP가 100302의 대상이 되고 guard가 차단한다. 허용목록 밖의 정상 사용자를 골라 막을 수 있다는 뜻이다.

panoptes-detect 쪽을 고쳤다. 앱이 XFF의 맨 오른쪽 값(신뢰하는 프록시가 덧붙인 값)을 쓰게 했고, 랩 트래픽은 edge 네트워크를 고정 대역 10.77.0.0/24로 바꾼 뒤 출발지 IP마다 고정 IP 송신 컨테이너를 띄워 보내게 했다. WAF가 보는 접속 주소가 컨테이너 IP 그대로라 실제 출발지로 기록된다. 호스트에서 직접 보낸 요청은 게이트웨이 10.77.0.1로 남으므로 허용목록에 넣었다.

바꾼 뒤 다시 재생했다(66건, 약 5초).

```
lines 66, failures 66, clock_adjusted 0, findings 8
block 5  (10.77.0.110, .131~.134)
skip 1   (10.77.0.120 allowlisted)
defer 2  (10.77.0.135, .136 rate_cap)
```

`client_ip`가 송신 컨테이너 IP 8개로 기록됐고, 요청마다 넣은 조작 XFF(203.0.113.66)는 무시됐다. 시계 보정도 0건이었다. 기대와 일치했다.

## 6. 정리

- 이미 있는 기능은 다시 만들지 않는다. 범위를 "Wazuh에 없는 판단"으로 좁히니 만들 것이 상한과 기록으로 줄었다.
- 판단을 순수 함수로 두면 같은 입력에 같은 출력이 보장되고, 테스트·재생·증명이 모두 이 함수 하나를 대상으로 삼을 수 있다.
- 성질 테스트는 일부러 넣은 버그를 잡는지까지 확인해야 믿을 수 있다.
- 자동 차단의 위험은 판단 로직보다 **입력**에 있었다. 출발지 IP가 조작 가능하면 상한도 허용목록도 공격자의 의도대로 동작한다.

다음 글에서는 이 판단을 실제 WAF 차단 목록에 반영하고, Wazuh AR에 연결한다.

## 참고

- [Wazuh — Active Response](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/index.html)
- [proptest](https://github.com/proptest-rs/proptest)
- [panoptes-detect (GitHub)](https://github.com/parkjongmin-ddam/panoptes-detect)
