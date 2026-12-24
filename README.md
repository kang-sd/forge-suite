# Forge Suite 정적 사이트 (GitHub Pages)

Forge 시리즈 크롬 확장프로그램 6종 전용 **개인정보처리방침** 및 **원격 CSS 셀렉터 JSON** 호스팅 폴더입니다.
기존 `seoung-do`(`jemifer-canvas.web.app`)와 완전히 분리된 독립 주소(`https://kang-sd.github.io/forge-suite/`)를 사용합니다.

## 포함 파일
- `.nojekyll` — GitHub Pages Jekyll 변환 비활성화 (JSON/HTML 원본 서빙 보장)
- `index.html` — 6종 확장 공식 안내 및 개인정보처리방침 링크 허브
- `config/sd-selectors.json` — 6종 공용 Gemini CSS 셀렉터 정적 설정 (6시간 캐시)
- `privacy/` — 6종 확장 개인정보처리방침 HTML
  - `canva-lite.html`
  - `miricanvas-sd.html`
  - `noteforge.html`
  - `storyforge.html`
  - `bookforge.html`
  - `pageforge.html`

## GitHub Pages 최초 게시 (3단계)
1. GitHub(`kang-sd`)에 **`forge-suite`** 라는 이름의 **Public** 저장소를 새로 생성합니다.
2. 이 `site/` 폴더 안의 파일들을 저장소 루트(`main` 브랜치)에 업로드(푸시)합니다.
   ```powershell
   cd E:\Projects\Extensions\site
   git init -b main
   git add .
   git commit -m "chore: initial Forge Suite site (privacy + selectors)"
   git remote add origin https://github.com/kang-sd/forge-suite.git
   git push -u origin main
   ```
3. GitHub 저장소 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 저장합니다.
   - 1~2분 후 `https://kang-sd.github.io/forge-suite/` 및 `https://kang-sd.github.io/forge-suite/config/sd-selectors.json` 접속을 확인합니다.

## Gemini 화면 구조 변경 시 10초 응급 복구 방법
1. GitHub 웹에서 `config/sd-selectors.json`을 열고 연필(Edit) 아이콘을 클릭합니다.
2. `configVersion` 날짜를 올리고(예: `"2026.12.24.1"` → `"2026.12.25.1"`), 바뀐 CSS 선택자를 `selectors.gemini.<항목>` 배열 맨 앞에 추가합니다.
3. **Commit changes**를 누르면 1~2분 내 배포되며, 6종 확장의 `[🔄 셀렉터 동기화]` 또는 6시간 자동 갱신으로 즉시 반영됩니다.
   - ※ 확장 프로그램 자체의 기능·UI·버그 수정은 반드시 Chrome 웹스토어에 새 ZIP을 업로드해야 업데이트됩니다.
