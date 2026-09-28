# message queue
##### 장점
- Producer와 Consumer간의 **decoupling**
- Producer는 메세지만 넣고 바로 응답하는 **비동기 처리**
- Producer나 Consumer가 잠깐 죽어도 메세지 큐가 남아있어서 **장애 격리**
- 트래픽이 몰려도 Consumer가 자기 속도로 소화할 수 있게 하는 **버퍼링**
##### 단점
- queue라는 관리할 시스템이 하나 더 생김
- 메세지가 언제 처리될지는 보장안됨
- 메세지가 유실되거나 중복 처리되거나


## 방식
- Point-to-Point: **하나의 메세지를 딱 하나의 Consumer만 가져간다**
```
                        ┌──▶ [워커 A]  (메시지 1, 4 처리)
[Producer] ──▶ [ 큐 ] ──┼──▶ [워커 B]  (메시지 2, 5 처리)
                        └──▶ [워커 C]  (메시지 3, 6 처리)
```
(RabbitMQ의 queue, AWS SQS)

- Pub/Sub: **하나의 메시지를 여러 Subscriber가 각각 받는다.**
```
                                 ┌──▶ [이메일 서비스]    (주문 1, 2, 3 모두 받음)
[주문 서비스] ──▶ [ 토픽: 주문 ] ─┼──▶ [포인트 서비스]    (주문 1, 2, 3 모두 받음)
                                 └──▶ [추천 서비스]      (주문 1, 2, 3 모두 받음)
```
(Google Cloud Pub/Sub, AWS SNS, RabbitMQ의 Exchange)

