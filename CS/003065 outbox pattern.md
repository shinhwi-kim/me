> **비즈니스 데이터 변경"과 "메시지 발행 의도"를 같은 로컬 트랜잭션으로 묶는 것**

## 왜 필요한가?
DB 커밋과 kafka 메세지 발행은 하나의 트랜잭션으로 묶을 수가 없음
- DB 커밋 후 발행 직전에 서버가 죽으면 메세지가 유실됨
- 발행 후 DB 롤백이 일어나면 실제로는 없는 이벤트가 발행됨

## 흐름
1. 같은 트랜잭션에서 `orders` INSERT와 `outbox` INSERT를 함께 처리하고 커밋
2. Relay worker가 outbox에서 아직 안 보낸 row를 읽어 브로커로 발행
3. 발행에 성공하면 해당 row를 sent로 표시하거나 삭제

## Relay 방식
- _Polling publisher_: `WHERE sent_at IS NULL ORDER BY id LIMIT N` 같은 쿼리로 주기적으로 조회. 구현은 단순하지만 지연이 생기고 DB 부하.
- _Transaction log tailing (CDC)_: `Debezium` 같은 도구가 binlog나 `WAL(Write Ahead Log)`을 읽어서 outbox INSERT를 이벤트로 바로 흘려보내요. 지연과 부하가 적은 대신 인프라가 더 무거워요.
- 보장 수준은 at-least-once (sent 마킹 직전에 relay가 죽으면 다시 메세지 발송하게 되므로). 
  -> 반드시 consumer쪽 멱등성이 필요

#### Relay가 여러대일 경우, 같은 row를 중복해서 가져가는 상황이 발생됨
**FOR UPDATE SKIP LOCKED**
```sql
BEGIN;
SELECT * FROM outbox
WHERE sent_at IS NULL
ORDER BY id
LIMIT 100
FOR UPDATE SKIP LOCKED;

-- 발행
UPDATE outbox SET sent_at = now() WHERE id IN (...);
COMMIT;
```
1. `FOR UPDATE`는 내가 읽은 row에 락을 검.
2. `SKIP LOCKED`는 다른 트랜잭션이 이미 락을 건 row를 기다리지 않고 건너뛰고, 다음 row를 가져옴.
3. 그래서 워커 A가 1~100을 잡고 있으면 워커 B는 101~200을 가져가요. DB 락을 일종의 작업 분배 큐처럼 쓰게 됨
4. (단점) A와 B가 병렬로 보내니까 같은 aggregate의 이벤트 순서가 뒤바뀔 수 있음

**그냥 리더를 하나만 두기**
- 리더를 하나만 두고, 대기하다가 리더가 죽으면 넘겨받는 식으로

