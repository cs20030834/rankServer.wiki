1. 구조

| 구조도 |
| ---------- | 
| ![okjsp logo](https://github.com/cs20030834/rankServer/blob/master/rankServerV1.png) |

2. RDS
 - mysql을 선택한 이유
     - Add보다 update가 빈번하기 때문
     - 추후 데이터추가와 확장성이 중요하다면 dynamoDB 도입을 고려

3. LAMBDA
 - 테스트용도로 /rank API get을 구현
     - select * from rank_info limit 20; 

4. API GW

5. 실제연동 사항

6. 차후 생각할점 - 인증

7. 차후 생각할점 - cognite

8. 참고사이트
