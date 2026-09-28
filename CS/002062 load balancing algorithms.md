# Load Balancing Algorithms

여러 서버 인스턴스로 트래픽을 분산시키는 방법. 어떤 기준으로 "다음 요청을 어디로 보낼지" 정하느냐가 알고리즘의 핵심.

## L4 vs L7 로드밸런싱

- **L4 (Transport layer)**: IP/Port 기준으로만 라우팅. 패킷 내용을 안 보므로 빠름. TCP 커넥션 자체를 분산
- **L7 (Application layer)**: HTTP 헤더, URL path, 쿠키 등을 보고 라우팅 가능 → 더 똑똑한 분산(예: `/api/*`는 A서버, `/static/*`는 B서버) 가능하지만 오버헤드 있음

## 알고리즘

1. **Round Robin**: 순서대로 하나씩 돌아가며 분배. 단순하지만 서버 성능/현재 부하 차이를 반영 못함
2. **Weighted Round Robin**: 서버 스펙에 따라 가중치를 둬서 더 좋은 서버가 더 많이 받게 함
3. **Least Connections**: 현재 연결 수가 가장 적은 서버로 보냄. 요청 처리 시간이 서버마다/요청마다 다를 때 Round Robin보다 균형이 잘 맞음
4. **Least Response Time**: 응답 시간 + 연결 수를 함께 고려
5. **IP Hash / Consistent Hashing**: 클라이언트 IP(or 특정 key)를 해시해서 항상 같은 서버로 보냄 → **세션 고정(sticky session)**이 필요할 때 사용. 서버 추가/제거 시 영향 최소화하려면 consistent hashing 사용 (100005 샤딩과 같은 원리)

## Health Check

- 로드밸런서가 주기적으로 각 서버에 헬스체크 요청을 보내서, 응답 없거나 비정상이면 그 서버를 풀에서 제외
- Active(로드밸런서가 직접 ping) vs Passive(실제 트래픽 처리 중 실패율 관찰) 방식

## Sticky Session 문제

- 특정 유저를 항상 같은 서버로 보내면(세션 데이터가 서버 로컬 메모리에 있는 경우 등) 그 서버 장애 시 세션 유실
- 근본적 해결은 서버를 **stateless**하게 만들고 세션을 외부 저장소(Redis 등)로 빼는 것 — 그러면 어느 서버로 가도 상관없어서 로드밸런싱이 훨씬 자유로워짐

## DNS 레벨 로드밸런싱 (GSLB)

- 여러 데이터센터/리전 간 분산은 로드밸런서 이전에 DNS 단계(GeoDNS, Anycast)에서 이루어지는 경우가 많음 — 사용자와 가까운 리전으로 먼저 라우팅 후, 그 안에서 L4/L7 로드밸런서가 다시 분산
