
iOS 팀원: S050_정재명, S057_조정래

## 두번 째 주 계획 
지난 주와는 달리 '도전'보다는 '기본'에 충실하자는 게 이번 주의 계획이다. 아직 도전하기에는 부족한 부분이 많다는 것을 느꼈고, 남은 2주 동안에는 기본기를 더욱 다지는 방향으로 프로젝트를 진행할 계획이다. 

## 로그인 빈 문자열일 때 

- 처음 계획
로그인 화면에서 id창과 password창을 검사하고 invalid하면 로그인 버튼을 비활성화하기로 했다. valid checker는 invalid하면 error message를 반환해주고, error message가 empty하면 valid로 친다. 

- 문제 상황
그래서 문제가 생겼다. id, password 텍스트 필드가 모두 비어 있을 때 

- 해결

## 콘솔 메세지로 값 확인할 때 주의!

- 상황

searchBar에 텍스트를 입력할 때 마다 searchBar의 textDidChange 델리게이트 함수로 입력된 텍스트를 터미널에서 확인해보려고 했다. 

- 문제

그런데 아무리 입력해도 다음과 같이 아무 것도 나오지 않았다. 계속 바인딩이 잘못되었나 뒤져보았지만 코드에는 문제가 없어보였다. 그렇게 시간을 30분 정도 허비했다.
![](https://user-images.githubusercontent.com/44443949/97890840-5e90f400-1d71-11eb-9ef2-44f29bfa169b.png)


- 해결

그런데 아래 사진과 같이 출력 창이 꺼져 있었다. <br>
![](https://user-images.githubusercontent.com/44443949/97890857-6355a800-1d71-11eb-9696-7e6307e074af.png)

그래서 다시 열어주었다. </br>
![](https://user-images.githubusercontent.com/44443949/97890876-694b8900-1d71-11eb-919b-726acde4ed8f.png)

## cell에 들어가는 Label 뱃지를 어떻게 구현할지
![스크린샷 2020-11-03 오전 1 02 58](https://user-images.githubusercontent.com/44443949/97889956-51bfd080-1d70-11eb-9902-24f0ec284fac.png)

- 문제 상황
cell에 들어가는 label 뱃지가 여러 개일 때 구현하는 방법에 대해 의논을 나누었다. 
    - 하나만 표시
    - 하나만 표시 하되, 두 개 이상일 경우를 의미하는 아이콘 추가 
    - 터치하면 모든 Label을 보여주는 뷰 표시
    - 스택뷰 사용
    - 스크롤 뷰를 사용하여 스크롤로 모든 뱃지 표시
    - self sizing cell을 사용하여 뱃지가 차지하는 공간만큼 cell 늘리기 
    - cell 안에 collection view를 삽입하여 모든 뱃지 표시, 이 때 cell도 collection view의 label이 늘어나는 만큼 커져야 함 

- 결론
최선은 self sizing cell + collectionview
하지만 compositional collectionview를 사용하여 self sizing cell을 나타내는 것이 쉬워보이지 않는다. 


## 회원 가입 화면을 어떤 방식으로 보여줄 것인가



## 


