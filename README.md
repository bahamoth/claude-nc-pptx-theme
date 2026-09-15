# nc-pptx-theme

NC(구 NCSOFT) CI 가이드라인 2026-08 판 기반 PPTX 테마 및 슬라이드 레이아웃 플러그인. 색·서체·모티프 값은 조직 디자인 시스템 [`ncmobilecasual/nc-design-system`](https://github.com/ncmobilecasual/nc-design-system)(NC × Astryx, 스킬 `nc-design`)과 같고, 이 플러그인은 네이티브 PPTX(PptxGenJS) 생성만 맡는다.

2.0.0 (2026-09-15): CI 2026-08 반영 — 회사명 `NC`·`엔씨` 만, 저작권 `ⓒ NC Corporation.`, accent line 은 흰 배경 Blue Tint 1·Navy 배경 Blue Tint 2, `Confidential` 표기. 1.0.0 은 `NCSOFT` 표기와 Blue Tint 4 강조를 쓰는 옛 판이다.

## Installation

```bash
claude plugin add bahamoth/claude-nc-pptx-theme
```

## Usage

NC 관련 프레젠테이션을 요청하면 자동으로 스킬이 활성화됩니다.

```
"NC 신규 게임 소개 발표자료 5장 만들어줘"
"NC 2025년 사업 성과 보고 PPT 만들어줘"
"Create a partnership proposal deck for NC in English"
```

## Features

- NC CI 가이드라인 공식 색상 팔레트 (NC Navy, Blue Tint 1-4, Accent 9색, Gray 3단계)
- 지정 서체: Pretendard (한국어) / Manrope (영문) — 혼용 금지
- 8종 슬라이드 레이아웃: Title, Section Divider, Bullets, Two Column, Stats Callout, Image+Text, Quote, Closing
- react-icons 벡터 아이콘 (이모지 대신)
- Stats Callout 동적 fontSize 계산 (KPI 1줄 보장)
- 차트 가로축 날짜 축약 가이드

## Requirements

### Fonts (필수)

Pretendard와 Manrope 폰트가 시스템에 설치되어 있어야 합니다.

```bash
# Pretendard
curl -sL -o /tmp/pretendard.zip "https://github.com/orioncactus/pretendard/releases/download/v1.3.9/Pretendard-1.3.9.zip"
unzip -qo /tmp/pretendard.zip -d /tmp/pretendard_fonts
cp /tmp/pretendard_fonts/public/static/Pretendard-*.otf ~/Library/Fonts/

# Manrope
mkdir -p /tmp/manrope_dl && cd /tmp/manrope_dl
for w in 200 300 400 500 600 700 800; do
  curl -sL "https://cdn.jsdelivr.net/fontsource/fonts/manrope@latest/latin-${w}-normal.ttf" -o "Manrope-${w}.ttf"
done
cp /tmp/manrope_dl/Manrope-*.ttf ~/Library/Fonts/
```

설치 후 PowerPoint/LibreOffice를 재시작해야 적용됩니다.

### NPM Packages

```bash
npm install pptxgenjs react react-dom react-icons sharp
```

## Companion Skills

이 플러그인은 다음 스킬과 함께 사용합니다:
- **pptx** (document-skills) — PPTX 생성/편집 워크플로우
- **theme-factory** (document-skills) — 범용 테마 시스템
