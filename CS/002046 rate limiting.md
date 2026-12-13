# Rate Limiting

특정 시간 동안 허용되는 요청 수를 제한해서 서버 과부하, 남용(abuse), 특정 유저의 리소스 독점을 방지하는 기법.

## 알고리즘

1. **Fixed Window Counter**: 고정 시간창(예: 1분)마다 카운터 초기화. 구현 단순하지만 경계 부근에서 순간적으로 2배 트래픽 허용 가능 (0:59에 100개 + 1:00에 100개 = 2초 사이 200개)
```
key: 2026-09-18T01:46 (EXPIRE 60s)
에다가 incr 해서 1분 사이 request 카운트
```

2. **Sliding Window Log**: 각 요청의 timestamp를 모두 저장하고, 매 요청마다 window 밖의 기록을 제거하며 개수 계산. 정확하지만 메모리 비용 큼
```
zset에다가 timestamp를 score로 해서 
1분보다 오래된요청은 삭제, 새로들어오는 요청은 추가
해당 zset 사이즈로 개수 세서 현재 요청을 허용할지 거부할지 정하면 됨

이거보다 좀 더 빠르게 하려면

크기 1000짜리 LIST를 사용해서
LINDEX key L-1 확인해서
- 비어있으면 approve
- 시간이 윈도우 밖이면 해당 내용 pop하고 approve
- 시간이 윈도우 안이면 1000개가 전부다 윈도우 안에서 일어난 요청이란 뜻이므로 throttle
- approve되면 0 index에 push
```

3. **Sliding Window Counter**: fixed window의 단순함 + 이전 window 비율을 가중합해서 경계 문제 완화 (근사치, 실무에서 많이 씀)
```
previous = 이전 window 요청 수
current  = 현재 window 요청 수
p        = 현재 window 진행률

previous * (1-p) + current < window_limit
이 만족해야함
Fixed Window Counter처럼 구현하는데, 이전 윈도우랑 같이 가중합해서 계산하면 됨
```

4. **Token Bucket**: 일정 속도로 토큰이 버킷에 채워지고, 요청마다 토큰 소비. 버킷이 비면 요청 거부. **버스트 허용**(순간적으로 쌓인 토큰만큼은 한꺼번에 처리 가능)이 특징
```
read
  ↓
calculate refill (지금 가능한 토큰량)

elapsed = current_time - last_refill_time
available_tokens = MIN(token_capacity, current_tokens + refill_rate * elapsed)
  ↓
check available token 
  ↓
decrement
  ↓
save

이 과정이 하나의 atomic operation으로 묶여서 실행되면 됨
보통 lua script로 작성함
```

5. **Leaky Bucket**: 요청이 큐에 쌓이고 일정한 속도로만 빠져나감. 버스트를 흡수하되 처리 속도는 항상 균일 (출력 속도 제한이 목적일 때)
```
redis에 LIST같은 자료구조로 push, lpop해서 일정한 속도로 리퀘스트 처리
```

## 분산 환경에서의 구현

- 서버가 여러 대면 로컬 메모리 카운터로는 전체 rate를 제어 못 함 → Redis 같은 중앙 저장소에 카운터를 두고 원자적 연산(`INCR` + `EXPIRE`, 또는 Lua script로 원자성 보장)으로 구현
- Redis 부하를 줄이려면 근사치를 허용하는 방식(각 서버가 로컬로 일부 처리 후 주기적 동기화)도 사용
	- INCR나 이런걸로 1씩 증가시키는게 아니라, 각각 서버가 1000개씩 가져가서 따로 속도 조절하는 식으로 (매 요청마다 INCR를 위한 레디스 접근을 방지)

## 초과 시 응답

- `HTTP 429 Too Many Requests` + `Retry-After` 헤더로 클라이언트에게 언제 재시도할지 안내

