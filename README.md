# 고양이의 모험 (Cat's Adventure)

빌드가 필요 없는 정적 사이트입니다. 모든 CSS/JS/그래픽이 `index.html` 한 파일에 들어 있어 경로 문제가 없습니다.

## GitHub Pages 배포
1. 이 폴더의 파일을 저장소 **루트**에 올립니다 (index.html, .nojekyll, database.rules.json).
2. 저장소 Settings > Pages > Source: `Deploy from a branch`, Branch: `main` / `/ (root)` > Save.
3. 잠시 후 `https://<사용자명>.github.io/<저장소명>/` 으로 접속합니다.

## Firebase 설정 (필수)
- Authentication > 로그인 방법: **이메일/비밀번호** 사용 설정
- Authentication > 설정 > 승인된 도메인: `<사용자명>.github.io` 추가
- Realtime Database > 규칙: `database.rules.json` 내용을 붙여넣고 게시
