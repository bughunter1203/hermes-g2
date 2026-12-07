---
type: 감시노트
created: 2026-12-07
status: 미읽음
topic: Even G2 플랫폼 주간 변화
previous: 2026-11-30-even-platform-watch.md
tags: [감시, even-g2, hermes]
---
# Even G2 플랫폼 주간 감시 2026-12-07

## 한 줄 요약
변화 있음: evenhub-cli 0.3.1 릴리스(2026-12-04, Widget 검증 중심), everything-evenhub 에 SDK 0.0.14 롱프레스·컨텍스트 메뉴 문서 커밋 ff9d3b9(2026-12-04, PR #43) 반영. SDK 0.0.16 은 그대로.

## 우리 앱에 영향이 있는 것 (있을 때만)
- PR #43 문서 병합(ff9d3b9: 컨텍스트 메뉴, 탭 후 롱프레스, 텍스트 밝기; handle-input·glasses-ui·sdk-reference 등 8개 파일) → 우리 입력 처리(롱프레스 소유권, 이슈 #27 관련)가 문서 기준과 맞는지 대조할 근거가 생김 → 다음 입력 관련 작업 때 handle-input/SKILL.md 와 대조할 것.
- CLI 0.3.1 은 `evenhub pack` 이 Widget 매니페스트를 검증하고 Widget `data`/`notify` 에 HTTPS endpoint·interval(≥60초)을 요구 → Widget 을 쓰지 않으면 영향 없음 → 현 패키징은 변경 불필요, CLI 업그레이드 시 pack 만 한 번 돌려 볼 것.

## (a) SDK·CLI
- SDK `@evenrealities/even_hub_sdk`: 변화 없음 (확인값: 0.0.16 / 2026-09-24T09:12:37Z). 근거: `npm view`.
- CLI `@evenrealities/evenhub-cli`: 0.2.0 → 0.3.1 (2026-12-04T04:23:38Z; 0.3.0 도 사이에 존재). `npm pack` 으로 두 버전을 받아 README Changelog 확인. 인용:
  - 0.3.1: "Widget `data` and optional `notify` each declare an HTTPS `endpoint` and an integer `interval` of at least 60 seconds. Private HTTPS hosts are valid." / "Widget data requests support POST with body mappings."
  - 0.3.0: "`evenhub pack` validates Widget manifests, layouts and bindings before writing the package, using the same published-package rules as the backend."
  - 패키지 diff: README, main.js, ehpk/pkg(wasm 포함), package.json 변경. CLI 는 d.ts export 가 없어 export diff 는 해당 없음.

## (b) everything-evenhub 이슈·PR·커밋
- 커밋(`git clone --depth 30`): 기준선 c0b13df(2026-11-28) 이후 1건. 최신 ff9d3b9 (2026-12-04, Lesenmiao "David" Yu) "docs: SDK 0.0.14 contextual menu, tap then long press, text brightness (#43)". 8개 파일, +348/-27. 즉 PR #43 은 병합됨.
- 이슈·PR 목록: 확인 실패: `curl -sL` 로 github.com 이슈·PR 페이지 요청 시 "GitHub access to this repository is not enabled for this session" 응답(프록시 차단). 이슈별 코멘트도 같은 이유로 못 봄.
- WebSearch 로 한 번 시도(스니펫만, 갱신 시각 없음, 신뢰도 낮음):
  - #29 `evenhub init` 이 오래된 app.json 기본값을 생성한다는 이슈(CLI 0.2.0·0.3.1 에서 min_sdk_version "0.0.16" 으로 쓰인다는 보고, #33 은 중복 처리). 우리 app.json 의 min 값과 무관한지는 미확인.
  - #24(iOS 알림 릴레이)는 Even 측이 계획 범위 밖이라며 닫음, #22(심박·R1)도 범위 밖이라는 답변, #28(BLE) 은 Even 측이 요청 접수했다고 답변, #44(near-field 팝업) 신규로 보임.
  - #26 은 SDK 0.0.16 에서 확인했다는 코멘트가 있음. #16·#11·#21 은 열린 상태로 보임. 모두 Even 측 해결 답변은 확인 못 함.
  - #9·#18·#20·#27·#36·#41 은 검색에 안 잡혀 상태 미확인.

## (c)(d) 블로그·Even Day·Even App·지원 문서
이 샌드박스에서 닿지 않는 출처. Firecrawl 감시기(월 08:30 KST)가 맡는다. Even Realities App 2.5.0 릴리스 여부도 그쪽에서 확인 필요.

## 다음 주 기준선
- SDK 0.0.16 (2026-09-24), CLI 0.3.1 (2026-12-04)
- everything-evenhub 마지막 커밋 ff9d3b9 (2026-12-04), PR #43 병합됨
- 이슈: 직접 확인 실패 — 검색 스니펫 기준 #29·#44 신규 인지, 나머지 기준선 유지
