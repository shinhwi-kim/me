
# Scope
> 변수를 어디에서 접근할 수 있는지를 결정하는 규칙

#### Global Scope
> 함수나 블록 바깥에서 선언된 변수 
```javascript
let a = 10;

function foo() {
  console.log(a);
}

foo(); // 10
```
a는 global scope라서 foo() 안에서도 접근 가능

#### Function Scope
> 함수 자신만의 scope
```javascript
function foo() {
  let a = 10;

  console.log(a); // 10
}

foo();

console.log(a); // ReferenceError
```
a는 foo 함수의 scope에 존재

#### Block Scope 
```javascript
if (true) {
  let a = 10;
  var b = 20;
}

console.log(a); // ReferenceError
console.log(b); // 20
```
let, const는 if 안에서 block scope를 가짐
var는 block scope를 만들지 않고 가장 가까운 function scope에 귀속됨
(그래서인지 var는 잘 쓰지 않음... 참 다행인듯)

#### Scope Chain
javascript에서는 변수를 찾을 때, 현재 Scope -> 바깥 Scope -> 더 바깥 ... -> ... -> Global Scope 순서로 찾아감 (반대로는 안됨)

```javascript
let a = 1;

function foo() {
  let b = 2;

  function bar() {
    let c = 3;

    console.log(a);
    console.log(b);
    console.log(c);
  }

  bar();
}
```

scope를 그려보면
```
Global Scope
├── a
└── foo
    │
    └── Function Scope
        ├── b
        └── bar
            │
            └── Function Scope
                └── c
```

#### Lexical Scope (= Static Scope)
> javascript의 scope는 호출된 위치가 아니라 함수가 작성된 위치를 기준으로 결정돼

```javascript
let a = "global";

function foo() {
  console.log(a);
}

function bar() {
  let a = "bar";

  foo();
}

bar(); // 결과 "global"
```
foo()가 bar() 안에서 호출했으니 bar의 a를 사용할 것 같지만 그렇지 않음.

```
Global
├── a = "global"
├── foo
│   └── a를 찾으면 Global로 감
│
└── bar
    └── a = "bar"
```
foo의 부모 scope는 bar가 아니라 Global
(아 이거... 대부분의 언어가 다 이러네.. 동적 스코프가 오히려 우리한테는 어색함)

# Closure
> 함수가 자신이 선언된 스코프(lexical scope)를 기억해서, 그 스코프 밖에서 실행되어도 그 변수에 접근할 수 있는 현상

(렉시컬 스코프를 사용하는 언어는 대부분 closure가 가능함 go, python ....)

```javascript
function outer() {
  let count = 0;

  return function inner() {
    count++;
    console.log(count);
  };
}

const counter = outer();

counter(); // 1
counter(); // 2
counter(); // 3
```
outer()는 이미 실행이 끝났는데도, inner는 count를 기억하고 있음.
왜냐하면 Inner가 선언될 당시의 scope를 기억하고 있기 때문에.
```
Global
├── outer
└── counter
      │
      ↓
    inner
      │
      │ [[Environment]]
      ↓
    outer Lexical Environment
      │
      └── count = 0
```

