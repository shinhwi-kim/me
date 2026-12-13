# DB Replication

하나의 DB 데이터를 여러 서버에 복제해서 가용성/읽기 확장성을 확보하는 것.

```
        Write
          │
          ▼
      [Master] ── binlog/WAL 전송 ──▶ [Replica 1]
          │                        ▶ [Replica 2]
        Read (강한 일관성 필요시 Master를 직접 조회)
          
   [Replica 1], [Replica 2] ← Read (일반 조회 분산)
```

## Master-Slave (Primary-Replica)

- write는 master로만, read는 replica로 분산 → read 확장에 유리
- **replication lag**: master에 쓴 데이터가 replica에 반영되기까지 걸리는 시간. 이 사이에 replica를 읽으면 "방금 내가 쓴 데이터가 안 보이는" 문제 발생 (read-your-writes 문제)
  - 해결: 중요한 read는 master로, 또는 쓰기 직후 일정 시간/버전 동기화 확인 후 replica 조회

## 복제 방식

- **비동기(Async)**: master가 commit하면 바로 응답, replica 반영은 나중에 → 성능 좋지만 master 장애 시 최신 데이터 유실 가능
- **동기(Sync)**: replica가 받았다고 확인해야 master가 commit 완료 → 안전하지만 느림, 지연에 취약
- **반동기(Semi-sync)**: 최소 1개 replica가 받았음을 확인 후 commit (MySQL semi-sync가 대표적) — 절충안

## Master-Master (Multi-Master)

양쪽에서 write 가능. 편리해 보이지만 conflict resolution(같은 row를 양쪽에서 동시에 수정)이 어려워서 잘 안 씀. 보통 서로 다른 지역/샤드를 담당하는 식으로 씀.

## Failover

master 장애 시 replica 중 하나를 새 master로 승격. 자동 failover 도구(Orchestrator, Patroni 등)가 replica의 최신 상태를 비교해서 승격 대상 선정 + 나머지 replica 재연결.

