url
 https://img.cashq.co.kr/api/get_order.php
메소드

GET 방식 
param

name|설명|상세설명
--|--|--
 id| 상점 아이디 |예시 B0084702 
 status| order_waiting, in_process, ordered|
 

 status (주문 상태) 3가지 

명칭|영문|설명
--|--|--
주문대기| order_waiting| 주문을 승인하고 접수를 기다리고 있는 주문건
처리중 |in_process| 배달중 접수를 승인한 건 리스트
주문현황(*주문됨)| ordered| 주문이 끝난 것 

* status는 미구현 차후 구현 할 것으로 생각함. 아직 고정된 것이 아니라 적절한 용어가 있으면 바꿀 생각
