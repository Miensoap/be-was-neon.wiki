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