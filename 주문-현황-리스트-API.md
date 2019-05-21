##  1. API 기본 정보

API 명	|메서드	|인증	|요청 URL	|출력 포맷|	설명
--|--|--|--|--|--
주문현황|GET|-| http(s)://img.cashq.co.kr/api/get_order.php | JSON | 주문 정보 출력
주문승인|GET|-| http(s)://img.cashq.co.kr/api/set_order.php | JSON | 주문 승인 가부 여부 정보 출력
토큰기록|POST|-|https://img.cashq.co.kr/api/token/set_token.php | JSON | 토큰 기록
로그인|POST|-|https://img.cashq.co.kr/api/login/get_auth.php | JSON | 로그인
        
   
## 2. 요청 변수

### 2.1. 주문현황

요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
 scode| 상점 아이디 |예시 B0084702 
 status| order_waiting, in_process, ordered|
 

 status (주문 상태) 3가지 

명칭|영문|설명
--|--|--
주문대기| order_waiting| 주문을 승인하고 접수를 기다리고 있는 주문건
처리중 |in_process| 배달중 접수를 승인한 건 리스트
주문현황(*주문됨)| ordered| 주문이 끝난 것 

* status는 미구현 차후 구현 할 것으로 생각함. 아직 고정된 것이 아니라 적절한 용어가 있으면 바꿀 생각

### 2.2. 주문승인
요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
 seq| 주문 테이블 번호 |Y||cashq.ordtake.seq 
 exam_num1| 주문승인 = 1, 주문 거부 = 2|Y|0
 exam_num2| 주문승인 여부에 따른 값 |Y|
 Tradeid| 거래번호|Y|

### 2.3. 토큰 기록

요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
 scode| 상점 아이디 |Y| |예시 B0084702 , scode (2.1.scode와 같은 것)
 ti_token| 발생한 토큰아이디|Y |
mb_hp|조회한 핸드폰 번호 |Y |
ti_type|android, iphone|Y |android| 아이폰인지 안드로이드 인지 키 구분을 합니다.


### 2.4. 로그인

요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
 scode| 상점 아이디 |Y| |예시 B0084702 , scode (2.1.scode와 같은 것) 
 mb_password| 상점 비밀번호|Y |
