## Day06 - 2020.11.02(월)

### Web

#### 백엔드 80% 개발완료

- 애플 OAuth 기능 구현 완료

- Issue 관련 API 구현
    - Create
    - Read
        - 단일 Issue Read
        - 페이지 단위 (10개) Issues Read
    - Delete
    - 내일 Update 구현할 예정

- Comment 관련 API 구현
    - Create
    - Read
        - 단일 Comment Read
        - 특정 Issue에 대한 Comments Read
    - Delete
    - Update
    - Delete와 update시 해당 댓글을 작성한 유저가 아니면 안되게 미들웨어를 통하여 막아놓음

- Label 관련 API 구현
    - Create
    - Read
        - 단일 Label Read
        - 등록되어 있는 모든 Labels Read
    - Update
    - Delete

- Milestone 관련 API 구현
    - Create
    - Read
    - Update
    - Delete

- 테스트 코드 작성
    - login/signup
    - comment
    - issue
    - label
    - milestone

### iOS
- 사용하지 않는 라이브러리 제거 
    - RxSwift
    - RxCocoa
    - then 
    - Kingfisher

- RxSwift로 바인딩 된 코드 Bindable로 수정 
    - 로그인 화면 수정
    - 이슈 목록 검색 화면 수정
    - 짝코딩을 통해 MVVM 아키텍처 학습

- UI 
    - 회원 가입 화면 추가
    - 마일 스톤 목록 화면 콜렉션 뷰 추가 
    - 이슈 목록 화면 UI 개선 
    - 이슈 목록 화면을 navigation에 embed
