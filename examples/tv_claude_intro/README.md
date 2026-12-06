# @tv_claude 홍보 쇼츠 – 10초 인트로 (HyperFrames)

- `index.html`: 1080×1920, 30fps, 10초. 훅(0–2.6s) → 방법 4단계 → 채널명 → 구독 CTA/루프.
- 폰트: `assets/fonts/`에 Noto Sans KR(500/700/800, OFL) TTF를 넣어야 합니다. (용량 때문에 저장소에는 미포함)
  `npm pack @expo-google-fonts/noto-sans-kr` 로 받을 수 있습니다.
- 검증: `npx hyperframes check` → runtime/layout(안전영역)/contrast 통과, 렌더 `npx hyperframes render`.
- `hooks_scored_en.txt`: ig-reel 채점기는 영문자만 인식 → 한국어는 영어 대응문으로 대리 채점한 결과입니다.
