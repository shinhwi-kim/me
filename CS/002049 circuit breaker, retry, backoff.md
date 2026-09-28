> 분산 시스템에서 장애가 전파(cascading failure)되는 걸 막기 위한 패턴들. 하나의 서비스 장애가 그걸 호출하는 모든 서비스로 번지는 걸 방지.

## Circuit Breaker
> 전기 회로 차단기에서 따온 개념. 실패율이 임계치를 넘으면 아예 호출을 차단해서 실패할 게 뻔한 요청으로 자원을 낭비하지 않게 함.

```
Closed (정상, 요청 통과)
   │
   │ 실패율 임계치 초과
   ▼
Open (차단, 즉시 실패 응답 — 호출 자체를 안 함)
   │
   │ 일정 시간 경과
   ▼
Half-Open (시험적으로 일부 요청만 통과시켜봄)
   │
   ├─ 성공 ──▶ Closed로 복귀
   └─ 실패 ──▶ 다시 Open
```

- Open 상태에서는 downstream 서비스가 이미 죽어있는 걸 알기 때문에 바로 실패(또는 fallback 응답) 반환 → downstream을 더 힘들게 만들지 않고, caller의 thread/connection도 아낌

## Retry

일시적 실패(네트워크 hiccup, 순간적 과부하)에 대해 자동으로 재시도.
- **멱등성(idempotency)이 보장된 요청에만** 안전하게 적용 가능 (100013 참고) — POST처럼 부작용 있는 요청을 무작정 재시도하면 중복 처리 위험
- 재시도 횟수 제한 필수 (무한 재시도는 오히려 장애 증폭)

#### Backoff 전략

- **Fixed interval**: 매번 동일 간격 재시도 — 동시에 실패한 모든 클라이언트가 똑같은 타이밍에 다시 몰림(thundering herd) 위험
- **Exponential Backoff**: 재시도 간격을 지수적으로 늘림 (1s → 2s → 4s → 8s...) — 장애 상황에서 부하를 빠르게 줄여줌
- **Jitter 추가**: exponential backoff에 랜덤 값을 더해서 여러 클라이언트의 재시도 타이밍이 겹치지 않게 분산 ("Exponential Backoff and Jitter")


