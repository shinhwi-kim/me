
>Go에서 함수를 독립적으로 실행시키는 매우 가벼운 실행 단위

# Goroutine vs Thread
```
OS Thread
   │
   ├── goroutine A
   ├── goroutine B
   ├── goroutine C
   └── goroutine D
```

Process와 Thread는 OS가 관리하는 실행 단위.
goroutine은 Go runtime이 관리하는 실행 단위
Go runtime이 goroutine을 관리하면서 적절한 OS thread에서 실행.
goroutine은 OS thread보다 훨씬 가벼움
(thread의 context switching에는 kernel-level scheduling이 들어가야함)
# **"Don't communicate by sharing memory; share memory by communicating."**

goroutine끼리 데이터를 같이 사용해야할 때, memory를 같이 쓰면서 lock을 잡는 것보다는 `channel`을 통해 데이터를 주고받는 방식을 선호


