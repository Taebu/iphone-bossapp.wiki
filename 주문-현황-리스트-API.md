##  1. API 기본 정보

API 명	|메서드	|인증	|요청 URL	|출력 포맷|	설명
--|--|--|--|--|--
주문현황|GET|-| https://img.cashq.co.kr/api/get_order.php | JSON | 주문 정보 출력
주문승인|GET|-| https://img.cashq.co.kr/api/set_order.php | JSON | 주문 승인 가부 여부 정보 출력
토큰기록|POST|-|https://img.cashq.co.kr/api/token/set_token.php | JSON | 토큰 기록
로그인|POST|-|https://img.cashq.co.kr/api/login/get_auth.php | JSON | 로그인
상점정보|POST|-|https://img.cashq.co.kr/api/set_store.php | JSON | "설정"메뉴 추가에 따른 상점정보 변경
상점조회|POST|-|https://img.cashq.co.kr/api/get_order.php | JSON | 날짜로 주문 조회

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

* status는 구현 완료.

exam_num1 | 구분 |설명
--|--|--
0|신규주문|
1|주문접수|
2|주문취소|
3|배달완료|
4|자동취소|
5|승인 후 취소|

### 2.1.1 주문현황 반환값

요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
order_result | exam_num#에 따른 상태값 |Y||cashq.ordtake.exam_num# 에 따른 상태 값

### 2.2. 주문승인
요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
 seq| 주문 테이블 번호 |Y||cashq.ordtake.seq 
 exam_num1| 주문승인 = 1, 주문 거부 = 2|Y|0
 exam_num2| 주문승인 여부에 따른 값 |Y|
 Tradeid| 거래번호|N| 요청 불필요.

### 2.2.1  주문 승인 (exam_num1=1) 
exam_num2 | 구분 |설명
--|--|--
1 | 40분 |
2 | 50분 |
3 | 60분 | 
4 | 70분 |  
5 | 80분 |  
6 | 90분 |


### 2.2.2  주문 취소 (exam_num1==2)
exam_num2 | 구분 |설명
--|--|--
1 | 고객 요청 취소|
2 | 업소 사정 취소 |
3 | 배달 불가 취소 | 
4 | 재료소진 | 
5 | 기타 |
 
### 2.3. 토큰 기록

요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
scode| 상점 아이디 |Y| |예시 B0084702
ti_token| 발생한 토큰아이디|Y |
mb_hp|조회한 핸드폰 번호 |Y |
ti_type|android, iphone|Y |android| 아이폰인지 안드로이드 인지 키 구분을 합니다.

ti_type를 설정하지 않으면 기본값을 iphone으로 설정 됩니다.
mb_hp가 없으면 공백으로라도 요청 해 주어야 합니다. php 레벨이 상승하면서 없는 요청을 참조하면 에러가 납니다.

### 2.4. 로그인

요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
 scode| 상점 아이디 |Y| |예시 B0084702
 mb_password| 상점 비밀번호|Y |

### 2.4.1 로그인 반환 값

요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
usingtime| 매장운영시간|Y |11:00_23:00(오픈시간_종료시간) 5분단위
store_info|안내사항|Y|안내사항에 대한 상세 내용
delivery_amount_yn|배달요금사용여부 |Y|배달요금 사용여부 상태 변경 Y,N으로 구분
delivery_yn|매장on/off|Y|매장을 열었는지 닫았는지 상태 변경 Y,N으로 구분
delivery_amount|배달요금|Y|배달요금 0~10000 1000단위 상승

### 2.5. 상점정보

요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
scode| 상점 아이디 |Y| |예시 B0084702
usingtime| 매장운영시간|Y |11:00_23:00(오픈시간_종료시간) 5분단위
store_info|안내사항|Y|안내사항에 대한 상세 내용
delivery_amount_yn|배달요금사용여부 |Y|배달요금 사용여부 상태 변경 Y,N으로 구분
delivery_yn|매장on/off|Y|매장을 열었는지 닫았는지 상태 변경 Y,N으로 구분
delivery_amount|배달요금|Y|배달요금 0~10000 1000단위 상승


### 2.6. 주문조회

요청 변수명 | 타입 | 필수 여부 |	기본값	|설명
--|--|--|--|--
scode| 상점 아이디 |Y| |예시 B0084702
order_status| 주문상태|Y | "search" 로 고정
searchDate|조회일|Y|날짜형식 "YYYY-MM-DD" 형태로|2019-07-31