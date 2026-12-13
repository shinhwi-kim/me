

lambda function(람다 함수)는 보통 `이름을 붙이지 않고 바로 만들어서 사용하는 짧은 함수` 라는 의미로 사용한다. 

typescript로 예를 들면 
```typescript
const add = (a, b) => a + b;
```
이런식으로 변수에 간단한 함수를 할당하거나

```typescript
nums.map(x => x+2)
```
이런식으로 람다 펑션을 함수로 넘기는 형태로 쓰인다. 

보통 anonymous function(익명 함수)과 거의 같은 의미로 사용되기도 한다. 
그래서 굳이 두개를 세밀하게 구분하는건 큰 의미 없다고 느껴진다. 

```typescript
// 람다 함수
nums.map(x => x+2)

// 익명 함수
nums.map(function (x) { 
  return x+2 
})
```

익명함수 중에 lambda expression 형태로 표현된 걸 람다 함수라고 말하고, 그래서 크게 보면
```
                 함수
                  │
          ┌───────┴───────┐
          │               │
       이름 있음         이름 없음
       (named)          (anonymous)
                          │
                    ┌─────┴─────┐
                    │           │
               일반 익명함수   람다/람다식
               function()      x => x * 2
```

이런 느낌으로 보면 좋지 않을까~


---
# named와의 성능 차이

named function으로 쓰는게 더 무겁고, anonymous로 쓰는게 더 가볍고, 그런 식으로 보는거 보다는 함수가 언제 생성되고 어떻게 쓰이는지가, 그리고 가독성이 더 중요하다. 

```typescript

// 1. named function
function double(x) {
    return x * 2;
}

for (let i = 0; i < 1000000; i++) {
    arr.map(double);
}

// 2. anonymous function
for (let i = 0; i < 1000000; i++) {
    arr.map(x => x * 2);
}
```

이렇게 두 개의 경우를 보면 1번 함수 객체를 생성해서 arr.map(~)에서 재사용한다고 볼 수 있다. 
그러나 2번의 경우는 매번 함수 객체가 새로 생겨서 실행될 수 있다. 

사실, 2번도 매번 새로 객체를 생성해서 실행되는 건 아니다.ㅎㅎ..

자바스크립트를 실행하는 엔진에서 저 코드를 어떤식으로 최적화할지는 잘 모르기 떄문에..
(저정도는 가뿐하게 최적화 할듯)

그래서 그냥 저런 경우 어떤식으로 작성해야할지는 가독성이 더 좋은 쪽으로 작성하는게 좋아보이고, 정말정말 시간적으로 최적화가 필요해 보이는 경우, 더 신경써서 건드리면 될 것 같다.