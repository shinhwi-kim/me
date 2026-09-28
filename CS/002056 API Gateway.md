# API Gateway

여러 마이크로서비스 앞단에서 클라이언트 요청을 받아 적절한 서비스로 라우팅해주는 단일 진입점(entry point).

```
Client
   │
   ▼
[API Gateway]
   │  인증, rate limiting, 라우팅, 로깅...
   ├──▶ User Service
   ├──▶ Order Service
   └──▶ Payment Service
```

API Gateway = 서비스/API 레벨의 교통정리
Load Balancer = 서버 인스턴스 레벨의 교통정리
(핵심 목적은 로드밸런서는 어떤 User Service에서 어떤 서버로 보낼지에 대한 거지만, API Gateway에서 해당 기능을 쓸수도, Load Balancer에서 API Gateway기능을 지원할수도 있음)

## 역할

- **라우팅**: URL/path 기반으로 어느 서비스로 보낼지 결정
- **인증/인가**: 토큰 검증을 게이트웨이에서 공통으로 처리 → 각 서비스가 중복 구현 안 해도 됨
- **Rate limiting / throttling**: 100011 참고, 서비스별/클라이언트별 정책 적용
- **Request/Response 변환**: 프로토콜 변환(외부는 REST, 내부는 gRPC), 응답 aggregation(여러 서비스 응답을 하나로 합쳐서 클라이언트에 반환 — BFF 패턴과 연결)
- **로깅/모니터링**: 진입점에서 트래픽 전체를 관측 가능
- **TLS termination**: HTTPS를 게이트웨이에서 처리하고 내부망은 평문(또는 별도 mTLS)으로

## 마이크로서비스에서 API Gateway가 필요한 이유

서비스가 많아지면 클라이언트가 각 서비스의 주소를 다 알아야 하고, 인증/rate limit 같은 공통 관심사를 서비스마다 중복 구현해야 함 → 이걸 한 곳으로 모음

## 주의점 / trade-off

- **SPOF(단일 장애점) 위험**: 게이트웨이가 죽으면 전체 시스템이 죽음 → 게이트웨이 자체의 고가용성 설계 필수(수평 확장, health check)
- **병목**: 모든 트래픽이 거치므로 게이트웨이 자체의 성능이 전체 처리량의 상한이 될 수 있음
- 비즈니스 로직이 게이트웨이에 스며들지 않도록 경계를 잘 유지해야 함 (게이트웨이는 라우팅/횡단 관심사만, 도메인 로직은 서비스에)

## BFF (Backend For Frontend)

클라이언트 종류(웹/모바일)별로 서로 다른 API Gateway/집계 레이어를 두는 패턴. 클라이언트마다 필요한 응답 형태가 다를 때 하나의 범용 게이트웨이보다 유연함.
