## Day08 - 2020.11.04(수)

### Web

- 리액트 아토믹 디자인 directory structure에 대해 학습하고 적용해보고자 시도

- 아토믹 디자인에서 `atom`에 해당하는 최소 단위의 컴포넌트 일부 생성

- 리액트에 자체에 대한 학습

### iOS

- GitHub OAuth 적용

## OAuth application 등록하고 Client-id & Client-secret 값 얻기

![스크린샷 2020-11-06 오후 11 40 14](https://user-images.githubusercontent.com/23518265/98379599-d66d6000-208a-11eb-9d82-44287d78d362.png)


![스크린샷 2020-11-06 오후 11 51 35](https://user-images.githubusercontent.com/23518265/98379771-0452a480-208b-11eb-90dc-3048de03092a.png)

- `Application name` : 말 그대로 적절한 이름의 어플리케이션 이름을 정해주면 된다.

- `Homepage URL` : iOS앱 클라이언트에서 인증할 예정이기 때문에 아무 url 이나 입력해주면 된다.

- `Authorization callback URL` : 나의 깃허브 계정을 앱에서 사용하겠다는 인증등록에 대한 허가의 증거를 반환해 줄 URL이다. OAuth Access Token 을 앱에서 직접 받으려면 어플리케이션 Scheme으로 직접 연결을 해주어야 한다.


<img width="1383" alt="스크린샷 2020-11-06 오후 11 59 28" src="https://user-images.githubusercontent.com/23518265/98380666-344e7780-208c-11eb-9bdf-b567b7d10921.png">

Xcode 에서 다음과 같이 URL Scheme 을 설정해 두어서 앱을 통해 Token을 받고, 인증 절차가 끝나면 브라우저에서 앱으로 되돌아올 수 있도록 하자.

## Code 얻기

다음과 같은 URL에 요청을 한다.

`GET https://github.com/login/oauth/authorize`

<img width="665" alt="스크린샷 2020-11-07 오전 12 08 17" src="https://user-images.githubusercontent.com/23518265/98381531-5a284c00-208d-11eb-9c32-38d4eb620c04.png">

파라미터의 경우 client_id 는 필수이고 나머지는 선택사항이다. redirect_uri는 기본값이 OAuth 등록할 때 사용했던 값이고, scope는 받을 정보에 대한 범위를 설정하는 값이다.

~~~ swift
class LoginManager {
  func requestCode() {
      let scope = "repo,user"
      let urlString = "https://github.com/login/oauth/authorize?client_id=\(client_id)&scope=\(scope)"
      if let url = URL(string: urlString), UIApplication.shared.canOpenURL(url) {
         UIApplication.shared.open(url)
      }
  }
}
~~~

이 후 다음과 같이 액션 메서드에 호출해주면 된다.
~~~ swift
    @IBAction func touchedSignInWithGithub(_ sender: Any) {
        LoginManager.shared.requestCode()
    }
~~~

이후 사용자가 로그인 버튼을 누르게 되면 브라우저를 통해 Github 인증을 거치게 되고 
