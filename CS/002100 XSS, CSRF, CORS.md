## XSS (Cross-Site Scripting)
> 공격자가 악성 스크립트를 내가 만든 브라우저에서 실행되게 만드는 공격. "내 서버가 신뢰할 수 없는 입력을 그대로 HTML로 렌더링"할 때 발생.

#### Stored XSS
> 악성 스크립트가 DB에 저장되어(예: 게시글 내용) 다른 유저가 그 글을 볼 때마다 실행됨
```
사용자가 게시글을 
<script>
  alert("해킹!");
</script>
이런식으로 작성해서 이게 DB에 그대로 저장되고, 이걸 그대로 웹페이지에 내려주고, 그대로 렌더링

공격자
  ↓
악성 JS가 포함된 게시글 작성
  ↓
서버 DB
  ↓
다른 사용자
  ↓
게시글 조회
  ↓
브라우저에서 악성 JS 실행
```

#### Reflected XSS
> 요청에 들어온 값이 서버 응답에 그대로 반사(reflect)되어 실행되는 XSS
> URL 파라미터 등에 담긴 스크립트가 응답 페이지에 그대로 반영되어 즉시 실행 (피싱 링크 클릭 유도)

```
검색 페이지 
GET /search?q=hello
에서

<h1>'hello' 검색 결과</h1>를 반환하는 경우

/search?q=<script>alert('XSS')</script> 이런 url을 피해자가 보내게 만들면
서버가 이 값을 그대로 html로 내리게 되고 

<h1>
  '<script>alert('XSS')</script>' 검색 결과
</h1>

브라우져가 스크립트를 실행함
```


#### DOM-based XSS
> 서버를 거치지 않고 클라이언트 JS가 직접 신뢰할 수 없는 데이터를 DOM에 삽입
```
이런 웹사이트에 
const name = new URLSearchParams(location.search).get("name");

document.querySelector("#message").innerHTML =
  "Hello " + name;
  
  
공격자가 https://example.com/?name=<img src=x onerror=alert('XSS')> 를 전달하면
element.innerHTML = "Hello <img src=x onerror=alert('XSS')>";
이렇게 되버림

URL
 ↓
location.search
 ↓
JavaScript
 ↓
innerHTML
 ↓
DOM 변경
 ↓
XSS
```

#### XSS 방어
> 사용자 입력을 HTML/JavaScript 코드로 해석되지 않도록
- 출력 시 이스케이핑 (HTML 특수문자를 entity로 변환 — 대부분의 프레임워크가 템플릿 렌더링 시 기본 적용)
- `Content-Security-Policy: script-src 'self'` 헤더로 실행 가능한 스크립트 출처 제한

## CSRF (Cross-Site Request Forgery)
> 사용자가 로그인된 상태를 이용해서, 공격자가 사용자 모르게 다른 사이트(악성 페이지)에서 내 서버로 요청을 보내게 만듦

```
1. 사용자가 은행 사이트에 로그인 (세션 쿠키 보유)
2. 사용자가 악성 사이트 방문
3. 악성 사이트에 내 서버로 요청을 보내는 코드 삽입

<form action="https://bank.com/transfer" method="POST">
  <input type="hidden" name="to" value="attacker">
  <input type="hidden" name="amount" value="1000000">
</form>

<script>
  document.forms[0].submit();
</script>

4. 브라우저는 자동으로 은행 사이트로 요청 보내면서 쿠키도 함께 전송(브라우저의 기본 동작)
5. 은행 서버는 유효한 세션 쿠키가 왔으니 정상 요청으로 처리해버림
```

#### CSRF 방어
- **CSRF Token**: 예측 불가능한 토큰을 서버가 발급하고, 요청 시 이 토큰을 함께 검증 (악성 사이트는 이 토큰 값을 알 수 없음)
- **SameSite 쿠키 속성**: `SameSite=Lax` 또는 `Strict`로 설정하면 다른 사이트에서 유발된 요청에는 쿠키가 자동 첨부되지 않음 (최근엔 이게 기본 방어선 역할)
- **상태를 변경하는 요청은 GET이 아닌 POST/PUT 등으로**
  GET은 HTML의 여러 기능으로 자연스럽게 발생 시킬 수 있음 (img, a, iframe, script ...)
  POST, PUT은 별도의 `<form>` 같은 걸 사용해야함
  
## CORS (Cross-Origin Resource Sharing)

공격이 아니라 **브라우저의 기본 보안 정책(Same-Origin Policy)을 완화**해주는 메커니즘. "다른 origin의 JS가 내 API를 호출해도 되는지"를 서버가 명시적으로 허용하는 것.

- 브라우저는 기본적으로 스크립트가 자신이 로드된 origin과 다른 origin으로 요청을 보내 응답을 읽는 것을 막음 (요청 자체는 나갈 수 있지만 브라우저가 응답을 스크립트에서 못 읽게 막는 경우도 있음 — 정확히는 요청 종류에 따라 다름)
- 서버가 `Access-Control-Allow-Origin: https://example.com` 같은 헤더로 "이 origin은 허용한다"고 응답해야 브라우저가 스크립트에 응답을 넘겨줌
- 상태를 변경할 수 있는 요청(POST 등, "simple request"가 아닌 경우)은 실제 요청 전에 **preflight**(`OPTIONS` 메서드)로 먼저 허용 여부를 확인

