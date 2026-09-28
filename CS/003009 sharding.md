# Sharding
> 하나의 큰 테이블/DB를 여러 물리 서버로 수평 분할하는 것. Replication이 "같은 데이터의 복사본"이라면, Sharding은 "다른 데이터를 다른 곳에" 나눠 저장하는 것.

## Sharding 전략
- 어떤 컬럼으로 나누느냐에 따라 이후 모든 쿼리 패턴이 결정됨
- 자주 같이 조회되는 데이터가 다른 샤드에 있으면 join/집계가 비싸짐

#### Range 기반
id 범위로 나눔 (1~1000 → shard1, 1001~2000 → shard2). 특정 범위에 트래픽이 몰리면 hotspot 발생 (최신 유저가 몰린 shard만 부하)
#### Hash 기반
`hash(key) % N`. 균등 분산에 유리하지만 샤드 수를 늘릴 때 대부분의 키가 재배치됨 (rehashing 비용)
#### Consistent Hashing
샤드 추가/제거 시 영향받는 키의 범위를 최소화. 해시 링(ring) 위에 노드와 키를 배치. DynamoDB, Cassandra 등에 built-in되어 있음.
```
              0
         .--------.
       /            \
     /                \
   75                  25
    |                   |
    |                   |
     \                 /
       \             /
         '----------'
              50

서버와 key를 모두 ring위에 배치
serverA: 10
serverB: 40
serverC: 70
hash("user:100") = 15
hash("user:101") = 35
hash("user:102") = 55
hash("user:103") = 80

          A(10)
            ●
          /   \
       80       15
       K103     K100

 C(70) ●         ● B(40)

       K102     K101
          \   /
          
핵심 전략은 **key에서 시계 방향으로 가다가 처음 만나는 서버가 그 key의 서버**
만약 serverD: 55인 서버를 하나 더 추가하면 40 ~ 55의 범위의 키만 serverC로 샤댱되던걸 serverD로 옮기게됨
serverD를 삭제하면 다시 serverC로 보내면됨

실제로는 특정 서버에 key가 몰리는걸 방지하기 위해 (추가 삭제하다보면 한쪽으로만 확 많이 몰리게됨)
Virtual Node라는 개념으로 서버하나를 ring에 여러번 배치함

serverA: 10, 35, 65, 90
serverB: 20, 50, 70, 93
serverC: 30, 55, 80, 97
```
#### Directory 기반
key → shard 매핑을 별도 lookup 테이블/서비스로 관리. 유연하지만 lookup 서비스 자체가 SPOF/병목이 될 수 있음

**Redis Cluster**
레디스는 slot = CRC16(key) % 16384으로 slot을 계산 후, 해당 slot이 어느 node가 관리할지는 따로 매핑함
그래서 hash + directory 기반 이라고 보면 될듯. (단 lookup 서비스가 따로 있는 형태는 아님)
명령어로 slot -> node 소유권을 바꿀 수 있고, 리샤딩 명령어로 이미 있던 데이터까지 migrate완료하면 새로 들어오는 key들도 새 노드로 이동함

**MongoDB**
key를 hash해서 나온 값을 range로 쪼갠 게 chunk. chunk 하나하나를 어느 shard가 담당하는지는 config server가 따로 관리(=directory)
그래서 이것도 hash + directory 기반. Redis Cluster랑 다른 점은 
chunk 개수가 고정이 아니라 데이터 늘어나면 자동으로 쪼개지고(chunk만 더 잘게 쪼개지는거지 다른 shard로 이동하지는 않음), 
balancer가 알아서 특정 샤드가 너무 커지면 chunk를 migrate해서 재배치함 

## 샤딩 후 생기는 문제

- Cross-shard JOIN 불가/비쌈 → 같이 조회되는 데이터는 같은 샤드에 두도록 설계(비정규화)
- Cross-shard transaction(분산 트랜잭션) → 2PC 또는 Saga 패턴 필요
- 전역 유니크 ID 생성이 어려워짐 → Snowflake ID, UUID 등 분산 ID 생성 전략 필요
- Auto-increment PK를 그대로 못 씀 (샤드마다 겹칠 수 있음)

## 리샤딩(재분배)

트래픽/데이터가 늘어서 샤드를 추가할 때 기존 데이터를 재배치해야 함. 무중단으로 하려면 
dual-write (old-shard, new-shard 양쪽에 둘다 write)
점진적 마이그레이션 (데이터를 옮길때 migration 작업 자체가 시스템에 주는 부하를 조절하기 위해 쪼개서)
같은 절차가 필요.
