web 팀원: J005_강석민, J131_윤현우, J214_한상욱

## 사건
- 처음 계획
    - Issue 관련 API를 테스트하여 제대로 동작하는지 확인하고자 했다.

- 문제 상황
    - API 테스트 코드를 실행하는 중, 에러가 발생했는데 `Unexpected token  in JSON at position at ~`라는 에러였다.

- 해결
    - JSON의 문법 오류였다. 너무 엄격한 문법이라고 생각되는데, 공백 4개여야 할 것이 3개로 되어 있어서 문제였다. 
    - 들여쓰기에 맞춰 공백의 개수를 맞춰주니 문제가 해결됐다.

## 사건
- 처음 계획
    - 하나의 issue 혹은 다수의 issue들을 불러올 때, `작성자인 user`와 `assignees로 할당되어 있는 user들`의 정보를 받아오고자 했다. Sequelize의 `findOne` 혹은 `findAll`에서 `include`에 user 테이블을 두 번 넣어주되, 관계 테이블을 의미하는 쪽은 `through: { attributes: [] }`를 추가하여 관계 테이블이라는 것을 명시해줬다.

- 문제 상황
    - 'SequelizeEagerLoadingError: user is associated to issue multiple times. To identify the correct association, you must use the 'as' keyword to specify the alias of the association you want to include.' 라는 에러가 발생했다.

- 해결
    - `src/models/user.js`와 `src/models/issue.js`에서 두 테이블을 associate하는 과정이 존재한다. `throught`만 설정해줬었는데, alias를 의미하는 `as`도 설정해줬어야 했다. 그렇게 설정한 alias는 service코드에서도 활용해야 한다. 정확한 이유는 모르겠지만, service에 있는 코드에서 user 테이블을 두 번 include할 때 어떤 것이 관계 테이블인 것이냐를 판단하는 기준인 것 같다. 

    - `src/models/user.js`와 `src/services/issue.js`만 보면, 다음과 같이 `as`를 활용해야 한다.
    ```javascript
    // src/models/user.js
    user.associate = (models) => {
    // ...
      user.belongsToMany(models.issue, {
        through: 'issue_assignee',
        as: 'assignees',
      });
    };
    ```
    ```javascript
    // src/models/issue.js
    issue.associate = (models) => {
    // ...
      issue.belongsToMany(models.user, {
        through: 'issue_assignee',
        as: 'assignees',
      });
    };
    ```
    ```javascript
    // src/services/issue.js
    const getTargetIssue = async (iid) => {
      try {
        const issue = await db.issue.findOne({
          //...
          include: [
            {
              model: db.user,
              attributes: ['uid', 'userId', 'nickname', 'image'],
            },
            // ...
            {
              model: db.user,
              attributes: ['uid', 'userId', 'nickname', 'image'],
              as: 'assignees',
              through: { attributes: [] },
            },
            // ...
          ],
        });
        return issue;
      } catch (err) {
        throw new Error(err);
      }
    };
    ```