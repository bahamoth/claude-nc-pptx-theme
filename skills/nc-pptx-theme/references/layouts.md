# NC PPTX 슬라이드 레이아웃 레퍼런스

각 레이아웃의 PptxGenJS 구현 패턴이다. 슬라이드 크기는 16:9 (10" x 5.625") 기준이다.

## 서체 규칙 (모든 레이아웃 공통)

아래 코드 예시에서 `FONT.head`, `FONT.body`는 프레젠테이션 언어에 따라 결정된다:
- **한국어 포함**: `FONT.head = FONT.body = "Pretendard"` — 숫자, 영문 포함 모든 텍스트
- **순수 영문**: `FONT.head = FONT.body = "Manrope"`
- 같은 슬라이드에서 Manrope과 Pretendard를 혼용하지 않는다

## 목차

1. [Title Slide](#1-title-slide)
2. [Section Divider](#2-section-divider)
3. [Content - Bullets](#3-content---bullets)
4. [Two Column](#4-two-column)
5. [Stats Callout](#5-stats-callout)
6. [Image + Text](#6-image--text)
7. [Quote / Highlight](#7-quote--highlight)
8. [Closing](#8-closing)

---

## 1. Title Slide

NC Navy 풀 배경에 큰 제목. 프레젠테이션의 첫인상을 결정한다.

```
┌──────────────────────────────────┐
│          NC Navy 배경             │
│                                  │
│   프레젠테이션 제목               │
│   (44pt ExtraBold White)         │
│                                  │
│   부제 또는 날짜                   │
│   (16pt Regular Blue Tint 3)     │
│                                  │
│                        ⓒ NC Corp.│
└──────────────────────────────────┘
```

```javascript
function addTitleSlide(pres, { title, subtitle, copyright }) {
  const slide = pres.addSlide();
  slide.background = { color: "003569" };

  // 제목
  slide.addText(title, {
    x: 0.8, y: 1.5, w: 8.4, h: 1.8,
    fontSize: 44, fontFace: FONT.head, bold: true,
    color: "FFFFFF", align: "left", valign: "middle",
  });

  // 부제
  if (subtitle) {
    slide.addText(subtitle, {
      x: 0.8, y: 3.4, w: 8.4, h: 0.6,
      fontSize: 16, fontFace: FONT.head,
      color: "A0D7FF", align: "left",
    });
  }

  // 좌측 하단 accent line — Navy 배경 위는 Blue Tint 2 (디자인 시스템 --color-accent-rule 다크 값)
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.8, y: 4.8, w: 1.5, h: 0.06,
    fill: { color: "5DAAFF" },
  });

  // 저작권
  slide.addText(copyright || "ⓒ NC Corporation.", {
    x: 6.5, y: 5.0, w: 3.0, h: 0.4,
    fontSize: 10, fontFace: FONT.head,
    color: "5DAAFF", align: "right",
  });

  return slide;
}
```

---

## 2. Section Divider

주제 전환 시 사용. NC Navy 배경으로 타이틀/클로징과 톤을 통일한다. Blue Tint 1은 accent 요소(섹션 번호, 라인)에만 사용한다.

```
┌──────────────────────────────────┐
│          NC Navy 배경             │
│                                  │
│  01  (Blue Tint 1 색상)           │
│  (60pt ExtraBold, 반투명)         │
│                                  │
│  섹션 제목                        │
│  (28pt SemiBold White)           │
│                                  │
└──────────────────────────────────┘
```

```javascript
function addSectionSlide(pres, { number, title }) {
  const slide = pres.addSlide();
  slide.background = { color: "003569" };  // NC Navy — 타이틀/클로징과 동일

  // 섹션 번호 (큰 숫자, Blue Tint 1 accent — Navy 배경 위에서 구분감)
  const num = String(number).padStart(2, "0");
  slide.addText(num, {
    x: 0.8, y: 1.0, w: 4.0, h: 1.5,
    fontSize: 60, fontFace: FONT.head, bold: true,
    color: "0541B4", transparency: 30, align: "left",
  });

  // 섹션 제목
  slide.addText(title, {
    x: 0.8, y: 2.5, w: 8.4, h: 1.2,
    fontSize: 28, fontFace: FONT.head, bold: true,
    color: "FFFFFF", align: "left", valign: "middle",
  });

  // 하단 얇은 accent line
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.8, y: 4.8, w: 2.0, h: 0.04,
    fill: { color: "A0D7FF" },
  });

  return slide;
}
```

---

## 3. Content - Bullets

핵심 포인트를 나열하는 가장 기본적인 콘텐츠 슬라이드. 좌측에 Navy 액센트 바를 넣어 단조로움을 방지한다.

```
┌──────────────────────────────────┐
│ White 배경                        │
│ ┃                                │
│ ┃  슬라이드 제목                   │
│ ┃  (28pt SemiBold Navy)          │
│ ┃                                │
│ ┃  • 포인트 1                     │
│ ┃  • 포인트 2                     │
│ ┃  • 포인트 3                     │
│ ┃  (14pt Regular Black)          │
│                      페이지 번호   │
└──────────────────────────────────┘
```

```javascript
function addBulletSlide(pres, { title, bullets, pageNum }) {
  const slide = pres.addSlide();
  slide.background = { color: "FFFFFF" };

  // 좌측 accent bar
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.5, y: 0.5, w: 0.08, h: 4.6,
    fill: { color: "003569" },
  });

  // 제목
  slide.addText(title, {
    x: 0.9, y: 0.5, w: 8.5, h: 0.8,
    fontSize: 28, fontFace: FONT.head, bold: true,
    color: "003569", align: "left", margin: 0,
  });

  // 구분선
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.9, y: 1.35, w: 8.5, h: 0.02,
    fill: { color: "CDD2D7" },
  });

  // 불릿 리스트
  const bulletItems = bullets.map((b, i) => ({
    text: b,
    options: {
      bullet: true,
      breakLine: i < bullets.length - 1,
      fontSize: 14, fontFace: FONT.body,
      color: "000000", paraSpaceAfter: 8,
    },
  }));

  slide.addText(bulletItems, {
    x: 0.9, y: 1.6, w: 8.5, h: 3.4,
    valign: "top",
  });

  // 페이지 번호
  if (pageNum) {
    slide.addText(String(pageNum), {
      x: 9.0, y: 5.1, w: 0.7, h: 0.4,
      fontSize: 10, fontFace: FONT.head,
      color: "878C91", align: "right",
    });
  }

  return slide;
}
```

---

## 4. Two Column

비교, 병렬 정보를 나란히 보여줄 때 사용한다.

```
┌──────────────────────────────────┐
│ White 배경                        │
│                                  │
│  슬라이드 제목 (28pt Navy)         │
│  ─────────────────────────────   │
│                                  │
│  ┌──────────┐  ┌──────────┐     │
│  │ 컬럼 제목  │  │ 컬럼 제목  │     │
│  │ 본문 내용  │  │ 본문 내용  │     │
│  │           │  │           │     │
│  └──────────┘  └──────────┘     │
└──────────────────────────────────┘
```

```javascript
function addTwoColumnSlide(pres, { title, left, right }) {
  const slide = pres.addSlide();
  slide.background = { color: "FFFFFF" };

  // 제목
  slide.addText(title, {
    x: 0.8, y: 0.4, w: 8.4, h: 0.8,
    fontSize: 28, fontFace: FONT.head, bold: true,
    color: "003569", margin: 0,
  });

  // 구분선
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.8, y: 1.25, w: 8.4, h: 0.02,
    fill: { color: "CDD2D7" },
  });

  // 좌측 컬럼 카드
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.8, y: 1.6, w: 4.0, h: 3.4,
    fill: { color: "F5F8FC" },
  });
  // 좌측 카드 상단 accent
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.8, y: 1.6, w: 4.0, h: 0.06,
    fill: { color: "003569" },
  });
  slide.addText(left.title, {
    x: 1.1, y: 1.85, w: 3.5, h: 0.5,
    fontSize: 18, fontFace: FONT.head, bold: true,
    color: "003569",
  });
  slide.addText(left.body, {
    x: 1.1, y: 2.4, w: 3.5, h: 2.3,
    fontSize: 13, fontFace: FONT.body,
    color: "4B5055", valign: "top",
  });

  // 우측 컬럼 카드
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 5.2, y: 1.6, w: 4.0, h: 3.4,
    fill: { color: "F5F8FC" },
  });
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 5.2, y: 1.6, w: 4.0, h: 0.06,
    fill: { color: "0541B4" },
  });
  slide.addText(right.title, {
    x: 5.5, y: 1.85, w: 3.5, h: 0.5,
    fontSize: 18, fontFace: FONT.head, bold: true,
    color: "0541B4",
  });
  slide.addText(right.body, {
    x: 5.5, y: 2.4, w: 3.5, h: 2.3,
    fontSize: 13, fontFace: FONT.body,
    color: "4B5055", valign: "top",
  });

  return slide;
}
```

---

## 5. Stats Callout

핵심 수치를 크게 강조한다. 2-4개의 KPI를 나란히 보여주는 데 적합하다.

```
┌──────────────────────────────────┐
│ White 배경                        │
│                                  │
│  슬라이드 제목 (28pt Navy)         │
│  ─────────────────────────────   │
│                                  │
│   ┌────┐    ┌────┐    ┌────┐    │
│   │ 95%│    │ 2.5M│    │ #1 │    │
│   │라벨 │    │라벨  │    │라벨 │    │
│   └────┘    └────┘    └────┘    │
└──────────────────────────────────┘
```

```javascript
function addStatsSlide(pres, { title, stats }) {
  // stats: [{ value: "1.2조원", label: "매출" }, ...]
  const slide = pres.addSlide();
  slide.background = { color: "FFFFFF" };

  // 제목
  slide.addText(title, {
    x: 0.8, y: 0.4, w: 8.4, h: 0.8,
    fontSize: 28, fontFace: FONT.head, bold: true,
    color: "003569", margin: 0,
  });

  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.8, y: 1.25, w: 8.4, h: 0.02,
    fill: { color: "CDD2D7" },
  });

  const count = stats.length;
  const gap = 0.3;
  const cardW = (8.4 - (count - 1) * gap) / count;
  const startX = 0.8;

  // ── 카드 수와 텍스트 길이에 따라 fontSize 동적 조절 ──
  // 카드 너비(인치) 대비 가장 긴 value의 글자수로 계산
  // 한글+숫자 혼합 기준: 1글자당 약 0.45인치 (bold 40pt 기준)
  const maxLen = Math.max(...stats.map(s => s.value.length));
  const idealSize = Math.floor((cardW * 0.9) / (maxLen * 0.45) * 40);
  const statFontSize = Math.min(60, Math.max(36, idealSize));  // 36pt ~ 60pt 범위

  stats.forEach((stat, i) => {
    const x = startX + i * (cardW + gap);

    // 수치 — autoFit + 동적 fontSize로 줄바꿈 방지
    slide.addText(stat.value, {
      x: x, y: 1.8, w: cardW, h: 1.5,
      fontSize: statFontSize, fontFace: FONT.head, bold: true,
      color: "003569", align: "center", valign: "bottom",
      autoFit: true, margin: 0,
    });

    // 하단 accent line — 흰 배경 위는 Blue Tint 1 (디자인 시스템 --color-accent-rule 라이트 값)
    slide.addShape(pres.shapes.RECTANGLE, {
      x: x + cardW * 0.3, y: 3.45, w: cardW * 0.4, h: 0.04,
      fill: { color: "0541B4" },
    });

    // 라벨
    slide.addText(stat.label, {
      x: x, y: 3.6, w: cardW, h: 0.6,
      fontSize: 14, fontFace: FONT.body,
      color: "878C91", align: "center", valign: "top",
      autoFit: true,
    });
  });

  return slide;
}
```

---

## 6. Image + Text

이미지와 텍스트를 좌우로 배치한다. 이미지는 좌측 절반을 차지한다.

```
┌──────────────────────────────────┐
│                 │                 │
│                 │  제목            │
│    이미지        │  (24pt Navy)    │
│    (cover)      │                 │
│                 │  본문 텍스트      │
│                 │  (14pt Black)   │
│                 │                 │
└──────────────────────────────────┘
```

```javascript
function addImageTextSlide(pres, { imagePath, title, body }) {
  const slide = pres.addSlide();
  slide.background = { color: "FFFFFF" };

  // 좌측 이미지 영역 (배경색 = 연한 블루)
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0, y: 0, w: 4.8, h: 5.625,
    fill: { color: "A0D7FF" },
  });

  // 이미지
  if (imagePath) {
    slide.addImage({
      path: imagePath,
      x: 0, y: 0, w: 4.8, h: 5.625,
      sizing: { type: "cover", w: 4.8, h: 5.625 },
    });
  }

  // 우측 텍스트 영역
  slide.addText(title, {
    x: 5.3, y: 1.0, w: 4.2, h: 1.0,
    fontSize: 24, fontFace: FONT.head, bold: true,
    color: "003569", valign: "bottom", margin: 0,
  });

  // accent line — 흰 배경 위는 Blue Tint 1
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 5.3, y: 2.15, w: 1.2, h: 0.04,
    fill: { color: "0541B4" },
  });

  slide.addText(body, {
    x: 5.3, y: 2.4, w: 4.2, h: 2.5,
    fontSize: 14, fontFace: FONT.body,
    color: "4B5055", valign: "top",
  });

  return slide;
}
```

---

## 7. Quote / Highlight

하나의 핵심 메시지를 강조한다. NC Navy 다크 배경을 사용한다.

```
┌──────────────────────────────────┐
│          NC Navy 배경             │
│                                  │
│      "핵심 메시지를               │
│       여기에 넣는다"               │
│      (24pt SemiBold White)       │
│                                  │
│      ── 화자 이름, 직책           │
│      (14pt Blue Tint 3)          │
│                                  │
└──────────────────────────────────┘
```

```javascript
function addQuoteSlide(pres, { quote, author }) {
  const slide = pres.addSlide();
  slide.background = { color: "003569" };

  // 인용 부호 (큰 장식용)
  slide.addText("\u201C", {
    x: 1.2, y: 0.8, w: 1.0, h: 1.0,
    fontSize: 80, fontFace: "Georgia",
    color: "0541B4", align: "left", valign: "top",
  });

  // 인용문
  slide.addText(quote, {
    x: 1.5, y: 1.6, w: 7.0, h: 2.5,
    fontSize: 24, fontFace: FONT.head, bold: true,
    color: "FFFFFF", align: "left", valign: "middle",
  });

  // 화자
  if (author) {
    slide.addShape(pres.shapes.RECTANGLE, {
      x: 1.5, y: 4.2, w: 1.0, h: 0.03,
      fill: { color: "5DAAFF" },
    });
    slide.addText(author, {
      x: 1.5, y: 4.35, w: 7.0, h: 0.5,
      fontSize: 14, fontFace: FONT.body,
      color: "A0D7FF", align: "left",
    });
  }

  return slide;
}
```

---

## 8. Closing

프레젠테이션의 마지막 슬라이드. 타이틀 슬라이드와 대응하는 다크 배경이다.

```
┌──────────────────────────────────┐
│          NC Navy 배경             │
│                                  │
│                                  │
│       Thank You                  │
│       (36pt ExtraBold White)     │
│                                  │
│       contact@ncsoft.com         │
│       (14pt Blue Tint 2)         │
│                                  │
│                        ⓒ NC Corp.│
└──────────────────────────────────┘
```

```javascript
function addClosingSlide(pres, { message, contact, copyright }) {
  const slide = pres.addSlide();
  slide.background = { color: "003569" };

  // 메인 메시지
  slide.addText(message || "Thank You", {
    x: 0.8, y: 1.5, w: 8.4, h: 1.5,
    fontSize: 36, fontFace: FONT.head, bold: true,
    color: "FFFFFF", align: "left", valign: "middle",
  });

  // accent line — Navy 배경 위는 Blue Tint 2
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.8, y: 3.2, w: 1.5, h: 0.04,
    fill: { color: "5DAAFF" },
  });

  // 연락처
  if (contact) {
    slide.addText(contact, {
      x: 0.8, y: 3.5, w: 8.4, h: 0.5,
      fontSize: 14, fontFace: FONT.head,
      color: "5DAAFF", align: "left",
    });
  }

  // 저작권
  slide.addText(copyright || "ⓒ NC Corporation. All Rights Reserved.", {
    x: 5.0, y: 5.0, w: 4.5, h: 0.4,
    fontSize: 10, fontFace: FONT.head,
    color: "5DAAFF", align: "right",
  });

  return slide;
}
```

---

## 레이아웃 선택 가이드

콘텐츠 유형에 따라 적합한 레이아웃을 선택한다:

| 콘텐츠 유형 | 추천 레이아웃 |
|------------|-------------|
| 프레젠테이션 시작 | Title Slide |
| 주제 전환 | Section Divider |
| 항목 나열 (3-6개) | Content - Bullets |
| A vs B 비교 | Two Column |
| 핵심 수치/KPI | Stats Callout |
| 제품/서비스 소개 + 이미지 | Image + Text |
| 미션/비전/핵심 메시지 | Quote / Highlight |
| 프레젠테이션 종료 | Closing |

## 레이아웃 조합 예시

10장짜리 프레젠테이션의 전형적인 구성:

1. **Title Slide** - 제목 + 날짜
2. **Content - Bullets** - 목차/Agenda
3. **Section Divider** - "01 현황 분석"
4. **Stats Callout** - 핵심 지표 3개
5. **Image + Text** - 현황 스크린샷 + 설명
6. **Section Divider** - "02 제안"
7. **Two Column** - As-Is vs To-Be
8. **Content - Bullets** - 실행 계획
9. **Quote / Highlight** - 핵심 메시지
10. **Closing** - 감사 + 연락처
