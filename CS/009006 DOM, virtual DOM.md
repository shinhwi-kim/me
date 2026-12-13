
#### DOM
브라우저가 관리하는 객체 모델

#### Virtual DOM
React 같은 라이브러리가 UI를 표현하기 위해 사용하는 JavaScript 객체 기반의 자료구조

**React의 Batching**
React는 일반적으로 Diff가 발생할 때마다 즉시 DOM을 업데이트하지 않음
여러 State 업데이트를 모아서 처리하고, Reconciliation을 거친 다음 Commit 단계에서 실제 DOM에 반영할 수 있음.

**Reconciliation**
이전 UI (virtual dom)과 새 UI (virtual dom) 비교를 통해 무엇을 변경할지 결정
**Commit**
결정된 변경사항을 실제 DOM에 적용

| 구분    | DOM            | Virtual DOM      |
| ----- | -------------- | ---------------- |
| 관리 주체 | 브라우저           | React 등 UI 라이브러리 |
| 자료구조  | 브라우저 DOM 객체    | JS 객체 기반 트리      |
| 주된 목적 | 문서 구조 및 화면 관리  | UI 상태와 변경 관리     |
| 변경    | DOM API로 직접 변경 | 새로운 UI 표현 생성     |

