## 1. Home
Vite + three.js로 인터랙티브 3D 웹페이지를 만들어줘. 다음 요소들을 포함해줘:
1. 떠있는 섬 (Floating island)

언덕 모양의 지오메트리 위에 바위/뿌리 형태의 하단부가 붙어있는 떠있는 섬을 만들어줘
초록색 윗면(잔디), 갈색/회색 아랫면(바위)으로 구성
천천히 위아래로 둠둠 떠다니는 듯한 애니메이션(sin 함수로 y position 흔들기) 추가

2. 로우폴리 빌딩

첨부한 이미지를 참고해서 코랄 핑크(#F0997B) 몸체, 진한 코랄(#D85A30) 상단 테두리, 초록색(#1D9E75) 액센트, 크림색(#F1EFE8) 패널로 구성된 로우폴리 빌딩을 BoxGeometry 조합으로 만들어줘
"New Workers" 텍스트는 CanvasTexture로 만들어서 패널에 입혀줘
flatShading: true 옵션으로 로우폴리 느낌을 살려줘
이 빌딩을 섬 위 적절한 위치에 배치해줘

3. 조명 & 배경

부드러운 AmbientLight + 방향성 있는 DirectionalLight로 로우폴리 스타일에 맞는 조명 구성
배경은 하늘색 그라디언트나 단색으로

4. 스크롤 줌인 인터랙션

GSAP ScrollTrigger를 사용해서 스크롤에 따라 카메라가 움직이게 해줘
스크롤 0%: 섬 전체가 보이는 와이드 샷
스크롤 100%: 빌딩에 가깝게 줌인된 샷 (빌딩의 "New Workers" 텍스트가 잘 보이도록)
scrub: true로 스크롤과 1:1 동기화
카메라 움직임은 lerp 또는 CatmullRomCurve3로 부드럽게 처리해줘

5. 페이지 구조

캔버스는 position: fixed로 전체 화면 고정
스크롤 가능한 빈 컨테이너(height: 300vh)를 만들어서 스크롤 트리거 역할을 하게 해줘

6. 텍스트 

Jeju Vibe Coding Camp

"이 문장의 각 단어를 span으로 분리해서, 마치 하늘에 떠 있는 구름처럼 위아래로 천천히 둥둥 떠다니는 애니메이션을 만들어줘. 조건은:

각 단어를 개별 span 요소로 감싸기
각 단어마다 translateY로 위아래로 부드럽게 움직이는 애니메이션 (예: -10px ~ +10px 사이)
ease-in-out 같은 부드러운 easing 사용, duration은 2~4초 정도로 느리게
각 단어마다 animation-delay를 다르게 줘서 서로 다른 타이밍에 움직이도록(stagger) 만들기
animation-iteration-count: infinite로 무한 반복
가능하면 Motion(Framer Motion 또는 motion.dev의 JS 라이브러리) 또는 순수 CSS keyframes 중 편한 방법으로 구현해줘
마우스를 올렸을 때(hover) 해당 단어가 살짝 더 크게 떠오르는 효과도 추가해줘"
위치는 1번 섬위 화면 중앙에 위치
