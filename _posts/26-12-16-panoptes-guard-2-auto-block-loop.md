---
layout: single
title: "[웹 탐지] panoptes-guard 2 — 자동 차단 루프: Wazuh AR에서 WAF 차단 목록까지"
excerpt: "판단 결과를 nginx deny 목록에 반영하고, Wazuh Active Response가 알림마다 guard를 실행하게 연결했다. 만료는 Wazuh timeout 대신 guard가 맡고(상태 없는 AR), 차단 목록 교체와 reload가 성공한 뒤에만 상태를 저장한다. Mac mini 실측에서 100302가 아니라 100311이 먼저 울려 AR이 실행되지 않은 일, WAF 이벤트로 발화한 100330 알림에는 client_ip가 없어 차단이 빠질 뻔한 일을 거쳐 대상 룰 4개(100302·100311·100312·100330)로 루프를 닫았다."
date: 2026-12-16
categories: ["Security", "웹 탐지"]
permalink: "/infra/security/panoptes-guard-2-auto-block-loop/"
tags: [Rust, Wazuh, Active-Response, nginx, ModSecurity, launchd, 자동차단, 상관분석, 실측]
---

[1편](/infra/security/panoptes-guard-1-decision-core/)의 `decide`는 판단만 했다. 이번 글은 그 판단을 실제 차단으로 이어 붙인 과정이다. 단계는 넷으로 나눴다.

| 단계 | 내용 | 환경 |
|---|---|---|
| 2a | 상태 저장, WAF 차단 목록 반영, 만료 정리 | Windows PC |
| 2b | Wazuh AR 입력(STDIN JSON) 처리 | Windows PC |
| 2c | Wazuh 실제 연동, 주기 만료 정리 | Mac mini (Wazuh 4.14.9) |
| 2d | AR 대상 룰 확대, IP 필드 `srcip` 우선 | Mac mini |

> 요약
> - 만료는 Wazuh `timeout`이 아니라 guard가 맡는다. AR은 `add`만 받는 상태 없는 방식이고, 만료 정리는 launchd가 60초마다 `guard sweep`으로 한다.
> - 실행 순서는 잠금 → 판단 → 차단 목록 교체 → reload → **reload 성공 후 상태 저장**이다. reload가 실패하면 상태를 저장하지 않아 다음 호출이 같은 판단을 다시 시도한다.
> - 알림 시각과 시스템 시각이 300초 넘게 차이 나면 판단하지 않는다. 시계가 미래로 튀면 상태가 미래에 고정돼 이후 판단이 전부 멈추기 때문이다.
> - Mac 실측 1차에서 AR이 한 번도 실행되지 않았다. 100311이 100301 알림을 먼저 가져가 100302가 성립하지 않았다.
> - 100330(WAF·앱 교차 상관)은 어느 쪽 이벤트로 발화할지 통제할 수 없었다. WAF 이벤트로 발화하면 `client_ip`가 없어 차단이 빠진다. Vector 공통 필드 `srcip`를 먼저 읽게 바꿨다.

## 1. 2a — 차단 목록과 만료

### 1.1 WAF 쪽 구성

WAF(nginx)의 `http` 블록은 `conf.d/*.conf`를 include하고, conf.d 파일은 기동 시 `/etc/nginx/templates/*.template`에서 만들어진다(`nginx -T`와 이미지 문서로 확인). 그래서 panoptes-detect에 템플릿 하나를 추가했다.

```nginx
# waf/templates/guard.conf.template → conf.d/guard.conf
include /etc/nginx/guard/*.conf;
```

`guard/` 디렉터리를 컨테이너 `/etc/nginx/guard`에 읽기 전용으로 마운트하고, guard가 그 안에 `blocklist.conf`를 쓴다. 파일이 아니라 디렉터리를 마운트한 이유가 있다. guard는 임시 파일을 쓰고 이름을 바꿔 교체하는데, 단일 파일 마운트는 이 교체가 컨테이너에 반영되지 않을 수 있다.

```nginx
# blocklist.conf (생성물, git 제외)
deny 10.77.0.110;
```

`http` 범위의 `deny`가 자체 접근 규칙이 없는 `location /`에도 적용되는지는 문서만으로 확신하지 못해 실측으로 확인했다. 차단 후 .110은 403, .111은 401(로그인 실패, 즉 앱까지 도달)이었다.

### 1.2 만료는 guard가 맡는다

만료를 Wazuh AR `timeout`에 맡기는 방법(상태형 AR)과 guard가 맡는 방법(A안) 중 A안을 골랐다. 차단 목록과 상태가 guard 한 곳에 있어야 상한 계산과 수동 해제(3편)가 일관된다. 판단 코어에 `expire`를 추가하고, 성질 E1~E4(만료분 전부 제거, 유효분 유지, 멱등, 시계 역행 시 무변화)를 같은 방식으로 고정했다.

### 1.3 실행 순서

```
1. <state_path>.lock 배타 잠금
2. 상태 읽기
3. 현재 시각으로 decide 또는 expire
4. 차단 집합이 바뀌었으면: 차단 목록 생성 → 임시 파일 → 이름 바꾸기 → reload
5. reload 성공(종료 코드 0) 후에만 상태 저장
6. Action을 JSONL로 출력, 잠금 해제
```

5번이 핵심이다. 상태를 먼저 저장하고 reload가 실패하면, guard는 "차단했다"고 기억하는데 WAF는 막지 않는 상태가 된다. 그 IP는 이미 차단 중이라 다음 알림에서도 Skip(AlreadyBlocked)되므로 계속 통과한다. 순서를 반대로 두면 reload가 실패해도 다음 호출이 같은 판단을 다시 한다. 상태 저장을 reload 앞으로 옮기는 버그를 일부러 넣어 테스트가 실패하는 것도 확인했다.

### 1.4 PC 실측 (ttl 30초)

| 확인 | 결과 |
|---|---|
| `decide --ip 10.77.0.110` | block, `deny 10.77.0.110;` → .110 403, .111 401 |
| 즉시 `sweep` | 출력 없음 |
| 31초 후 `sweep` | unblock(expired) → .110 401 |
| `decide --ip 10.77.0.120` | skip(allowlisted) |
| .131~.136 연속 decide | .131~.134 block, .135·.136 defer(rate_cap) |

마지막 줄에서 spec의 기대값이 틀렸다. "6개 중 5개 block"을 기대했는데 4개만 차단됐다. 34초 전 .110 차단이 60초 창 안에 남아 있어 창 안 차단 수가 1 + 4 = 5였다. guard는 P4대로 동작했고, 틀린 것은 앞 단계 차단을 빼고 계산한 기대값이었다.

## 2. 2b — Wazuh AR 입력

Wazuh 4.14 문서 기준으로 AR 실행 파일은 전체 알림이 담긴 JSON을 STDIN 한 줄로 받는다.

| 항목 | 내용 |
|---|---|
| 메시지 | `version`, `origin`, `command`(add/delete), `parameters`{`extra_args`, `alert`, `program`} |
| 상태 없는 AR | STDIN 읽기 → JSON 파싱 → `command`가 add인지 확인 → 필요한 값 추출. `check_keys` 교환 없음 |
| 상태형 AR | `check_keys`를 STDOUT으로 보내고 응답을 기다림 (A안에서는 쓰지 않음) |

그래서 `guard ar`는 **STDOUT에 아무것도 쓰지 않는다**. 결과는 별도 파일(`ar.jsonl`)에 덧붙인다. 상태형 AR에서 STDOUT은 제어 채널이기 때문이다.

알림 `timestamp`는 `2021-02-01T20:58:44.830+0000`처럼 오프셋에 콜론이 없어 RFC 3339가 아니다. 전용 형식으로 파싱하고, 문서 예시 값이 1612213124초가 되는지 단위 테스트로 고정했다.

### 시계 차이 검사

```toml
[enforce]
ar_log_path = "target/guard-ar.jsonl"
max_clock_skew_secs = 300
```

`|now − 알림 시각| > 300`이면 판단하지 않고 `defer(clock_skew)`를 남긴다. 1편의 판단 순서 0(시계 역행)과 짝을 이루는 장치다. 시스템 시계가 크게 앞으로 튀면 상태의 `last_now`가 미래로 고정되고, 시계가 돌아온 뒤에는 모든 판단이 역행으로 멈춘다. 300초는 100302의 timeframe(120초)보다 넉넉하게 잡은 초기값이다.

PC 실측에서 알림 시각을 10분 전으로 바꾼 메시지는 `defer(clock_skew, skew_secs 600)`로 기록되고 차단 목록은 바뀌지 않았다. delete 메시지는 `ignored(delete_not_used)`로 남고 차단이 유지됐다.

## 3. 2c — Mac mini 실제 연동

### 3.1 배치

| 위치 | 권한 | 내용 |
|---|---|---|
| `/opt/panoptes/guard/bin/guard` | root:wazuh 750 | release 빌드 |
| `/opt/panoptes/guard/policy.toml` | root:wazuh 640 | 정책 |
| `/opt/panoptes/guard/state/` | root:wheel 700 | 상태·잠금 |
| `/Library/Ossec/active-response/bin/panoptes-guard` | root:wazuh 750 | 래퍼: `exec guard ar --policy …` |
| `/Library/LaunchDaemons/kr.panoptes.guard-sweep.plist` | root:wheel 644 | 60초마다 `guard sweep` |

manager 쪽 설정은 `timeout_allowed`·`timeout` 없이 둔다. 이것으로 상태 없는 AR이 된다.

```xml
<command>
  <name>panoptes-guard</name>
  <executable>panoptes-guard</executable>
</command>
<active-response>
  <disabled>no</disabled>
  <command>panoptes-guard</command>
  <location>local</location>
  <rules_id>100302</rules_id>
</active-response>
```

처음 대상은 100302 하나였다. 아래 1차 실측 뒤에 100311을, 2d에서 100312·100330을 더했다.

`location local`은 이벤트를 만든 agent(Mac 호스트)에서 실행한다는 뜻이다. upstream `wazuh_manager.conf`는 기본 cluster key 등을 담고 있어 공개 저장소에 통째로 복사하지 않았다. 대신 스크립트가 표지 주석과 함께 이 조각만 삽입하고, 이미 있으면 교체한다.

### 3.2 1차: AR이 실행되지 않았다

재생 후 알림을 보니 100301 49건과 100311 7건만 있고 100302는 0건이었다. AR 대상이 100302뿐이었으므로 guard는 한 번도 실행되지 않았다.

원인은 룰끼리의 경합이었다. 재생 스크립트가 요청마다 다른 사용자명을 쓰다 보니, IP마다 5번째 실패에서 100311(같은 IP·여러 계정, 5회/300초)이 먼저 성립했다. 그 이벤트는 100311 알림이 되어 100301 알림이 IP당 7건만 남았고, 100302(100301 알림 8회/120초)는 채워지지 않았다. Wazuh 문서에 따르면 `if_matched_sid`는 해당 ID의 **알림**이 기간 안에 있을 때 매칭된다.

100311도 "같은 IP를 막는" 것이 맞는 룰이라 AR 대상에 넣었다. 100302 경로를 따로 확인하려고 재생에 `--same-user`(IP마다 고정 계정 1개) 옵션도 추가했다.

### 3.3 2차·3차

| 차수 | 경로 | ar.jsonl 결과 |
|---|---|---|
| 2차 (기본 재생) | 100311 | .110 block(같은 IP 두 번째 알림은 skip already_blocked), .120 skip allowlisted, .131~.134 block, .135·.136 defer rate_cap |
| 3차 (`--same-user`) | 100302 (+ 일부 100311) | 분포는 2차와 같음: block 5, skip 1, defer 2 |

3차에서 실제 100302 알림을 처음 확인했다. `data.client_ip`에 출발지 IP가 들어 있고, Vector가 넣은 `data.srcip`도 같은 값이었다. `timestamp`는 `2026-12-14T09:49:52.700+0000` 형식으로 guard 파서와 맞았고, skew는 0~1초였다.

예측이 틀린 곳도 기록해 둔다. 2차에서 시나리오 A의 응답이 "401과 403이 섞일 것"으로 예상했는데 401 10건이었다. 재생 요청이 1~2초 안에 끝나 AR 실행이 마지막 요청 뒤에 일어났다. 차단은 그다음 요청부터 적용된다. 탐지 기반 자동 차단은 짧은 버스트를 막지 못한다는 뜻이기도 하다.

launchd sweep이 TTL 후 자동으로 해제(`unblock 10.77.0.110 expired`)하는 것도 확인했다. OrbStack을 종료·재기동해도 `/var/run/docker.sock` 링크가 유지되고 root의 `guard sweep`이 정상 동작했다.

## 4. 2d — 대상 룰 확대와 `srcip`

### 4.1 어떤 룰에 자동 차단을 걸까

기준을 셋으로 정했다.

1. 같은 출발지 기준 룰이다 (IP 하나를 막는 대응이 맞다)
2. 단일 이벤트가 아니라 반복·상관 근거가 있다 (P1에서 오탐 920350을 겪었다)
3. level 10 이상이다

| 룰 | 판단 |
|---|---|
| 100302, 100311 | 기존 |
| 100330 (level 13, WAF 공격 + 계정 잠금 교차 상관) | 추가 |
| 100312 (level 10, API 키 무차별 대입) | 추가 |
| 100305 (level 9) | 보류: 로그인 사용자 행위라 계정 단위 대응이 맞음. NAT 공유 사용자 동반 차단 위험 (4편에서 100309로 해결) |
| 100310 | 제외: 여러 IP → 한 계정 |
| 100211, 100221 | 제외: WAF가 요청 단위로 이미 차단 |
| 100220 | 제외: 응답 단계 탐지. IP 차단으로 유출이 막히지 않음 |
| 100201, 100210 | 제외: CRS 단일 매칭, 오탐 이력 |

### 4.2 100330 알림에는 `client_ip`가 없을 수 있다

100330은 `same_srcip` + `different_field panoptes_source`로 WAF 이벤트와 앱 이벤트를 묶는다. 그런데 WAF 로그에는 최상위 `client_ip`가 없고, Vector가 WAF는 `transaction.client_ip`, 앱은 `client_ip`를 공통 필드 `srcip`로 복사한다. 2c까지의 guard는 `data.client_ip`만 읽었으므로, 100330이 WAF 이벤트로 발화하면 오류를 기록하고 차단하지 않는다.

frequency 룰 알림의 `data`가 발화시킨 이벤트의 필드인지는 문서로 확인하지 못해 실측으로 봤다.

- 1차: 요청 순서를 "WAF → 잠금", "잠금 → WAF"로 나눠 보냈는데 두 알림 모두 앱 이벤트로 발화했다. 모든 알림이 같은 시각에 처리돼, 두 파일(app.log, modsec.log)의 처리 순서가 요청 순서와 달랐던 것으로 보인다.
- 2차: 잠금과 WAF 요청 사이에 15초를 두자 100330 알림의 `data`가 WAF 이벤트 필드였다. `client_ip`는 없고 `srcip`만 있었다.

결론은 "100330이 어느 쪽 이벤트로 발화할지는 통제할 수 없다"였다. guard가 `srcip`를 먼저 읽고, 없을 때만 `client_ip`를 읽게 바꿨다. 어떤 필드에서 읽었는지(`ip_field`)도 기록에 남긴다.

```rust
    let (ip_field, ip_text) = match (data.srcip, data.client_ip) {
        (Some(v), _) => ("srcip", v),
        (None, Some(v)) => ("client_ip", v),
        (None, None) => return Err("alert.data.srcip/client_ip가 없습니다".into()),
    };
```

판단 코어(`decide`)는 바꾸지 않았다. 따라서 3편의 Lean 증명과 DRT에는 영향이 없다.

### 4.3 Mac 실측

| 시나리오 | ar.jsonl | 이후 요청 | 판정 |
|---|---|---|---|
| xcorr (.80, WAF → 잠금) | `wazuh-100330` block, ip_field srcip | 403 | 통과 |
| xcorr-rev (.81, 잠금 → 15초 → WAF) | `wazuh-100330` block, ip_field srcip | 403 | 통과 (`srcip` 단독 경로) |
| apikey (.60) | `wazuh-100312` block | 403 (15번째 요청부터) | 통과 |
| waf-only (.82, 음성) | 기록 없음 | 200 | 통과 |

xcorr-rev는 2d 이전 guard였다면 `client_ip 없음` 오류로 차단되지 않았을 알림이다. 음성 시나리오(WAF 단독 1회)는 차단되지 않았다.

1차 실측은 다른 이유로 무산됐다는 것도 적어 둔다. manager에 AR 설정을 넣는 스크립트가 실행 권한 없이 커밋돼(100644) `permission denied`로 끝났고, 시나리오는 AR 없이 탐지만 돌았다. 또 bob·alice 계정에 이전 실습의 로그인 실패 2회가 남아 있어 3회째에 잠겼다. 시뮬레이터가 첫 423 응답에서 멈추도록 고쳤다.

이후 1편의 재생(`--same-user`)으로 회귀를 확인했다. ar.jsonl 8줄이 모두 `wazuh-100302`, `ip_field srcip`였고 분포(block 5, skip 1, defer 2)가 2c 3차와 같았다.

## 5. 정리

- 상태를 바꾸는 순서가 실패의 모양을 정한다. reload 성공 뒤에 저장하면 실패해도 다음 호출이 다시 시도한다.
- STDOUT 하나도 프로토콜의 일부다. 상태 없는 AR이라도 STDOUT은 비워 둔다.
- 룰은 서로 알림을 가져간다. AR 대상을 정할 때는 "무엇이 먼저 발화하는가"를 실측으로 봐야 한다.
- 여러 로그 파일에 걸친 상관 알림은 어느 이벤트로 발화할지 보장되지 않는다. 그래서 공통 필드(`srcip`)를 기준으로 읽어야 한다.
- 예측이 틀린 곳(상한 기대값, 401/403 섞임)은 대부분 앞 단계의 상태나 처리 지연을 빼고 계산한 탓이었다.

다음 글에서는 `decide`·`expire`를 Lean으로 옮겨 성질을 증명하고, Rust 구현과 같게 동작하는지 대조한다.

## 참고

- [Wazuh — Custom active response scripts](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/custom-active-response-scripts.html)
- [Wazuh — ossec.conf active-response](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/active-response.html)
- [nginx — ngx_http_access_module](https://nginx.org/en/docs/http/ngx_http_access_module.html)
