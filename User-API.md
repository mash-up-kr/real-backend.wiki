| name | method | url |
| --- | --- | --- |
| [회원 가입](#회원-가입) | `POST` | /auth/register/ |
| [로그인](#로그인) | `POST` | /auth/login/ |
| [회원 조회](#회원-조회) | `GET` | /auth/user/ |
| [회원 정보 수정](#회원-정보-수정) | `PATCH` | /auth/user/ |
| [회원 탈퇴](#회원-탈퇴) | `DELETE` | /auth/user/ |

<br>

# 회원 가입
| name | method | url | description |
| --- | --- | --- | --- |
| 회원 가입 | `POST` | /auth/register/ | 새 회원 추가 |

## Request 
### Body
| Name | Data Type | Required | Default Value | Description |
| --- | --- | --- | --- | --- |
| email | String | `true` | - | 이메일(username으로 사용) |
| password | String | `true` | - | 비밀번호 |
| nickname | String | `true` | - | 닉네임 |

```json
{
    "email": "test@naver.com",
    "password": "test",
    "nickname": "test"
}
```

## Response
### Body
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| user | [User](https://github.com/mash-up-kr/real-backend/wiki/Models#user) | `1` | - | 가입한 회원 정보 |
| token | String | `1` | - | 토큰 |

```json
{
    "user": {
        "nickname": "test",
        "email": "test@naver.com"
    },
    "token": "d72933d5c58d80f36d944583bca4bf3ac941999835a39dc0b53e3b0878d7e527"
}
```

<br>

# 로그인
| name | method | url | description |
| --- | --- | --- | --- |
| 로그인 | `POST` | /auth/login/ | 로그인하여 토큰 얻기 |

## Request 
### Body
| Name | Data Type | Required | Default Value | Description |
| --- | --- | --- | --- | --- |
| email | String | `true` | - | 이메일 |
| password | String | `true` | - | 비밀번호 |

```json
{
    "email": "test@naver.com",
    "password": "test"
}
```

## Response
### Body
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| user | [User](https://github.com/mash-up-kr/real-backend/wiki/Models#user) | `1` | - | 로그인한 회원 정보 |
| token | String | `1` | - | 토큰 |

```json
{
    "user": {
        "nickname": "test",
        "email": "test@naver.com"
    },
    "token": "d72933d5c58d80f36d944583bca4bf3ac941999835a39dc0b53e3b0878d7e527"
}
```

<br>

# 회원 조회
| name | method | url | description |
| --- | --- | --- | --- |
| 꿈 조회 | `GET` | /auth/user/ | 토큰에 따른 회원 정보 조회 |

## Request 
### Header
| Header Name | Required | Default Value | Description |
| --- | --- | --- | --- |
| Authorization | `true` | - | 로그인/회원가입을 통해 얻은 토큰값 (`token <token>`) |

## Response
### Body
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| nickname | String | `1` | 사용자의 닉네임 |
| email | String | `1` | 사용자의 이메일 |

```
{
    "nickname": "test",
    "email": "test@naver.com"
}
```

<br>

# 회원 정보 수정
| name | method | url | description |
| --- | --- | --- | --- |
| 회원 정보 수정 | `PATCH` | /auth/user/ | 회원(자신)의 정보 수정 |

## Request 
### Header
| Header Name | Required | Default Value | Description |
| --- | --- | --- | --- |
| Authorization | `true` | - | 로그인/회원가입을 통해 얻은 토큰값 (`token <token>`) |

### Body
| Name | Data Type | Required | Default Value | Description |
| --- | --- | --- | --- | --- |
| email | String | `false` | - | 이메일(username으로 사용) |
| password | String | `false` | - | 비밀번호 |
| nickname | String | `false` | - | 닉네임 |
```
{
    "nickname":"test_2"
}
```

## Response
### Body
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| nickname | String | `1` | 사용자의 닉네임 |
| email | String | `1` | 사용자의 이메일 |
```
{
    "nickname": "test_2",
    "email": "test2@naver.com"
}
```

<br>

# 회원 탈퇴
| name | method | url | description |
| --- | --- | --- | --- |
| 회원 탈퇴 | `DELETE` | /auth/user/ | 회원 탈퇴(즉시 반영) |

## Request 
### Header
| Header Name | Required | Default Value | Description |
| --- | --- | --- | --- |
| Authorization | `true` | - | 로그인/회원가입을 통해 얻은 토큰값 (`token <token>`) |

## Response
Body 없음(성공시 `204 No Content`)
