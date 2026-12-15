# 반편성 결과 조회 (2027학년도)

새 학년도 반편성 결과를 개별 조회하는 정적 페이지입니다. GitHub Pages로 화면만 서빙하고,
실제 조회는 Google Apps Script 웹앱(`/exec`)의 `doPost` 엔드포인트가 처리합니다.

- 화면: `index.html` (정적 파일 1개, 빌드 없음)
- 조회 요청: `POST` + `Content-Type: text/plain;charset=utf-8` + JSON 본문
  (`{"clientId": "...", "input": {"grade": "...", "classNo": "...", "name": "...", "phoneTail": "...."}}`)
- 응답: `{"ok":true,"grade":"4","classNo":"1"}` 처럼 일치하는 1명의 배정 학년·반만 반환
- 실패: `MISMATCH`(불일치, 남은 시도 횟수) / `LOCKED`(연속 5회 실패 시 10분 제한) / `ERROR`

## 개인정보

이 저장소에는 학생 이름·연락처·명단 등 개인정보가 **한 글자도** 포함되어 있지 않습니다.
입력값은 서버에 저장되지 않으며, 조회에 쓰인 뒤 폐기됩니다.
