<details><summary> Day1 </summary>
<p>

### Common

- Ground Rule 작성
- 요구사항 명세서 작성 [[링크]](https://docs.google.com/spreadsheets/d/1b-VofzGHSOVnBWABg0ouAjqW2dhDYXcouFnjbKV5CNI/edit#gid=0)
- erd 설계
  - OAuth 여부에 따라 Boolean값과 uid가 변경된다.

    ![](https://i.imgur.com/nhTtYOd.png)

</p>
</details>

<details><summary> Day2 </summary>
<p>

### Common

- 깃헙 이슈와 마일스톤, 프로젝트 정리

    ![](https://i.imgur.com/ReELC4r.png)

- 가상서버 구축 및 sql 환경 설정

### Web

- 웹 개발환경 세팅
    - 프론트 : React App 설치
    - 백 : babel, eslint, prettier, webpack, 아키텍쳐 설계
    
    ![](https://i.imgur.com/Dg0y0h3.png)

### iOS

- Preview 적용
    - Instant Run 이나 Hot Reload를 SwiftUI를 사용하지 않고, UIKit 에서 사용하고 싶어서 찾아봤다.[[참고 영상]](https://www.youtube.com/watch?v=1fPkMipHqFE&t=156s&ab_channel=iOSDeveloperfromUkraine)
    
    ![Oct-27-2020 22-05-50](https://user-images.githubusercontent.com/23518265/97305610-aced5100-18a0-11eb-8d52-c02cecb8f51c.gif)

- Preview 를 사용하기 위해서는 UIViewRepresentable 을 상속받는 구조체가 필요

~~~swift
extension UIView {

    var liveView: some View {
        LiveView(view: self)
    }
    
    struct LiveView<V: UIView>: UIViewRepresentable {
        
        let view: V
        
        func makeUIView(context: UIViewRepresentableContext<LiveView<V>>) -> V {
            return view
        }
        
        func updateUIView(_ uiView: V, context: UIViewRepresentableContext<LiveView<V>>) {
            
        }
        
    }
}
~~~

</p>
</details>

<details><summary> Day3 </summary>
<p>

### Common

- Wiki 전면 개편

### Web

- 깃허브 이슈마다 마일스톤 할당
- Sequelize DB 모듈을 위한 db configuration 작성
- Sequelize DB 초기 환경설정
- Sequelize DB를 활용하여 테이블 생성 및 관계 형성

### iOS

- RxSwift(Observable, Subscribe, RxCocoa)학습
- 깃허브 이번 주 할 일 마일스톤 할당
- ValidationChecker 구현
- IssueListModel 구현, 더미 데이터 생성
- IssueListMainViewController 구현

</p>
</details>