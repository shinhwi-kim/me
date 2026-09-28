
```

                CPU
                 │
                 ▼
            User Mode
	             |
          Thread A 실행
                 │
         ┌───────┴────────┐
         │                │
     System Call       Interrupt
         │                │
         └───────┬────────┘
                 ↓
             Kernel Mode
                 │
          필요한 Kernel 코드
                 │
          ┌──────┴──────┐
          │             │
       계속 A 실행    Schedule 필요 
                        │
                    Scheduler
                        │
                     Thread B
                        ↓
                   User Mode


```

thread A가 유저모드에서 실행되다가 kernel쪽 진입이 필요한 상황이오면
kernel 모드로 변경됨 그리고 커널 코드를 실행 
(돌아올 RIP, RSP등 register값을 kernel stack에 쌓음)
커널 모드에서의 작업 종료 후 유저모드로 다시 돌아옴

thread B와 동시에 커널모드로 실행되고 있을때는 resource들은 lock으로 보호하고, 
각각의 실행흐름 kernel stack, cpu register값을 가짐.

## 정리

```
- 커널 코드(Scheduler, Filesystem, Network) 는 하나 (공용으로 씀)

- Scheduler는 평소에 계속 돌아가는 프로그램이 아니라, Timer Interrupt, Block/Unblock, Thread 종료, 명시적 양보 등 "CPU를 누구에게 줄지 다시 판단해야 하는 사건"이 발생했을 때 Kernel 코드로 실행된다. 

- 추상적 구조
Thread A
├── User mode 상태
│   ├── User Stack
│   └── CPU 상태
│
└── Kernel mode 상태
    ├── Kernel Stack
    └── CPU 상태

Thread B
├── (같음)

```
