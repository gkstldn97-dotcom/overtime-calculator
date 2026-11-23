# 야근시간 계산기

야근·특근 기록을 입력하면 초과근로수당 양식(.xlsx)으로 내려받을 수 있는 웹 앱입니다.

- 앱 주소: https://gkstldn97-dotcom.github.io/overtime-calculator/
- iPhone **Safari**에서 주소를 열고 공유 → **홈 화면에 추가**를 누르면 앱처럼 전체 화면으로 실행됩니다.
- 입력한 기록은 기기 브라우저 저장소(localStorage)에만 저장되며 서버로 전송되지 않습니다.
- 설정에서 사원명·회사명·파일명을 넣으면 요약문과 엑셀 상단, 파일명에 함께 반영됩니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 본체(단일 파일, 외부 의존 없음) |
| `manifest.webmanifest` | 홈 화면 앱 매니페스트 |
| `sw.js` | 오프라인 사용을 위한 서비스워커 |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | 홈 화면 아이콘 |
