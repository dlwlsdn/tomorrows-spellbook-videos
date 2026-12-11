# 내일의 마도서 · 플레이 영상

공개 허용된 플레이 영상과 정적 재생 페이지를 보관하는 영상 전용 저장소입니다.

Mac 개발 빌드의 자동 입력 플레이이며 무음 약 30초입니다. 개발용 측정 도구가 약 10초마다 전투를 리셋합니다.

## 구성과 게시

- `site/videos/tom-45/`: 모바일 재생 제어·인라인 재생을 지원하는 영상 페이지와 원본 H.264 MP4.
- 영상: 1280×720, 30.148021초, 22,989,011 bytes. SHA256: `5911403c0cd3df67d1b27b20c0124c4e4182b4979f22047b47dc955ecf10204a`.
- PR에서는 영상 무결성 검사만 실행합니다. GitHub Pages의 Source를 GitHub Actions로 설정한 뒤, `Gameplay video Pages`를 main에서 수동 실행해야 `site/`만 게시됩니다.
- 배포 전 예상 경로: `https://dlwlsdn.github.io/tomorrows-spellbook-videos/videos/tom-45/`. 실제 게시와 공개 재생 검증은 별도로 확인합니다.

로컬 확인: `python3 -m http.server 8765 --directory site` 실행 후 `http://localhost:8765/videos/tom-45/`에서 재생합니다.
