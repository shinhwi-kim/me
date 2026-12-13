
## 전체 흐름
기본적으로 javascript에서 비동기 작업을 실행하는 방식은
- microTask: `Promise` (asycn/await, then) 이후의 continuation 작업
	- Promise: 미래에 결과가 나올 값을 표현하고, 그 결과를 이어서 처리하기 위한 객체/메커니즘
	  (3가지 상태: pending, fulfilled, rejected)
- macroTask: `setTimeout`, `setInterval`, `setImmediate`의 callback, 일부 I/O callback, ... 
두가지 방식이 있다.

```
Macro Task 실행 (사실 이부분은 그냥 javascript 시작 부분인데, 그냥 즉시 시작된 macro Task라고 봐도 될듯)
                    │
                    ▼
             동기 JS 실행 (Call Stack 쌓임)
                    │
                    ▼
            Call Stack 빔
                    │
                    ▼
          ┌─────────────────┐
          │ microTask Queue │◀─────┐
          └────────┬────────┘      │
                   │               │
	        하나 꺼내 실행            |
                   │               │           
             Promise.then() ───────┘
             새로운 Microtask 추가
                   │
                   ▼
          microTask Queue가 빌 때까지 반복
                   │
                   ▼
          ┌─────────────────────────────────────┐
          │ 다음 macroTask Queue에서 하나 꺼내서 실행 │ ────────────> 제일 위로
          └─────────────────────────────────────┘
```
간단히 보면 이런 그림이고, 말로 해보면 (대충)
지금 진행중인 동기 JS 코드를 쭉 다 실행하면서 setTimeout, setInterval 이런것들은 macroTask Queue에 
Promise 객체는 microTask Queue로 쌓이게됨
그리고 동기 JS코드 다 실행 후 microTask Queue를 싹다 비움 (새로 쌓이면 그것도 다 비움)
그리고 다 비이면 macroTask에서 한개 꺼내서 실행
반복

#### 코드를 진행하다가 만나는 것들에 따른 세부 상황
| 만난 것                         | 어떻게 됨                                                     |
| ---------------------------- | --------------------------------------------------------- |
| `console.log()`              | 즉시 Call Stack에서 실행                                        |
| 일반 함수 호출                     | Call Stack에서 실행                                           |
| CPU 계산                       | 끝날 때까지 Call Stack 점유                                      |
| `Promise.then()`             | 새로운 Microtask 예약                                          |
| `await` + 아직 pending Promise | async 함수 중단, 나중에 continuation을 Microtask로 예약              |
| `setTimeout()`               | Timer에 등록하고 Microtask는 계속 실행                              |
| `fetch()`                    | 네트워크 작업 시작, Promise를 반환하고 계속 실행                           |
| `await fetch()`              | 네트워크 작업 시작 → 현재 async 함수 중단 → 완료 후 continuation Microtask |
#### macroTask, microTask Queue에 쌓이는 시점
사실 해당 코드 부분이 실행되자마자 큐에 들어가는건 아니고, 
걔네들의 조건이 완료되고 callback이나 Promise Reaction이 Queue에 들어감

```
             비동기 작업 시작
                    │
          ┌─────────┼─────────┐
          ▼         ▼         ▼
       Timer      Network    File I/O
          │         │         │
          │       epoll      Worker Pool
          │         │         │
          ▼         ▼         ▼
       시간 만료   데이터 도착   작업 완료
          │         │         │
          └─────────┼─────────┘
                    │
                    ▼
             "완료 / 실행 가능"
                    │
              ┌─────┴─────┐
              ▼           ▼
         Callback       Promise Reaction
              │           │
              ▼           ▼
    Macro Task Queue     Microtask Queue
                            
```

###### macroTask queue 생김새
사실 한개는 아니고 
```
        ┌──────────────┐
        │    Timers    │ ← timer callback
        └──────┬───────┘
               ↓
        ┌──────────────┐
        │    Poll      │ ← I/O callback
        └──────┬───────┘
               ↓
        ┌──────────────┐
        │    Check     │ ← setImmediate
        └──────┬───────┘
               ↓
             반복
```
요런식으로 생겼음. 그냥 뭐 아무튼 묶어서 macroTask queue에 들어간다고 일단 추상화해도 될듯


#### I/O의 callback 방식 vs await 방식
```javascript
fs.readFile("test.txt", (err, data) => {
  console.log(data);
});
```

```
fs.readFile()
     │
     ▼
File I/O
     │
     ▼
파일 읽기 완료
     │
     ▼
callback이 실행 가능한 상태
     │
     ▼
Node Event Loop의 I/O 처리
     │
     ▼
callback이 macroTask Queue로
     │
     ▼
Call Stack
      ↓
console.log(data)
```
여기서는 macroTask로 실행된다고 보면 되고,

```javascript
const data = await fs.readFile("test.txt");
console.log(data);
```

```
fs.readFile()
      ↓
File I/O 시작
      ↓
Promise pending
      ↓
await
      ↓
async 함수 일시 중단
      │
      │
      │   파일 읽는 동안
      │   async 함수 쪽은 다른 일을 할 수 있음
      │
      ▼
File I/O 완료
      ↓
Promise fulfilled
      ↓
await 이후 continuation가 microStack Queue로
      ↓
Call Stack
      ↓
console.log(data)
```
여기서는 microTask로 실행됨

## microtask starvation
> Microtask Starvation = Microtask가 Event Loop의 실행 기회를 계속 독점해서 다른 작업(Macro Task 등)이 굶는 현상

```javascript
function loop() {
  queueMicrotask(() => {
    console.log("micro");

    loop();
  });
}

loop();

setTimeout(() => {
  console.log("timer");
}, 0);
```
microTask가 다음 microTask를 만들어서 MicroTask Queue가 비이질 않아서 timer callback이 실행이 안됨


## process.nextTick
> 노드 전용 큐, 지금 실행 중인 동기 코드가 끝나자마자, 다른 어떤 비동기 작업보다도 먼저 실행할 것을 담는 큐
```
현재 실행 중인 코드 (동기)
 → process.nextTick 큐      ← Node 전용, Promise보다 먼저
 → microtask 큐 (Promise)
 → 다음 macrotask (타이머, I/O 콜백, setImmediate ...)
```

예시
```js
setTimeout(() => console.log('timeout'));
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));
console.log('sync');

// 출력: sync → nextTick → promise → timeout
```