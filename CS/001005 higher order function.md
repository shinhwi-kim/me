
Higher-Order Function (HOF) 고차원 함수는
`함수를 인자로 받거나, 함수를 반환하는 함수` 이다.

#### 함수를 인자로 받는 경우

예로 들면
```typescript
[1, 2, 3].map(x => x * 2);
```
이 경우 map은 함수를 인자로 받는 고차원 함수이다.

map과 같은 행동을 하는 고차원 함수를 간단히 만들어보면

```typescript
function myMap(arr, callback) {
    const result = [];

    for (const value of arr) {
        result.push(callback(value));
    }

    return result;
}
```

요렇게 만들어 볼 수 있다.

#### 함수를 반환하는 경우

```typescript

function multiplyBy(n) {
	return x => x * n;
}

const double = multiplyBy(2);
const triple = multiplyBy(3);

double(10); // 20
triple(10); // 30
```

여기서 multiplyBy는 인자 n으로 곱하는 함수를 반환하는 함수이다. 

# 고차함수의 장점

```
// 일반적인 함수 
데이터 → [정해진 동작] → 결과 

// 고차 함수 
데이터 + [동작을 전달] → 결과 
			↑ 
		외부에서 결정
```

코드 재사용성이 높아지고, 동작을 분리하고 조립할 수 있다.

예를 들어 filter를 생각해보면
```typescript
users.filter(user => user.age >= 20);
```

조건에 맞는 것만 골라낼거야 (filter) 라는 것과
20세 이상에 대해서 (how?) 라는 두 개를 구분할 수 있게 된다.

