
iOS 팀원: S050_정재명, S057_조정래

## 두번 째 주 계획 
지난 주와는 달리 '도전'보다는 '기본'에 충실하자는 게 이번 주의 계획이다. 아직 도전하기에는 부족한 부분이 많다는 것을 느꼈고, 남은 2주 동안에는 기본기를 더욱 다지는 방향으로 프로젝트를 진행할 계획이다. 

<br>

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

<br>

## 버튼 이미지 꽉채우는 법 <br>
![](https://user-images.githubusercontent.com/44443949/98390886-4c78c380-2099-11eb-8f50-5e1b6ff59699.png)

<br>

위 화면에 있는 + 버튼을 넣을 때 버튼의 크기를 늘렸는데도 안에 들어있는 + 이미지가 커지지 않는 현상이 있었다. 이것 저것 만져보다가 스토리보드에서 아래와 같은 설정을 해주면 해결이 된다는 것을 알게 되었다.

<br>

![](https://user-images.githubusercontent.com/44443949/98379409-9c9c5980-208a-11eb-985b-8ecb7fa0a1fb.png)

<br>

물론 코드로도 내부 이미지를 버튼 크기에 맞추는 방법이 있다. 

<br>

```swift
    button.contentEdgeInsets = UIEdgeInsets(top: 10, left: 0, bottom: 10, right: 0)
```

<br>

## 서치바 없애기 
검색이 시작되면 서치바 옆에 Cancel 버튼을 보여주어야 했다. 처음에는 버튼을 넣어보려고 했지만 쉽지 않았다. 그래서 혹시나 해서 찾아봤는데 애플에서 제공해주는 함수가 있었다. Cancel은 기본 기능 중 하나였던 것. 
```swift
    searchBar.setShowsCancelButton(true, animated: true)
    // 또는
    searchBar.showsCancelButton = true
```

또한 서치바 취소 버튼을 눌렀을 때 실행시킬 로직은 다음 델리게이트 함수에 넣어주면 된다. 당연히 델리게이트이기 때문에 서치바.delegate에 이 함수를 구현한 객체를 넣어줘야 한다. 
```swift 
    func searchBarCancelButtonClicked(_ searchBar: UISearchBar) {

    }
```

<br>

## 이슈 목록 검색 기능 구현 중 발생한 에러

서치 바에 텍스트를 입력하면 그 때마다 issue 데이터를 뒤져서 지금까지 입력된 텍스트와 동일한 타이틀을 가지는 이슈를 찾는 로직을 구현했었다. 그리고 만약 동일한 타이틀을 가진 이슈가 발견되면 해당 타이틀로 구성된 [String] 배열을 만들준다. 그리고 이 배열을 데이터 소스로 사용하여 snapshot을 실행시켜 검색 중에 일치하는 title을 검색 리스트에 표시한다. 그런데 title String은 유일한 값이 아니라는 것을 생각하지 못했었다. 

diffable 데이터 소스를 사용하여 스냅샷으로 cell을 구성하면, datasource가 되는 데이터들이 서로 구분되어야 한다. 그런데 title은 이슈의 유일한 값이 아니다. 그래서 동일한 title이 여러 개 존재할 수 있다. 그래서 error가 났다. issue 배열을 돌면서 입력된 text가 포함된 텍스트를 filter로 바로 만들어 주었기 때문에 [Stirng]배열에 중복된 값이 포함 되었다. 그래서 apply snapshot을 하면서 앱이 죽어버렸다. 

이를 해결하기 위해 reduce를 사용하여 중복된 값을 제거해 주었다. 
```swift 
weakSelf.status.searchResultTitleList.value
                = weakSelf.status.issues.value.filter {
                    $0.title.contains(newText)
                }.reduce([String()], { (uniqueTitleList, issueListModel) in
                    if !uniqueTitleList.contains(issueListModel.title) {
                        return uniqueTitleList + [issueListModel.title]
                    }
                    return uniqueTitleList
                })
```

<br>

## viewDidLoad와 viewDidAppear


<br>

## 레이아웃 깨짐 현상 - 다양한 디바이스 지원 고려 안해서 생긴 문제..!

스토리보드에서 화면을 구성할 때 사용한 디바이스 크기는 아이폰 11이었다. constraint로 상대적인 위치를 설정해주었기 때문에 당연히 다른 디바이스에서도 똑같이 보여줄 것이라고 판단했다. 그런데 이게 무슨일인지.. 아이폰 11에서는 왼쪽 사진처럼 잘 표시되지만, 작은 화면에서는 오른쪽 사진처럼 콜렉션뷰가 완전히 잘못된 위치에 배치되었다. 

|![](https://user-images.githubusercontent.com/44443949/98382660-d1121480-208e-11eb-9a2a-79794f163edd.png)|![](https://user-images.githubusercontent.com/44443949/98382507-a2943980-208e-11eb-8ae8-17e0cffaa9b1.png)|
|-|-|

이 콜렉션뷰는 단순히 콜렉션뷰로 설정된 것이 아니다. 컨테이너뷰에 연결되어있다. 원래는 스토리 보드에서 컨테이너뷰에 embed까지 해서 사용하려고 했으나 뷰 컨트롤러를 참조하기 위해선 뷰 컨트롤러 객체를 생성하고 컨테이너 뷰에 embed해야 했다. 스토리보드에서 embed하면, 현재 컨테이너 뷰에 연결된 뷰 컨트롤러 객체에 접근할 방법이 없다. 그래서 스토리보드에서는 컨테이너뷰만 만들어 놓고 연결할 뷰 컨트롤러는 세그웨이로 연결하지 않은 상태로 둔다. 그리고 필요할 때 뷰 컨트롤러를 스토리보드에서 불러와서 필요한 값을 주입해주고 컨테이너 뷰에 addsubview해주었다. 

그런데 이게 문제였다. 단순히 뷰컨트롤러.view를 컨테이너뷰에 addsubview한 것으로는 부족했다. 스토리보드에서 작업한 뷰컨트롤러는 아이폰 11이었기 때문에 뷰 컨트롤러의 rootview의 frame이 아이폰 11에 맞춰져 있었다. 더 작거나 큰 기기에서 safeArea에 제약이 걸린 컨테이너뷰에 아이폰 11으로 만든 스토리보드 씬에서 설정된 크기 그대로 addSubview를 하면, 위치가 제대로 잡히지 않았다. 

그래서 addSubview와 함께 containerView의 Frame을 새로 추가되는 뷰컨트롤러의 view의 bound에 넣어주는 작업을 추가해주었다. 그랬더니 깔끔하게 해결되었다!
```swift
    issueResultViewController.view.frame = resultContainerView.bounds
```

<br>

## 애니메이션 날림 현상 - 뷰의 frame이 정해지는 시점

마찬가지로 다양한 디바이스를 고려하지 않았기 때문에 다음과 같은 문제가 발생했다. 아이폰11에서는 잘 되었지만, 다른 디바이스에서는 다음과 같이 화면의 위치가 제대로 설정되지 않았다. 

|![](https://user-images.githubusercontent.com/44443949/98391728-5f3fc800-209a-11eb-82c2-f5a2d1807161.gif)|![](https://user-images.githubusercontent.com/44443949/98391723-5cdd6e00-209a-11eb-826f-9c5cfdad6c7b.gif)|
|-|-|


## git rebase -i 사용하기




