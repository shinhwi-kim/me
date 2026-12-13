# CDN (Content Delivery Network)
> 원본 서버(origin)와 물리적으로 가까운 여러 지역의 edge 서버에 콘텐츠를 캐싱해서, 사용자가 자기와 가까운 서버에서 응답받게 하는 분산 서버 네트워크.

```
User(한국) ──▶ Edge Server(서울) ──(cache miss시)──▶ Origin Server(미국)
```
1. 사용자 요청이 DNS(Anycast/GeoDNS)를 통해 가장 가까운 edge로 라우팅
2. edge에 캐시된 데이터 있으면 바로 응답 (cache hit)
3. 없으면 origin에 요청해서 가져온 뒤 캐싱하고 응답 (cache miss)

## 목적
- **지연시간(latency) 감소**: 물리적 거리를 줄여서 RTT 단축
- **origin 부하 감소**: 대부분의 요청을 edge에서 처리
- **가용성/DDoS 완화**: 트래픽이 여러 edge로 분산되어 origin이 직접 공격받는 걸 어느 정도 막아줌

## 캐싱 대상
- 정적 자산(이미지, JS/CSS, 동영상)이 전통적 대상
- 최근에는 API 응답도 캐싱 가능한 경우(공개 데이터, 변경 빈도 낮은 GET) edge에서 처리 — Edge Computing/Edge Function(Cloudflare Workers, Lambda@Edge)으로 로직 자체를 edge에서 실행하기도 함

## 응답 시 Cache-Control 헤더
> "이 응답을 캐시해도 되는가?, 얼마나 오래 사용할 수 있는가?"

#### Cache-Control: public, max-age=3600
```
Cache-Control: public, max-age=3600 (얼마 동안 캐시를 바로 사용해도 되는가?)
ETag: "abc123" (이 데이터의 버전/상태가 무엇인가?)
Last-Modified: Thu, 17 Sep 2026 10:00:00 GMT (이 데이터가 언제 수정됐는가?)
```
"public cache에 저장해도 되고, 3600초 동안 fresh하다"
응답에 해당 헤더가 있을 경우, CDN, browser에서 둘 다 캐싱 (물론 CDN 정책에 따라 다름)

#### 만료시
```
Browser
	│
	│ GET /app.js
	| If-None-Match: "abc123" or If-Modified-Since: Thu, 18 Sep 2026 10:00:00 GMT
	|
	▼
CDN (CDN에 캐시가 fresh면 CDN에서 바로 응답)
	│
	│ GET /app.js
	| If-None-Match: "abc123" or If-Modified-Since: Thu, 18 Sep 2026 10:00:00 GMT
	|
	▼
Origin (If-None-Match == Etag 확인)

```
If-None-Match로 확인할 수도 있고, If-Modified-Since로 업데이트 된 건지 확인할 수도 있음

#### Cache-Control: private, max-age=3600
"개인 캐시에는 저장해도 되지만 shared cache에는 저장하면 안 된다."
응답에 해당 헤더가 있을 경우, 보통 browser에서만 캐싱

#### Cache-Control: no-store
"이 응답을 캐시에 저장하지 마"

#### Cache-Control: no-cache
"캐시를 사용할 때 Origin과 유효성 검사를 해라."

```
[최초]

Origin
  │
  │ 200
  │ Cache-Control: no-cache
  │ ETag: "v1"
  ▼
 CDN ───── 저장
  │
  ▼
 Browser ── 저장


[다음 요청]

Browser
  │
  │ If-None-Match: "v1"
  ▼
 CDN
  │
  │ (필요하면 Origin에 validation)
  ▼
 Origin
  │
  │ 304 Not Modified
  ▼
 CDN
  │
  │ 304 Not Modified
  ▼
 Browser
  │
  └── 기존 캐시 body 사용
```

## 요청 시 Cache-Control
> "내가 이 요청을 어떤 캐시 조건으로 보내고 싶은가?"

#### Cache-Control: no-cache
캐시된 응답을 그냥 쓰지 말고 검증 요청. 
browser -> CDN -> Origin 캐시 검증
(하지만 CDN에서의 캐시 정책에 따라 다름)

#### Cache-Control: no-store
"이 요청의 응답을 캐시에 저장하거나 기존 캐시를 사용하지 마." 
브라우져에서는 캐시 사용 안함. 
(하지만 CDN에서의 캐시 정책에 따라 다름)


# 무효화 (purge)
- 배포 시 정적 자산 파일명에 해시(content hash)를 붙여서 사실상 무효화 불필요하게 만드는 게 일반적 (`app.abc123.js`)
- 즉시 무효화가 필요하면 CDN provider의 purge API 호출 (전체 edge에 전파되는데 약간의 지연 있음)

#### Content Hash
보통 static asset에 많이 씀
```
배포 1
app.abc123.js
       ↓
     캐싱
       ↓

배포 2
app.def456.js
       ↓
     새로운 URL
       ↓
     새 캐싱

→ 기존 캐시를 지울 필요 없음

```

URL이 바뀌는 파일은 오래 캐싱하고, URL이 고정된 파일은 자주 확인하도록 함
index.html은 짧게 캐싱하고 validation 하도록 설정
그리고 index.html 안에는
```html
<script src="/app.def456.js"></script>
```
이런식으로 content hash를 붙이고, 길게 캐싱
#### Purge
url을 바꿀 수 없는 경우에 특히 필요
```
배포
 ↓
Origin 파일 변경
 ↓
CDN Purge API
 ↓
Edge 캐시 무효화
 ↓
다음 요청에서 새 파일 가져옴
```

각 Edge에 purge가 전파되어야해서 API를 호출하는 순간 모든 캐시가 동시에 삭제되지는 않음
```
Purge /app.js
       │
       ▼
   CDN 시스템
       │
       ├── 서울 Edge → 삭제
       ├── 도쿄 Edge → 삭제
       ├── 싱가포르 → 삭제
       └── 미국 Edge → 삭제
```


## query parameter (cache busting)
> 쿼리 파라미터를 이용해서 캐시를 무효화하는 방법

```
/logo.png
/logo.png?v=1
/logo.png?v=2
```
CDN 입장에서는 다른 url. 그래서 별개의 캐시키로 취급
단, 이렇게 하려면 query string을 캐시 키에 포함하도록 CDN 설정을 해야함

