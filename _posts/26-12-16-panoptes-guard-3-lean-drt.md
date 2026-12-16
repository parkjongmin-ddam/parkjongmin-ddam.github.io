---
layout: single
title: "[웹 탐지] panoptes-guard 3 — Lean으로 증명하고 DRT로 맞춰 보기"
excerpt: "판단 코어 decide·expire를 Lean 4 실행 모델로 옮겨 성질 D0·E1~E4·P1~P4를 증명하고, Rust 구현과 Lean 모델에 같은 무작위 입력 10만 건을 넣어 출력을 비교했다(DRT, 불일치 0). 일부러 넣은 버그 4종은 모두 불일치로 잡혔다. 같은 틀로 수동 해제 release를 추가하면서, 해제가 상한 여유를 만들지 않는다는 성질(R3)을 증명 대상으로 넣었다. 증명된 것은 모델이고 Rust 코드는 DRT로 대조한 것이라는 한계도 함께 적는다."
date: 2026-12-16
categories: ["Security", "웹 탐지"]
permalink: "/infra/security/panoptes-guard-3-lean-drt/"
tags: [Lean4, 형식검증, DRT, 차등테스트, Rust, proptest, 변형테스트, Cedar, 실측]
---

[2편](/infra/security/panoptes-guard-2-auto-block-loop/)까지 자동 차단 루프가 닫혔다. 판단 코어의 성질 P1~P4는 proptest로 확인하고 있었지만, 무작위 테스트는 "찾지 못했다"는 뜻이지 "없다"는 뜻이 아니다. 이번 글은 판단 코어를 Lean 4로 옮겨 성질을 증명하고, Rust 구현이 그 모델과 같게 동작하는지 대조한 과정이다.

> 요약
> - 방식은 AWS Cedar의 검증 중심 개발과 같다. 실행 가능한 Lean 모델을 만들어 성질을 증명하고, Rust 구현은 같은 무작위 입력을 양쪽에 넣어 출력을 비교(DRT)한다.
> - 증명: D0(시계 역행), E1~E4(만료 정리), P1~P4(허용목록·만료·멱등·상한). `sorry` 0, 공리는 Lean 기본 공리만.
> - DRT 10만 건 불일치 0. 일부러 넣은 버그 m1~m4는 모두 불일치로 검출됐다.
> - 수동 해제 `release`를 같은 틀로 추가했다. 해제해도 상한 계산용 차단 기록은 줄이지 않는다(R3). "해제 → 재차단"으로 상한을 우회하지 못하게 하기 위해서다.
> - 한계: 증명 대상은 Lean 모델이다. Rust 코드 자체를 증명한 것은 아니고, 둘이 같다는 근거는 DRT(표본 검사)다.

## 1. 왜 Cedar 방식인가

Rust 코드를 직접 증명하는 방법도 있지만 도구와 비용이 크다. AWS Cedar(권한 정책 언어)는 다른 길을 택했다.

1. 실행 가능한 Lean 모델을 만들고 모델에 대해 성질을 증명한다
2. Rust 구현과 Lean 모델에 같은 무작위 입력을 대량으로 넣어 출력을 비교한다

증명은 모델의 성질을 보장하고, DRT는 구현이 모델과 같다는 근거를 준다. panoptes-guard의 판단 코어는 이미 I/O 없는 순수 함수라 이 방식이 그대로 맞는다. 범위는 guard-core의 `decide`, `expire`, 정책 검증(ttl·window 0 거부)으로 두고, 파싱·시계 보정·파일 처리 같은 CLI 부분은 기존 Rust 테스트에 맡겼다.

## 2. 모델: Rust를 Lean으로 옮기기

| Rust | Lean | 비고 |
|---|---|---|
| `u64` | `Nat` + 상한 `U64_MAX = 2^64 − 1` | Lean `Nat`은 넘치지 않으므로 `checked_add` 실패를 `now + ttl > U64_MAX`로 모델링 |
| `now.saturating_sub(t)` | `Nat` 뺄셈 | 0 아래로 내려가지 않는 점이 같음 |
| `IpAddr` | `Nat` | IPv4 → u32 값, IPv6 → 2^32 + 값. Rust `IpAddr` 순서(V4 < V6)와 같게 |
| `BTreeMap<IpAddr, u64>` | 키 순 정렬 `List (Nat × Nat)` | Unblock 순서가 BTreeMap 순회 순서와 같아야 함 |
| `Vec<u64>` (최근 차단 시각) | `List Nat` | 뒤에 추가, `filter`로 정리 (`retain`과 같은 순서) |

판단 순서 2~5는 증명을 나누기 쉽게 `finalAction`으로 분리했다. 동작은 Rust와 같다.

```lean
def finalAction (n : State) (ip : Nat) (p : Policy) (now : Nat) : State × Action :=
  -- 2. 허용목록
  if p.allowlist.contains ip then (n, .skip ip .allowlisted)
  -- 3. 이미 차단 중
  else if isBlocked ip n.blocked then (n, .skip ip .alreadyBlocked)
  -- 4. 시간 창당 차단 수 상한
  else if p.maxBlocks ≤ n.recent.length then (n, .defer ip .rateCap)
  -- 5. 차단 (u64 넘침이면 보류)
  else if u64Max < now + p.ttl then (n, .defer ip .timeOverflow)
  else ({ n with blocked := insertSorted ip (now + p.ttl) n.blocked, recent := n.recent ++ [now] },
        .block ip (now + p.ttl))
```

[1편](/infra/security/panoptes-guard-1-decision-core/)의 Rust `decide`와 줄 단위로 대응된다. 이 대응을 눈으로만 믿지 않으려고, 증명보다 **DRT를 먼저** 돌렸다. 모델이 Rust와 다르면 모델에 대한 증명은 의미가 없기 때문이다.

## 3. DRT: 같은 입력, 같은 출력

```
guard-drt (Rust, 무작위 입력 생성) ──입력 줄──▶ guard_model (Lean 실행 파일)
      │                                              │
      └── guard-core decide/expire 결과 ◀── 비교 ──▶ Lean 결과
```

- 입력 생성: proptest 전략을 결정적 시드로 돌린다. 시각은 대부분 1.7e9~1.8e9, 일부는 u64 상한 근처, `until == now` 경계, 창 경계 근처 시각, 그리고 1/4은 시계 역행 입력이다.
- Lean 실행 파일을 한 번만 띄워 표준 입력으로 전체를 보낸다(케이스마다 프로세스를 만들지 않음).
- 형식은 숫자만 쓰는 한 줄 텍스트다. Lean 쪽에서 JSON 파서 의존을 피하려고 했다.

```
입력: op now ip ttl window max|allow ...|ip:until ...|recent ...|lastNow
출력: ip:until ...|recent ...|lastNow|action ...
```

- 비교 대상: 결과 상태 전체(차단 목록, 최근 차단 시각, 마지막 판단 시각)와 Action 목록(순서 포함).

PC(Windows, Lean 4.36.0)에서 돌린 결과다.

```
DRT seed 1, 100,000건: 불일치 0
coverage  B 22,318 / U 100,869 / S:A 5,355 / S:K 4,205
          D:R 21,140 / D:C 18,860 / D:O 3,340
Rust 595ms, Lean 1,500ms
```

coverage는 Rust 쪽 결과에 나온 Action 종류별 건수다(B 차단, U 만료 해제, S 건너뜀, D 보류). 모든 분기를 실제로 지나갔는지 보는 용도다. 불일치 0이라도 어떤 분기가 0건이면 그 분기는 비교되지 않은 것이다.

### 변형으로 DRT 자체를 시험하기

DRT가 차이를 정말 찾는지 확인하려고 Rust 쪽에 버그를 넣는 패치를 만들었다.

| 패치 | 변경 | 불일치 |
|---|---|---|
| m1 | 상한: `len >= max` → `len > max` | 7,514 |
| m2 | 만료: `until <= now` → `until < now` | 26,410 |
| m3 | 시간 창: `now − t < window` → `<= window` | 195 |

셋 다 잡혔다. m3는 10만 건 중 195건으로 적다. 창 경계에 정확히 걸리는 입력이 드물기 때문이고, 입력 생성에 "창 경계 근처 시각"을 일부러 넣은 이유이기도 하다.

## 4. 증명

| ID | Lean 정리 |
|---|---|
| D0 | `now < last_now`이면 상태 불변, Action은 `Defer ClockRegression` 하나 |
| E1~E4 | 만료 정리 후 만료 항목 없음 / 유효 항목 유지 / 멱등 / 역행 시 불변 |
| P1 | 허용목록 대상에 대해 `Block`이 나오지 않는다 |
| P2 | 모든 `Block`은 `until = now + ttl`, `now < until ≤ U64_MAX` |
| P3 | 같은 탐지를 같은 `now`로 두 번 넣으면 두 번째 상태가 첫 번째와 같고 두 번째에 `Block`이 없다 |
| P4 | `Block`은 창 안 차단 수 < max일 때만 나오고, 판단 전 ≤ max이면 판단 후에도 ≤ max |

P1과 P4 불변식의 정리 문장이다.

```lean
theorem p1_allowlist_never_blocked (s : State) (ip : Nat) (p : Policy) (now x u : Nat)
    (h : Action.block x u ∈ (decideFinding s ip p now).2) :
    p.allowlist.contains x = false := by
  ...

theorem p4_cap_invariant (s : State) (ip : Nat) (p : Policy) (now : Nat)
    (h : s.recent.length ≤ p.maxBlocks) :
    (decideFinding s ip p now).1.recent.length ≤ p.maxBlocks := by
  ...
```

P4는 Rust 성질 테스트와 모양이 다르다. Rust는 "임의 구간의 Block 수가 상한 이하"를 판단 여러 번에 걸쳐 확인하지만, Lean에서는 **한 번의 판단에 대한 불변식**으로 증명했다. 여러 번의 판단에 대한 성질은 이 불변식과 시각의 단조 증가에서 따라오지만, 그 연결은 증명하지 않았다. 범위 밖으로 남긴 부분이다.

Mathlib 없이 Lean core만 썼다. 빌드는 두 번째에 성공했다. 첫 번째 실패는 이랬다.

- `simp`가 `List.contains … = true`를 `∈`로 바꿔 가정과 모양이 달라졌다 → 경우 나누기 보조 정리를 `simp only`로 바꾸고 Bool 보조 정리를 추가했다.
- Lean 4.36에서 `if_neg`가 폐기 예정 경고를 냈다 → 가정을 직접 넘기고 `↓reduceIte`를 썼다.

증명 완료 기준은 `sorry` 0건, 그리고 `#print axioms` 결과가 Lean 기본 공리(propext, Classical.choice, Quot.sound)뿐인 것이다. 10개 정리 모두 기본 공리 중 일부만 썼고 `sorryAx`는 없었다. `Classical.choice`는 `p3_idempotent`에만 나왔다. `by_cases` 같은 전술이 쓰는 공리다.

## 5. 같은 틀로 수동 해제 추가 (2e)

자동 차단에는 해제 경로도 필요하다. 그때까지는 TTL(600초) 만료 후 sweep만 해제 경로였다. 오탐으로 막힌 IP를 운영자가 바로 풀 수 있도록 `release`를 판단 코어에 추가했다.

```
0. now < last_now           → 상태 불변, Defer(ClockRegression)
1. expire(state, now)       → 만료분 Unblock
2. 차단 중이면              → 목록에서 지우고 Release
3. 차단 중이 아니면         → Skip(NotBlocked)
```

설계에서 고민한 지점은 "최근 차단 시각 목록(`recent_blocks`)을 같이 줄일 것인가"였다. 줄이면 해제할 때마다 상한에 여유가 생기고, "차단 → 해제 → 차단 → 해제"로 상한을 우회할 수 있다. 그래서 해제는 차단 목록에서만 지우고 `recent_blocks`는 건드리지 않게 했다. 이 결정을 성질 R3으로 만들어 증명 대상에 넣었다.

| ID | 성질 |
|---|---|
| R0 | 시계 역행이면 상태 불변, `Defer ClockRegression` |
| R1 | 역행이 아니면 해제 후 대상은 차단 목록에 없다 |
| R2 | 대상 외 차단 항목은 `expire` 결과와 같다 |
| R3 | `recent_blocks`는 `expire` 결과와 같다 (해제로 상한 여유가 생기지 않음) |
| R4 | 같은 `now`로 두 번 해제하면 두 번째는 `Skip NotBlocked`, 상태 불변 |
| R5 | 기존 불변식 유지 (P1, P4 불변식) |

```lean
theorem r3_release_recent (s : State) (p : Policy) (ip now : Nat) :
    (releaseIp s p ip now).1.recent = (expire s p now).1.recent ∧
    (releaseIp s p ip now).1.lastNow = (expire s p now).1.lastNow := by
  ...
```

Rust proptest, Lean 증명(8개 정리), DRT(op 2 추가)를 모두 같은 방식으로 붙였다. 결과는 PC 기준이다.

```
lake build 성공 (20 jobs), #print axioms: 18개 정리 모두 기본 공리만, sorryAx 없음
DRT seed 1, 100,000건: 불일치 0
coverage  B 17,982 / U 101,160 / L 1,262 / S:A 4,395 / S:K 3,394 / S:N 13,739
          D:R 16,768 / D:C 20,091 / D:O 2,638
```

release가 입력 비율에 들어가면서(decide 3 : expire 1 : release 1) 건수 분포가 3절과 달라졌다. 변형도 하나 추가했다.

| 패치 | 변경 | 불일치 |
|---|---|---|
| m1 | 상한 비교 | 6,075 |
| m2 | 만료 경계 | 26,491 |
| m3 | 창 경계 | 157 |
| m4 | 해제할 때 `recent_blocks`에서도 하나를 지움 (R3 위반) | 920 |

m4는 바로 위에서 막으려던 버그다. DRT가 잡았다.

### Mac 실측: 해제 직후 403

```
apikey → 100312 AR block 198.51.100.60 → 요청 403
sudo guard unblock --ip 198.51.100.60 --reason "2e e2e" → release, manual, deny 삭제
같은 초에 보낸 요청 → 403 (기대: 200)
```

차단 목록에서는 바로 지워졌는데 요청은 여전히 403이었다. 원인을 좁히려고 198.51.100.61을 차단한 뒤 해제하고 0.5초 간격으로 요청을 보냈다.

```
403, 200, 200, 200, 200, 200
```

nginx 문서에 따르면 `-s reload`는 마스터 프로세스에 신호만 보낸다. 마스터가 새 설정으로 worker를 띄우고 이전 worker에 종료를 요청하므로, reload 명령이 끝난 직후의 요청은 이전 worker가 처리할 수 있다. guard의 상태·차단 목록 반영은 즉시이고 WAF 적용은 reload 완료 후다(이번 측정에서는 0.5초 이내). 차단에도 같은 지연이 있다(2편 apikey에서 15번째 요청부터 403).

nginx에는 reload 완료를 알려 주는 표준 수단이 없어서 guard가 기다리게 하지는 않았다. 대신 운영 문서와 Playbook에 "확인은 1~2초 뒤에"를 적었다.

## 6. 한계

이 연재에서 가장 조심해서 써야 하는 부분이다.

- **증명된 것은 Lean 모델이다.** Rust 코드를 증명한 것은 아니다. Rust와 모델이 같다는 근거는 DRT, 즉 표본 검사다. 10만 건 불일치 0은 강한 근거지만 증명은 아니다.
- **P4는 한 번의 판단에 대한 불변식으로만 증명했다.** 판단 여러 번에 걸친 형태는 Rust proptest로만 확인했다.
- **CLI 부분은 증명 범위 밖이다.** 파싱, 시계 보정, 파일 교체, reload는 Rust 단위·성질 테스트와 실측으로만 확인했다.
- DRT 입력 분포는 사람이 정했다. 분포 밖의 입력에서 다르게 동작할 가능성은 coverage와 변형 검출로 줄였을 뿐 없앤 것은 아니다.

## 7. 정리

- 증명 전에 DRT를 먼저 돌렸다. 모델이 구현과 다르면 증명은 다른 프로그램에 대한 것이 된다.
- 변형 패치는 테스트를 시험하는 테스트다. 성질 테스트(1편)와 DRT 모두 일부러 넣은 버그를 잡는 것까지 확인했다.
- 설계 결정(해제가 상한 여유를 만들지 않음)을 성질로 적어 두면 증명과 DRT가 그 결정을 지켜 준다. m4가 그 예다.
- 형식 검증을 붙여도 실제 시스템의 지연(nginx reload)은 그대로 남는다. 판단의 정확성과 집행의 시점은 따로 확인해야 한다.

다음 글에서는 판단 대상을 IP에서 계정으로 넓힌다.

## 참고

- [How We Built Cedar: A Verification-Guided Approach (arXiv 2407.01688)](https://arxiv.org/abs/2407.01688)
- [Lean 4 — Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/)
- [nginx — Controlling nginx](https://nginx.org/en/docs/control.html)
