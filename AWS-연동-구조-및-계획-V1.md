## 1. 구조

| 구조도 |
| ---------- | 
| ![okjsp logo](https://github.com/cs20030834/rankServer/blob/master/rankServerV1.png) |

## 2. RDS
 - mysql을 선택한 이유
     - Add보다 update가 빈번하기 때문
     - 추후 데이터추가와 확장성이 중요하다면 dynamoDB 도입을 고려

## 3. LAMBDA
 - EC2를 사용하는 것보다 관리리소스가 적게 들기때문에 사용함
 - 추호 단순DB update용도가 아닌, 인증로직이 필요하다면 EC2로 갈아타거나 cognite를 사용해야될 필요있음
 - 테스트용도로 /rank API get을 구현
     - select * from rank_info limit 20; 

## 4. IAM
 - LAMBDA, API GW 외부접근을 위한 권한 설정 및 제한
 - Cognite 사용을 하게 된다면 다시 설정할 필요있음

## 5. API GW
 - 일단 AWS SDK를 사용하게 되면 바로 LAMBDA에 접근이 가능하여 활용을 안 할 수 도 있음

## 6. 실제연동 사항
 - https://docs.aws.amazon.com/mobile/sdkforunity/developerguide/what-is-unity-plugin.html 의 샘플구동
 - LAMBDA를 실행하여 DB테이블을 읽어오는 구조
 - 파라미터 세팅 샘플도 있으나, 실제로 사용하지는 않음 (테스트용도 LAMBDA이기 때문)

## 7. 차후 생각할점 - 인증
  - 기본적으로 고민해야되는 부분
     - 코드를 뜯어서, 혹은 호출 패킷을 분석하여 똑같은 방식으로 호출을 하게된다면??
     - Q1. 게임을 통해서 랭크데이터를 전송했는가?
     - Q2. 정당한 방법으로 랭크데이터를 생성했는가? 


             *) Q1 대응
             <일반적인 인증프로세스>
  
             1. Client에서 Server를 통해 로그인 요청
             2. 인증서버(ex. 페이스북 등)에서 ID에 매칭되는 인증정보를 리턴
             3. Cient와 Server에 각각 해당 정보를 저장
 
             <랭킹정보 저장>
 
             1. Client에서 Server로 랭킹정보와 위에서 얻은 인증정보를 같이 전송
             2. Server에서는 인증버서로 인증정보를 던져서 올바를 요청인지 검증
             3. 검증이 안료되었으면 Server에서는 랭킹정보를 저장
             4. Client에 결과전송

             *) Q2 대응
             - 해당부분은 개발자가 고려해서 대응해야됨
             - 이 정도 시간, 혹은 프로세스 등을 고려해서 해당 랭킹정보가 올바른 것인지 검증이 되어야됨

   - 페북같은 별도 계정제공 업체를 사용하지 않는다고 하였으니 해당부분에 대한 고민이 좀 더 필요
   - 고랭커 같은 경우는 퍼즐 풀이 프로세스를 같이 저장하여 검증하는 방법도 고려함이 좋을거 같음

## 8. 차후 생각할점 - cognite
  - 인증정보를 쉽게 관리하기 위해 사용고려
  - 페북같은 외부업체에서 제공하는 openId 뿐만 아니라 게스트ID를 이용하는 부분도 있음
  - 스팀ID를 활용해야된다면 같이 써야될 수 도 있음

## 9. 참고사이트

        1. 아이폰빌드
         - https://m.blog.naver.com/yoohee2018/220896180576

        2. aws 모바일게임구성 참고
         - http://theeye.pe.kr/archives/2481#disqus_thread

        3. apigw, lambda와 rds
         - http://gun0912.tistory.com/59
         -  http://webs.co.kr/index.php?mid=nodejs&document_srl=3314425
         - http://blog.msalt.net/222

        4. aws sdk를 이용하여 lambda실행
         - http://blog.be-style.jpn.com/article/176654751.html
         - 에러처리
         -- https://github.com/aws-samples/aws-gaming-unity-labs-sample/issues/1
         -- https://qiita.com/kanatano_mirai/items/f9d3e9cb73de329bf025

        5. 구조도 프로그램
         - draw.io

