## Day09 - 2020.11.05(목)

### Web

- 아토믹 디자인 맛보기

- atom, molecules, organisms, template, page 단계들을 모두 경험했고 label 페이지를 생성

    - 아직 버튼에 대한 기능들이 구현되지 않아서 껍데기만 존재하는 화면

- API를 전면 검토하며 실제 필요한 정보를 반환하는지 확인하고, 그렇지 않은 API들은 수정

- API 테스트 코드들을 모두 실행해보고 올바르지 않은 테스트 코드는 수정

- 실제 API의 request/response와 API 명세서에 기재되어 있는 API request/response를 비교하며 수정할 부분들을 수정

### iOS
- Apple 로그인 구현 완료 (서버 API와 연동 확인 필요)

- 각종버그 수정
   - 탭바 버튼에 이미지 추가
   - 폰트 사이즈 변경
   - 토큰 값 수정
   - 서버에 맞게 모델 설정
   - 네비게이션 Title 안보이던 것 수정
   - issueList close 요청 API service 함수 수정
   - delete시 바로 셀 삭제 구현
   - delete, close 후 셀이 다시 돌아오도록 수정

- iOS 앱 배포