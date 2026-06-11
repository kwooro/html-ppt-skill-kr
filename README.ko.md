# html-ppt · HTML PPT Studio

> AI 에이전트가 정적 HTML 프레젠테이션을 빠르게 만들 수 있도록 돕는 AgentSkill입니다.
> **36개 테마**, **15개 완성형 deck 템플릿**, **31개 페이지 레이아웃**, **47개 애니메이션**
> (CSS 27개 + Canvas FX 20개), 그리고 발표자 모드를 제공합니다. 순수 HTML/CSS/JS라 빌드가 필요 없습니다.

**저자:** lewis &lt;sudolewis@gmail.com&gt;
**라이선스:** MIT
**English docs:** [README.md](README.md)

![html-ppt 커버 · 실시간 미리보기](docs/readme/hero.gif)

## 발표자 모드

아무 deck에서 `S` 키를 누르면 별도의 발표자 창이 열립니다. 발표자 창에는 드래그와 크기 조절이 가능한 네 가지 카드가 있습니다.

- 현재 슬라이드 미리보기
- 다음 슬라이드 미리보기
- 발표 원고
- 타이머

미리보기는 같은 deck HTML을 `?preview=N`으로 iframe에 로드하므로 청중 화면과 같은 CSS, 테마, 글꼴, 뷰포트를 사용합니다. 페이지 이동은 `BroadcastChannel`과 `postMessage`로 동기화되어 다시 로드 없이 부드럽게 전환됩니다.

발표 원고 작성 원칙:

1. 읽을 대본이 아니라 말할 때 보는 신호로 작성합니다.
2. 슬라이드당 150~300단어 정도로 유지합니다.
3. 문어체보다 실제로 말하는 구어체를 사용합니다.

자세한 내용은 [references/presenter-mode.md](references/presenter-mode.md)를 참고하거나 `templates/full-decks/presenter-mode-reveal/` 템플릿을 복사해 시작하세요.

## 설치

```bash
npx skills add https://github.com/kwooro/html-ppt-skill-kr
```

설치 후 AgentSkill을 지원하는 에이전트에게 다음처럼 요청할 수 있습니다.

> “사이버펑크 테마로 8장짜리 기술 공유 슬라이드를 만들어줘”
> “이 outline을 투자자용 pitch deck으로 바꿔줘”
> “흰 배경의 부드러운 스타일로 9장짜리 이미지 카드 글을 만들어줘”
> “발표자 모드와 발표 원고가 있는 제품 공유 deck을 만들어줘”

## 구성

| 항목 | 수량 | 위치 |
|---|---:|---|
| 발표자 모드 | 신규 | `S` 키 / `?preview=N` |
| 테마 | 36 | `assets/themes/*.css` |
| 완성형 deck 템플릿 | 15 | `templates/full-decks/<name>/` |
| 단일 페이지 레이아웃 | 31 | `templates/single-page/*.html` |
| CSS 애니메이션 | 27 | `assets/animations/animations.css` |
| Canvas FX 애니메이션 | 20 | `assets/animations/fx/*.js` |
| Showcase deck | 4 | `templates/*-showcase.html` |
| 검증 스크린샷 | 56 | `scripts/verify-output/` |

## 테마

각 테마는 CSS token 파일입니다. `<link>` 한 줄을 바꾸면 전체 deck의 색, 글꼴, 그림자, 여백 분위기가 바뀝니다. 전체 목록은 `templates/theme-showcase.html`에서 확인할 수 있습니다.

대표 테마:

- `minimal-white`, `editorial-serif`, `soft-pastel`, `sharp-mono`
- `tokyo-night`, `dracula`, `catppuccin-mocha`, `terminal-green`
- `corporate-clean`, `pitch-deck-vc`, `academic-paper`
- `cyberpunk-neon`, `vaporwave`, `y2k-chrome`

![36개 테마 중 일부](docs/readme/themes.png)

## 완성형 deck 템플릿

실제 deck에서 추출한 스타일과 일반적인 발표 시나리오용 템플릿이 함께 들어 있습니다.

- `xhs-white-editorial` — 흰 배경 매거진형 카드
- `graphify-dark-graph` — 어두운 배경의 지식 그래프
- `knowledge-arch-blueprint` — 블루프린트/아키텍처 스타일
- `hermes-cyber-terminal` — 터미널 기반 사이버펑크 스타일
- `obsidian-claude-gradient` — 보라색 그라데이션 카드
- `testing-safety-alert` — 테스트/보안 경고 스타일
- `xhs-pastel-card` — 부드러운 파스텔 카드
- `dir-key-nav-minimal` — 방향키 기반 미니멀 deck
- `pitch-deck`, `product-launch`, `tech-sharing`, `weekly-report`, `xhs-post`, `course-module`, `presenter-mode-reveal`

![15개 완성형 deck 템플릿](docs/readme/templates.png)

## 단일 페이지 레이아웃

`templates/single-page/`에는 cover, toc, section-divider, bullets, two-column, three-column, quote, KPI, table, code, diff, terminal, timeline, roadmap, chart, CTA, thanks 등 31개 레이아웃이 있습니다. 필요한 `<section class="slide">...</section>` 블록을 복사해서 deck에 붙이면 됩니다.

![31개 레이아웃](docs/readme/layouts-live.gif)

## 애니메이션

- CSS 애니메이션: `fade-up`, `rise-in`, `zoom-pop`, `blur-in`, `glitch-in`, `typewriter`, `neon-glow`, `stagger-list`, `counter-up`, `path-draw` 등
- Canvas FX: `particle-burst`, `confetti-cannon`, `firework`, `starfield`, `matrix-rain`, `knowledge-graph`, `neural-net`, `constellation`, `orbit-ring`, `word-cascade` 등

![47개 애니메이션](docs/readme/animations.png)

## 빠른 시작

```bash
# base 템플릿으로 새 deck 생성
./scripts/new-deck.sh my-talk

# 전체 쇼케이스 확인
open templates/theme-showcase.html
open templates/layout-showcase.html
open templates/animation-showcase.html
open templates/full-decks-index.html

# headless Chrome으로 PNG 내보내기
./scripts/render.sh templates/theme-showcase.html
./scripts/render.sh examples/my-talk/index.html 12
```

## 키보드 단축키

```text
← → Space PgUp PgDn Home End   페이지 이동
F                               전체 화면
S                               발표자 창 열기
N                               노트 서랍 열기
R                               타이머 재설정
O                               전체 보기
T                               테마 전환
A                               현재 슬라이드 애니메이션 순환
#/N                             N번째 페이지로 이동
?preview=N                      미리보기 모드
```

## 프로젝트 구조

```text
html-ppt-skill/
├── SKILL.md                      agent 진입점
├── README.md                     영어 README
├── README.ko.md                  한국어 README
├── references/                   상세 문서
├── assets/                       공통 CSS, 테마, 런타임, 애니메이션
├── templates/                    base, showcase, full-deck, single-page 템플릿
├── scripts/                      deck 생성 및 PNG 렌더링 스크립트
└── examples/demo-deck/           실행 가능한 예시 deck
```

## 디자인 원칙

- **Token 기반 디자인 시스템:** 색, 글꼴, 그림자, radius를 theme token으로 관리합니다.
- **Iframe 격리 미리보기:** 테마와 레이아웃 쇼케이스가 서로 스타일을 오염시키지 않습니다.
- **Zero build:** 정적 HTML/CSS/JS만 사용합니다.
- **한국어와 영어 중심:** 한국어 문서와 예시를 기본으로 사용할 수 있도록 정리했습니다.

## 라이선스

MIT © 2026 lewis &lt;sudolewis@gmail.com&gt;
