## GMP
> **M1**이라는 OS thread가 현재 **P1**이라는 Go scheduler context를 가지고 **G**를 실행
- **G (Goroutine)**: 실행할 작업 단위. stack은 처음엔 작게(2KB) 시작해서 필요 시 동적으로 growth (OS thread의 고정된 큰 stack, 보통 1-8MB와 대비됨 — 이게 goroutine을 수십만 개 만들 수 있는 이유)
- **M (Machine)**: 실제 OS Thread
- **P (Processor)**: 스케줄링 컨텍스트. **P의 개수 = `GOMAXPROCS`** (기본값 = CPU 코어 수). M이 실제로 G를 실행하려면 반드시 P를 하나 확보해야 함


```
     P1              P2              P3
   (local run queue) (local run queue) (local run queue)
   [G][G][G]         [G][G]           [G]
      │                 │                │
      M1                M2               M3  ← 각 P에 붙어서 G를 실행하는 OS thread
```

- N개의 goroutine을 M개의 OS thread 위에 다대다(M:N)로 매핑 → thread-per-goroutine이 아니므로 context switching 비용이 훨씬 적음 (user-space에서 스케줄링, kernel 개입 없음)

## Work Stealing

- 각 P는 자기 local run queue를 우선 처리
- 자기 큐가 비면, 다른 P의 큐에서 goroutine을 훔쳐와서(work stealing) 유휴 P가 놀지 않게 함 → 부하 분산

## Blocking system call 처리

- goroutine이 blocking system call(파일 I/O 등)을 하면, 그 M은 커널에서 대기하게 됨
- 이때 Go 런타임은 그 M에서 P를 떼어내서 **다른 M**(새로 만들거나 idle한 M)에 붙여줌 → 해당 P는 계속 다른 goroutine들을 실행 가능, blocking 중인 M만 대기
- **Network I/O**는 시스템콜 자체가 아니라 자체 **netpoller**(epoll/kqueue 기반, 100024 참고)를 통해 비동기로 처리하므로 M을 점유하지 않고도 수많은 goroutine의 네트워크 대기를 효율적으로 처리 (이게 Go로 대량 동시 커넥션 서버를 쉽게 만들 수 있는 핵심)
```
M1
│
└── P1
	│
	├── G1  ← 실행 중
	├── G2
	└── G3
```
-> blocking system call 실행
```
M1                 P1
│                  │
└── G1             ├── G2
    ↓              └── G3
  syscall
    ↓
  BLOCK
```
-> idle M이 있으면 붙고, M2가 G2 실행
```
M2
│
└── P1
     │
     ├── G2  ← 실행 중
     └── G3
```
-> blocking system call 완료 (M1이 block에서 깨어남)
```
M1
 │
 └── syscall 완료
```
-> M1이 예전의 P1을 자동으로 다시 가지고 가는 것이 아니라, 다시 P를 얻거나, 상황에 따라 다른 처리를 함
(지금 상황은 다른 P를 얻어서 실행되는 상황)
```
M1                      M2
 │						│
 └── P2					└── P1
	  │						 │
	  |						 ├── G2  ← 실행 중
	  └── G1				 └── G3
      
```

그런데 non-blocking의 경우는
```
파일 I/O 등
→ blocking syscall
→ M이 실제로 block될 수 있음
→ P를 다른 M에게 넘김

non-blocking
→ Go netpoller
→ epoll/kqueue 등으로 기다림
→ M을 실제 blocking syscall에 넣지 않고 다른 G 실행

그래서 

G1
 ↓
conn.Read()
 ↓
데이터 아직 없음
 ↓
G1을 waiting 상태로
 ↓
P에 있는 다른 G 실행

이렇게 효율적으로 처리됨
```

## Preemption (선점)
> goroutine이 CPU를 너무 오래 잡고 있을 때 Go runtime이 어떻게 뺏어오느냐

예전 Go(1.14 이전)는 **cooperative preemption(협력적 선점)**
goroutine이 함수 호출 지점에서만 스케줄링 체크포인트를 가져서, 무한 루프처럼 함수 호출이 없는 코드는 다른 goroutine에게 양보를 안 함(starve)
```
P1
├── G1
└── G2

이 경우에

[G1]
func foo() {
    for {
        // CPU를 계속 사용
    }
}

함수 호출 없이 계속 CPU를 사용중이면 P1이 G2를 영원히 실행하지 않음.
```

Go 1.14+부터 **비동기 선점(async preemption)**
시그널을 이용해 실행 중인 goroutine을 강제로 중단시키고 스케줄러에 제어권을 돌려줄 수 있게 개선됨 (아무 순간에 멈추는건 아니고 안전하게 중단할 수 있는 safe point를 고려해서 멈춤)

```
G1 실행
 │
 | CPU 사용
 │
 ├── preemption request (M1에게 OS signal)
 │
 │  조금 더 실행
 │
 └── safe point
       ↓
   G1 중단
       ↓
   scheduler
       ↓
   G2 실행
```
