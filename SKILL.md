---
name: html-ppt
description: HTML PPT Studio — 한국어와 영어 프레젠테이션, PPT, slides, keynote, deck, 발표 원고, 발표자 모드, pitch deck, 기술 공유 자료, 보고서형 HTML deck을 템플릿 기반으로 작성할 때 사용합니다. 36개 테마, 15개 full-deck 템플릿, 31개 단일 페이지 레이아웃, 47개 애니메이션, 키보드 런타임과 발표자 모드를 제공합니다.
---

# html-ppt — HTML PPT Studio

정적 HTML 프레젠테이션을 템플릿 기반으로 작성합니다. 하나의 theme 파일은 하나의 시각 스타일이고, 하나의 layout 파일은 하나의 페이지 유형이며, 모든 페이지는 `assets/base.css`의 token 기반 디자인 시스템을 공유합니다.

## Install

```bash
npx skills add https://github.com/kwooro/html-ppt-skill-kr
```

빌드 없이 순수 HTML/CSS/JS와 선택적 CDN webfont만 사용합니다.

## What the skill gives you

- **36 themes** (`assets/themes/*.css`) — minimal-white, editorial-serif, soft-pastel, sharp-mono, arctic-cool, sunset-warm, catppuccin-latte/mocha, dracula, tokyo-night, nord, solarized-light, gruvbox-dark, rose-pine, neo-brutalism, glassmorphism, bauhaus, swiss-grid, terminal-green, xiaohongshu-white, rainbow-gradient, aurora, blueprint, memphis-pop, cyberpunk-neon, y2k-chrome, retro-tv, japanese-minimal, vaporwave, midcentury, corporate-clean, academic-paper, news-broadcast, pitch-deck-vc, magazine-bold, engineering-whiteprint
- **15 full-deck templates** (`templates/full-decks/<name>/`) — 실제 deck 스타일에서 추출한 템플릿과 pitch-deck, product-launch, tech-sharing, weekly-report, xhs-post, course-module, presenter-mode-reveal 같은 시나리오 템플릿
- **31 layouts** (`templates/single-page/*.html`) with realistic demo data
- **27 CSS animations** (`assets/animations/animations.css`) via `data-anim`
- **20 canvas FX animations** (`assets/animations/fx/*.js`) via `data-fx`
- **Keyboard runtime** (`assets/runtime.js`) — arrows, T(theme), A(anim), F/O, S(presenter mode), N(notes), R(reset timer)
- **FX runtime** (`assets/animations/fx-runtime.js`) — `[data-fx]`를 slide 진입 시 자동 초기화하고 slide를 떠날 때 정리
- **Showcase decks** for themes / layouts / animations / full-decks gallery
- **Headless Chrome render script** for PNG export

## When to use

슬라이드 기반 산출물이 필요하거나 텍스트/메모를 발표 가능한 deck으로 바꿔야 할 때 사용합니다. 처음부터 직접 HTML을 만들기보다 기존 템플릿을 복사해 내용을 교체하는 방식을 우선합니다.

### 발표자 모드

사용자가 발표, 강연, 기술 공유, 발표 원고, speaker notes, presenter view, 프롬프터를 언급하거나 “팀에 설명해야 한다”, “말이 막힐까 걱정된다”처럼 실제 발표 상황을 말하면 `presenter-mode-reveal` full-deck 템플릿을 우선 사용하세요. 각 slide의 `<aside class="notes">` 안에 150~300단어 정도의 발표 원고를 작성합니다.

발표 원고 작성 규칙:
1. **대본이 아니라 큐 신호** — 핵심어는 굵게, 전환 문장은 별도 단락으로 작성합니다.
2. **슬라이드당 150~300단어** — 약 2~3분 분량을 기준으로 합니다.
3. **문어체보다 구어체** — 실제 발표에서 말하듯 자연스럽게 씁니다.

모든 full-deck 템플릿은 `runtime.js`에 내장된 `S` 키 발표자 모드를 지원합니다. 발표자 창에는 현재 slide, 다음 slide, 발표 원고, 타이머 카드가 표시됩니다.

## Before you author anything — ALWAYS ask or recommend

슬라이드를 쓰기 전에 세 가지를 확인하세요.

1. **Content & audience.** 주제, slide 수, 청중(엔지니어/임원/학생/VC 등)을 확인합니다.
2. **Style / theme.** 톤에 맞는 2~3개 테마를 추천합니다.
   - Business / investor pitch → `pitch-deck-vc`, `corporate-clean`, `swiss-grid`
   - Tech sharing / engineering → `tokyo-night`, `dracula`, `catppuccin-mocha`, `terminal-green`, `blueprint`
   - Image-card / social post → `xiaohongshu-white`, `soft-pastel`, `rainbow-gradient`, `magazine-bold`
   - Academic / report → `academic-paper`, `editorial-serif`, `minimal-white`
   - Edgy / cyber / launch → `cyberpunk-neon`, `vaporwave`, `y2k-chrome`, `neo-brutalism`
3. **Starting point.** 가장 가까운 `templates/full-decks/<name>/` 또는 `templates/single-page/` 레이아웃을 제안합니다.

좋은 시작 질문 예시:

> 이 PPT를 만들어드릴 수 있어요. 먼저 세 가지만 확인할게요.
> 1. 대략적인 내용, 페이지 수, 청중은 누구인가요?
> 2. 선호하는 스타일이 있나요? 없다면 `tokyo-night`, `corporate-clean`, `soft-pastel` 중에서 추천드릴게요.
> 3. 기존 full-deck 템플릿을 기반으로 시작해도 괜찮을까요?

## Quick start

1. **Scaffold a new deck.** From the repo root:
   ```bash
   ./scripts/new-deck.sh my-talk
   open examples/my-talk/index.html
   ```
2. **Pick a theme.** Open the deck and press `T` to cycle. Or hard-code it:
   ```html
   <link rel="stylesheet" id="theme-link" href="../assets/themes/aurora.css">
   ```
   Catalog in [references/themes.md](references/themes.md).
3. **Pick layouts.** Copy `<section class="slide">...</section>` blocks out of
   files in `templates/single-page/` into your deck. Replace the demo data.
   Catalog in [references/layouts.md](references/layouts.md).
4. **Add animations.** Put `data-anim="fade-up"` (or `class="anim-fade-up"`) on
   any element. On `<ul>`/grids, use `anim-stagger-list` for sequenced reveals.
   For canvas FX, use `<div data-fx="knowledge-graph">...</div>` and include
   `<script src="../assets/animations/fx-runtime.js"></script>`.
   Catalog in [references/animations.md](references/animations.md).
5. **Use a full-deck template.** Copy `templates/full-decks/<name>/` into
   `examples/my-talk/` as a starting point. Each folder is self-contained with
   scoped CSS. Catalog in [references/full-decks.md](references/full-decks.md)
   and gallery at `templates/full-decks-index.html`.
6. **Render to PNG.**
   ```bash
   ./scripts/render.sh templates/theme-showcase.html       # one shot
   ./scripts/render.sh examples/my-talk/index.html 12      # 12 slides
   ```

## Authoring rules (important)

- **Always start from a template.** Don't author slides from scratch — copy the
  closest layout from `templates/single-page/` first, then replace content.
- **Use tokens, not literal colors.** Every color, radius, shadow should come
  from CSS variables defined in `assets/base.css` and overridden by a theme.
  Good: `color: var(--text-1)`. Bad: `color: #111`.
- **Don't invent new layout files.** Prefer composing existing ones. Only add
  a new `templates/single-page/*.html` if none of the 30 fit.
- **Respect chrome slots.** `.deck-header`, `.deck-footer`, `.slide-number`
  and the progress bar are provided by `assets/base.css` + `runtime.js`.
- **Keyboard-first.** Always include `<script src="../assets/runtime.js"></script>`
  so the deck supports ← → / T / A / F / S / O / hash deep-links.
- **One `.slide` per logical page.** `runtime.js` makes `.slide.is-active`
  visible; all others are hidden.
- **Supply notes.** Wrap speaker notes in `<div class="notes">…</div>` inside
  each slide. Press S to open the overlay.
- **NEVER put presenter-only text on the slide itself.** Descriptive text like
  "이 페이지에는..." 또는 "발표자: 여기에..." 또는 작은 설명 캡션이 표시됩니다.
  aimed at the presenter MUST go inside `<div class="notes">`, NOT as visible
  `<p>` / `<span>` elements on the slide. The `.notes` class is `display:none`
  by default — it only appears in the S overlay. Slides should contain ONLY
  audience-facing content (titles, bullet points, data, charts, images).

## Writing guide

See [references/authoring-guide.md](references/authoring-guide.md) for a
step-by-step walkthrough: file structure, naming, how to transform an outline
into a deck, how to choose layouts and themes per audience, how to do a
Korean + English deck, and how to export.

## Catalogs (load when needed)

- [references/themes.md](references/themes.md) — all 36 themes with when-to-use.
- [references/layouts.md](references/layouts.md) — all 31 layout types.
- [references/animations.md](references/animations.md) — 27 CSS + 20 canvas FX animations.
- [references/full-decks.md](references/full-decks.md) — all 15 full-deck templates.
- [references/presenter-mode.md](references/presenter-mode.md) — **스피커 모드 + 축어적 글쓰기 가이드(기술 공유/연설을 위해 읽어야 함)**.
- [references/authoring-guide.md](references/authoring-guide.md) — full workflow.

## File structure

```
html-ppt/
├── SKILL.md                 (this file)
├── references/              (detailed catalogs, load as needed)
├── assets/
│   ├── base.css             (tokens + primitives — do not edit per deck)
│   ├── fonts.css            (webfont imports)
│   ├── runtime.js           (keyboard + presenter + overview + theme cycle)
│   ├── themes/*.css         (36 token overrides, one per theme)
│   └── animations/
│       ├── animations.css   (27 named CSS entry animations)
│       ├── fx-runtime.js    (auto-init [data-fx] on slide enter)
│       └── fx/*.js          (20 canvas FX modules: particles/graph/fireworks…)
├── templates/
│   ├── deck.html                  (minimal 6-slide starter)
│   ├── theme-showcase.html        (36 slides, iframe-isolated per theme)
│   ├── layout-showcase.html       (iframe tour of all 31 layouts)
│   ├── animation-showcase.html    (20 FX + 27 CSS animation slides)
│   ├── full-decks-index.html      (gallery of all 14 full-deck templates)
│   ├── full-decks/<name>/         (14 scoped multi-slide deck templates)
│   └── single-page/*.html         (31 layout files with demo data)
├── scripts/
│   ├── new-deck.sh                (scaffold a deck from deck.html)
│   └── render.sh                  (headless Chrome → PNG)
└── examples/demo-deck/            (complete working deck)
```

## Rendering to PNG

`scripts/render.sh` wraps headless Chrome at
`/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`. For multi-slide
capture, runtime.js exposes `#/N` deep-links, and render.sh iterates 1..N.

```bash
./scripts/render.sh templates/single-page/kpi-grid.html        # single page
./scripts/render.sh examples/demo-deck/index.html 8 out-dir    # 8 slides, custom dir
```

## Keyboard cheat sheet

```
←  →  Space  PgUp  PgDn  Home  End    navigate
F                                       fullscreen
S                                       open presenter window (magnetic cards: current/next/script/timer)
N                                       quick notes drawer (bottom overlay)
R                                       reset timer (in presenter window)
?preview=N                              URL param — force preview-only mode (single slide, no chrome)
O                                       slide overview grid
T                                       cycle themes (reads data-themes attr)
A                                       cycle demo animation on current slide
#/N in URL                              deep-link to slide N
Esc                                     close all overlays
```

## License & author

MIT. Copyright (c) 2026 lewis &lt;sudolewis@gmail.com&gt;.
