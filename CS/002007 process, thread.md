
# process
>실행 중인 프로그램에 OS가 부여한 **독립적인 실행 환경**

- 독립적인 virtual address space

# Thread
>Thread는 Process 내부의 **실제 실행 흐름**

```
Process
│
├── Thread A ── 실행 흐름
├── Thread B ── 실행 흐름
└── Thread C ── 실행 흐름
```

- process가 가지는 virtual address space를 공유
- stack, registers(cpu 실행 상태)는 각자 가짐



# 데이터 교환

## process
독립적인 메모리 공간을 가짐

**IPC** (Inter-Process Communication)
- Pipe
- Unix Domain Socket
- TCP/UDP Socket
- Shared Memory
- Message Queue
- Signal

## Thread
process의 메모리 공유
- Mutex
- Semaphore
- Condition Variable
- Atomic
- Lock-free data structure

