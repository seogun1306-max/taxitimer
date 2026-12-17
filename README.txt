택시타이머 GitHub Pages 업데이트

포함 내용
- index.html: 업로드한 원본 HTML의 기존 기능을 유지하면서 웹앱 아이콘 연결 및 공용 패치노트 읽기/내보내기 기능을 반영했습니다.
- favicon.ico, favicon-16.png, favicon-32.png: 브라우저 파비콘
- apple-touch-icon.png: iPhone 홈 화면 아이콘
- icon-192.png, icon-512.png, icon-1024.png: 웹앱 아이콘
- site.webmanifest: PWA 표시 이름 및 아이콘 설정
- patch-notes.json: 모든 방문자가 공통으로 읽는 패치노트 데이터

GitHub에 올리는 방법
1. 이 압축 파일의 모든 파일을 기존 GitHub Pages 저장소에서 index.html이 있는 루트 폴더에 업로드합니다.
2. 기존 index.html과 site.webmanifest는 이 파일로 교체하고, 아이콘 파일과 patch-notes.json을 같은 위치에 둡니다.
3. GitHub에 커밋한 뒤 Pages 배포가 완료되면 모든 방문자가 같은 patch-notes.json을 읽습니다.

패치노트 업데이트 방법
1. 웹앱 설정 > 패치노트 관리자에서 관리번호를 입력합니다.
2. 패치노트를 추가/수정/삭제하고, 현재 버전을 바꿉니다.
3. '공유용 patch-notes.json 내보내기' 버튼을 누릅니다.
4. 내려받은 patch-notes.json을 GitHub 저장소 루트의 기존 patch-notes.json에 덮어쓰고 커밋합니다.
5. GitHub Pages가 배포되면 모두에게 같은 패치노트가 표시됩니다.

중요
GitHub Pages는 정적 호스팅이므로 방문자 브라우저의 관리자 편집 내용이 GitHub 파일에 자동으로 기록될 수 없습니다. 서버나 데이터베이스 없이 전 사용자에게 자동 동기화할 수는 없습니다. 이 버전은 별도 서버/비밀키 없이 안전하게 공유되도록 JSON 파일을 GitHub에 커밋하는 방식입니다.

기존 패치노트 데이터
이전에 저장한 패치노트는 localStorage에 있었기 때문에 작성한 브라우저에만 존재합니다. 이 업데이트를 기존 관리자 브라우저에서 처음 열었을 때, 아직 공유 파일이 게시된 적이 없다면 그 브라우저의 기존 패치노트를 임시로 복구해 보여줍니다. 반드시 JSON 내보내기 후 GitHub에 커밋해야 다른 사용자도 볼 수 있습니다.
