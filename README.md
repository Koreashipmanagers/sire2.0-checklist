# SIRE 2.0 Self-checklist (PWA)

## 폴더 구성
- index.html : 앱 본체 (기존 체크리스트 + 설치·업데이트 기능)
- manifest.webmanifest : 앱 이름, 아이콘, 색상
- sw.js : 오프라인 실행·자동 업데이트 담당
- icons/ : 앱 아이콘
- exceljs.min.js : 엑셀 추출 도구 (앱 안에 포함, 오프라인 동작)
- pdf.min.js, pdf.worker.min.js : 첨부 PDF를 엑셀용 이미지로 바꾸는 도구

## GitHub Pages로 올리기 (무료)
1. github.com 가입 후 오른쪽 위 + → New repository
2. 이름 예: sire2-checklist, Public 선택 → Create repository
3. "uploading an existing file" 클릭 → 이 폴더 안의 파일과 icons 폴더를 통째로 끌어다 놓기 → Commit changes
4. Settings → Pages → Branch를 main / (root) 로 선택 → Save
5. 1~2분 뒤 https://<아이디>.github.io/sire2-checklist/ 주소가 생김 → 이 주소를 선박에 배포

## 선박에서 설치
- Windows PC (Edge/Chrome): 주소 접속 → 오른쪽 아래 "앱 설치" 버튼 또는 주소창 오른쪽 설치 아이콘
- 안드로이드 (Chrome): 주소 접속 → "앱 설치" 버튼 또는 메뉴 → 홈 화면에 추가
- 아이폰/아이패드 (Safari): 공유 버튼 → 홈 화면에 추가

## 수정본 올릴 때
1. 바뀐 파일(index.html 등)을 새 파일로 교체해서 업로드 — 도구 파일(exceljs.min.js, pdf.min.js, pdf.worker.min.js)이 저장소에 있는지도 확인
2. sw.js 맨 위 VERSION 숫자를 하나 올림 (예: sire2-v1 → sire2-v2)
3. 선박 앱이 인터넷에 연결되면 "새 버전이 있습니다" 안내가 뜨고, 업데이트를 누르면 반영 (입력 내용 유지)
