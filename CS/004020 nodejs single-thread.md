## 요약
Node.js는 JavaScript 코드를 실행하는 main thread는 하나이고 Event Loop를 중심이다. 네트워크 I/O는 OS의 비동기 I/O 이벤트 메커니즘(예: Linux의 epoll)을 활용하며, epoll로 직접 처리하기 어려운 일부 작업은 libuv의 Thread Pool 등에 맡겨 Event Loop가 blocking되지 않도록 하는 구조


```
                    Node.js
                       │
                       ▼
               ┌─────────────┐
               │ Event Loop  │
               │ Main Thread │
               └──────┬──────┘
                      │
             ┌────────┴─────────┐
             │                  │
             ▼                  ▼
       Network I/O          Blocking 작업
             │                  │
             ▼                  ▼
           epoll           libuv Worker
             │                  │
             └────────┬─────────┘
                      ▼
                 작업 완료
                      │
                      ▼
                 Event Loop
                      │
                      ▼
              JavaScript 실행
```

## blocking I/O의 작업에 대해 
nodejs의 libuv (OS의 비동기 I/O와 Thread Pool 등을 사용할 수 있게 해주는 C/C++ 기반의 라이브러리)에 의해 실행되는데, blocking I/O에서는 main thread가 블락킹 되버리므로 thread pool에 있는 worker thread를 이용함

그래서 nodejs는 완전 싱글쓰레드다 라고 말하기보다는
"JavaScript 실행 모델이 하나의 메인 스레드 + Event Loop 중심이다. nodejs 프로세스 내부에는 libuv의 worker thread pool 같은 다른 스레드도 존재하며 blocking 작업을 처리할 수 있다."
라고 이해하면 좀 더 좋을 듯 하다


