# 랭킹 Api
api호출하여 아래 두가지 기능수행
1. (최고 스코어면) 갱신
2. 결과로는 저장되어있는 스코어 정보조회

#### API 종류
서버 API

#### Request URL
http://localhost/rank

#### HTTP Method
GET,POST

#### Request

| 파라미터     | 타입      | 필수 | 설명                                          |
|--------------|-----------|-----------|-----------------------------------------------|
| id | <center>String</center> |*Y* | 사용자구분을 위한 유니크한 키 |
| score | long |*Y* | 스코어 |
| deck | <center>String</center> | *Y* | 덱 |

#### Request Example
```
http://localhost/rank?id=testId&score=12345&deck=a,b,c
```
# API 호출 실패
정의필요