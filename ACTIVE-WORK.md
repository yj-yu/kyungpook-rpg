# ACTIVE WORK

## RIG-004 / QA-001 P0 — 2026-12-06, verify
- 기준 main 7ac3118ed7f3b5d16e6eebf0e3902385fc1e47ed, 열린 PR 0. [Pages 47616477832](https://github.com/yj-yu/kyungpook-rpg/actions/runs/47616477832) build/deploy 성공(동일 SHA, QA 합격과 별개). 이전 정상 공개 SHA 873687e2f63d8b0da21cf405555a499f7573c30a, Pages 47609485603.
- [QA 47616477871](https://github.com/yj-yu/kyungpook-rpg/actions/runs/47616477871): bundled server regression 및 실제 PC/mobile avatar-browser PASS, skinCount=10/attached/hidden/wardrobe persisted. PC 실제 E 탑승 및 정차 하차 성공(9.18m, landed, blocked=false, occupied=false). 모바일은 입력 이전 tests/starter-entry.js:21에서 카드/열린 dialog 해제 대기 5000ms 초과. 실제 원인(카드 종류 또는 modal/부하)은 로그만으로 확정 불가. 차량 패치 실패로 단정하지 않음.
- 변경: 기존 starter-entry.js 실패 진단에 단계, 카드 제목/hidden, 열린 dialog ID/제목, 역할 단계, HUD/버튼 표시 상태, 로딩/초점, 페이지 오류 추가. 기존 대기 시간/단언/입력/실제 검사와 워크플로 유지. JS 구문, 모의 상태 확인 5개 및 기존 검사문 동일성 확인. 변경 SHA는 이 파일의 Git history 참조.
- 로컬 git DNS 제한으로 실제 실패 재현 불가. 캡처 artifact 15973089892 등록은 확인했으나 직접 열람 미실시. 새로운 검사/Pages 결과, 실제 주행, 두 클라이언트, 실기기 FPS 미확인.
- 다음 한 가지: 새 QA의 starter failure state로 입력 전 UI 차단 원인을 확인하고 재현 후 최소 수정. 이미 통과한 검사 반복 변경 금지, 추가 학교 전파 보류.
- 보호: 지도, 학교 설정/저장키, 엔진/차량 물리/네트워크, 기존 검사 강도, 스케줄. 게임 코드 변경 없음.
