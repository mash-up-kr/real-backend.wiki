| name | method | url |
| --- | --- | --- |
| [회원 가입](#회원-가입) | `POST` | /join |
| [로그인](#로그인) | `POST` | /login |
| [회원 탈퇴](#회원-탈퇴) | `DELETE` | /user |
| [꿈 목록 조회](#꿈-목록-조회) | `GET` | /dreams |
| [꿈 추가](#꿈-추가) | `POST` | /dreams |
| [꿈 수정](#꿈-수정) | `PUT` | /dreams/{dreamId} |
| [꿈 삭제](#꿈-삭제) | `DELETE` | /dreams/{dreamId} |
| [꿈 조회](#꿈-조회) | `GET` | /dreams/{dreamId} |
| [꿈 결과 추가](#꿈-결과-추가) | `POST` | /dreams/{dreamId}/results |
| [꿈 결과 수정](#꿈-결과-수정) | `PUT` | /dreams/{dreamId}/results |
| [꿈 결과 삭제](#꿈-결과-삭제) | `DELETE` | /dreams/{dreamId}/results |

<br>

# 회원 가입
| name | method | url | description |
| --- | --- | --- | --- |
| 회원 가입 | `POST` | /join | apple 로그인을 통해 얻은 unique id로 회원가입 진행 |

# 로그인
| name | method | url | description |
| --- | --- | --- | --- |
| 로그인 | `POST` | /login | apple 로그인을 통해 얻은 unique id로 로그인 진행 |

# 회원 탈퇴
| name | method | url | description |
| --- | --- | --- | --- |
| 회원 탈퇴 | `DELETE` | /user | 유저와 관련된 정보 모두 삭제하여 회원 탈퇴 |

<br>

# 꿈 목록 조회
| name | method | url | description |
| --- | --- | --- | --- |
| 꿈 목록 조회 | `GET` | /dreams | 요청한 유저 자신의 모든 꿈 목록을 조회 |

## Request 
### Header
| Header Name | Required | Default Value | Description |
| --- | --- | --- | --- |
| uid | `true` | - | 토큰을 대신하는 unique id |

## Response
### Body
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| dreams | [Dream](#) | `N` | 꿈에 대한 정보 |

```
{
  "dreams": [
    {
      "title": "스위스 여행",
      "description": "어쩌구 저쩌구 설명 설명 ... ",
      "startAt": 2019-12-23,
      "completeBy": 2020-10-10,
      "tag": "travel",
      "isCompleted": false
    },
    {
      "title": "스위스 여행",
      "description": "어쩌구 저쩌구 설명 설명 ... ",
      "startAt": 2019-12-23,
      "completeBy": 2020-10-10,
      "tag": "travel",
      "isCompleted": false
    },
    .....
  ]
}
```

<br>

# 꿈 추가
| name | method | url | description |
| --- | --- | --- | --- |
| 꿈 추가 | `POST` | /dreams | 새로운 꿈을 추가 |

## Request 
### Header
| Header Name | Required | Default Value | Description |
| --- | --- | --- | --- |
| uid | `true` | - | 토큰을 대신하는 unique id |

### Body
| Name | Data Type | Required | Default Value | Description |
| --- | --- | --- | --- | --- |
| title | String | `true` | - | 꿈의 제목 |
| description | String | `false` | - | 꿈에 대한 상세한 설명, 목표 등 |
| startAt | Date | `false` | 오늘 날짜 | 꿈 달성을 시작할 날자 |
| completeBy | Date | `false` | - | 꿈을 완료할 기한 |
| tag | String | `true` | - | 꿈이 속한 태그 |
```
{
    "title": "스위스 여행",
    "description": "어쩌구 저쩌구 설명 설명 ... ",
    "startAt": 2019-12-23,
    "completeBy": 2020-10-10,
    "tag": "travel"
}
```

## Response
### Body
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| id | Inteager | `1` | - | 꿈의 제목 |
| title | String | `1` | - | 꿈의 제목 |
| description | String | `0...1` | - | 꿈에 대한 상세한 설명, 목표 등 |
| startAt | Date | `1` | 오늘 날짜 | 꿈 달성을 시작할 날자 |
| completeBy | Date | `0...1` | - | 꿈을 완료할 기한 |
| tag | String | `1` | - | 꿈이 속한 태그 |

```
{
    "id": 13413,
    "title": "스위스 여행",
    "description": "어쩌구 저쩌구 설명 설명 ... ",
    "startAt": 2019-12-23,
    "completeBy": 2020-10-10,
    "tag": "travel"
}
```

<br>

# 꿈 수정
| name | method | url | description |
| --- | --- | --- | --- |
| 꿈 수정 | `PUT` | /dreams/{dreamId} | 기존의 꿈 수정 |

## Request 
### Header
| Header Name | Required | Default Value | Description |
| --- | --- | --- | --- |
| uid | `true` | - | 토큰을 대신하는 unique id |

### Body
| Name | Data Type | Required | Default Value | Description |
| --- | --- | --- | --- | --- |
| title | String | `false` | - | 꿈의 제목 |
| description | String | `false` | - | 꿈에 대한 상세한 설명, 목표 등 |
| startAt | Date | `false` | - | 꿈 달성을 시작할 날자 |
| completeBy | Date | `false` | - | 꿈을 완료할 기한 |
| tag | String | `false` | - | 꿈이 속한 태그 |
```
{
    "title": "스위스 여행",
    "description": "어쩌구 저쩌구 설명 설명 ... ",
    "startAt": 2019-12-23,
    "completeBy": 2020-10-10,
    "tag": "travel"
}
```

## Response
### Body
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| id | Inteager | `1` | 꿈의 제목 |
| title | String | `1` | 꿈의 제목 |
| description | String | `0...1` | 꿈에 대한 상세한 설명, 목표 등 |
| startAt | Date | `1` | 꿈 달성을 시작할 날자 |
| completeBy | Date | `0...1` | 꿈을 완료할 기한 |
| tag | String | `1` | 꿈이 속한 태그 |

```
{
    "id": 13413,
    "title": "스위스 여행",
    "description": "어쩌구 저쩌구 설명 설명 ... ",
    "startAt": 2019-12-23,
    "completeBy": 2020-10-10,
    "tag": "travel"
}
```

<br>

# 꿈 삭제
| name | method | url | description |
| --- | --- | --- | --- |
| 꿈 삭제 | `DELETE` | /dreams/{dreamId} | 기존의 꿈 삭제 |

## Request 
### Header
| Header Name | Required | Default Value | Description |
| --- | --- | --- | --- |
| uid | `true` | - | 토큰을 대신하는 unique id |

<br>

# 꿈 조회
| name | method | url | description |
| --- | --- | --- | --- |
| 꿈 조회 | `GET` | /dreams/{dreamId} | 단일 꿈에 대한 상세정보 조회 |

## Request 
### Header
| Header Name | Required | Default Value | Description |
| --- | --- | --- | --- |
| uid | `true` | - | 토큰을 대신하는 unique id |

## Response
### Body
| Name | Data Type | Number | Description |
| --- | --- | --- | --- |
| dream | [Dream](#) | `1` | 꿈의 상세 정보 |
| result | [Result](#) | `0...1` | 완료된 꿈일 경우 결과 정보 |

```
{
  "dream": {
    "title": "스위스 여행",
    "description": "어쩌구 저쩌구 설명 설명 ... ",
    "startAt": 2019-12-23,
    "completeBy": 2020-10-10,
    "tag": "travel",
    "isCompleted": false
  },
  "result": {
    ...
  }
}
```

<br>


# 꿈 결과 추가
| name | method | url | description |
| --- | --- | --- | --- |
| 꿈 결과 추가 | `POST` | /dreams/{dreamId}/result | 꿈 달성시 상세 정보 기록 |

## Request 
### Header
| Header Name | Required | Default Value | Description |
| --- | --- | --- | --- |
| uid | `true` | - | 토큰을 대신하는 unique id |

### Body
| Name | Data Type | Required | Default Value | Description |
| --- | --- | --- | --- | --- |
| completeAt | Date | `true` | - | 꿈의 달성 일자 |
| review | String | `true` | - | 꿈 달성에 대한 상세 후기, 달성 내용, 방식 등 |
| photo | Date | `false` | 오늘 날짜 | 꿈 달성을 시작할 날자 |
| completeBy | Date | `false` | - | 꿈을 완료할 기한 |
| tag | String | `true` | - | 꿈이 속한 태그 |

> 작성중....

# 꿈 결과 수정
# 꿈 결과 삭제
