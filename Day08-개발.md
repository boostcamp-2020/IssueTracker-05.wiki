## Day08 - 2020.11.04(수)

### Web

- 리액트 아토믹 디자인 directory structure에 대해 학습하고 적용해보고자 시도

- 아토믹 디자인에서 `atom`에 해당하는 최소 단위의 컴포넌트 일부 생성

- 리액트에 자체에 대한 학습

### iOS

- GitHub OAuth 적용

1. OAuth application 등록하고 Client-id & Client-secret 값 얻기

![스크린샷 2020-11-06 오후 11 40 14](https://user-images.githubusercontent.com/23518265/98379599-d66d6000-208a-11eb-9d82-44287d78d362.png)


![스크린샷 2020-11-06 오후 11 51 35](https://user-images.githubusercontent.com/23518265/98379771-0452a480-208b-11eb-90dc-3048de03092a.png)

- `Application name` : 말 그대로 적절한 이름의 어플리케이션 이름을 정해주면 된다.

- `Homepage URL` : iOS앱 클라이언트에서 인증할 예정이기 때문에 아무 url 이나 입력해주면 된다.

- `Authorization callback URL` : 나의 깃허브 계정을 앱에서 사용하겠다는 인증등록에 대한 허가의 증거를 반환해 줄 URL이다. OAuth Access Token 을 앱에서 직접 받으려면 어플리케이션 Scheme으로 직접 연결을 해주어야 한다.


<img width="1383" alt="스크린샷 2020-11-06 오후 11 59 28" src="https://user-images.githubusercontent.com/23518265/98380666-344e7780-208c-11eb-9bdf-b567b7d10921.png">






