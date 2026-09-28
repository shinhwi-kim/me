# 큰 흐름
```
              Channel
                 │
       값 없음 → G1 park
                 │
                 ↓
              G1 waiting
                 │
                 ↓
          scheduler가 G2 실행
                 │
                 │
              G2: ch <- 10
                 │
                 ↓
          G1을 runnable로
                 │
                 ↓
          scheduler가 G1 실행
```


# 상세 흐름

#### 처음
```Go
ch := make(chan int)

go func() {
    v := <-ch
    fmt.Println(v)
}()
```

#### G1 실행
```
G1
 ↓
<-ch
 ↓
값 없음
```

runtime:
```
G1
 ↓
sudog 생성/연결
 ↓
ch.recvq에 등록
 ↓
G1 = waiting
 ↓
scheduler에 park 요청
 ↓
다른 G가 실행됨
```
`G`: 실제 Goroutine

`sudog`: Goroutine과 Channel 사이의 대기 관계를 나타내는 runtime 객체
```
select {
case v := <-ch1:
    // ...
case v := <-ch2:
    // ...
}
G1은 ch1, ch2 둘다 기다리는 중

                 G1
                 │
          ┌──────┴──────┐
          │             │
       sudog          sudog
          │             │
          ▼             ▼
       ch1.recvq     ch2.recvq
       
이러한 관계가 표현되도록 별도의 객체로 runtime이 들고있음
```
`recvq`: Receive를 기다리는 Goroutine들의 대기열
`sendq`: Send를 기다리는 Goroutine들의 대기열 (받을 곳이 없으면 sendq에 등록됨)
```
`sudog`는 "대기 관계 하나"를 나타내는 객체이고, `recvq`/`sendq`는 그런 `sudog`들을 "받기 대기 / 보내기 대기"로 나눠서 관리하는 큐

             Channel
                │
        ┌───────┴───────┐
        │               │
      recvq           sendq
        │               │
        ▼               ▼
 "값 주세요"         "값 보낼게요
  기다리는 G"         그런데 못 보내요"
```
`park`: Goroutine을 잠재워서 실행 대상에서 빼는 것 (Runnable -> Waiting)
#### 나중에 ch <- 10

runtime:
```
ch.recvq
 └── G1
```
발견
```
10
 ↓
G1에게 전달
 ↓
G1 = runnable
 ↓
scheduler가 G1을 다시 실행
```
