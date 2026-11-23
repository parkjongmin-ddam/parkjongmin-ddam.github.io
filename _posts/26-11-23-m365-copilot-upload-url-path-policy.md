---
layout: single
title: "Copilot 파일 업로드만 허용하는 URL 경로 정책 실측 — OneDrive 차단과 Copilot 업로드는 양립하는가 (mitmproxy)"
excerpt: "망분리 환경에서 OneDrive 직접 접근은 막고 Copilot 파일 업로드만 허용하는 URL 경로 정책을 mitmproxy로 재현해 클라이언트별로 실측했다. OneDrive 호스트를 통째로 막으면 Copilot 업로드도 실패했고, 업로드 경로(/personal/*/_api/v2.0/drive)만 열면 업로드는 됐지만 Copilot이 만든 파일과 업로드한 파일을 열 수 없었다. 열람 경로를 추가로 열면 Copilot 화면과 Outlook 웹에서 기존 OneDrive 파일에 접근할 수 있게 됐고, SharePoint를 복호화 대상에서 빼면 경로 정책 자체가 적용되지 않았다."
date: 2026-11-23
categories: ["IAM", "Entra ID·M365"]
permalink: "/iam/m365-copilot-upload-url-path-policy/"
tags: [M365, Copilot, OneDrive, SharePoint, 프록시, mitmproxy, URL필터링, 망분리, TRv2, 실측]
---

망분리 환경에서 Microsoft 365 Copilot을 도입할 때 자주 나오는 요구가 있다. 사용자가 OneDrive에 직접 접근하는 것은 막고, Copilot에 파일을 올려 질문하는 것은 허용하고 싶다는 것이다. 이를 위해 웹 프록시에서 OneDrive 호스트는 차단하고 Copilot 업로드에 쓰이는 경로만 여는 방식이 검토된다.

이 방식이 실제로 의도대로 동작하는지 프록시를 직접 세워 클라이언트별로 확인했다.

| 질문 | 확인 방법 |
|---|---|
| OneDrive 호스트를 통째로 막으면 Copilot 업로드도 막히는가 | Stage 3 |
| 업로드 경로만 열면 업로드는 되고 OneDrive 접근은 막히는가 | Stage 4 |
| 그 상태에서 Copilot이 만든 파일은 열 수 있는가 | Stage 4 |
| 파일을 열 수 있도록 경로를 더 열면 무엇이 같이 열리는가 | Stage 5 |
| SharePoint를 복호화하지 않으면 경로 정책이 동작하는가 | V17 |

> 요약
> - Copilot 파일 업로드는 클라이언트가 사용자 OneDrive(`{tenant}-my.sharepoint.com`)에 파일을 직접 올리는 구조다. 그래서 OneDrive 호스트를 통째로 막으면 Copilot 앱·웹 업로드가 모두 실패했다.
> - `{tenant}-my.sharepoint.com`은 막고 `/personal/*/_api/v2.0/drive` 경로만 열면 업로드와 응답은 정상이었다. 브라우저 OneDrive와 Office 데스크톱의 OneDrive 파일 열기는 차단됐다.
> - 다만 이 상태에서는 Copilot이 만든 파일과 업로드한 파일의 열기·웹 편집·다운로드가 모두 막혔다. 결과적으로 "업로드만 허용"하는 정책이다.
> - graph·substrate 호스트까지 같은 식으로 경로를 좁히면 파일 전송은 되지만 Copilot 대화 자체가 실패했다.
> - 파일을 열 수 있도록 `/_api/v2.0/shares/` 등을 추가로 열면, Copilot이 만들지 않은 기존 OneDrive 파일도 Copilot 화면에서 열렸고 Outlook 웹에서 OneDrive 파일을 복사본으로 첨부할 수 있었다.
> - 경로 정책은 SharePoint 트래픽을 복호화해야만 동작한다. SharePoint를 복호화 제외로 두면 경로 판정이 0건이었고 OneDrive 웹이 그대로 열렸다.

## 0. 환경

클라이언트의 직접 인터넷 연결을 끊고 모든 트래픽이 프록시 1대를 거치게 했다. 실제 SWG 대신 mitmproxy 애드온 스크립트로 호스트 차단, 경로 허용, 헤더 삽입 정책을 단계별로 바꿔 가며 적용했다.

| 항목 | 값 |
|---|---|
| 클라이언트 | CL-COPILOT01, Windows 11 25H2, 로컬 계정. 폐쇄 스위치(10.20.20.11/24, 게이트웨이·DNS 없음), WinINET·WinHTTP 프록시만 설정. Entra 가입·기기 등록 없음 |
| 프록시 | PROXY01, Windows Server 2025, mitmproxy 12.3.1(10.20.20.1:3128). 단계별 스크립트로 정책 전환, 요청별 로그(TSV) 기록 |
| 테넌트 | 실제 M365 테넌트. 테스트 계정과 더미 파일만 사용(Keyword `BLUEHERON-7731`, 분기 예산 100/120/90) |
| 클라이언트 버전 | Microsoft 365 Apps 16.0.20625.20108(Current Channel), OneDrive 26.212.1029.0006, Teams 26288.2004.5269.3420 |
| 시험 대상 | Copilot 앱, Copilot 웹, Edge 사이드바 Copilot, Office 데스크톱(Word·Excel·PowerPoint), OneDrive 웹·동기화 앱, Teams, Outlook 웹 |

| 단계 | 정책 | 목적 |
|---|---|---|
| Stage 0 | 복호화 없이 통과 | 기준선(호스트 수준) |
| Stage 1 | 로그인 도메인만 복호화 + TRv2 헤더 삽입 | 프록시 방식 TRv2 확인 |
| Stage 2 | SharePoint·Graph·Substrate·Copilot·Office 호스트 복호화 | 동작별 URL·메서드 수집 |
| Stage 3 | `{tenant}-my.sharepoint.com` 호스트 전체 차단(CONNECT 403) | 호스트 차단 시 영향 |
| Stage 4 | 같은 호스트를 복호화하고 `^/personal/[^/]+/_api/v2.0/drive`만 허용, 나머지 403 | 업로드 경로만 허용 |
| Stage 4-strict | Stage 4 + graph·substrate도 업로드 관련 경로만 허용 | 공용 호스트까지 좁힐 때 영향 |
| Stage 5 | Stage 4 + `/_api/v2.0/shares/*/driveItem`, `/personal/*/_api/v2.1/shares/`, `/:x:/g/personal/` 허용 | 파일 열람 경로 추가 시 영향 |
| V17 | Stage 4 규칙 그대로, SharePoint만 복호화 제외 | SWG에서 M365를 복호화 예외로 둔 상황 |

단계마다 같은 더미 파일로 시나리오를 수행하고 화면과 프록시 로그를 대조했다. 프록시 차단 응답은 403 본문에 `Blocked by lab proxy: <규칙명>`을 넣어 어느 규칙에 걸렸는지 화면에서 바로 보이게 했다.

## 1. Copilot 파일 업로드 호출 흐름

Stage 2에서 복호화한 로그로 확인한 업로드 순서다. Copilot 앱과 웹이 같았다.

1. `GET graph.microsoft.com/v1.0/me/drive/special/copilotuploads` — 업로드 폴더 조회
2. `POST graph.microsoft.com/v1.0/me/drive/special/copilotuploads:/{file}:/createUploadSession` — 업로드 세션 생성. 같은 이름이 있으면 409를 받고 이름을 바꿔 다시 요청
3. `PUT {tenant}-my.sharepoint.com/personal/{user}/_api/v2.0/drive/items/{itemId}/uploadSession` — 파일 본문 전송, 201
4. `POST substrate.office.com/searchservice/api/v1/unfurl`, `GET graph.microsoft.com/v1.0/drives/{driveId}/items/{itemId}` — 첨부 파일 정보 조회
5. `POST cr.m365copilotapp.svc.cloud.microsoft/hwav2/chat`, `substrate.office.com/m365Copilot/Chathub/{id}`(WebSocket) — 질문과 응답

파일 본문은 3단계에서 사용자 OneDrive로 올라간다. Copilot 앱도 파일을 첨부할 때 OneDrive(회사 또는 학교)에 복사본을 보낸다고 안내한다. `substrate.office.com/search/api/v1/`은 업로드 전용이 아니라, 페이지를 열 때부터 호출되는 검색·추천 API(userconfig, suggestions, recommendations)였다.

## 2. Stage 3 — OneDrive 호스트 전체 차단

`{tenant}-my.sharepoint.com`을 CONNECT 단계에서 막았다. 1~2단계(graph)는 200으로 통과했지만, 3단계 PUT이 SharePoint로 가지 못해 업로드가 실패했다.

![Stage 3 — Copilot 앱 업로드 실패](/assets/images/m365-copilot-upload-url-lab/01-st3-app-upload-fail.jpg)

| 동작 | 결과 |
|---|---|
| Copilot 앱 업로드 | 실패: "파일을 업로드하는 중 오류가 발생했습니다. 다시 시도하세요." |
| Copilot 웹 업로드 | 실패(같은 문구) |
| 생성 파일 열기·웹 편집·다운로드 | 실패(ERR_FAILED) |
| 브라우저 OneDrive | 차단(ERR_TUNNEL_CONNECTION_FAILED) |
| Excel 데스크톱 OneDrive 파일 열기 | 통합 문서가 열리지 않음, 오류 문구 없음 |

OneDrive를 호스트 단위로 막으면 Copilot 파일 업로드도 같이 막힌다.

## 3. Stage 4 — 업로드 경로만 허용

SharePoint를 복호화하고 `/personal/*/_api/v2.0/drive` 경로만 허용했다. graph·substrate 호스트는 경로 제한 없이 열어 두었다.

### 3-1. 되는 것

Copilot 앱과 웹 모두 업로드 후 응답이 정상이었다. 로그에서 업로드 PUT이 201로 허용된 것을 확인했다.

![Stage 4 — Copilot 앱 업로드 성공, 응답 정상](/assets/images/m365-copilot-upload-url-lab/02-st4-app-upload-ok.jpg)

![Stage 4 프록시 로그 — 업로드 PUT 201 허용, 차단 경로 집계](/assets/images/m365-copilot-upload-url-lab/03-st4-proxy-log-put201.jpg)

로그 아래쪽 집계를 보면 `/_api/v2.0/shares/...`, `/:x:/g/personal/...`가 403으로 막혔다. 이 경로가 아래 "안 되는 것"의 원인이다.

### 3-2. 안 되는 것

| 클라이언트 | 동작 | 결과 | 막힌 경로 |
|---|---|---|---|
| Copilot 앱 | 업로드한 파일 카드 열기 | "파일을 표시할 수 없습니다. Word에서 열어 보세요." | `/_api/v2.0/shares/{id}/driveItem` 403 |
| Copilot 앱·웹 | 생성 파일 열기·웹 편집·다운로드 | 파일은 생성되지만 카드 없이 링크만 표시, 링크는 403 | `/:x:/g/personal/...` 403 |
| Edge 사이드바 | 생성 파일 웹 편집·다운로드 | 불가 | `/:x:/g/personal/...` 403 |
| OneDrive 웹 | 접속 | 불가. 이미 열려 있던 탭은 브라우저 캐시 화면이 남음 | `onedrive.aspx` 등 403 |
| OneDrive 동기화 앱 | 처음 연결 | 오류 0x8004de40 | `/_api/web/DefaultDocumentLibrary/ID` 403 |
| Office 데스크톱 | OneDrive 파일 열기 | Excel·PowerPoint "요청한 정보를 다운로드할 수 없습니다.", Word "…을(를) 열 수 없습니다." | `cellstorage.svc`, 파일 경로 403 |
| Teams | 채팅 첨부 파일 열기 | 불가(업로드·전송은 됨) | 파일 보기 경로 403 |
| Teams | Teams 안 OneDrive 앱 | 불가 | `/_layouts/15/filebrowser.aspx` 403 |
| Outlook 웹 | OneDrive 파일 복사본 첨부 | 진행이 멈춤 | `/_api/v2.0/shares/{id}/` 403 |

![Stage 4 — 업로드한 파일 카드를 열면 "파일을 표시할 수 없습니다"](/assets/images/m365-copilot-upload-url-lab/04-st4-uploaded-card-fail.jpg)

![Stage 4 — Edge 사이드바에서 만든 파일 링크를 열면 403](/assets/images/m365-copilot-upload-url-lab/05-st4-created-link-403.jpg)

![Stage 4 — Excel 데스크톱에서 OneDrive 파일 열기 실패](/assets/images/m365-copilot-upload-url-lab/06-st4-excel-desktop-fail.jpg)

반대로 Office 데스크톱 Copilot 사이드바는 두 시나리오 모두 동작했다. OneDrive에 동기화되지 않은 로컬 파일을 열어 수정을 요청하는 경우와, 새 문서에서 사이드바에 파일을 첨부해 내용을 작성하는 경우다. 사이드바 첨부 파일도 `copilotuploads` → `uploadSession` PUT 경로로 처리돼 허용 범위에 들어갔다. Copilot이 별도의 새 파일을 만드는 기능은 세 앱 모두 정책 적용 전부터 없었다.

Teams 채팅 첨부 업로드도 통과했다. 업로드 경로가 `/personal/{user}/_api/v2.0/drive/root:/Microsoft Teams 채팅 파일/{file}:/content`로, 허용한 경로 패턴에 포함되기 때문이다. 허용 경로는 Copilot 전용이 아니다.

### 3-3. graph·substrate까지 경로를 좁힌 경우(Stage 4-strict)

graph는 `/v1.0/me/drive/special/copilotuploads…`, substrate는 `/search/api/v1/…`만 허용하고 두 호스트의 나머지 경로를 막았다. 파일 전송(createUploadSession 200, uploadSession PUT 200)은 됐지만 Copilot 대화 자체가 실패했다. 파일 없이 "1+1은 얼마야?"만 물어도 같은 오류가 났다.

![Stage 4-strict — 파일 없이 일반 대화도 실패](/assets/images/m365-copilot-upload-url-lab/07-strict-chat-fail.jpg)

![Stage 4-strict 프록시 로그 — 업로드 PUT 허용, Chathub·unfurl 403](/assets/images/m365-copilot-upload-url-lab/08-strict-proxy-log.jpg)

대화에 필요한 `substrate.office.com/m365Copilot/Chathub`과 `/searchservice/api/v1/unfurl`이 막혔기 때문이다. graph와 substrate는 Outlook·Teams 등도 쓰는 공용 호스트라, 업로드 경로만으로 좁히는 것은 현실적이지 않다.

## 4. Stage 5 — 파일 열람 경로 추가 허용

Stage 4에서 막힌 파일 열기를 풀기 위해 아래 경로를 추가로 열었다.

- `/_api/v2.0/shares/*/driveItem`
- `/personal/*/_api/v2.1/shares/`
- `/:x:/g/personal/`

| 클라이언트 | 동작 | 결과 |
|---|---|---|
| Copilot 앱·웹 | 생성 파일 열기·웹 편집 | 가능. 공유 링크가 아니라 `/_api/v2.0/shares/{id}/driveItem`으로 열려 Word·PowerPoint도 열림 |
| Copilot 앱·웹 | 다운로드 | Excel·PowerPoint는 가능. Word는 `/_layouts/15/download.aspx`로 이동해 403 |
| Copilot 앱 | 업로드한 파일 카드 열기 | 가능 |
| Copilot 앱 | 기존 OneDrive 파일 열기(Copilot이 만들지 않은 파일) | 가능 |
| Copilot 앱 | 데스크톱 앱에서 열기 | 불가(`Doc.aspx` 403) |
| Edge 사이드바 | 생성 파일 웹 편집(새 탭) | 불가. `/:w:/g/` 403, `/:w:/`까지 열어도 SharePoint 쿠키가 없으면 `Authenticate.aspx` 403 |
| OneDrive 웹·동기화 앱 | 접속·동기화 | 불가 |
| Office 데스크톱 | OneDrive 파일 열기 | 불가 |
| Outlook 웹 | OneDrive 파일 링크·복사본 첨부 | 가능 |
| Teams | 채팅 첨부 파일 열기, Teams 안 OneDrive 앱 | 불가 |

Copilot에 OneDrive 폴더의 기존 파일을 찾아 달라고 하자 Copilot 화면 안의 웹 Excel로 열렸다. 추가로 연 `shares/driveItem` 경로는 Copilot이 만든 파일 전용이 아니다.

![Stage 5 — Copilot이 만들지 않은 기존 OneDrive 파일이 Copilot 화면에서 열림](/assets/images/m365-copilot-upload-url-lab/09-st5-existing-onedrive-file.jpg)

Outlook 웹에서는 OneDrive 파일 선택 창이 열리고 복사본 첨부가 됐다. OneDrive 웹을 막아도 메일 첨부로 OneDrive 파일 내용을 옮길 수 있는 경로가 생긴다.

![Stage 5 — Outlook 웹에서 OneDrive 파일 복사본 첨부 성공](/assets/images/m365-copilot-upload-url-lab/10-st5-outlook-copy-attach.jpg)

Word 다운로드는 추가 경로를 열어도 `download.aspx`에서 막혔다.

![Stage 5 — Word 복사본 다운로드는 download.aspx 403](/assets/images/m365-copilot-upload-url-lab/11-st5-word-download-403.jpg)

![Stage 5 프록시 로그 — 경로별 허용·차단 집계(일부)](/assets/images/m365-copilot-upload-url-lab/12-st5-proxy-log.jpg)

## 5. V17 — SharePoint를 복호화하지 않으면

Stage 4 규칙은 그대로 두고 SharePoint만 복호화 대상에서 뺐다. 프록시는 CONNECT 터널만 보게 되어 경로를 알 수 없다. 결과는 경로 판정 0건이었고, OneDrive 웹과 공유 링크가 모두 열렸다.

Microsoft는 M365 트래픽의 TLS 복호화를 권장하지 않고, Optimize·Allow 범주 엔드포인트는 TLS break and inspect와 호환되지 않는다고 안내한다. 실제 SWG에서 M365가 복호화 예외로 잡혀 있다면, 경로 기반 정책은 설정해도 적용되지 않는다. 반대로 경로 정책을 쓰려면 Microsoft 권장과 반대로 SharePoint를 복호화해야 하고, 그에 따른 앱 오류를 감수해야 한다.

## 6. TRv2 헤더(Stage 1)

로그인 도메인만 복호화하고 TRv2 헤더(`sec-Restrict-Tenant-Access-Policy`)를 삽입했다. 자사 테넌트 Copilot은 정상이었고, 개인 Microsoft 계정과 다른 테넌트 회사 계정의 로그인은 차단됐다. TRv2 동작 자체는 앞서 정리한 [TRv2 실측 글](/iam/m365-trv2-tenant-restrictions/)과 [유니버설 TRv2 글](/iam/m365-trv2-universal-gsa/)에서 다뤘다.

## 7. 정리

| 정책 | Copilot 업로드 | Copilot 파일 열람 | OneDrive 직접 접근 | 부작용 |
|---|---|---|---|---|
| 호스트 전체 차단 | 불가 | 불가 | 차단 | Copilot 업로드 불가 |
| 업로드 경로만 허용 | 가능 | 불가 | 차단 | Teams 첨부 업로드도 같이 통과 |
| graph·substrate까지 경로 제한 | 전송만 됨 | 불가 | 차단 | Copilot 대화 자체 불가 |
| 열람 경로 추가 허용 | 가능 | 대부분 가능(Word 다운로드 제외) | 웹·동기화는 차단 | Copilot·Outlook 웹으로 기존 OneDrive 파일 접근 가능 |
| SharePoint 복호화 제외 | 가능 | 가능 | 허용 | 경로 정책 미적용 |

- 업로드 경로만 여는 방식은 이름 그대로 "업로드만 허용"이다. Copilot이 만든 파일을 사용자가 열거나 받아 가는 시나리오는 이 방식으로 충족되지 않는다.
- 열람까지 허용하려면 `shares` 계열 경로를 열어야 하고, 이 경로는 일반 OneDrive 파일에도 쓰인다. "OneDrive 직접 접근 차단"의 범위가 사실상 OneDrive 웹·동기화 앱으로 줄어든다.
- 허용 경로는 Copilot 전용 경로가 아니라 OneDrive API 경로다. 같은 경로를 쓰는 다른 M365 기능도 함께 통과한다.
- 경로 정책은 SharePoint 복호화가 전제다. 현장 SWG의 M365 복호화 예외 설정을 먼저 확인해야 한다.
- 관찰한 URL은 클라이언트 업데이트로 바뀔 수 있다. 경로 기반 정책은 버전이 바뀔 때마다 재검증이 필요하다.

## 8. 이번 범위에서 확인하지 못한 것

- 다른 사용자가 공유한 파일 열기: 시험용 두 번째 계정이 필요해 미실측
- Outlook 웹 링크 첨부(Stage 4): 미실측
- 실제 SWG 제품의 와일드카드·하위 경로 매칭 방식: mitmproxy 정규식으로 재현한 것이라 제품별 동작은 별도 확인 필요
- Entra 가입·기기 등록된 단말: 이번 클라이언트는 로컬 계정 + "이 앱에만 로그인" 상태

## 참고 문서

- [Microsoft 365 network connectivity principles](https://learn.microsoft.com/microsoft-365/enterprise/microsoft-365-network-connectivity-principles)
- [Managing Microsoft 365 endpoints](https://learn.microsoft.com/microsoft-365/enterprise/managing-office-365-endpoints)
- [Network intermediation for Microsoft 365](https://learn.microsoft.com/microsoft-365/enterprise/network-intermediation)
- [Microsoft 365 URLs and IP address ranges](https://learn.microsoft.com/microsoft-365/enterprise/urls-and-ip-address-ranges)
