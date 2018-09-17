# 수정필요
1. 인증로직확인필요
     - 모바일 클라이언트라서 ip로 제한할 수 없음
     - 유니크한 키값만 필요한게 아니라, 인증로직필요
          - 페이스북, 구글, 카카오톡, 애플 등..
2. swagger, 테스트프레임웍 확인필요
3. 최고스코어일때만 갱신토록 로직수정필요 (현재는 무조건 갱신)
4. bitbucket로 코드이전
    - db정보뿐아니라 uri정보도 private하게 보관할 필요성있음 (aws 해킹과금대비)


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