---
type: 감시노트
created: 2026-11-30
status: 미읽음
topic: Even G2 플랫폼 주간 변화
previous: 2026-11-23-even-platform-watch.md
tags: [감시, even-g2, hermes]
---
# Even G2 플랫폼 주간 감시 2026-11-30

## 한 줄 요약
변화 있음: everything-evenhub 에 새 커밋 c0b13df(2026-11-28, PR #52)로 Widgets·독립 알림(notify) 스킬이 추가됨. SDK 0.0.16·CLI 0.2.0 은 그대로. 이슈·PR 갱신은 7주째 확인 실패.

## 우리 앱에 영향이 있는 것 (있을 때만)
- Widgets(선언형 Dashboard Card/Expanded)와 notify(독립 POST 폴링, `receivedIds` 확인응답) 문서화 → 플러그인과 별개로 대시보드·알림 경로가 생겼고, 알림은 Even Realities App 2.5.0+ 와 SDK 0.0.16+ 를 요구하며 시뮬레이터로는 검증 불가(설치 빌드 필요) → 헤르메스 알림 푸시 용도로 쓸 수 있는지 검토 항목으로 올릴 것을 권한다(현 코드는 변경 불필요).
- notify 백엔드는 `X-EvenHub-Device-SN` 으로만 안경을 식별하고 자동 Authorization 이 없음 → 쓰게 된다면 사용자 인증은 바인딩 코드 방식으로 자체 설계해야 함 → 도입 전 보안 설계를 먼저 할 것.

## (a) SDK·CLI
변화 없음 (확인값: `@evenrealities/even_hub_sdk` 0.0.16 / 2026-09-24T09:12:37Z, `evenhub-cli` 0.2.0). 근거: `npm view`. 새 버전 없음, changelog·d.ts diff 해당 없음.

## (b) everything-evenhub 이슈·PR·커밋
- 커밋: 새 커밋 1건. 최신 c0b13df (2026-11-28, Lesenmiao "David" Yu) "feat(skills): add Widgets and independent notification workflows (#52)". 16개 파일, +280/-1. 내용: 스킬 15개로 확장(`widgets`, `notifications` 추가), README에 "Plugin 경험 + 선택적 Widget 경험" 설명 — 시뮬레이터는 Plugin만 미리보기, Widget은 폰 미리보기, 알림은 설치 빌드 필요. notify 선언 `{interval(≥60초), endpoint(HTTPS)}`, 앱이 POST 로 폴링, 본문은 `{"receivedIds":[…≤64]}` 만, 응답은 root `notification`(available/id/title/description). 기존 `timer`/`endpoint_notif` 키는 쓰지 말라고 명시. 이전 기준선 cb8321f(2026-10-21) 이후 이 1건만 존재(`git clone --depth 30` 확인).
- 이슈·PR·코멘트: 확인 실패: `curl -sL` 로 github.com/even-realities/everything-evenhub/issues, /pulls 요청 시 "GitHub access to this repository is not enabled for this session" JSON(프록시 차단). 이번에는 WebSearch 재시도를 생략함. #26·PR #43·#41 의 Even 측 답변 여부 미확인.

## (c)(d) 블로그·Even Day·Even App·지원 문서
이 샌드박스에서 닿지 않는 출처. Firecrawl 감시기(월 08:30 KST)가 맡는다. 단 위 커밋이 언급한 Even Realities App 2.5.0 릴리스 여부는 그쪽에서 확인 필요.

## 다음 주 기준선
- SDK 0.0.16 (2026-09-24), CLI 0.2.0
- everything-evenhub 마지막 커밋 c0b13df (2026-11-28)
- 이슈·PR: 기준선 유지 (#26 updated 2026-10-23, PR #43 미병합 — 미재확인)
