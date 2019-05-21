##  1. API 기본 정보

API 명	|메서드	|인증	|요청 URL	|출력 포맷|	설명
--|--|--|--|--|--
주문현황|GET|-| http(s)://img.cashq.co.kr/api/get_order.php | JSON | 주문 정보 출력
주문승인|GET|-| http(s)://img.cashq.co.kr/api/set_order.php | JSON | 주문 승인 가부 여부 정보 출력


## 2. 요청 변수

### 2.1. 주문현황

요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
 id| 상점 아이디 |예시 B0084702 
 status| order_waiting, in_process, ordered|
 

 status (주문 상태) 3가지 

명칭|영문|설명
--|--|--
주문대기| order_waiting| 주문을 승인하고 접수를 기다리고 있는 주문건
처리중 |in_process| 배달중 접수를 승인한 건 리스트
주문현황(*주문됨)| ordered| 주문이 끝난 것 

* status는 미구현 차후 구현 할 것으로 생각함. 아직 고정된 것이 아니라 적절한 용어가 있으면 바꿀 생각

### 2.2. 주문승인
