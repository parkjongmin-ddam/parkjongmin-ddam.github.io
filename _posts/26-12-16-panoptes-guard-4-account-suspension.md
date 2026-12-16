---
layout: single
title: "[웹 탐지] panoptes-guard 4 — IP에서 계정으로: 계정 정지와 이중 방어"
excerpt: "로그인 사용자가 남의 주문 조회와 관리자 API를 반복하는 경우는 IP가 아니라 계정을 막아야 한다. 판단 코어를 키 타입에 대해 일반화해 IP와 계정이 같은 decide·성질·증명을 쓰게 했고, 같은 계정의 권한 거부 반복 룰(100309)과 정지 목록 파일 연동을 붙였다. 정지 목록이 줄 단위 파일이라 계정 이름에 줄바꿈이 들어가면 다른 계정을 정지시킬 수 있어, guard와 앱 가입 단계 두 곳에서 같은 규칙으로 막았다."
date: 2026-12-16
categories: ["Security", "웹 탐지"]
permalink: "/infra/security/panoptes-guard-4-account-suspension/"
tags: [Rust, 제네릭, Wazuh, Active-Response, 계정정지, IDOR, 이중방어, 입력검증, DRT, 실측]
---

[2편](/infra/security/panoptes-guard-2-auto-block-loop/)에서 100305(같은 IP의 권한 거부 반복, level 9)를 자동 차단 대상에서 보류했다. 권한 거부는 로그인한 사용자의 행위라 IP보다 계정을 막는 것이 맞고, NAT 뒤에 있는 다른 사용자까지 함께 막힐 위험이 있었기 때문이다. 이번 글은 그 보류를 계정 정지로 푼 과정이다.

> 요약
> - 판단 코어를 키 타입 `K: Ord + Clone`에 대해 일반화했다. IP 차단은 `K = IpAddr`, 계정 정지는 `K = Account`이고 판단 순서·성질은 같다.
> - Lean 모델은 키를 `Nat`의 순서·같음으로만 다뤄 바꿀 필요가 없었다. 계정 키에서도 성질이 성립한다는 근거는 DRT 계정 모드(불일치 0)와 순서 보존 대응 proptest다.
> - 새 룰 100309(같은 계정의 권한 거부 6회/60초, level 10) → guard가 정지 목록 파일 갱신 → 앱이 요청·로그인을 403으로 거부한다.
> - 정지 목록은 줄 단위 파일이다. 계정 이름에 줄바꿈이 들어가면 다른 계정을 정지시키는 주입이 된다. guard와 앱 가입 단계 양쪽에서 `[A-Za-z0-9._@-]{1,64}`로 막았다.
> - 해제 직후 1건이 늦게 반영된 일이 있었다. OrbStack 파일 공유 계층의 캐시로 추정한다.

## 1. 왜 계정인가

panoptes-detect 앱에서 권한 거부(`authz.denied`)는 두 경우에 남는다.

| reason | 상황 | 응답 |
|---|---|---|
| owner | 남의 주문 조회 (IDOR 시도) | 404 |
| role | 일반 사용자의 관리자 API 호출 | 403 |

두 경우 모두 이미 로그인한 세션에서 일어난다. 공격자를 특정하는 단위는 IP보다 계정이 정확하다. 계정을 막으면 같은 NAT 뒤의 다른 사용자는 영향을 받지 않는다.

앱에는 계정 잠금(`users.locked_until`)이 이미 있다. 하지만 로그인에서만 확인하므로 **이미 발급된 세션에는 영향이 없다**. 세션 쿠키는 12시간이다. 로그인한 상태로 권한 거부를 반복하는 사용자를 멈추려면 매 요청에서 확인하는 별도 장치가 필요했다.

## 2. 판단 코어: 키 일반화

새 판단 함수를 따로 만들지 않고 기존 `decide`·`expire`·`release`를 키 타입에 대해 일반화했다.

```rust
pub fn decide<K: Ord + Clone>(
    state: &State<K>,
    finding: &Finding<K>,
    policy: &Policy<K>,
    now: u64,
) -> (State<K>, Vec<Action<K>>) {
```

판단 순서와 동작은 바꾸지 않았고 필드 이름만 `ip`에서 `key`로 바꿨다. IP와 계정은 정책·상태 파일을 완전히 분리해 상한과 허용목록을 공유하지 않는다. 계정 쪽 허용목록에는 관리자 계정을 넣어 관리자가 자동 정지로 잠기지 않게 했다.

```toml
[account]
allowlist = ["admin"]
ttl_secs = 600              # 앱의 계정 잠금(10분)과 같음
window_secs = 60
max_blocks_per_window = 5
state_path = "/opt/panoptes/guard/state/account-state.json"
list_path = "/opt/panoptes/blocklist/suspended-accounts.txt"
```

### 증명은 그대로 쓸 수 있나

[3편](/infra/security/panoptes-guard-3-lean-drt/)의 Lean 모델은 처음부터 키를 `Nat`으로 두고 **순서와 같음만** 썼다. IP 고유의 성질(서브넷 등)에 기대는 정리는 없다. 따라서 Rust의 키 타입 `K`의 순서가 모델의 `Nat` 순서와 대응하면, 증명된 성질이 계정 키에서도 성립한다.

이 대응은 증명이 아니라 시험으로 확인했다.

- **DRT 계정 모드:** 같은 무작위 입력의 IP 수 값을 `u` + 0으로 채운 39자리 문자열로 바꿔 계정 키로 판단하고, 출력을 다시 수로 되돌려 Lean 결과와 비교한다. 0을 채운 고정 길이라 문자열 순서와 수 순서가 같다.

```rust
pub fn nat_to_account(n: u128) -> String {
    format!("u{n:039}")
}
```

- **순서 보존 대응 proptest:** IP 키 입력을 순서 보존 문자열 키로 바꿔 넣었을 때 `decide`·`expire`·`release` 결과가 같은 대응인지 확인한다.

PC 결과다.

```
DRT seed 1, 100,000건
  IP 모드     불일치 0, coverage 2e와 동일
  계정 모드   불일치 0, coverage 동일
변형 m1~m4 × 두 모드: 6,075 / 26,491 / 157 / 920 (2e와 같은 건수)
```

IP 모드의 결과가 일반화 전(2e)과 완전히 같다는 것이 "판단 동작은 바뀌지 않았다"는 근거다.

## 3. 탐지와 집행

### 3.1 룰 100309

```xml
<rule id="100309" level="10" frequency="6" timeframe="60">
  <if_matched_sid>100304</if_matched_sid>
  <same_user />
  <description>panoptes-app: repeated authorization failures by same account (user $(dstuser))</description>
</rule>
```

계정 비교에 `same_field user`가 아니라 `same_user`를 쓴 이유는 [P3 글](/infra/security/panoptes-p3-auth-detection/)에서 다뤘다. Wazuh json 디코더가 `user`를 정적 필드 `dstuser`로 매핑하고, 정적 필드에는 `same_field`를 쓸 수 없다. 100305(같은 IP, level 9)는 탐지로 남기고 AR 대상에서는 뺐다. AR은 별도 command(`panoptes-guard-account`)로 붙이고, guard는 `--target account`로 알림의 `data.dstuser`에서 계정을 읽는다.

### 3.2 정지 목록 파일 연동

IP 차단과 같은 구조로 만들었다.

| 구성 | 내용 |
|---|---|
| guard | 정지 계정을 한 줄에 하나씩 쓴 파일을 원자적으로 교체한다. reload는 없다 |
| 마운트 | 같은 `guard/` 디렉터리를 앱 컨테이너에 읽기 전용으로 마운트. WAF는 `*.conf`만 include하므로 `.txt`는 nginx에 영향 없음 |
| 앱 | 파일의 (mtime, size, inode) 중 하나라도 바뀌면 다시 읽음 |
| 앱 `current_user` | 정지 계정이면 403 `account suspended`, 이벤트 `authz.suspended` |
| 앱 `login` | 정지 상태면 403, 이벤트 `auth.login.failure`(reason suspended). 실패 횟수는 올리지 않음 |
| 파일 없음·읽기 오류 | 정지 없음으로 처리(fail-open), 오류는 앱 로그에 한 번 남김 |

fail-open은 의도한 선택이다. 정지 목록이 깨졌다고 모든 사용자를 막는 쪽보다, 자동 대응이 잠시 꺼지는 쪽이 랩의 서비스 영향이 작다. nginx include가 빈 디렉터리에서 deny 없이 동작하는 것과도 맞춘 것이다. 세션은 지우지 않는다. 정지가 풀리면 기존 세션을 그대로 쓴다. 오탐일 때 사용자 피해를 일시적인 것으로 제한하기 위해서다.

## 4. 줄 단위 파일과 주입

정지 목록은 줄 단위 파일이다. 계정 이름이 `bob\nalice`라면 guard가 이 계정 하나를 정지할 때 파일에는 `bob`과 `alice` 두 줄이 생긴다. **다른 계정(alice)을 정지시키는 주입**이다. 그런데 앱은 가입 시 길이(1~64)만 검사하고 문자는 제한하지 않았다.

그래서 guard 쪽에 검증된 계정 타입을 두었다. 검증을 통과하지 못하면 판단 자체를 하지 않고 오류를 기록한다(`invalid_account`).

```rust
    pub fn parse(s: &str) -> Result<Self, String> {
        if s.is_empty() || s.len() > ACCOUNT_MAX_LEN {
            return Err(format!("계정 이름 길이 오류 (1~{ACCOUNT_MAX_LEN}): {s:?}"));
        }
        if !s
            .bytes()
            .all(|b| b.is_ascii_alphanumeric() || matches!(b, b'.' | b'_' | b'@' | b'-'))
        {
            return Err(format!("계정 이름 허용 문자 오류: {s:?}"));
        }
        Ok(Self(s.to_string()))
    }
```

### 이중 방어: 앱 가입 단계 (2h)

guard 한 곳에서만 막으면 그 검증이 빠지는 순간 주입이 다시 가능해진다. 같은 규칙을 앱 가입 단계에도 넣었다.

```python
USERNAME_RE = re.compile(r"[A-Za-z0-9._@-]{1,64}")

@app.post("/auth/signup", status_code=201)
def signup(body: Credentials, request: Request, db: OrmSession = Depends(get_db)):
    if not USERNAME_RE.fullmatch(body.username):
        # 입력값은 기록하지 않는다(길이만)
        set_event(request, "auth.signup.rejected", reason="username_format",
                  length=len(body.username))
        raise HTTPException(status_code=422, detail="invalid username")
```

여기서 한 가지를 일부러 하지 않았다. **로그인에는 이 제한을 걸지 않았다.** 로그인 입력 모델에 제한을 걸면 FastAPI 검증 단계에서 422로 끝나 `auth.login.failure` 이벤트가 남지 않는다. 그러면 형식이 이상한 사용자 이름으로 하는 대입 공격이 탐지(100301·100302·100311)에서 빠진다. 형식이 맞지 않는 이름은 가입할 수 없으므로, 로그인에서는 기존처럼 `unknown_user` 실패로 기록되면 충분하다.

가입 거부는 룰 100313(level 5)으로 남겼다. 반복 상관 룰은 만들지 않았다.

## 5. Mac 실측

### 5.1 계정 정지 (2f)

IDOR 시뮬레이션(출발지 198.51.100.70, 계정 bob)을 돌렸다.

```
주문 1~30 조회: 404 14 / 200 1 / 403 15, 관리자 API 403 ×3
알림: 100304 ×12, 100309 ×2 (권한 거부 6·12번째), 100305 0
ar.jsonl: wazuh-100309 block account bob (until +600), 두 번째 알림은 skip already_blocked
정지 목록 파일: bob
```

공격 도중 정지가 반영돼 이후 주문 조회 15회와 관리자 API 3회가 403(account suspended)이 됐다. 소유자 불일치는 원래 404로 응답하므로 403은 정지에 의한 것이다. 정지 중 bob 로그인은 403, alice는 200이었다.

**100305와 100309의 경합.** 두 룰은 같은 100304 알림을 참조한다. 출발지와 계정이 하나인 이 시나리오에서는 6번째 이벤트에서 두 룰 조건이 동시에 채워진다. 2편에서 100311이 알림을 먼저 가져가 100302가 밀린 일이 있어서, 이번에도 한쪽이 발화하지 않을 수 있다고 보고 확인 항목으로 두었다. 결과는 두 번 모두 100309가 발화하고 100305는 0건이었다. 평가 순서 규칙은 문서로 확인하지 못해 실측 사실만 기록했다. 100309가 더 높은 level로 같은 사건을 남기므로 탐지 누락은 아니고, 100305는 같은 IP에서 여러 계정을 쓰는 경우에 남는다.

**해제 직후 1건 지연.** `guard unblock --account bob`은 바로 `release`를 기록했지만, 직후 bob 로그인은 403이었다. 몇 분 뒤 다시 확인하니 200이었다. 호스트와 컨테이너에서 파일 내용·mtime·크기는 같았고 inode만 달랐다(파일 공유 계층이 inode를 따로 매김). OrbStack 파일 공유의 속성 캐시로 앱이 교체를 잠시 늦게 본 것으로 추정한다. 지연 크기는 측정하지 않았다. 코드는 바꾸지 않고, 문서의 "반영 지연 없음"을 "해제 직후 1건 지연 관측, 확인은 몇 초 뒤"로 고쳤다.

회귀로 IP 경로(apikey → 198.51.100.60 403)도 확인했다.

### 5.2 가입 제한 (2h)

| 입력 | 결과 |
|---|---|
| `bad name` | 422 |
| `bad\nname` | 422 |
| `한글` | 422 |
| 65자 | 422 |
| `signup-2h-<시각>` | 201 |
| `bad name`으로 로그인 | 401, 알림 100301 (reason unknown_user) |

형식 위반 이름의 로그인 실패도 그대로 탐지됐다. WAF는 공백·줄바꿈·한글이 든 가입 본문을 막지 않고 앱까지 전달했다.

예측이 틀린 곳이 하나 있다. 100313 알림을 4건으로 예상했는데 3건이었다. 65자 입력은 기존 입력 모델(`max_length 64`)에서 먼저 422가 돼 가입 핸들러까지 오지 않았다. 거부 결과는 같고 이벤트만 남지 않은 것이다. 기존 계정 중 규칙에 맞지 않는 이름은 0건이었다.

## 6. 정리

- 판단 대상이 바뀌어도 판단 로직은 그대로 둘 수 있다. 키를 일반화하고, 일반화 전후 IP 모드 결과가 같은지로 "동작 불변"을 확인했다.
- 증명을 다른 타입에 옮겨 쓸 때는 그 근거를 따로 남겨야 한다. 여기서는 순서 보존 대응과 DRT 계정 모드였다.
- 자동 대응의 출력 형식(줄 단위 파일)이 새 공격면이 될 수 있다. 출력 쪽(guard)과 입력 쪽(앱 가입) 두 곳에서 같은 규칙으로 막았다.
- 막는 위치를 고를 때는 탐지 이벤트가 사라지지 않는지도 봐야 한다. 그래서 가입만 제한하고 로그인은 그대로 두었다.

다음 글에서는 guard 자신의 판단·오류를 Wazuh로 올려 보이게 하고, v1을 정리한다.

## 참고

- [Wazuh — Rules syntax (same_user, if_matched_sid)](https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html)
- [OWASP — Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
