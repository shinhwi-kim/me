

```
Browser Rendering Pipeline
│
├── 1. HTML / CSS 다운로드
│
├── 2. HTML 파싱
│   └── DOM Tree 생성
│
├── 3. CSS 파싱
│   └── CSSOM Tree 생성
│
├── 4. Render Tree 생성
│   └── DOM + CSSOM 결합
│
├── 5. Layout (Reflow)
│   └── 각 요소의 위치와 크기 계산
│
├── 6. Paint
│   └── 색상, 배경, 테두리 등 그리기
│
└── 7. Composite
    └── 레이어 합성 후 화면 출력

```

2. Dom Tree 생성
브라우저는 HTML을 파싱해서 DOM(Document Object Model)을 생성
DOM은 HTML 문서를 객체들의 트리 구조로 표현
DOM은 단순한 HTML 문자열이 아니라 JavaScript에서 접근하고 조작할 수 있는 객체들의 트리

3. CSSOM Tree 생성
CSS 규칙을 브라우저가 이해할 수 있는 객체 구조로 변환.
DOM이 HTML의 구조를 나타낸다면 CSSOM은 각 요소에 적용될 CSS 규칙

4. Redner Tree 생성
DOM과 CSSOM을 결합해서 Render Tree 생성
Render Tree는 실제 화면에 표시할 요소들을 중심으로 구성 
DOM에 있는 모든 노드가 Render Tree에 포함되는 것은 아님
(`<script>` 같은건 시각적 렌더링 대상이 아님)

5. Reflow

6. Paint
계산된 위치에 실제로 화면을 그림

7. Composite
여러 레이러를 합성해서 실제 화면에 출력


