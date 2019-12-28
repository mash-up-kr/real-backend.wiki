* [User](#user)
* [Dream](#dream)

---

# User
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| email | String | `1` | 유저 이메일 |
| nickname | String | `1` | 유저 닉네임 |

# Dream
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| user | [User](https://github.com/mash-up-kr/real-backend/wiki/Models#user) | `1` | 꿈 작성자 정보 |
| id | Integer | `1` | 꿈 ID |
| description | String | `1` | 꿈 상세 설명 |