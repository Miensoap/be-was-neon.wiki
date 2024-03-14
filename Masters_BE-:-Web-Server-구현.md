

**WAS 만들기 미션을 진행하며, 요구사항을 구현하기 위해 필요했던 것들을 공부해 정리했습니다.**

## 📰 HTTP 요청 메시지를 읽어 원하는 정보를 얻을 수 있다! 
---

### 🤔 HTTP 요청 메시지 형식이 어떻게 될까?

```
start-line
*(header-field CRLF)
empty line (CRLF)
[message body]
```

- HTTP 요청 메시지는 `start-line` , `header` , `body` 으로 구분된다
	- 요청에서의 시작 라인은  `request-line` 이고 , 아래의 형식으로 이루어져 있다
	``` request-line = method SP request-target SP HTTP-version CRLF ```

#### 🤓 요청 메시지의 첫 줄을 읽으면 다음 3가지 정보를 알 수 있다!

1. 요청 메서드
2. 요청 대상 리소스
3. HTTP 버전

---

### 🤔 요청 대상 리소스는 어떻게 식별할까?

##### URI (Uniform Reource Identifier) : 통합 자원 식별자
- URL : Location , 리소스의 위치를 지정한다
- URN : Name , 리소스에 이름을 부여한다

- URN 이름만으로 실제 리소스를 찾는 방법이 보편화되지 않아 찾기 힘들다
- 주로 URL 을 사용한다

#### 🤓 URL로 요청한 리소스를 식별한다

---

### 🤔 URL은 어떻게 이루어져 있을까?

##### URL 문법

```
scheme://[userinfo@]host[:port][/path][?query][#fragment]

ex)
https://www.google.com:443/search?q=hello&hl=ko
```

1. userinfo : URL에 사용자정보를 포함하여 인증. 거의 사용 X
2. host : 호스트명. 도메인 네임 , ip 주소 사용
3. Port : 일반적으로 http는 80 , https는 443 사용
4. Path : 리소스 경로 , 계층적 구조로 표현
5. query : key=value 형태 , ?로 시작 / &로 추가. query parameter/string
6. fragment떠

#### 🤓 URL 중 Path를 읽으면 요청한 리소스 파일을 특정할 수 있다

---

## 📨 HTTP 응답 메시지를 작성해 정적 파일을 보낼 수 있다!
---
### 🤔HTTP 응답 메시지 형식은 어떻게 될까?

- 응답에서의 시작 라인은  `status-line` 이고 , 아래의 형식으로 이루어져 있다
	``` status-line = HTTP-version SP status-code SP reason-phrase CRLF ```

- `header` 에는 HTTP 전송에 필요한 부가정보들이 Key -Valye 형태로 담긴다
- 많은 [표준 헤더](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields) 가 있고 , 필요시 임의의 헤더를 추가할 수 있다

- `body` 에는 실제 전송할 데이터가 담긴다
- HTML 문서 , 이미지, ... JSON 등 byte로 표현 가능한 모든 데이터를 전송할 수 있다
#### 🤔파일을 응답하려면 , 메시지에 어떤 정보를 담아야 할까?

1. 상태 코드 : 요청이 잘 처리되었다는 상태 코드를 담아야 한다
2. 파일의 타입과 길이 :  `header-field` 에 Content-Type , Length 를 담아야 한다
3. 실제 파일 내용 데이터 : `body` 에 파일의 내용을 byte 형태로 담아야 한다