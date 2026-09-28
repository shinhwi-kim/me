# Cache Invalidation Strategies

"컴퓨터 과학에는 두 가지 어려운 문제가 있다: cache invalidation과 naming" 이라는 농담이 있을 정도로 캐시 최신성 유지가 어려운 문제.

## 캐싱 전략

1. **Cache-Aside (Lazy loading)**: 애플리케이션이 직접 캐시를 확인 → miss면 DB 조회 후 캐시에 채움
   ```
   read: cache 확인 → miss → DB 조회 → cache에 저장 → 응답
   write: DB 업데이트 → cache 삭제(무효화)
   ```
   가장 흔한 패턴. 캐시 장애 시에도 DB로 fallback 가능해서 안전한 편

2. **Write-Through**: 쓰기 시점에 캐시와 DB를 동시에(또는 캐시를 거쳐) 갱신. 항상 최신 상태 유지되지만 write latency 증가

3. **Write-Behind (Write-Back)**: 캐시에만 먼저 쓰고, 비동기로 나중에 DB에 반영. write가 빠르지만 캐시 장애 시 데이터 유실 위험

4. **Read-Through**: cache-aside와 비슷하지만 캐시 레이어 자체가 miss 시 DB 조회 책임을 짐 (애플리케이션 코드가 더 단순해짐) - redis에서 해당 기능을 제공하는 것이 아니므로, 별도의 캐시 라이브러리나 캐시 서버/레이어를 구현

## Invalidation(무효화) 방법

- **TTL 기반**: 일정 시간 지나면 자동 만료. 단순하지만 그 사이엔 stale 데이터를 보여줄 수 있음
- **명시적 삭제/갱신**: DB write 시점에 관련 캐시 키를 직접 지우거나 갱신 (`DEL`, `SET`)
- **버전/이벤트 기반**: 데이터 변경 이벤트(CDC, message queue)를 구독해서 캐시를 갱신 — write 경로와 캐시 갱신 로직을 분리 가능

## 흔한 문제

**Cache Stampede (Thundering Herd)**: 인기 키 하나가 만료되는 순간 동시에 수많은 요청이 DB로 몰림
- mutex/lock으로 한 요청만 DB 조회하게 하고 나머지는 대기(re-fetch)
- TTL에 random jitter (TTL = 10분 + random(0~60초) 를 줘서 동시 만료 방지, probabilistic early expiration
**Cache Penetration**: 존재하지 않는 key를 계속 조회(캐시 miss → DB도 없음)해서 DB에 부하 → null 값도 짧은 TTL로 캐싱하거나 Bloom filter로 존재 여부 사전 필터링
- Null Caching
- Bloom Filter  ???
**Cache Avalanche**: 여러 키가 동시에 만료되거나 캐시 서버 자체가 다운되어 트래픽이 한꺼번에 DB로 몰림 
- 여러 키 동시 만료 -> TTL 분산
- redis 서버 다운 -> HA/Cluster (레디스를 고가용성으로 구성), DB 보호 (DB Connection Pool 제한)

