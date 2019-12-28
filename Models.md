| Model |
| --- |
| [User](#user) |
| [Dream](#dream) |

<br>

# User
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| email | String | `1` | 유저 이메일 |
| nickname | String | `1` | 유저 닉네임 |

<br>

# Dream
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| user | [User](#user) | `1` | 꿈 작성자 정보 |
| id | Integer | `1` | 꿈 ID |
| description | String | `1` | 꿈 상세 설명 |
| start_at | String | `1` | 시작일 |
| complete_by | String | `1` | 목표 종료일 |
| tag | Integer | `1` | 태그 번호 |
| created_at | String | `1` | 꿈 생성일 |
| updated_at | String | `1` | 꿈 최종 수정일 |
| is_completed | Boolean | `1` | 꿈 달성 여부 |