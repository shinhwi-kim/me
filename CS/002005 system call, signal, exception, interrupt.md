

```
                    CPU에서 실행 중
                         │
             ┌───────────┴───────────┐
             │                       │
        프로그램이 요청            외부/CPU 이벤트
             │                       │
        System Call            ┌──────┴──────┐
             │                 │             │
             ↓             Interrupt      Exception
          Kernel               │             │
             │                 └──────┬──────┘
             │                        ↓
             └─────────────────────> Kernel
                                      │
                                      ↓
                               필요하면 Signal
                                      │
                                      ↓
                                  Process
```
#### System Call
>User Mode의 프로그램이 Kernel에게 운영체제의 서비스를 요청하기 위한 공식적인 인터페이스 

"커널아 이거 좀 해줘"
(예시) read, write, socket, mmap
#### Interrupt
>CPU가 실행 중일 때 외부 장치 등의 이벤트가 발생하여 CPU에 처리를 요청하는 메커니즘

"cpu야 외부로부터 처리할 일이 생겼다"
(예시) Timer Interrupt, Network Card, Disk, Keyboard

#### Exception
>CPU가 명령어 실행 중 특정 조건을 감지하여 정상적인 실행 흐름을 잠시 중단하고, 운영체제의 처리가 필요함을 알리는 이벤트

"CPU: 뭔가 잘못 됐는데?"
(예시) Page Fault, Invalid Instruction, 잘못된 메모리 접근
#### Signal
>Kernel이 Process/Thread에게 특정 이벤트가 발생했음을 알리는 비동기적인 소프트웨어 알림 메커니즘

"프로세스야, 너한테 이런 이벤트가 발생했어"
(예시) SIGTERM, SIGKILL, SIGINT


# system call, interrupt 예시
```
1. System Call
Process
   ↓
User Mode
"커널아 네트워크 I/O 해줘"
   ↓
Kernel Mode


2. Network I/O 완료
Network Card
    │
    │ Hardware Interrupt
    ↓
CPU
    ↓
Kernel Mode
    ↓
Interrupt Handler
    ↓
"데이터 도착했네"
    ↓
A를 Runnable 상태로 변경
    ↓
Scheduler
    ↓
Thread A 선택
    ↓
A의 실행 상태 복원
    ↓
A Kernel Mode
    ↓
recv() 처리 완료
    ↓
A User Mode
```



# exception, signal 예시
```
┌──────────────────────────┐
│       Thread A            │
│       User Mode           │
│                           │
│       *p = 10             │
└────────────┬─────────────┘
             │
             ↓
          CPU Exception
             │
             ↓
┌──────────────────────────┐
│       Thread A            │
│       Kernel Mode         │
│                           │
│  Exception Handler        │
│        ↓                  │
│  메모리 접근 확인         │
│        ↓                  │
│  "잘못된 접근이다"         │
│        ↓                  │
│  SIGSEGV pending          │
└────────────┬─────────────┘
             │
             ↓
     User Mode 복귀 준비
             │
             ↓
      Signal Delivery
             │
             ↓
┌──────────────────────────┐
│       Thread A            │
│       User Mode           │
│                           │
│       SIGSEGV handler     │
└──────────────────────────┘
             │
             ↓
      signal return
             │
             ↓
       종료 또는 복귀

```

Exception이 발생하면 CPU가 커널로 제어를 넘기고, 커널은 해당 Exception을 처리.
그 처리 결과가 프로세스에 알려져야 한다면 Signal을 사용.
