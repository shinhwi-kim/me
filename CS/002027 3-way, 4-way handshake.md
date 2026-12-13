# TCP Handshake

## 3-way handshake (연결 수립)

SYN (Synchronize)
```
Client                     Server
  │────── SYN ────────▶│   "연결하고 싶어" (seq=x) 내 시작 번호는 x야
  │◀──── SYN+ACK ──────│   "알겠어, 나도" (seq=y, ack=x+1), 네 x확인했고, 나는 y 시작이야
  │────── ACK ────────▶│   "네 y 확인" (ack=y+1)
  │                    │
  │◀═════ 연결 완료 ════▶│
  │◀══ TLS Handshake ══▶│  (https 통신일 경우)
  
```

- 양방향으로 각자의 시퀀스 번호를 교환/확인해야 하므로 3번이 최소 (SYN, SYN+ACK, ACK)
- Server는 SYN을 받으면 `SYN_RECEIVED` 상태로 대기 큐(backlog)에 넣어둠 → 이 큐가 가득 차면 **SYN Flood** 공격에 취약 (대량의 SYN만 보내고 ACK를 안 보내서 큐를 고갈시킴)

#### SYNFlood 방어법: SYN Cookie
```
0. TCP SYN Cookie 설정 활성화
   
SYN
 ↓
cookie 계산 
5-tuple(양쪽 IP/Port) + time_counter + 서버만 아는 secret 단방향 hashing
 ↓
SYN+ACK(seq=cookie)
 ↓
[server에 연결 상태 저장 X]
 ↓
ACK(ack=cookie+1)
 ↓
cookie 검증 (클라이언트가 보낸 ACK의 정보와 time_counter 후보 + secret으로 hashing 재계산)
 ↓
[server에 이제 연결 상태 생성]
 ↓
ESTABLISHED
```
5-tuple: (출발지 IP, 출발지 Port, 목적지 IP, 목적지 Port, Protocol)
time_counter: 서버는 전역적으로 대략 몇십 초 단위(리눅스는 관례적으로 64초)로 1씩 증가하는 카운터를 하나 들고 있음. 너무 오래된 핸드쉐이크는 정상적인 상황이 아니라고 판단하는 용도로도 쓰임

원래 SYN 요청이 오면 server kernel에
```
┌──────────────────────────────┐
│ 아직 완성되지 않은 연결       │
│                              │
│ Client IP                    │
│ Client Port                  │
│ Server IP                    │
│ Server Port                  │
│ TCP Sequence 정보            │
│ TCP Window 관련 정보         │
│ TCP 옵션 정보                │
│ 상태 = SYN_RECEIVED          │
│ 재전송 타이머                │
│ 기타 TCP 상태                │
└──────────────────────────────┘
```
이러한 데이터를 SYN backlog 같은 대기 구조에서 관리. 그래서 저장해야할 데이터가 많음
(kernel 설정으로 SYN backlog를 늘리거나, ACK를 기다리는 timeout을 줄이기도 함)

SYN Cookie에서는 해당 데이터를 저장하지 않고
hashing(5-tuple + time_counter + 서버만 아는 secret) 계산해서 seq 번호로 보냄
나중에 cookie 재계산으로 올바른 핸드쉐이크인지 확인

이걸 적용하고 나서도 해결이 안되는 대규모 공격은 
서버까지 일단 패킷이 들어와서 처리가 되는거 자체가 부담이므로
```
				SYN Flood
				   │
				   ▼
		  ┌─────────────────┐
		  │ DDoS Protection  │  ← 대규모 공격
		  └────────┬────────┘
				   ↓
		  ┌─────────────────┐
		  │ Firewall / LB   │  ← filtering/rate limit
		  └────────┬────────┘
				   ↓
		  ┌─────────────────┐
		  │ TCP Stack       │
		  │ SYN Cookie      │  ← SYN backlog 보호
		  │ backlog tuning  │
		  │ timeout         │
		  └────────┬────────┘
				   ↓
				Server
```
## 4-way handshake (연결 종료)

```
Client                     Server
  │──────── FIN ──────────▶│   "나 끝낼게"
  │◀──────── ACK ──────────│   "확인"
  
  │◀───── 남은 DATA ────────│  (서버가 남은 데이터 마저 전송)
  │◀───── 남은 DATA ────────│
  
  │◀──────── FIN ──────────│   "나도 끝낼게"
  │──────── ACK ───────────▶│   "확인"
  
  │  (TIME_WAIT 상태로 일정 시간 대기)
```

- TCP는 양방향 통신이기 때문에 한쪽이 FIN을 보내도 반대쪽의 송신 방향은 아직 열려 있을 수 있어서, 양쪽이 각각 FIN을 보내야 하기 때문에 4-way가 필요함.
  client에서 FIN을 보내고 server가 ack를 보내도 server쪽에서는 보내고 싶은 데이터가 남아 있을 수 있음. 데이터 전송 다하고 나서 server도 fin을 보탬.
- 상대의 ACK를 못 받았을 경우를 대비해 먼저 FIN을 보낸 쪽이 **TIME_WAIT** 상태로 일정 시간(보통 2MSL) 대기 — 이 상태가 많이 쌓이면 소켓 고갈 문제 발생 가능 (서버가 대량의 단명 연결을 처리할 때 튜닝 포인트)

??? 왜 먼저 FIN을 보낸 쪽(A)이 time_wait을 하는가 
- (A가 마지막 ACK를 보낸 후, 바로 연결 정보를 삭제해버린 경우) 마지막 ACK가 네트워크에서 유실되면 B입장에서는 "내 FIN"에 대한 ACK가 안왔는데? 라고 FIN을 A한테 재전송해버림. 근데 A는 연결정보를 삭제했어서 "그런거 없는데?"가 되버림. 그래서 연결정보를 잠깐 유지하는 time_wait을 해야함
- 오래된 패킷이 네트워크에서 떠돌다가 늦게 도착한 경우, 연결을 즉시 재사용하면 오래된 패킷이 새로운 패킷과 섞일 가능성이 생김. "이 연결의 오래된 패킷들이 네트워크에서 사라질 시간을 확보하자."
- 먼저 FIN을 받은 쪽은 자신이 보낸 마지막 FIN에 대한 ACK를 받으면 즉시 연결 종료를 할 수 있음. 그래서 먼저 보낸 쪽 (A)만 time_wait을 하면 됨

#### 서버쪽에 time_wait이 너무많이 생기면 포트 고갈이 됨
TIME_WAIT을 직접 없애려고 하기보다, TIME_WAIT을 만들어내는 "짧은 TCP 연결의 반복" 자체를 줄이는 게 핵심
```
1. 연결을 불필요하게 만들고 끊지 않는다
2. Keep-Alive 사용
3. Connection Pool 사용
4. HTTP/2 등의 connection multiplexing 활용
5. 그래도 부족하면 OS의 ephemeral port / TCP 설정 튜닝
```
