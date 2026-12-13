> Authentication (인증) 나는 "철수"야 
> Authorization (인가) 나 이거 해도 돼?


#### 대표적인 방법들
Authentication
- **비밀번호 기반**: 아이디/비밀번호 조합
- **MFA (다중 인증)**: 비밀번호 + OTP, SMS 코드, 인증 앱 등
- **생체 인증**: 지문, 얼굴 인식
- **토큰 기반**: JWT, 세션 토큰
- **OAuth/OIDC**: 구글, 깃허브 등으로 로그인
- **SSO (Single Sign-On)**: 한 번 로그인으로 여러 서비스 접근

Authorization
- **RBAC (Role-Based Access Control)**: 역할(admin, user 등)에 권한을 매핑
- **ABAC (Attribute-Based Access Control)**: 속성(팀, 시간대, 환경 등) 기반으로 동적 판단
- **ACL (Access Control List)**: 리소스별로 누가 어떤 권한을 가지는지 명시
- **PBAC / Policy 기반**: 정책 엔진(OPA 같은)으로 판단

## OAuth / OIDC 로그인 절차

0. OAuth client id 만들기
```
0.1 개발자가 앱 정보(이름, redirect_uri 등)을 입력
0.2 Google이 자체적으로 랜덤한 `client_id`와 `client_secret`을 생성해서 개발자에게 보여줌 (`GOCSPX-superSecretValue` 같은 값)
0.3 개발자는 이 값을 복사해서 자기 서버의 환경변수(.env)에 저장해둠
```

1. "구글로 로그인" 클릭
```
쇼핑몰 서버가 권한 요청 scope가 포함된 google url로 리다이렉트

(예시)
https://accounts.google.com/o/oauth2/v2/auth? 
	client_id=shopping-mall-12345
	 &redirect_uri=https://shopping.com/auth/callback 
	 &response_type=code 
	 &scope=openid email profile 
	 &state=random_csrf_token
	 
1.1. 사용자가 "구글로 로그인" 클릭
1.2. 쇼핑몰 서버가 미리 정해둔 scope를 넣어서 위 URL 조립
1.3. 브라우져를 해당 URL로 리다이렉트 (302)
1.4. 브라우져가 google 서버에 도착
   -> google이 "누구세요" 로그인 화면 보여줌
```

2. 권한 요청 scope 동의
```
2.1. 로그인 성공하면 구글에서 "이 앱이 [~~~, email, 연락처, ...] 권한을 요청합니다" 동의 화면
	(scope는 이미 3단계에서 url에 정해져있음)
2.2 google 서버가 브라우져에게 HTTP 302 리다이렉트 응답을 보냄
	{
		location: 처음 로그인 요청할때 받은 redirect_uri, 
		code: 매우 짧은 수명(보통 **10분 이내, 대부분 1회용**)을 가진 authorization code,
		state: 1단계에서 쇼핑몰이 보냈던 값 그대로 돌아옴. CSRF 공격 방지용. 쇼핑몰 서버는 이 값이 자기가 원래 보낸 값과 같은지 반드시 검증	
	}
2.2 브라우져 -> 쇼핑몰 서버 콜백

```

3. 쇼핑몰 서버 -> 구글 토큰 발급 요청
```
3.1 서버에서 code값 추출하고, state 체크하고, ... 서버에서 google 서버로 토큰 발급 요청

POST /token HTTP/1.1 
Host: oauth2.googleapis.com 
Content-Type: application/x-www-form-urlencoded 

grant_type=authorization_code 
&code=4/0AY0e-g7abc123XYZ 
&client_id=shopping-mall-12345 
&client_secret=GOCSPX-superSecretValue &redirect_uri=https://shopping.com/auth/callback

이때 code랑 client_id, client_secret도 같이 보냄 (code를 이용해서 토큰 발급을 요청하는 앱이 허용된 앱이 맞는지 확인)

```
???: 왜 굳이 1회용 코드 발급 같은 절차를 넣어서 이걸 이용해서 acess_token, id_token을 받아올까?
-> 보안적인 이유임. token이 url에 실어져서 가버리면 브라우져 히스토리에 남게됨. 
그래서 `1회용` 코드로 브라우져 거치는 것 없이 `앱 서버 <-> 구글 서버` 간에 토큰 교환이 이루어지게 함. 그리고 이때 앱의 client_id, client_secret도 같이 확인해야 하는 이유도 있음.

4. 구글 -> 쇼핑몰 서버 토큰 발급
```json
{
  "access_token": "ya29.a0AfH6SMBx7...",
  "expires_in": 3599,
  "refresh_token": "1//0gLK9x...",
  "scope": "openid email profile",
  "token_type": "Bearer",
  "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6..."
}

- `access_token`: Google API 호출용 (여기선 profile/email scope만 요청했으니 캘린더 API는 못 부름)
- `id_token`: JWT, 디코딩하면 `{ "sub": "10987654321", "email": "hong@gmail.com", "email_verified": true, "aud": "shopping-mall-12345", "iss": "https://accounts.google.com", "exp": 1234567890 }` 같은 payload
- `refresh_token`: access_token 만료 시 재사용
```

id_token은 JWT이고
aud: 이 토큰을 받도록 지정된 대상, 즉 backend의 OAuth Client ID
sub: google이 발급한 고유 사용자 식별자 (유저)

access_token은 JWT일수도있고 아닐수도있는데,
```JSON
{
  "iss": "https://auth.google.com",
  "sub": "user-123",
  "aud": "google-calendar-api",
  "scope": "calendar.readonly",
  "exp": 1790000000
}
```
이런식이라고 생각하면됨
aud: google의 resource 서버 
sub: 토큰의 주체 - 이건 user일수도있고 backend-server일 수도 있고
scope: 할수있는 범위


5. 쇼핑몰 서버에서 id_token 검증
```
5.1 Google의 공개키(JWKS, `https://www.googleapis.com/oauth2/v3/certs`)로 JWT 서명 검증
`aud` 클레임이 우리 client_id와 일치하는지 확인
`iss`가 `accounts.google.com`인지 확인
`exp`(만료시간)이 지나지 않았는지 확인
```

6. 쇼핑몰 서버에서 DB 처리 및 세션, 자체 토큰 발급
```
6.1 id_token에 있는 정보를 보고 기존 회원인지 확인

6.2 access_token, refresh_token은 디비에 저장 
-> 나중에 google api에 사용)

6.3 쇼핑몰 자체 토큰 발급 (e.g., xyz789abc...)

쇼핑몰앱에서 로그인 기능만 필요하고, 구글쪽 데이터의 접근이 필요하지 않다면 디비에 굳이 저장해 둘 필요는 없음
```
???: 그렇다면 id_token만으로 이미 로그인 정보 확인이 가능한데 쇼핑몰 자체 토큰을 발급해야해? id_token을 http_only에 담고 refresh_token만 어딘가에서 매핑해서 가져오면 되는거아냐? (디비든 레디스든)
-> 
- 그래도 되는데, 이렇게 할 경우 google에 너무 강하게 결합되버림. 구글 서버가 멈추게 되면 쇼핑몰도 멈추게 되버림, 자체 토큰이면 예전에 구글로 로그인 해둔건 자체적으로 지속되지만, id_token을 재발급 받는 과정에서 문제가 생김. 
- id_token에는 쇼핑몰만의 정보를 담지 못함. 유저에 대한 쇼핑몰쪽 정보를 더 적기 위해 자체 토큰을 사용하면 좋음
- 당연하게도 로그인 방식이 여러개 (카카오,네이버,이메일 ...) 일 경우, 자체 토큰을 쓰는게 좋음
- 강제 로그아웃, 계정 정지 같은 방식을 하기 위해 자체적으로 관리하는 것이 좋음

7. 쇼핑몰 서버 -> 브라우져 (최종 응답)
```
HTTP/1.1 302 Found
Set-Cookie: shopping_session=xyz789abc...; HttpOnly; Secure; SameSite=Lax
Location: https://shopping.com/
```


## OAuth (Open Authorization)
> 제 3자 앱에게 제한된 권한을 위임

(나쁜 방식) 구글 이메일에 있는 연락처 정보를 쇼핑몰에서 보고싶어. 쇼핑몰 앱에 구글 계정 아이디/비밀번호를 저장해두면 되겠네

(OAuth) 비밀번호는 저장하지 않고, 딱 연락처만 가져갈 수 있는 권한만 쇼핑몰 앱에게 넘겨주고 싶어.

#### `1.0`과 `2.0`의 차이
단순한 버전 차이가 아니라 사실상 완전히 다른 프로토콜
**OAuth 1.0**: 모든 요청마다 **암호학적 서명**을 만들어야 함. HTTP 메서드, URL, 파라미터들을 특정 규칙으로 조합한 뒤, `consumer_secret` + `token_secret`으로 HMAC-SHA1 서명을 계산해서 요청마다 붙임.
```
oauth_signature=tR3+Ty81lMeYAr/Fid0kMTYa/WM=
oauth_signature_method=HMAC-SHA1
oauth_timestamp=1191242096
oauth_nonce=kllo9940pd9333jh
...
```

**OAuth 2.0**: 이런 서명 과정이 **전부 사라짐** 그냥 토큰을 헤더에 실어 보내면 끝

```
Authorization: Bearer ya29.a0AfH6SMBx7...
```

`Bearer`라는 이름 자체가 "이 토큰을 가진 사람(bearer)은 누구든 접근 가능"이라는 뜻이에요. 서명 검증 없이 **토큰 값 자체가 곧 증명**이 되는 거예요.

#### `2.0`에서 이렇게 할 수 있는 / 해야만 하는 이유
- TLS(HTTPS)에 보안을 위임. 1.0시절에는 HTTPS가 보편적이지 않았다. 그래서 스스로를 지켜야 했음
- Grant Type의 유연성 확장
	- **OAuth 1.0**: 흐름이 거의 하나로 고정돼 있었어요 (request token → 사용자 인가 → access token 교환, 이른바 "3-legged" 방식).
	- **OAuth 2.0**: 다양한 클라이언트 상황에 맞춘 **여러 Grant Type**이 생겼어요:
		- Authorization Code (우리가 계속 얘기한 것 — 서버 있는 웹앱)
		- Client Credentials (사용자 없는 서버-서버 통신)
		- PKCE (모바일/SPA처럼 secret을 숨길 수 없는 환경)
		- Refresh Token (토큰 갱신 전용)

## OIDC (OpenID Connect)
> OAuth 2.0의 메커니즘(authorization code flow, token endpoint 등)을 **그대로 재사용**하면서, 거기에 "신원 확인"이라는 목적에 필요한 표준(id_token 형식, UserInfo, Discovery)을 얹은 **별도의 프로토콜**.

옛날에 OAuth 이용해서 받은 access_token으로 자꾸 로그인 처리를 해버리니까, 이래저래 문제가 있었음
- access_token의 서명방법이 제각각이라 로그인으로 사용하기 어려움이 있고, 데이터를 앱에서 확인할 방법이 없음. 
- access_token 자체가 "어떤 API를 호출할 수 있는가"에 대한거라 "누구를 위해 발급됐는가"에 대한 정보가 없어서, 다른 앱에서 재사용하는 경우가 발생
- id_token은 데이터를 앱에서 확인해서 누구인지 알수 있는데, access_token이 누구꺼인지 알려면 user <-> access_token 정보를 디비에 저장해두고 디비를 한번 찔러야했음.

그래서 OAuth위에서 Authentication에 대해 표준을 만들었음

1. id_token의 형식
```
`sub`, `email`, `name`, `aud`, `iss`, `exp` 같은 claim 이름과 의미를 표준화
```
-> JWT 토큰으로 
```JSON
{
  "iss": "https://accounts.google.com", // idp
  "sub": "user-123", // 유저
  "aud": "shopping-mall-a-client-id", // oauth client
  "email": "user@example.com",
  "exp": 1790000000
}
```
oauth client에게 준 해당 토큰 발급자 설명

2. userInfo 엔드포인트
```
GET /oauth2/v3/userinfo
Authorization: Bearer ya29.a0AfH6SMBx7...
```
id_token에는 최소한의 정보만 들어있는 경우가 있어요. 더 자세한 프로필 정보(프로필 사진 URL, 성별 등)가 필요하면, access_token을 들고 별도의 표준화된 엔드포인트를 호출할 수 있어요.
이것도 OIDC가 "이런 엔드포인트가 있어야 하고, 이런 형식으로 응답해야 한다"고 표준화

3. Discovery 문서 (자동 설정)
OIDC를 지원하는 provider는 다음 URL에 자기 설정 정보를 공개해야 해요:
```
GET https://accounts.google.com/.well-known/openid-configuration
```
여기엔 authorization endpoint 주소, token endpoint 주소, 공개키(JWKS) 위치 등이 다 들어있어요. 개발자가 일일이 문서 찾아가며 하드코딩할 필요 없이, 라이브러리가 이 URL 하나만 보고 자동으로 필요한 설정을 다 가져올 수 있게 만든 거예요.

## SSO
> 딱 한 곳(accounts.google.com)에서만 로그인하고, 나머지 서비스는 그 로그인 상태를 그대로 물려받는 것
```
	  ┌─────────────────────────────┐
	  │   IdP (Identity Provider)   │
	  └─────────────────────────────┘
				   │
	   ┌──────────────────────┐
	   ↓           ↓           ↓
     SP (Service Provider)
     Gmail      YouTube       쇼핑몰
```

#### how ?
> id_token/세션이 공유되는 게 아니라, **OIDC 흐름 자체가 조용히 다시 실행**
```
1. 쇼핑몰 B에서 "구글로 로그인"
2. 브라우져가 Google로 리다이렉트
3. google이 확인해보니 이미 로그인 세션 쿠키가 있음 -> 바로 code 발급
4. 브라우져->쇼핑몰 B 콜백->쇼핑몰 B서버가 code로 토큰 교환(id_token, access_token...)
5. 쇼핑몰 B 자체 토큰, 새 세션 발급
```
이 OIDC 단계에서 사람이 개입하는 부분이 생략되고 자동으로 이루어짐
실무에서 이걸 더 매끄럽게 하는 기법: Silent Authentication

실제로는 페이지 전체가 리다이렉트되는 게 사용자 경험상 살짝 깜빡거릴 수 있어서, `prompt=none`이라는 파라미터를 추가해 **숨겨진 iframe으로 이 과정을 백그라운드에서 처리**하는 기법도 써요:

```
&prompt=none
```

이걸 추가하면 Google은 "사용자에게 아무것도 보여주지 말고, 세션이 있으면 바로 code를, 없으면 에러를 내놔"라고 동작해요. 화면 깜빡임 없이 완전히 조용하게 SSO를 처리할 수 있게 해주는 옵션이에요.
(google session은 구글이 따로 관리함. 쇼핑몰A에서 계속 로그인 상태라고해서 google session이 유지되지 않음 - 쇼핑몰A는 자체토큰을 따로 쓰니까)

#### OIDC / SAML 기반

OIDC와 목적은 똑같지만 (신원 확인 + SSO), 기술적으로 다름
**XML로 작성된 "주장(Assertion)"**을 주고받는 프로토콜. id_token이 JWT(JSON)였다면, SAML은 그 자리를 **SAML Assertion**이라는 XML 문서가 대신함

1. 직원이 slack 접속 -> slack이 Okta로 리다이렉트
```
GET https://slack.com/some-workspace HTTP/1.1
```

2. Okta (IdP) 로그인
브라우저가 저 Location으로 GET 요청 보냄. Okta가 로그인/세션 확인.

3. Okta에서 html 전달 (with XML)
```
3.1 Okta가 XML 문서를 하나 만듦 (SAML Assertion)
3.2 자기 개인키로 이 XML에 **전자서명**을 함
3.3 서명된 XML 전체를 문자열로 **Base64 인코딩**함 → `PHNhbWxwOlJlc3BvbnNlIHhtbG5z...` 같은 긴 문자열이 나옴
3.4 이 문자열을 그대로 HTML 템플릿에 끼워 넣어서 하나의 완성된 HTML 문서를 만듦
```
완성된 HTML 전체를 응답으로 주고, 그 안 `<input hidden>`의 `value` 속성에 (base64로 인코딩된) XML 문자열을 텍스트로 박아 넣음

4. 브라우져가 HTML 받음
브라우져는 받은 html 문서 파싱이 끝나면, load 이벤트가 자동 발생
```html
<body onload="document.forms[0].submit()">
```
이렇게 해두고 load 이벤트 단계에서 자동 submit

5. onload -> slack쪽으로 POST 요청 생성
```javascript
document.forms[0].submit();
```
이게 실행되면서 브라우져에서 http 요청 조립
- method: **POST** (`<form method="POST">`에서 가져옴)
- URL: **`https://slack.com/sso/saml/acs`** (`action` 속성에서 가져옴)
- body: 폼 안의 모든 `<input>` 값들을 `key=value&key=value` 형태로 자동 인코딩

6.  Slack 서버: 서명 검증
   Okta의 X.509 공개 인증서로 XML 서명 검증 (위변조 여부 확인)
   
7. Slack 자체 세션 발급 (로그인 완료)

