## Day6 - 2020.11.02(월)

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