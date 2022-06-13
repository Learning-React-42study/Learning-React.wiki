# GraphQL
## What's GraphQL?
> 요청하는 data를 선언적으로 기술하는 쿼리. 요청한 데이터를 모두 담아 한 응답으로 돌려줌.

## GraphQL query 예시
```
query findRepos($login: String!) {
  user(login: $login) {
    id
    login
    name
    location
    avatar_url: avatarUrl
    repositories(first: 100) {
      totalCount
      nodes {
        name
      }
    }
  }
}
```

## GraphQL response 예시
> GraphQL은 query로 요청한 정보만 반환한다.

```
{
  "data": {
    "user": {
      "id": "MDQ6VXNlcjc5NTkyNjA0",
      "login": "hyew-kim",
      "name": "Kim Hyewon",
      "location": null,
      "avatar_url": "https://avatars.githubusercontent.com/u/79592604?u=9cf807612ce5121bb2018cb4a85b3ff599357128&v=4",
      "repositories": {
        "totalCount": 33,
        "nodes": [
          {
            "name": "prgrms-fejs"
          },
          {
            "name": "42_piscine"
          },
          {
            "name": "printf"
          }, ...
       ]}
     }
   }
}

```

