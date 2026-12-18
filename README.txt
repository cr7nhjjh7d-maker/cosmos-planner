하늘·바다·우주 플래너
======================

오늘 밤 하늘(달·별자리·달 없는 별 촬영 골든타임)과 일출·노을·물때, 출사 주의 체크리스트,
우주 스케일(행성별 나이·몸무게·빛의 속도)과 사진 일괄 스탬프·캡션을 한곳에 모은 플래너입니다.

■ 이 폴더에 있는 것
- index.html : 앱 전체가 들어 있는 한 파일(외부 요청 없음, 오프라인 동작)
- manifest.webmanifest, sw.js : 홈 화면에 설치(PWA)하고 오프라인으로 열기
- og-image.png (1200×630) : 공유 카드 미리보기
- robots.txt, sitemap.xml : 검색 노출
- icons/ : 앱 아이콘

■ 쓰는 법
1) 맨 위 ‘관측 설정’에서 날짜·시각·지역(한국 주요 도시 프리셋 또는 위도·경도 직접 입력)을 고릅니다.
   모든 시각은 한국 표준시(KST, UTC+9) 기준입니다.
2) ‘오늘 밤’ 탭: 달 위상·밝기·나이, 달이 뜨고 지는 시각, 달 없는 별 촬영 골든타임(천문야간 중 달이
   지평선 아래에 있는 시간), 위에서 올려다본 별자리 차트(동·남·서·북 별자리와 행성), 2026~2027 주요
   천문 현상 D-day, 폰·카메라 촬영 설정 치트시트와 500 법칙 셔터 계산을 봅니다.
3) ‘일출·물때’ 탭: 일출·일몰·낮 길이·태양 정오, 24시간 골든아워·블루아워·박명 타임라인,
   달의 나이로 보는 간이 물때, 출사 환경 주의 체크리스트(확인 항목), 공식 특보 바로가기를 제공합니다.
4) ‘우주·사진’ 탭: 행성별 내 나이·몸무게와 빛의 속도 거리 체험, 사진 최대 30장 일괄 편집——
   기본값은 GPS·EXIF를 지운 사본 저장, 토글을 켜면 사진 위에 보이는 장소·시각·문구 스탬프를 넣어
   저장합니다. 색감·여백 분석으로 위치·글씨색·문구 3개를 추천하고 인스타/X 캡션을 만들어 주며,
   음성(지원 브라우저)이나 입력칸으로 스탬프 항목을 켜고 끌 수 있습니다. ZIP 일괄 다운로드,
   출사 기록장(JSON 백업/복원)을 지원합니다.
5) 하단 ‘⚙️ 화면 설정’에서 테마(라이트·다크·세피아), 언어(한국어·English·日本語·中文),
   글자 크기, 화면 여백을 바꿀 수 있습니다.

■ 개인정보
- 사진은 이 기기(브라우저) 안에서만 처리되며 어디로도 전송되지 않습니다. 원본 파일은 절대 덮어쓰지 않고
  편집한 사본만 새로 저장합니다.
- 불러온 사진과 저장할 사본에서는 GPS·EXIF 정보가 항상 제거됩니다. 스탬프를 켜면 장소·시각이 사진 위에
  보이는 글씨로 들어갑니다.
- 입력·체크리스트·기록장은 이 브라우저(localStorage)에만 저장됩니다. 회원가입·광고·추적 스크립트·외부 API 호출이 없습니다.
- 음성 인식은 브라우저·운영체제 기능이며, 브라우저에 따라 음성이 인식 서비스로 전달될 수 있습니다.

■ 알아 둘 점
- 천문 계산(일출·일몰·월출·월몰·박명·골든아워·행성·유성우 등)은 근사 계산이며 실제와 몇 분~수십 분 차이가 날 수 있습니다.
- 날씨·특보·해상·조수 정보는 기상청·국립공원공단·해양수산부·국립해양조사원의 공식 안내를 확인하세요.
- 출사와 야간 이동 시 주의할 점을 확인하고 판단하는 일은 이용자 본인의 책임입니다. 체크리스트는 위험을 없애 주지 않습니다.
- 음성 스탬프 제어는 사진 속 피사체나 사람을 지우는 기능이 아닙니다.
- 천문 현상 일정·시각은 한국천문연구원·IMO·NASA 등 공개 자료를 정리한 참고 정보입니다. (기준일 2026-12-19)

■ 직접 열기
- 이 폴더를 정적 호스팅(GitHub Pages 등)에 올리면 그대로 동작합니다.
- 서비스워커(PWA)는 https 또는 localhost에서만 켜집니다.

────────────────────────────────
English
- Sky · Sea · Space Planner: tonight's moon phase, moonrise/moonset, moonless stargazing golden time,
  an all-sky constellation chart, 2026–2027 astronomical events countdown, sunrise/sunset/magic hours,
  a quick tide guide, a shoot-day hazard checklist with links to official advisories, cosmic scale
  (age/weight on other worlds, light-speed travel times), and batch photo stamping/captions with ZIP export.
- Photos are processed only on your device. Originals are never overwritten; GPS/EXIF is always removed
  from saved copies. Voice stamp control uses the browser's Speech Recognition API when available and is
  not an object eraser.
- Astronomical calculations are approximations (minutes to tens of minutes may differ). Always check
  official advisories from KMA, KNPS, MOF and KHOA; judging conditions on site is the user's responsibility.
- Fully offline single file, PWA installable, four languages (ko/en/ja/zh), light/dark/sepia themes.
  No sign-up, no tracking, no external requests. Reference as of 2026-12-19.
