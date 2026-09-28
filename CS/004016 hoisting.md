
## Hoisting
> 변수와 함수 선언이 스코프 최상단으로 "끌어올려지는" 것처럼 동작하는 현상. 실제로 코드가 이동하는게 아니라 JS엔진이 실행 전 컴파일(파싱) 단계에서 선언을 미리 메모리에 등록해두는 것

```javascript
foo(); // 정상 작동 
function foo() { console.log("hi"); }
```

## let vs var
```javascript
console.log(a); // undefined (에러 아님)
var a = 5;


console.log(b); // ReferenceError: Cannot access 'b' before initialization
console.log(c); // ReferenceError
let b = 5;
const c = 5;
```
var는 선언+ 초기화(undefined)가 호이스팅됨
그래서 선언 전에 접근해도 undefined가 나옴

let, const는 선언만 hoisting됨. 초기화는 선언문 도달할 때까지 이루어지지 않아서 TDZ(Temporal Dead Zone) 에러 발생

## 함수 선언 vs 함수 표현식

```javascript
foo(); // 정상 작동
function foo() { console.log("hi"); }

bar(); // TypeError: bar is not a function
var bar = function() { console.log("hi"); };
```
함수 선언문은 통째로 호이스팅됨
var bar가 호이스팅 되듯이 undefined로 되어있어서 함수로서 동작하지 못함.
