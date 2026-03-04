# ENjOYCODE — 투자를 즐기다 ✦

> **혼돈 속에서, 나만의 투자를 즐기다.**  
> 포트폴리오 관리부터 캔들차트 분석, 투자 메모, 커뮤니티까지 — 모든 투자 경험을 하나의 앱에서.

---

## 📱 프로젝트 소개

**ENjOYCODE**는 모바일 퍼스트(세로형) 투자 앱의 랜딩 페이지입니다.  
국내 주식 투자자들을 위한 올인원 플랫폼을 소개하는 인터랙티브 싱글 페이지 앱(SPA)으로,  
빌드 툴 없이 CDN 기반 React 18로 제작되었습니다.

🔗 **라이브 데모**: [GitHub Pages](https://geniel-ai.github.io/enjoycode-app/)

---

## ✨ 주요 기능 (소개 섹션)

| 아이콘 | 기능 | 설명 |
|--------|------|------|
| 📊 | 포트폴리오 | 보유 종목과 손익을 한눈에 |
| 🕯️ | 캔들차트 | MA·RSI·MACD 실시간 분석 |
| ⚡ | 실시간 시세 | 에너지 넘치는 시장 데이터 |
| 💬 | 커뮤니티 | 투자자들과 인사이트 공유 |
| 📝 | 투자 메모 | 전략·회고·분석 체계적 기록 |
| 🔔 | 스마트 알림 | 목표가·뉴스 알림 자동화 |

---

## 🎨 페이지 구성

```
Hero Section          — 메인 헤드라인, CTA 버튼, 포트폴리오 미리보기 카드
Ticker Tape           — 실시간 주가 티커 스크롤 (KOSPI·KOSDAQ·종목)
Stats Section         — 누적 투자자 / 기록된 거래 / 만족도 카운트업 애니메이션
Features Section      — 6가지 핵심 기능 그리드
Brand Philosophy      — ENjOYCODE 5가지 키워드 (Enjoy·Enlightenment·Energy·Entropic·Elite)
App Download          — App Store / Google Play 다운로드 배지
CTA Section           — 최종 전환 유도
Footer                — 로고 · 카피라이트
```

---

## 🛠 기술 스택

| 구분 | 기술 |
|------|------|
| UI 라이브러리 | React 18 (CDN, UMD) |
| 트랜스파일러 | Babel Standalone |
| 스타일링 | CSS-in-JS (인라인 스타일) |
| 빌드 툴 | **없음** (Zero-build) |
| 배포 | GitHub Pages |

> 별도의 `npm install` 없이 `index.html` 단일 파일로 동작합니다.

---

## 🚀 로컬 실행

```bash
# 저장소 클론
git clone https://github.com/Geniel-ai/enjoycode-app.git
cd enjoycode-app

# index.html을 브라우저에서 바로 열거나,
# 간단한 로컬 서버 사용 (선택)
npx serve .
# 또는
python -m http.server 8080
```

브라우저에서 `http://localhost:8080` 접속 후 확인.

---

## 📐 디자인 가이드

### 컬러 팔레트

| 역할 | 색상 | HEX |
|------|------|-----|
| Primary (Yellow) | ![#FFD200](https://placehold.co/12x12/FFD200/FFD200.png) | `#FFD200` |
| Background (Dark) | ![#0D0D1A](https://placehold.co/12x12/0D0D1A/0D0D1A.png) | `#0D0D1A` |
| 상승 | ![#F04452](https://placehold.co/12x12/F04452/F04452.png) | `#F04452` |
| 하락 | ![#1B64DA](https://placehold.co/12x12/1B64DA/1B64DA.png) | `#1B64DA` |
| 수익 (Green) | ![#059669](https://placehold.co/12x12/059669/059669.png) | `#059669` |

### 타겟 뷰포트
- **모바일 퍼스트** (세로형), 최대 너비 `480px`
- `user-scalable=no` 설정으로 모바일 네이티브 앱 경험 구현

---

## 🌟 브랜드 철학 — 5 Keywords

| 키워드 | 한국어 | 설명 |
|--------|--------|------|
| ✦ **Enjoy** | 즐기다 | 투자가 즐거운 경험이 되다 |
| ◈ **Enlightenment** | 깨달음 | 데이터로 얻는 통찰과 인사이트 |
| ⚡ **Energy** | 에너지 | 시장을 움직이는 살아있는 힘 |
| ◎ **Entropic** | 혼돈 속 질서 | 불확실성 속 나만의 전략 |
| ◆ **Elite** | 나만의 기준 | 자신만의 투자 철학을 가진 사람 |

---

## 📂 파일 구조

```
enjoycode-app/
└── index.html   # 전체 앱 (HTML + React + CSS 단일 파일)
```

---

## 📄 라이선스

© 2026 ENjOYCODE. All rights reserved.
