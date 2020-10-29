협업을 하던 도중 프로그래밍 실력이 부족하여서 서버 아키텍쳐를 분석해기로 하였다. 팀에 조금이라도 기여하고 싶었고 이번 기회를 통해 실력을 올려야겠다.

<br>



#### 서버 폴더 구조

```text
build
 |_ app.js
src
 |_ api
     |_ controllers
     |_ middlewares
     |_ routes
 |_ config
 |_ loaders
     |_ passport
 |_ migrations
 |_ models
 |_ seeders
 |_ services
```

<br>



#### 각 폴더의 역할

- build
  - webpack을 통해 나온 결과물
  - 해당 app.js를 통해 서버를 실행

- src
  - server를 실질적으로 동작시키는 코드를 담고 있는 부분
  - 우리가 실제로 작업하게 되는 공간

* api
  * 우리가 라우터로 처리해야 되는 작업들이 담겨있는 폴더 
  * 라우터를 호출하는 부분과 라우터를 통해 사용할 콜백 함수가 담겨있음
* controllers
  * 라우터가 실행되고 나면 실행해야 될 콜백 함수들을 담은 폴더
  * 클라이언트에게 요청을 받으면 다시 클라이언트로 전달할 무언가를 만드는 작업을 하는 곳
* middlewares
  * 라우터에서 클라이언트에서 요청한 작업을 처리하기 전 먼저 처리해야 될 작업들을 미들웨어로 처리
* routes
  * 클라이언트에서 요청하는 라우터를 가지고 있는 폴더
  * 각각의 요청에 맞게 url을 분리한 파일들이 들어감
  * 각각의 라우터는 요청에 해당하는 콜백 함수를 가짐
* config
  * 서버에서 사용할 환경설정을 담아 놓은 폴더
  * db설정, cors설정, 포트 설정등이 들어갈 수 있음
  * 각각의 파일을 살펴보면 현재 개발에서 사용할 환경설정이 존재하고 이 값들은  .env에서 뽑아온 형식으로 구성
* loaders
  * 처음 express 세팅과 db에 대한 세팅, passport 전략이 들어있는 부분
  * 앱을 실행하는 부분에서는 loader의 정보만을 불러서 실행
* migrations
  * 추후에 추가
* models
  * db에서 사용할 테이블을 담아두는 곳
* seeders
  * 추후에 추가

- services
  - api가 처리하는 콜백함수에서 클라이언트에 직접 반환하지는 않지만 서버 내부 로직에서 필요한 작업을 처리
  - api는 서버 내부의 로직까지 처리하면 너무 할 일이 많아져서 controller와 service를 분리함

## 역할로 보는 각 폴더가 가지고 있는 파일

- build
  - app.js 
    - 실질적으로 앱을 구동시키는 부분
    - loaders에 index.js를 불러와서 실행
- src
  - 이 친구는 파일을 따로 하나 가지고 있으면 그게 조금 이상한 듯
- api
  - index.js
    - 라우터로 실행할 부분을 index.js에 모아서 한번에 내보냄
- controllers
  - login.js
    - routes의 login.js부분에서 콜백을 담고 있다.
    - 추후에 내용 추가
- routes
  - login.js
    - 로그인을 처리할 라우터를 담고 있다.
    - 추후에 내용 추가
- config(왜 dbConfig만 dotenv를 불러왓는지 물어보자)
  - dbConfig.js
    - db에 대한 환경설정 변수들을 담고 있는 파일
    - 개발 모드, 테스트 모드, 프로덕션 모드를 가지고 있음
    - 각 부분은 host, port, username, pw, database 명, db 종류를 가짐
    - .env에서 필요한 부분을 뽑아오는 형태(반드시 .env를 불러오자)
  - express.js
    - CORS 옵션에 대한 설정을 담음
    - credentials를 true로 두어서 클라이언트 요청이 동일 출처 정책에 막히지 않도록 해두자.
  - server.js
    - 서버 포트 정보를 가짐
- loaders
  - express.js
    - logger설정, cors설정, json설정, url인코딩 설정, cookieParser설정, 라우터 설정, 에러 설정을 함
    - cors 설정에서는 config에서 설정한 express.js의 corsOption을 넣자.
    - url 인코딩은 extends를 false로 놓자.
    - 라우터는 config에서 설정한 prefix를 넣어서 특정 url이 붙어야만 접근할 수 있도록 하자
  - index.js
    - loader에서 설정한 파일들을 모두 모아 한번에 내보내는 부분
  - mysql.js
    - sequelize를 이용하여 db에 연결하는 부분
- passport
  - 추후 내용 추가
- migrations
  - 추후 내용 추가
- models
  - 상황에 맞는 table을 sequlize로 작성한 파일들
    - 1대 1, 1대 N, M대 N의 관계를 설정함
    - 테이블의 칼럼 설정

- seeders
  - 추후에 내용 추가

