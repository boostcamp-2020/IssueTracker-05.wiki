## Day04 - 2020.10.29(목)

### Web

- 모듈을 import할 때 `'../../controllers/~'`와 같이 경로의 depth가 깊어질 때 소스코드가 지저분해지는 것을 방지하기 위해 `babel-alias` 환경설정
    - 기존에는 `module_alias` 모듈을 설치하여 이용하고 있었으나 VS Code 상에서 빨간 밑줄이 자꾸만 그어지는 문제가 발생하여 babel의 기능을 활용하고자 결정
    - 그 결과, `'@controllers/~'`와 같은 형태로 변경

- 로컬 회원가입 기능 구현
    - Seqeulize DB를 활용하여 id 중복검사 함수 구현
    - Seqeulize DB를 활용하여 새로운 유저 생성 함수 구현
    - bcrypt를 활용하여 새로운 유저 생성 시 패스워드 해쉬화 함수 구현
    - 정규표현식을 활용하여 기획서에서 요구하는 id와 패스워드 조건 검증하는 함수 구현

- 로그인 기능 일부 구현
    - bcrypt를 활용하여 유저가 입력한 패스워드가 일치하는지 검증하는 함수 구현

- VS Code의 REST Client Extension을 활용하여 API 테스트 코드 구현
    - 회원가입을 시도한 id가 DB 내에 저장되어있는지 중복 여부 검사
    - 중복 여부를 마친 id가 DB 내에 저장되는지 검사
    
- OAuth
    - Github와 Apple를 passport로 설치
    - Github 로그인 구현
    - Apple 로그인의 경우 개발자 계정이 필요하므로 잠시 보류

### iOS
- github, Apple OAuth 2.0 로그인 구현
    - github OAuth
        - OAuth Application 등록 후 Credential ID, Secret 값 획득
        - redirection_url 으로 Code 획득
        - Code 를 통해 Access_token 획득
        - github API 를 통해 User Info 요청
    - Apple OAuth
        - 최초 1회에 한해서 Apple Email 및 Password 요청
        - ASAuthorizationAppleIDCredential 에서 User 정보 추출 
        - 이후 추가적인 인증없이 keyChain 에 저장된 정보를 통해 로그인 가능

- IssueList 화면 구성
     - RxSwift를 활용하여 ViewModel 구현 후 SearchList 뷰 컨트롤러에서 바인딩
     - Search bar 에서 검색 중일때는 Cell Title의 String Matching 을 통해 검색 결과 노출
     - 검색 완료 시 다시 Result Collection View 표시

- TabBarController 화면 구성
     - Dummy Token이 존재하면 TabBarController가 첫번 째 화면이 되고 그렇지 않으면 로그인 화면이 첫번 째 화면이 되도록 구성
     - LabelList, MilestoneList 씬도 TabBarController에 추가