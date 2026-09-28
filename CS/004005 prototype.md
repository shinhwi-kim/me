
# `[[Prototype]]`, prototype chain
> 자바스크립트 객체에는 내부적으로 다른 객체를 부모로 참조하는 연결이 하나 있다.

정식 명칭은 `[[Prototype]]`

```
const person = {
  name: "Kim"
};
```

이런 person이라는 객체는
```
person
  │
  └── [[Prototype]]
          ↓
    Object.prototype
          │
          ↓
        null
```
`Object.prototype`을 `[[Prototype]]`관계를 가진다.

그래서 person에 toString()을 구현하지 않아도
1. `person`에서 `toString` 찾음
2. 없음
3. `person.[[Prototype]]`으로 이동
4. `Object.prototype`에서 `toString` 찾음
5. 실행

# `__proto__`

개발자가 객체의 `[[Prototype]]`을 접근할 때  `__proto__`로 접근한다.

```javascript
const person = {
  name: "Kim"
};

console.log(person.__proto__); // Object.prototype
```

현대에는
```javascript
Object.getPrototypeOf(person)
Object.setPrototypeOf(obj, proto)
```
을 더 선호

# prototype
```javascript
function Person(name) {
  this.name = name;
}

console.log(Person.prototype);
```
여기서 `Person.prototype`은 Person 함수가 가지고 있는 일반적인 프로퍼티다.
그리고 이 객체는
```
Person.prototype
      │
      └── constructor → Person
```

이건 왜 가지는가를 보면

```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.hello = function () {
  console.log(`Hello ${this.name}`);
};

const a = new Person("Kim");
const b = new Person("Lee");
```
여기서 a, b 두개의 객체는 Person이라는 클래스로 만들어진 것이고,

```
a, b
│
├── name: "Kim", "Lee"
│
└── [[Prototype]]
        ↓
   Person.prototype
        │
        └── hello()
```
이러한 관계를 가진다.

prototype에 함수를 정의하는 이유는
```javascript
function Person(name) {
  this.name = name;

  this.hello1 = function () {
    console.log(`Hello ${this.name}`);
  };
}
/*
a
 └── hello1 → 함수 A
b
 └── hello1 → 함수 B
c
 └── hello1 → 함수 C
*/

Person.prototype.hello2 = function () {
  console.log(`Hello ${this.name}`);
};
/*
a ─────┐
b ─────┼──→ Person.prototype ──→ hello 함수
c ─────┘
*/
```
hello1은 객체가 만들어질때마다 새로운 hello1함수가 만들어지고,
여러 객체가 hello2를 공유할 수 있다.

이걸 Person이라는 함수를 만들고, `new`로 만들면
내부적으로 대략
```javascript
// const a = new Person("Kim");
const a = {};
Object.setPrototypeOf(a, Person.prototype);
Person.call(a, "Kim");
```
이런 일이 일어난다.

그래서 최종적으로 관계가

```
  ┌────────────────────┐
  │      Person        │
  │      (함수)         │
  └────────────────────┘
		│
		│ .prototype
		↓
  ┌────────────────────┐
  │ Person.prototype   │
  └────────────────────┘
		↑
		│ [[Prototype]]
		│
  ┌────────────────────┐
  │      person        │
  │      (객체)         │
  └────────────────────┘
```

현대에는 함수로 정의안하고, `class` 문법을 사용한다.

즉 대충 보면
**결국 JavaScript의 상속은 prototype chain이다**

# constructor
> `constructor`는 prototype 객체에 있는 Person 함수를 가리키는 프로퍼티다.

```javascript

function Person() {}
console.log(Person.prototype.constructor === Person); // true
```

구조적으로 보면
```
Person
  │
  │ prototype
  ↓
Person.prototype
  │
  │ constructor
  ↓
Person
```

# 정리

전체 구조를 한번에 보면
```
                 Person 함수 (class)
                    │
                    │ .prototype
                    ↓
             Person.prototype
                    │
          ┌─────────┴─────────┐
          │                   │
      constructor           hello(), ...
          │
          ↓
Person (Person.prototype.Person)


     new Person("Kim")
            │
            ↓
        person 객체
            │
            │ [[Prototype]]
            ↓
     Person.prototype
            │
            │ [[Prototype]]
	 Object.prototype
		    │
		    ↓
		  null

```

| 개념                 | 의미                                     |
| ------------------ | -------------------------------------- |
| `[[Prototype]]`    | 객체가 가지고 있는 **실제 prototype 연결**         |
| `__proto__`        | `[[Prototype]]`을 접근하는 오래된 방식           |
| `Person.prototype` | `Person` 함수가 가지고 있는 **prototype 객체**   |
| `constructor`      | prototype 객체에서 원래 생성자 함수를 가리키는 일반 프로퍼티 |

# class에서의 메소드 사용 방식

1. instance method 
   prototype에 정의 -> 메소드 공유 (일반적인 클래스 함수) 
```
class Person {
  hello() {
    console.log(this.name);
  }
}
```

2. instance-specific method / per-instance method
   생성자에서 정의 -> 인스턴스마다 새 함수
```javascript
function Person(name) {
  this.name = name;

  this.hello1 = function () {
    console.log(`Hello ${this.name}`);
  };
}

class Person {
  constructor(name) {
    this.name = name;

    this.hello = function () {
      console.log(this.name);
    };
  }
}
```

3. static method / class method
> 클래스 자체에서 호출하는 함수
```javascript
class Person {
  hello() {}
  
  static helloStatic() {}
}

Person.helloStatic(); // ✅
```
prototype에서의 관계로 보면
```

Person
 ├─ helloStatic()     ← static method / class method
 │
 └─ prototype
      └─ hello()      ← instance method
```