# 공통
- 지금 전체 적용된 스크롤 화면에 딱 맞춤하면 왜 아래로 슬쩍 떨어져서 이전화면이 헤더 아래에 살짝 보여
살짝 보이는 문제 수정해줘 



 # PRD: Home → Intro 줌인 스크롤 전환 (Color Bridge Transition)

## 1. 개요
홈 화면의 "둥둥 뜨는 초록 섬"을 스크롤에 따라 줌인하고, 섬의 초록색이 뷰포트를 꽉 채우는 순간
다음 페이지로 자연스럽게 전환한다. 섬 색상과 다음 페이지 배경색을 동일하게 맞춰
페이지 경계가 보이지 않는 끊김 없는(seamless) 전환을 구현한다.

- 레퍼런스: Apple.com Zoom In Scroll Animation (pinned scale + scrub)
- 핵심 차별점: 줌 대상의 색 = 다음 섹션 배경색 → "컬러 브릿지"로 컷 없이 연결

## 2. 목표 / 비목표
- 목표
  - 스크롤 양에 1:1로 반응하는(scrub) 부드러운 줌인
  - 줌 완료 시점과 다음 섹션 진입 시점의 색상이 완벽히 일치
  - 데스크탑/모바일 동일 경험
- 비목표
  - 자동 재생 애니메이션(스크롤과 무관한 타임라인) 아님
  - 페이지 라우팅 변경 아님(단일 페이지 내 섹션 전환)

## 3. 색상 토큰
| 토큰 | 값 |
|------|-----|
| `--island-green` | rgb(16, 71, 45) / #10472D |
| `--section2-bg`  | rgb(16, 71, 45) / #10472D  ← island-green과 반드시 동일 |

> 섬(메시 material 또는 오버레이)과 Section 2 배경은 **단일 변수**를 공유한다.
> 값이 어긋나면 전환 순간 색 경계가 드러나므로 하드코딩 금지.

## 4. 인터랙션 흐름
1. **초기 상태**: 홈. 초록 섬이 화면 중앙에 둥둥 떠 있음(기존 floating 애니메이션 유지).
2. **줌 구간(스크롤 진행)**: 스크롤 진행도(0→1)에 따라 섬이 카메라 쪽으로 줌인 / scale-up.
   진행도가 올라갈수록 화면에서 초록 영역의 비율이 커진다.
3. **풀필(fill) 시점(진행도 1)**: 섬의 초록색이 뷰포트를 완전히 덮어 화면 전체가 #10472D.
4. **전환**: 이 순간 Section 2(배경 #10472D)가 노출됨 → 색이 같아 경계가 안 보임.
   이후 Section 2의 콘텐츠(텍스트/요소)가 페이드/슬라이드로 등장.

## 5. 화면 구조
- Section 1 (Home): three.js 캔버스 + 초록 섬, ScrollTrigger pin 대상
- Transition Layer: 줌 마지막 단계에서 화면을 채우는 초록(섬 자체 또는 풀스크린 오버레이)
- Section 2: 배경 #10472D, 콘텐츠 영역

## 6. 기술 구현 (GSAP ScrollTrigger + Spline viewer) — 하이브리드 확정
줌 대상은 Spline 카메라가 아니라 (A) spline-viewer 요소의 가벼운 scale + (B) Section 2의 원형 clip 리빌.
두 동작을 하나의 ScrollTrigger(scrub)에 묶고, 진행 구간을 겹쳐 끊김 없이 인수인계한다.

- 단계 분배 (progress 0→1)
  - 0.0 ~ 0.45 : spline-viewer scale 1.0 → 1.15 (섬 줌 인상). blur 최소화 위해 1.15 상한.
  - 0.30 ~ 1.0 : Section 2(배경 #10472D)를 clip-path circle로 0 → 풀커버 리빌.
  - 0.30~0.45 겹침 구간에서 줌→리빌이 부드럽게 연결됨.
- Section 2는 home 위에 position:fixed, 평소 clip-path: circle(0%)로 숨김.
- 리빌 원점은 섬의 화면상 위치(예: 50% 45%)에 맞춤 → 섬에서 초록이 퍼지는 느낌.
- 색이 같은 섹션을 직접 드러내므로 별도 색 페이드/스왑 불필요.
- Spline 기존 floating 애니메이션은 그대로 유지.

const splineEl = document.querySelector("spline-viewer");
const section2 = document.querySelector("#section2");
const map = (v, a, b) => Math.min(1, Math.max(0, (v - a) / (b - a))); // 구간 정규화

ScrollTrigger.create({
  trigger: "#home",
  start: "top top",
  end: "+=150%",
  pin: true,
  scrub: 1,
  onUpdate: (self) => {
    const p = self.progress;
    // (A) 섬 줌: 0~0.45 구간에서 1.0→1.15
    const zoom = 1 + 0.15 * map(p, 0, 0.45);
    splineEl.style.transform = `scale(${zoom})`;
    // (B) 원형 리빌: 0.30~1.0 구간에서 0→150vmax (풀커버)
    const r = 150 * map(p, 0.30, 1.0);
    section2.style.clipPath = `circle(${r}vmax at 50% 45%)`;
  },
});

## 7. 파라미터 명세 (튜닝값, 개발 중 조정)
| 항목 | 기본값 | 비고 |
|------|--------|------|
| 줌 스크롤 길이(end) | +=150% | 너무 짧으면 급격, 길면 지루 |
| scrub | 1 | 관성 정도 |
| 시작 scale | 1.0 | 섬 초기 크기 |
| 종료 scale | 화면 풀필되는 값 | 뷰포트 기준 계산 |
| ease | none(scrub) | 스크롤 직결 |

## 8. 전환 트리거 조건
- progress >= 1.0 (줌 완료) → 화면이 100% #10472D
- 이 조건 충족 시점 = Section 2 진입 시점 (별도 색 페이드 불필요)

## 9. 엣지 케이스 / 반응형 / 접근성
- 반응형: 모바일/태블릿/데스크탑 뷰포트별 "풀필되는 scale" 재계산(aspect ratio 대응)
- 빠른 스크롤: scrub로 건너뛰어도 마지막 프레임 색이 항상 #10472D로 수렴해야 함
- 리사이즈: `ScrollTrigger.refresh()` + 종료 scale 재계산
- `prefers-reduced-motion`: 줌 생략하고 색 페이드만으로 전환(또는 즉시 전환)
- 역스크롤: Section 2 → Home 복귀 시 줌아웃도 동일하게 자연스럽게

## 10. 완료 기준 (Acceptance Criteria)
- [ ] 스크롤 진행에 따라 섬이 끊김 없이 줌인된다
- [ ] 줌 완료 순간 화면 전체가 #10472D로 균일하다
- [ ] Home→Section 2 전환에서 색 경계/깜빡임이 보이지 않는다
- [ ] 데스크탑/모바일 모두 풀필 scale이 정확하다
- [ ] 역스크롤 시 줌아웃이 자연스럽다
- [ ] reduced-motion 환경에서 대체 전환이 동작한다

# Intro
- 전체 배경색 변경 #10472D
- 뒤에 깔린 curricullum text 색상 #ffff 으로 변경하고 oppacity 값 100%로 진행 
- 만들어진 카드 5개 삭제하고 spline viewer로 만든 카드들로 변경
주소: <iframe src='https://my.spline.design/card-hGA9An4QYYrC154FcIlQc9dv/' frameborder='0' width='100%' height='100%'></iframe>

- 스크롤하면 뒷배경은 아래로 내려가지 않고 다섯번째 카드가 나왔을때 아래로 내려가기 
- 카드는 첫진입시는 안보이다가 스크롤을 하면 스크롤에 따라 화면 오른쪽으로 순서대로 등장해서 좌측 화면으로 나가서 없어짐 (자동 애니메이션 아님)
- 스크롤을 멈추면 카드가 화면내에서 둥둥 떠있는 모션 적용
- 카드는 직선으로 왼쪽으로 이동되는게 아니라 반원을 따라가는 듯이 곡선으로 움직여서 없어짐 

# Day 1
## scene 1
- 드랍 완료된 드래그 오브젝트는 비활성 처리 

# Day 2
## scene 1
- 드랍 완료시 회색 직사각형이 왼쪽부터 순서대로 생김 (회색 직사각형 크기는 하단 디자인된 화면 코드에서 나타내는 4개의 네모 아트보드 크기와 동일하게)
- 회색 직사각형이 생긴 후 왼쪽부터 하단 코드의 디자인이 fade in 되는데 첫번째 화면 다 나온 후 두번째 화면 나오도록 순차적으로 
- 화면이 생길때 위에 마우스가 직접 디자인 하는 듯이 커서 모션 넣어줘 
- 디자인 코드:
-<!-- Design System -->
<!DOCTYPE html>

<html class="dark" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@800&amp;family=Space+Grotesk:wght@400;700&amp;family=Space+Mono&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<style>
        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        .gloss-overlay {
            background: linear-gradient(135deg, rgba(255,255,255,0.2) 0%, rgba(255,255,255,0) 50%, rgba(255,255,255,0) 100%);
        }
        .pixel-pattern {
            background-image: radial-gradient(circle, #ff24e4 1px, transparent 1px);
            background-size: 20px 20px;
            opacity: 0.1;
        }
        .neon-glow {
            text-shadow: 0 0 10px rgba(255, 172, 232, 0.8), 0 0 20px rgba(255, 36, 228, 0.5);
        }
        @keyframes scanline {
            0% { transform: translateY(-100%); }
            100% { transform: translateY(1000%); }
        }
        .scanline {
            width: 100%;
            height: 2px;
            background: rgba(42, 229, 0, 0.1);
            position: absolute;
            animation: scanline 8s linear infinite;
        }
    </style>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    "colors": {
                        "error": "#ffb4ab",
                        "tertiary-fixed": "#79ff5b",
                        "secondary-fixed-dim": "#00dbe9",
                        "on-secondary-fixed": "#002022",
                        "error-container": "#93000a",
                        "surface-variant": "#412c53",
                        "on-secondary-container": "#00686f",
                        "surface": "#1e092f",
                        "primary-fixed-dim": "#fface8",
                        "on-primary-fixed": "#3a0033",
                        "outline-variant": "#574050",
                        "inverse-primary": "#ad009b",
                        "primary": "#fface8",
                        "tertiary": "#2ae500",
                        "secondary-container": "#00eefc",
                        "on-secondary": "#00363a",
                        "background": "#1e092f",
                        "secondary": "#d3fbff",
                        "on-tertiary-fixed-variant": "#095300",
                        "primary-container": "#ff24e4",
                        "on-primary-fixed-variant": "#840076",
                        "surface-container-highest": "#412c53",
                        "surface-container-high": "#362147",
                        "on-surface-variant": "#ddbed1",
                        "surface-tint": "#fface8",
                        "on-secondary-fixed-variant": "#004f54",
                        "on-background": "#f1daff",
                        "secondary-fixed": "#7df4ff",
                        "surface-container": "#2b163c",
                        "surface-container-low": "#261238",
                        "on-tertiary": "#053900",
                        "inverse-surface": "#f1daff",
                        "surface-dim": "#1e092f",
                        "on-primary": "#5e0053",
                        "surface-bright": "#463058",
                        "primary-fixed": "#ffd7f0",
                        "on-surface": "#f1daff",
                        "tertiary-container": "#1da800",
                        "on-error": "#690005",
                        "on-tertiary-fixed": "#022100",
                        "on-tertiary-container": "#043200",
                        "outline": "#a5889b",
                        "on-error-container": "#ffdad6",
                        "surface-container-lowest": "#18042a",
                        "inverse-on-surface": "#3c274e",
                        "tertiary-fixed-dim": "#2ae500",
                        "on-primary-container": "#520049"
                    },
                    "borderRadius": {
                        "DEFAULT": "0.125rem",
                        "lg": "0.25rem",
                        "xl": "0.5rem",
                        "full": "0.75rem"
                    },
                    "spacing": {
                        "base": "8px",
                        "gutter": "16px",
                        "stack-loose": "32px",
                        "stack-tight": "4px",
                        "container-padding": "20px"
                    },
                    "fontFamily": {
                        "code-md": ["Space Mono"],
                        "headline-xl": ["Bricolage Grotesque"],
                        "headline-lg-mobile": ["Bricolage Grotesque"],
                        "code-sm": ["Space Mono"],
                        "headline-lg": ["Bricolage Grotesque"],
                        "label-bold": ["Space Grotesk"],
                        "body-md": ["Space Grotesk"]
                    },
                    "fontSize": {
                        "code-md": ["16px", {"lineHeight": "24px", "fontWeight": "400"}],
                        "headline-xl": ["48px", {"lineHeight": "52px", "letterSpacing": "-0.04em", "fontWeight": "800"}],
                        "headline-lg-mobile": ["28px", {"lineHeight": "32px", "fontWeight": "800"}],
                        "code-sm": ["14px", {"lineHeight": "20px", "fontWeight": "400"}],
                        "headline-lg": ["32px", {"lineHeight": "36px", "letterSpacing": "-0.02em", "fontWeight": "800"}],
                        "label-bold": ["14px", {"lineHeight": "18px", "fontWeight": "700"}],
                        "body-md": ["16px", {"lineHeight": "24px", "fontWeight": "400"}]
                    }
                },
            },
        }
    </script>
</head>
<body class="bg-background text-on-background font-body-md overflow-x-hidden min-h-screen">
<!-- TopAppBar -->
<header class="fixed top-0 w-full z-50 flex justify-between items-center px-gutter h-16 bg-background border-b-4 border-black shadow-[0px_4px_0px_0px_rgba(0,0,0,1)]">
<div class="flex items-center gap-4">
<button class="material-symbols-outlined text-primary p-1 hover:translate-y-1 hover:shadow-none active:translate-x-1 active:translate-y-1 active:shadow-none transition-all">
                menu
            </button>
<div class="font-headline-lg-mobile text-headline-lg-mobile text-primary border-2 border-black shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] px-2 bg-surface-container">
                VibeCode
            </div>
</div>
<button class="material-symbols-outlined text-primary p-1 hover:translate-y-1 hover:shadow-none active:translate-x-1 active:translate-y-1 active:shadow-none transition-all">
            face
        </button>
</header>
<!-- Main Content Canvas -->
<main class="relative pt-24 pb-32 px-gutter min-h-screen flex flex-col items-center justify-center overflow-hidden">
<!-- Atmospheric Background Elements -->
<div class="absolute inset-0 pixel-pattern pointer-events-none"></div>
<div class="absolute top-1/4 -left-20 w-64 h-64 bg-primary rounded-full blur-[120px] opacity-20"></div>
<div class="absolute bottom-1/4 -right-20 w-80 h-80 bg-tertiary rounded-full blur-[150px] opacity-10"></div>
<div class="scanline"></div>
<!-- Logo Section -->
<div class="relative z-10 mb-12 animate-bounce-slow">
<div class="relative p-2 bg-black border-4 border-black shadow-[8px_8px_0px_0px_rgba(42,229,0,1)] transform -rotate-3">
<img alt="VibeCode Logo" class="w-48 h-48 object-contain" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAuGD8yrswuQcySfuj8yzwmPXUbuSe6RTzDL-YTtg-Mas1c4NUgH_H9mxcjfJUZbfFxaEy3_1nNy7PYfN4B3s95Y6QW3ekeeYmYbWs-SHylKy6pdGOorz1taEPXmKMgMP3XIOyRyglKy9DJUlGwZFEEFPBlruDPB5pOnuv3oGPprt8R1aV9XxQh3Sv9bg9RXHveYSaI4y_4DgKZ7O5X5Zw_1pOTPAOQpxnLjY8OioZ9wpGta8jvvGy0pUcYwHneVycVDtmcGlJjfm5o"/>
<!-- Decorative Stickers -->
<div class="absolute -top-6 -right-6 bg-tertiary text-on-tertiary font-label-bold text-label-bold px-2 py-1 border-2 border-black rotate-12 shadow-[2px_2px_0px_0px_black]">
                    NEW V.2
                </div>
</div>
</div>
<!-- Welcome Text -->
<div class="text-center z-10 space-y-4 mb-16">
<h1 class="font-headline-xl text-headline-xl text-primary neon-glow uppercase tracking-tighter transform skew-x-[-10deg]">
                Start Your Vibe
            </h1>
<p class="font-code-md text-code-md text-secondary-fixed-dim bg-black/50 inline-block px-4 py-1 border-b-2 border-secondary-container">
                // system_status: ready_to_code
            </p>
</div>
<!-- Action Buttons Grid -->
<div class="grid grid-cols-1 md:grid-cols-2 gap-8 w-full max-w-2xl z-10">
<!-- New Project Button -->
<button class="group relative bg-primary-container border-4 border-black p-6 shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] hover:translate-x-1 hover:translate-y-1 hover:shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] active:translate-x-2 active:translate-y-2 active:shadow-none transition-all flex flex-col items-start overflow-hidden">
<div class="gloss-overlay absolute inset-0 pointer-events-none"></div>
<span class="material-symbols-outlined text-4xl mb-4 text-white">add_box</span>
<span class="font-headline-lg text-headline-lg text-white mb-2">New Project</span>
<span class="font-body-md text-body-md text-on-primary-container text-left opacity-90">Initialize a fresh environment with zero boilerplate.</span>
<div class="absolute bottom-0 right-0 p-2 opacity-10 group-hover:opacity-30 transition-opacity">
<span class="material-symbols-outlined text-6xl">rocket_launch</span>
</div>
</button>
<!-- Continue Coding Button -->
<button class="group relative bg-secondary-container border-4 border-black p-6 shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] hover:translate-x-1 hover:translate-y-1 hover:shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] active:translate-x-2 active:translate-y-2 active:shadow-none transition-all flex flex-col items-start overflow-hidden">
<div class="gloss-overlay absolute inset-0 pointer-events-none"></div>
<span class="material-symbols-outlined text-4xl mb-4 text-on-secondary-container">history</span>
<span class="font-headline-lg text-headline-lg text-on-secondary-container mb-2">Continue</span>
<span class="font-body-md text-body-md text-on-secondary-container text-left opacity-90">Jump back into your last session: 'Cyberpunk_UI_v1'</span>
<div class="absolute bottom-0 right-0 p-2 opacity-10 group-hover:opacity-30 transition-opacity">
<span class="material-symbols-outlined text-6xl">terminal</span>
</div>
</button>
</div>
<!-- Recent Activity Bento (Small) -->
<div class="mt-16 w-full max-w-2xl grid grid-cols-2 md:grid-cols-4 gap-4 z-10">
<div class="bg-surface-container border-2 border-black p-3 shadow-[4px_4px_0px_0px_black] flex flex-col items-center">
<span class="material-symbols-outlined text-tertiary">bolt</span>
<span class="text-xs font-label-bold uppercase mt-1">24 Streak</span>
</div>
<div class="bg-surface-container border-2 border-black p-3 shadow-[4px_4px_0px_0px_black] flex flex-col items-center">
<span class="material-symbols-outlined text-primary">favorite</span>
<span class="text-xs font-label-bold uppercase mt-1">1.2k Likes</span>
</div>
<div class="bg-surface-container border-2 border-black p-3 shadow-[4px_4px_0px_0px_black] flex flex-col items-center">
<span class="material-symbols-outlined text-secondary-fixed">folder</span>
<span class="text-xs font-label-bold uppercase mt-1">12 Repos</span>
</div>
<div class="bg-surface-container border-2 border-black p-3 shadow-[4px_4px_0px_0px_black] flex flex-col items-center">
<span class="material-symbols-outlined text-on-surface-variant">stars</span>
<span class="text-xs font-label-bold uppercase mt-1">Level 42</span>
</div>
</div>
</main>
<!-- BottomNavBar -->
<nav class="fixed bottom-0 w-full z-50 flex justify-around items-center px-4 pb-4 pt-2 bg-surface border-t-4 border-black shadow-[0px_-4px_0px_0px_rgba(0,0,0,1)]">
<!-- Home (Active) -->
<a class="flex flex-col items-center justify-center bg-primary-container text-on-primary-container border-2 border-black shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] rounded-xl px-4 py-1 active:scale-95 transition-transform" href="#">
<span class="material-symbols-outlined" style="font-variation-settings: 'FILL' 1;">home</span>
<span class="font-label-bold text-label-bold">Home</span>
</a>
<!-- Code -->
<a class="flex flex-col items-center justify-center text-on-surface-variant hover:bg-secondary-container hover:text-on-secondary-container rounded-xl px-2 py-1 transition-all active:scale-95" href="#">
<span class="material-symbols-outlined">code</span>
<span class="font-label-bold text-label-bold">Code</span>
</a>
<!-- Projects -->
<a class="flex flex-col items-center justify-center text-on-surface-variant hover:bg-secondary-container hover:text-on-secondary-container rounded-xl px-2 py-1 transition-all active:scale-95" href="#">
<span class="material-symbols-outlined">folder_open</span>
<span class="font-label-bold text-label-bold">Projects</span>
</a>
<!-- Social -->
<a class="flex flex-col items-center justify-center text-on-surface-variant hover:bg-secondary-container hover:text-on-secondary-container rounded-xl px-2 py-1 transition-all active:scale-95" href="#">
<span class="material-symbols-outlined">stars</span>
<span class="font-label-bold text-label-bold">Social</span>
</a>
</nav>
<!-- Navigation Drawer (Hidden by default, triggered by leading_icon) -->
<aside class="fixed inset-y-0 left-0 z-[60] flex flex-col p-container-padding bg-surface-container-highest border-r-4 border-black shadow-[8px_0px_0px_0px_rgba(0,0,0,1)] transition-transform -translate-x-full h-full w-80 rounded-r-full" id="main-drawer">
<div class="flex items-center mb-10 gap-4">
<div class="w-16 h-16 rounded-full border-4 border-black shadow-[4px_4px_0px_0px_black] overflow-hidden bg-primary-container">
<img class="w-full h-full object-cover" data-alt="A pixel-art style character avatar for a digital profile, wearing futuristic headphones and a high-collar neon jacket. The art style is bold with thick black outlines and vibrant pink and purple tones, fitting a high-energy creative coding application. The lighting is dramatic and synthetic, like an arcade display." src="https://lh3.googleusercontent.com/aida-public/AB6AXuDM13o63KW_t8kteObWcrYP5t0uspGkue6-rRPvzXUX98vXDuLieHZqStZcrkBG4bm7At8EEeajRa9ePQPfu1C--Ptb8ttxhxhlID3iMfHSF9NQlFLjmLZKldlOBEzCwdhoZTcsHb8llK-r4Ad7a96fURyhva-Ltka1sraUYTgrAOVimraSlyEXy5DTGoZSutPsv-226G4UB-DeG7-SS8cHwYvicRVc8xnw61V4TNxrVNsZSxh6if336tMQ3-DlQ9dK2L63pdA-juVW"/>
</div>
<div>
<h3 class="font-headline-lg text-headline-lg text-primary leading-tight">Coder_Zero</h3>
<p class="font-body-md text-body-md text-on-surface-variant">Level 42 Archmage</p>
<p class="text-xs font-label-bold text-tertiary">VibePoints: 2000</p>
</div>
</div>
<nav class="space-y-4">
<a class="flex items-center gap-3 p-3 bg-tertiary-container text-on-tertiary-container border-2 border-black font-bold shadow-[4px_4px_0px_0px_black] active:translate-x-1 transition-all" href="#">
<span class="material-symbols-outlined">person</span> My Profile
            </a>
<a class="flex items-center gap-3 p-3 text-on-surface-variant hover:bg-primary-container hover:text-on-primary-container transition-all" href="#">
<span class="material-symbols-outlined">settings</span> Settings
            </a>
<a class="flex items-center gap-3 p-3 text-on-surface-variant hover:bg-primary-container hover:text-on-primary-container transition-all" href="#">
<span class="material-symbols-outlined">keyboard</span> Keyboard Layouts
            </a>
<a class="flex items-center gap-3 p-3 text-on-surface-variant hover:bg-primary-container hover:text-on-primary-container transition-all" href="#">
<span class="material-symbols-outlined">auto_awesome</span> Sticker Shop
            </a>
<hr class="border-black opacity-20"/>
<a class="flex items-center gap-3 p-3 text-error hover:bg-error-container hover:text-white transition-all" href="#">
<span class="material-symbols-outlined">logout</span> Logout
            </a>
</nav>
</aside>
<script>
        // Micro-interaction for drawer
        const menuBtn = document.querySelector('header button:first-child');
        const drawer = document.getElementById('main-drawer');
        
        menuBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            drawer.classList.toggle('-translate-x-full');
        });

        document.addEventListener('click', (e) => {
            if (!drawer.contains(e.target)) {
                drawer.classList.add('-translate-x-full');
            }
        });

        // Add some "sticker" hover movement
        document.querySelectorAll('button, a').forEach(el => {
            el.addEventListener('mouseenter', () => {
                const rot = (Math.random() - 0.5) * 6;
                el.style.transform += ` rotate(${rot}deg)`;
            });
            el.addEventListener('mouseleave', () => {
                el.style.transform = el.style.transform.replace(/ rotate\(.*deg\)/, '');
            });
        });
    </script>
</body></html>

<!-- VibeCode Logo -->
<!DOCTYPE html>

<html class="dark" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>VibeCode // Project Dashboard</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@800&amp;family=Space+Grotesk:wght@400;700&amp;family=Space+Mono&amp;family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<style>
        @import url('https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@800&family=Space+Grotesk:wght@400;700&family=Space+Mono&display=swap');

        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }

        .y2k-gloss {
            position: relative;
            overflow: hidden;
        }
        .y2k-gloss::after {
            content: "";
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, rgba(255,255,255,0.15) 0%, rgba(255,255,255,0) 20%, rgba(255,255,255,0.1) 40%, rgba(255,255,255,0) 60%);
            transform: rotate(-45deg);
            pointer-events: none;
        }

        .racing-stripes {
            background-image: repeating-linear-gradient(45deg, transparent, transparent 10px, rgba(0,0,0,0.1) 10px, rgba(0,0,0,0.1) 20px);
        }

        .pressed-effect:active {
            transform: translate(4px, 4px);
            box-shadow: 0px 0px 0px 0px rgba(0,0,0,1) !important;
        }

        body {
            background-color: #1e092f;
            color: #f1daff;
            font-family: 'Space Grotesk', sans-serif;
        }
    </style>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    "colors": {
                        "error": "#ffb4ab",
                        "tertiary-fixed": "#79ff5b",
                        "secondary-fixed-dim": "#00dbe9",
                        "on-secondary-fixed": "#002022",
                        "error-container": "#93000a",
                        "surface-variant": "#412c53",
                        "on-secondary-container": "#00686f",
                        "surface": "#1e092f",
                        "primary-fixed-dim": "#fface8",
                        "on-primary-fixed": "#3a0033",
                        "outline-variant": "#574050",
                        "inverse-primary": "#ad009b",
                        "primary": "#fface8",
                        "tertiary": "#2ae500",
                        "secondary-container": "#00eefc",
                        "on-secondary": "#00363a",
                        "background": "#1e092f",
                        "secondary": "#d3fbff",
                        "on-tertiary-fixed-variant": "#095300",
                        "primary-container": "#ff24e4",
                        "on-primary-fixed-variant": "#840076",
                        "surface-container-highest": "#412c53",
                        "surface-container-high": "#362147",
                        "on-surface-variant": "#ddbed1",
                        "surface-tint": "#fface8",
                        "on-secondary-fixed-variant": "#004f54",
                        "on-background": "#f1daff",
                        "secondary-fixed": "#7df4ff",
                        "surface-container": "#2b163c",
                        "surface-container-low": "#261238",
                        "on-tertiary": "#053900",
                        "inverse-surface": "#f1daff",
                        "surface-dim": "#1e092f",
                        "on-primary": "#5e0053",
                        "surface-bright": "#463058",
                        "primary-fixed": "#ffd7f0",
                        "on-surface": "#f1daff",
                        "tertiary-container": "#1da800",
                        "on-error": "#690005",
                        "on-tertiary-fixed": "#022100",
                        "on-tertiary-container": "#043200",
                        "outline": "#a5889b",
                        "on-error-container": "#ffdad6",
                        "surface-container-lowest": "#18042a",
                        "inverse-on-surface": "#3c274e",
                        "tertiary-fixed-dim": "#2ae500",
                        "on-primary-container": "#520049"
                    },
                    "borderRadius": {
                        "DEFAULT": "0.125rem",
                        "lg": "0.25rem",
                        "xl": "0.5rem",
                        "full": "0.75rem"
                    },
                    "spacing": {
                        "base": "8px",
                        "gutter": "16px",
                        "stack-loose": "32px",
                        "stack-tight": "4px",
                        "container-padding": "20px"
                    },
                    "fontFamily": {
                        "code-md": ["Space Mono"],
                        "headline-xl": ["Bricolage Grotesque"],
                        "headline-lg-mobile": ["Bricolage Grotesque"],
                        "code-sm": ["Space Mono"],
                        "headline-lg": ["Bricolage Grotesque"],
                        "label-bold": ["Space Grotesk"],
                        "body-md": ["Space Grotesk"]
                    },
                    "fontSize": {
                        "code-md": ["16px", {"lineHeight": "24px", "fontWeight": "400"}],
                        "headline-xl": ["48px", {"lineHeight": "52px", "letterSpacing": "-0.04em", "fontWeight": "800"}],
                        "headline-lg-mobile": ["28px", {"lineHeight": "32px", "fontWeight": "800"}],
                        "code-sm": ["14px", {"lineHeight": "20px", "fontWeight": "400"}],
                        "headline-lg": ["32px", {"lineHeight": "36px", "letterSpacing": "-0.02em", "fontWeight": "800"}],
                        "label-bold": ["14px", {"lineHeight": "18px", "fontWeight": "700"}],
                        "body-md": ["16px", {"lineHeight": "24px", "fontWeight": "400"}]
                    }
                },
            },
        }
    </script>
<style>
    body {
      min-height: max(884px, 100dvh);
    }
  </style>
  </head>
<body class="bg-background text-on-background min-h-screen pb-32">
<!-- TopAppBar -->
<header class="fixed top-0 w-full z-50 flex justify-between items-center px-gutter h-16 bg-background dark:bg-background border-b-4 border-black shadow-[0px_4px_0px_0px_rgba(0,0,0,1)]">
<div class="font-headline-lg-mobile text-headline-lg-mobile text-primary border-2 border-black shadow-[4px_4px_0px_0px_rgba(0,0,0,1)] px-2 bg-surface-container">
            VibeCode
        </div>
<div class="flex gap-4">
<button class="material-symbols-outlined text-primary text-3xl hover:translate-y-1 transition-all">menu</button>
<button class="material-symbols-outlined text-primary text-3xl hover:translate-y-1 transition-all">face</button>
</div>
</header>
<main class="pt-24 px-container-padding max-w-5xl mx-auto">
<!-- Dashboard Header -->
<div class="mb-stack-loose">
<h1 class="font-headline-lg text-headline-lg md:text-headline-xl md:font-headline-xl text-primary mb-2">My VibeStack</h1>
<p class="font-body-md text-body-md text-on-surface-variant max-w-xl">
                Managing your high-energy pixel clusters. Don't let the vibes drop below critical levels.
            </p>
</div>
<!-- Bento Grid for Projects -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
<!-- Project Card 1: Neon Yellow -->
<div class="group relative bg-[#FFD700] text-black border-4 border-black shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] p-5 flex flex-col justify-between transition-all hover:-translate-y-1 hover:-translate-x-1 hover:shadow-[12px_12px_0px_0px_rgba(0,0,0,1)] min-h-[280px] y2k-gloss">
<div>
<div class="flex justify-between items-start mb-4">
<div class="bg-black text-white px-2 py-1 border-2 border-black font-code-sm text-code-sm uppercase">Active_Flow</div>
<div class="material-symbols-outlined text-4xl" style="font-variation-settings: 'FILL' 1;">electric_bolt</div>
</div>
<h3 class="font-headline-lg-mobile text-headline-lg-mobile leading-tight mb-2">CyberSynth Engine</h3>
<p class="font-body-md text-body-md mb-4 opacity-90">Low-latency audio synthesis via WebAssembly. High energy peaks.</p>
</div>
<div class="space-y-3">
<div class="flex justify-between items-end">
<span class="font-label-bold text-label-bold uppercase tracking-widest">Vibe Level</span>
<span class="font-code-md text-code-md font-bold">98%</span>
</div>
<div class="h-6 w-full bg-black/20 border-2 border-black overflow-hidden relative">
<div class="h-full bg-primary racing-stripes" style="width: 98%"></div>
</div>
<div class="flex justify-between items-center pt-2">
<span class="font-code-sm text-code-sm">LINES: 12,402</span>
<button class="material-symbols-outlined hover:scale-125 transition-transform">terminal</button>
</div>
</div>
</div>
<!-- Project Card 2: Neon Pink -->
<div class="group relative bg-primary-container text-white border-4 border-black shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] p-5 flex flex-col justify-between transition-all hover:-translate-y-1 hover:-translate-x-1 hover:shadow-[12px_12px_0px_0px_rgba(0,0,0,1)] min-h-[280px] y2k-gloss">
<div>
<div class="flex justify-between items-start mb-4">
<div class="bg-black text-white px-2 py-1 border-2 border-black font-code-sm text-code-sm uppercase">Vibe_Check</div>
<div class="material-symbols-outlined text-4xl" style="font-variation-settings: 'FILL' 1;">auto_awesome</div>
</div>
<h3 class="font-headline-lg-mobile text-headline-lg-mobile leading-tight mb-2">PixelPusher 3000</h3>
<p class="font-body-md text-body-md mb-4 opacity-90">Retro-futurist shader library for ultra-glossy UI components.</p>
</div>
<div class="space-y-3">
<div class="flex justify-between items-end">
<span class="font-label-bold text-label-bold uppercase tracking-widest">Vibe Level</span>
<span class="font-code-md text-code-md font-bold">82%</span>
</div>
<div class="h-6 w-full bg-black/20 border-2 border-black overflow-hidden relative">
<div class="h-full bg-secondary-container racing-stripes" style="width: 82%"></div>
</div>
<div class="flex justify-between items-center pt-2">
<span class="font-code-sm text-code-sm">LINES: 4,591</span>
<button class="material-symbols-outlined hover:scale-125 transition-transform">code</button>
</div>
</div>
</div>
<!-- Project Card 3: Acid Green -->
<div class="group relative bg-tertiary-fixed text-black border-4 border-black shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] p-5 flex flex-col justify-between transition-all hover:-translate-y-1 hover:-translate-x-1 hover:shadow-[12px_12px_0px_0px_rgba(0,0,0,1)] min-h-[280px] y2k-gloss">
<div>
<div class="flex justify-between items-start mb-4">
<div class="bg-black text-white px-2 py-1 border-2 border-black font-code-sm text-code-sm uppercase">Root_Access</div>
<div class="material-symbols-outlined text-4xl" style="font-variation-settings: 'FILL' 1;">skull</div>
</div>
<h3 class="font-headline-lg-mobile text-headline-lg-mobile leading-tight mb-2">DarkNet Crawler</h3>
<p class="font-body-md text-body-md mb-4 opacity-90">Automated meta-data harvester for archival simulation projects.</p>
</div>
<div class="space-y-3">
<div class="flex justify-between items-end">
<span class="font-label-bold text-label-bold uppercase tracking-widest">Vibe Level</span>
<span class="font-code-md text-code-md font-bold">64%</span>
</div>
<div class="h-6 w-full bg-black/20 border-2 border-black overflow-hidden relative">
<div class="h-full bg-error racing-stripes" style="width: 64%"></div>
</div>
<div class="flex justify-between items-center pt-2">
<span class="font-code-sm text-code-sm">LINES: 8,220</span>
<button class="material-symbols-outlined hover:scale-125 transition-transform">bug_report</button>
</div>
</div>
</div>
<!-- Stats Card / Extra space -->
<div class="md:col-span-2 lg:col-span-3 bg-surface-container-highest border-4 border-black shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] p-6 overflow-hidden relative">
<div class="absolute -right-8 -top-8 opacity-10">
<span class="material-symbols-outlined text-[200px]">monitoring</span>
</div>
<div class="relative z-10 grid grid-cols-2 md:grid-cols-4 gap-8">
<div>
<p class="font-label-bold text-label-bold text-tertiary mb-1 uppercase">Total Projects</p>
<p class="font-headline-lg text-headline-lg">14</p>
</div>
<div>
<p class="font-label-bold text-label-bold text-primary mb-1 uppercase">Avg Vibe</p>
<p class="font-headline-lg text-headline-lg">81%</p>
</div>
<div>
<p class="font-label-bold text-label-bold text-secondary-container mb-1 uppercase">Uptime</p>
<p class="font-headline-lg text-headline-lg">99.9</p>
</div>
<div>
<p class="font-label-bold text-label-bold text-error mb-1 uppercase">Heat Level</p>
<p class="font-headline-lg text-headline-lg">CRIT</p>
</div>
</div>
</div>
<!-- Project Card 4: Cyber Blue -->
<div class="group relative bg-secondary-container text-black border-4 border-black shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] p-5 flex flex-col justify-between transition-all hover:-translate-y-1 hover:-translate-x-1 hover:shadow-[12px_12px_0px_0px_rgba(0,0,0,1)] min-h-[280px] y2k-gloss">
<div>
<div class="flex justify-between items-start mb-4">
<div class="bg-black text-white px-2 py-1 border-2 border-black font-code-sm text-code-sm uppercase">Cloud_Sync</div>
<div class="material-symbols-outlined text-4xl" style="font-variation-settings: 'FILL' 1;">cloud_done</div>
</div>
<h3 class="font-headline-lg-mobile text-headline-lg-mobile leading-tight mb-2">VibeVault Storage</h3>
<p class="font-body-md text-body-md mb-4 opacity-90">Decentralized storage layer for high-resolution project assets.</p>
</div>
<div class="space-y-3">
<div class="flex justify-between items-end">
<span class="font-label-bold text-label-bold uppercase tracking-widest">Vibe Level</span>
<span class="font-code-md text-code-md font-bold">100%</span>
</div>
<div class="h-6 w-full bg-black/20 border-2 border-black overflow-hidden relative">
<div class="h-full bg-primary racing-stripes" style="width: 100%"></div>
</div>
<div class="flex justify-between items-center pt-2">
<span class="font-code-sm text-code-sm">LINES: 22,091</span>
<button class="material-symbols-outlined hover:scale-125 transition-transform">database</button>
</div>
</div>
</div>
</div>
</main>
<!-- Create New FAB -->
<button class="fixed bottom-24 right-8 z-[100] w-20 h-20 bg-primary-container text-white border-4 border-black shadow-[6px_6px_0px_0px_rgba(0,0,0,1)] rounded-full flex items-center justify-center hover:-translate-y-1 hover:-translate-x-1 hover:shadow-[10px_10px_0px_0px_rgba(0,0,0,1)] active:translate-x-1 active:translate-y-1 active:shadow-none transition-all group y2k-gloss">
<span class="material-symbols-outlined text-5xl group-hover:rotate-90 transition-transform">add</span>
<span class="absolute -top-12 right-0 bg-black text-primary px-3 py-1 font-label-bold text-label-bold border-2 border-primary hidden group-hover:block whitespace-nowrap">NEW_PROJECT</span>
</button>
<!-- BottomNavBar -->
<nav class="fixed bottom-0 w-full z-50 flex justify-around items-center px-4 pb-4 pt-2 bg-surface dark:bg-surface border-t-4 border-black shadow-[0px_-4px_0px_0px_rgba(0,0,0,1)]">
<a class="flex flex-col items-center justify-center text-on-surface-variant hover:bg-secondary-container hover:text-on-secondary-container active:scale-95 transition-all" href="#">
<span class="material-symbols-outlined text-2xl">home</span>
<span class="font-label-bold text-label-bold">Home</span>
</a>
<a class="flex flex-col items-center justify-center text-on-surface-variant hover:bg-secondary-container hover:text-on-secondary-container active:scale-95 transition-all" href="#">
<span class="material-symbols-outlined text-2xl">code</span>
<span class="font-label-bold text-label-bold">Code</span>
</a>
<a class="flex flex-col items-center justify-center bg-primary-container text-on-primary-container border-2 border-black shadow-[2px_2px_0px_0px_rgba(0,0,0,1)] rounded-xl px-4 py-1 active:scale-95 transition-all" href="#">
<span class="material-symbols-outlined text-2xl">folder_open</span>
<span class="font-label-bold text-label-bold">Projects</span>
</a>
<a class="flex flex-col items-center justify-center text-on-surface-variant hover:bg-secondary-container hover:text-on-secondary-container active:scale-95 transition-all" href="#">
<span class="material-symbols-outlined text-2xl">stars</span>
<span class="font-label-bold text-label-bold">Social</span>
</a>
</nav>
<!-- Subtle Glitch Overlays -->
<div class="fixed inset-0 pointer-events-none z-[999] overflow-hidden opacity-20 mix-blend-overlay">
<div class="w-full h-2 bg-white/10 absolute top-0" id="scanline"></div>
</div>
<script>
        // Micro-interaction for scanline
        const scanline = document.getElementById('scanline');
        let pos = 0;
        function moveScanline() {
            pos += 2;
            if (pos > window.innerHeight) pos = -20;
            scanline.style.top = pos + 'px';
            requestAnimationFrame(moveScanline);
        }
        moveScanline();

        // Card interaction sounds (simulated visual effect)
        const cards = document.querySelectorAll('.y2k-gloss');
        cards.forEach(card => {
            card.addEventListener('mouseenter', () => {
                card.style.filter = 'brightness(1.1)';
            });
            card.addEventListener('mouseleave', () => {
                card.style.filter = 'brightness(1)';
            });
        });
    </script>
</body></html>

## scene 2
- 좌상단 캡션 텍스트 수정 DAY 2 - ai 디자인이 마음에 안들경우
- 캡션 위치도 scene 1 위치랑 동일하게 만들어줘 
- 지금 중앙텍스트 다 읽기도 전에 전체화면이 내려가 버러서 텍스트를 읽을수가 없음 화면 고정시켜줘 텍스트 다보이기 전에 

## scene 3
- 지금 레이아웃이 세로로 되어 있는데 og 이미지는 왼쪽 파비콘은 오른쪽으로 위치 변경해줘
- 진짜 ui 처럼 디자인 퀄리티 높여줘 
- 각각 이미지 아래 캡션 달아줘 뭐가 뭔지 모르겠어
- 해당 이미지에 화살표 아이콘 넣어서 시선 유도 모션 넣어줘 

# Day 3

## scene 1
- 캡션 텍스트 변경: Day3 - 프론트엔드

## scene 2
- 캡션 텍스트 변경: Day3 - 최소한의 명령어 

## scene 3
- 캡션 텍스트 변경: Day3 - 페이지 나누기 
- 페이지가 적을 때는 분리되는게 아니라 분리 후 가로로 배열이 되어야 해
- 패이지가 많을 때 합쳐지면 하나의 색깔로 변하게 해줘 
- 위에 모션 적용 후 페이지가 적을 때와 많을 때 사이 모션 자연스럽게 구현해줘 

# Day 4

## scene 1
- 여기도 텍스트랑 알럿창 다 나올때 까지 화면 고정해줘 지금 텍스트 다 나오기전에 다음 scene으로 넘어감
- 텍스트 폰트 크기 30% 줄여줘
- 좌측 캡션 넣어줘: Day4 - 백엔드 설계의 어려움 

## scene 2
- 서버는 돈 주고 사자랑 오늘 할 일을 미루자 버튼 아래 나오는 텍스트 가독성이 없는데 읽을 수 있게 수정

# Day 5
- 발표 카드는 검정 결석카드는 흰색으로 바꾸고 결석의 텍스트 검정으로 변경 
- 제주 -> 서울 텍스트는 삭제하고 드래그해서 자축하세요 텍스트 넣어줘 아이콘도 빼줘 
- 카드 아래 아래로 스크롤 하면 마지막 무대가 시작됩니다 는 삭제하고 뒤에 들어간 클릭앤 드래그 기능을 비행기 티켓 나오는 화면에 바로 해볼 수 있도록 수정
- 결석을 선택했을때 나오는 알럿창에 괜찮아요. 다음 기회가 있어요 텍스트 삭제 후 AI는 매일 발전됩니다. 추가해줘 


