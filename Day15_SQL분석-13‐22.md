<p>25/FEB/2024</p>

---

# 인터랙티브 대시보드 2 - 필터

- 대시보드 > 동작 > 동작 추가
- 원본시트 에 어떤 동작을 했을때 어떻게 필터값을 보여줄 것인가?
- 영상에서는 원본시트는 ‘선택’, 대상 시트는 ‘모든 값 표시’ 했음

# 인터랙티브 대시보드 3 - 하이라이트

- 대시보드 > 동작 > 하이라이트 추가
- 마지막에 타이틀을 추가하고 타이틀의 레이아웃도 설정할 수 있음.

# Appendix. 놓치기 쉬운 도구설명

- 소수점과 같은 서식을 더 깨끗하게 조절해야 최적의 그래프가 됨.
- 소수점을 서식에서 조절하고 마크창에 ‘도구설명’을 클릭하여 서식 편집 가능

# Appendix. 대시보드 레이아웃

- 바둑판식 Vs. 부동형
    - 바둑판식은 시트들이 겹치지 않도록 크기를 조절해주는 것.
        - 부동형은 서로 겹치는 방식으로 가능 예를 들면 범례를 그래프 위에 올리는 것.
- 대시보드의 레이아웃을 보면 ‘가로 컨테이너’, ‘세로 컨테이너’ 가 있다.
- 컨테이너를 이용하면 컨텐츠 사이즈가 스스로 조절되어 편리하다.

# 관계와 조인

- Tableau도 조인을 할 수 있다.
- 조인도 가능하지만 조인 없이도 테이블 간의 관계를 설정할 수 있습니다.
    - 단일 테이블에 병합되지 않고, 조인 시 발생 가능한 데이터 중복/필터링 문제를 방지합니다.
- 우리의 실습 데이터도 이것이 필요하다.
- 시트를 데이터 원본창에서 조인할 수 있다.
- 시트 사이에 선이 생기면 그것은 ‘관계’가 생긴 것이다.

# 관계를 적용한 그래프 만들기

- 먼저 ‘운영형태별’ 및 ‘취급상품범위별’, ‘판매매체별’ 시트를 만들고 다 대시보드에 얹어준다.
- 운영형태별 시트의 필터에 ‘상품군별’필터 전체를 추가해준다.
- 해당 필터를 ‘대시보드’에 추가하고 ‘워크시트에 적용’ > ‘선택한 워크시트’ 를 클릭하면 이제 3가지 그래프는 각각의 상품군별 거래액을 확인 가능하다.

# Looker Studio 개요

- 루커 스튜디오 = 기존 구글 데이터 스튜디오
- 2019 구글 > 루커 스튜디오 인수
- 장점: 편리한 공유, 공동작업, 편리한 리포팅
- 단점을 희석하는 강력한 장점 : 무료

# Looker Studio 인터페이스

- 속성 패널-스타일
    - 디자인적 부분을 결정하는 파트
- 데이터 패널
    - 해당 데이터의 필드를 볼 수 있다
- 패널 관리자 (가장 오른쪽)
    - 패널을 키고 끌 수 있다.
- 메뉴 패널
    - 리소스는 데이터가 포함된 데이터소스를 볼 수 있다.
    - 왼쪽 패널은 페이지로 페이지를 각각 추가할 수 있다.
- Tableau Vs. Looker Studio
    - Tableau는 왼쪽에 툴을 모아두었다면 LookerStudio 는 오른쪽에 툴을 모아두었다.
    - Tableau
        - 시트를 각각의 그래프를 만들고 대시보드에 쌓는다
        - 대시보드에 꽉 차게 배치된다
            - 바둑판형 기억하시죠?
        - 응용할 시각화 방법이 많다
    - Looker Studio
        - 그때그때 페이지에 표를 만든다
        - 배치가 자유롭다
            - 개인적으로는 파워포인트와 유사한 느낌
        - 시각화 형태가 준비되어 있다
            - 테마도 제공하니 색상이 고민될 때 사용하자

# 측정기준과 측정항목

## 측정기준 및 측정항목

### 측정기준과 측정항목(필드로 통칭)에는 차트에 표시되거나 보고서의 컨트롤에 의해 처리된 데이터가 포함됩니다.

- 측정기준에는 집계되지 않은 데이터가 포함됩니다. 측정기준은 이름, 설명, 색상, 크기, 기타 데이터 특성 등 데이 터의 카테고리라고 생각하세요. 차트에 추가하는 측정기준에 따라 차트의 데이터가 그룹화됩니다. 측정기준은 속 성 패널에서 녹색 필드로 표시됩니다.
- 측정항목은 측정기준에 포함된 데이터를 측정하고 차트의 숫자 척도와 데이터 계열을 제공합니다. 측정항목은 속 성 패널에서 파란색 필드로 표시됩니다.

## 데이터 컬러

| Tableau | 차원 | 측정값 | 연속형 | 불연속형 |
| --- | --- | --- | --- | --- |
| Looker Studio | 측정기준 | 측정항목 | 연속형 | 불연속형 |

# 표

- 측정기준 : 차원
- 측정항목 : 데이터가 집계될 항목
- 표의 디자인은 스타일에서 세부조정할 수 있고 속성 패널에서 큰 표 스타일을 바굴 수 있다.

# 표와 조건부서식

- 스타일에 ‘조건부 서식’이 있음.
- 그러면 ‘규칙 만들기’ 이동. - 엑셀의 규칙 이랑 똑같음.

# 잘 활용하면 편리한 필터

- 표를 두개를 복사하여 하나의 표는 모든 정보를 두고 아래의 정보는 필터하여 보고싶은 것만 보게 하면 편리하다.
- 앞에서 생성한 필터를 다른 표에도 적용할 수 있다
- 리소스 > 필터관리 : 필터를 관리할 수 있다.

# 피봇 테이블(pivot table)

- 속성패널 가면 아랫쪽 피봇 테이블이 있다.
- 간단하게 피봇테이블을 조절할 수 있다.

# 파이차트와 도넛차트

- 파이차트의 속성 > 스타일 들어가면 원형차트의 조각의 갯수를 정할 수 있다.
- 라벨은 기본값이 비중이지만 스타일에서 변경 가능 i.e. 값 - 거래액
- 파이차트 > 스타일 > 색상표시 > 색상표시 아래 보면 - 도넛차트를 바로 설정할 수 있다.
- 데이터에서 ‘거래액’을 바로 캔버스로 가져오면 ‘스코어카드’로 거래액의 총 합이 나온다.

# 열 차트 (막대/바 차트)

- 열차트에서도 파이차트와 마찬가지로 상위 10개의 바만 먼저 생성해준다.
- ‘측정항목’은 설정의 ‘세부측정기준 추가’ 에서 할 수 있다. i.e. 세부측정기준에 ‘운영형태별’추가
- 스타일에서 ‘누적’인지 아닌지 빠르게 설정이 가능하다.

# 참조선과 매개변수 맛보기

- 속성패널 > 스타일 > 참조선
    - 유형 : 상숫값 / 측정항목 / 매개변수
        - 측정항목을 선택하면 평균값 선을 표시할 수 있다.
        - 😍 매개변수를 추가하고 싶으면 ‘데이터 패널’의 ‘매개변수 추가’ 들어가서 설정하기
        - 그 후 ‘데이터 패널’에서 추가한 매개변수를 ‘캔버스’에 추가한다.
            - 그러면 참조선을 맘대로 적용가능
            - 일반 사용자들도 해당 매개변수를 사용할 수 있어서 좋다.
    - 값
    - 축

# Appendix. 매개변수 복습

### 참조 밴드

- 스타일 > 참조밴드 추가
- 두개의 참조선을 만드는 것임
- 매개변수도 ‘시작값’ 그리고 ‘종료값’두가지를 설정해야한다.
- ‘범위’를 설정하고 ‘기본값’을 적용하여 사용자의 편의성을 생각해줄 수 도 있다.

### 컨트롤 추가

- 메뉴바에서 ‘컨트롤 추가’ > ‘입력상자’ 해서 매개변수를 추가할 수 있다.

# Looker Studio에서 날짜 다루기

- ‘날짜’형태가 ‘텍스트’타입으로 되어있을 때.
- **PARSE DATE**
텍스트를 날짜로 변환합니다.
- **사용 예시**
`PARSE_DATE ("%X", DateText)` PARSE_DATE('날짜형식' '바꿀 문자열)
- **구문**
`PARSE_DATE(format_string, text)`
- **매개변수**
`format_string` -이 함수가 지원하는 형식 요소 목록은 DATE에 지원되는 형식 요소 를 참고하세요.
`text` - 날짜의 텍스트 표현.
- **반환 데이터 유형**
날짜

| DateTimeText | 수식 | 결과 |
| --- | --- | --- |
| 25/12/08 | PARSE_DATETIME("%d/%m/%Y", DateTime) | 2008-12-25 + 시간 |
| 25/12/08 | PARSE_DATE("%d/%m/%Y", DateTime) | 2008-12-25 |
- 예시

| Dec 5 2008  | %b %e %Y |
| --- | --- |
| 2008.12.05 | %Y.%m.%d |
| 05/12/08  | %d/%m/%y |
| Jan.00 | %b.%y |
- 루커 스튜디오 - 데이터 스튜디오 도움말: [[PARSE_DATE - 데이터 스튜디오 도움말 (google.com)](https://support.google.com/looker-studio/answer/9739156?hl=ko&sjid=15120337222341564880-AP)](https://support.google.com/looker-studio/answer/9739156?hl=ko&sjid=15120337222341564880-AP)
- Google Cloud 도움말 - [Date functions  |  BigQuery  |  Google Cloud](https://cloud.google.com/bigquery/docs/reference/standard-sql/date_functions)

### 거래액 조원으로 단위 바꾸기

- 데이터 패널 > 필드추가 해서 구문 입력하기 : `거래액 / 1000000` > 필드 이름: 거래액(단위 : 조원)

### 날짜필드 바꾸기 구문

- 데이터 패널 > 필드추가 해서 구문 입력하기 : `PARSE_DATE("%b.%y", 날짜)`

# 시계열 차트

- 차트 추가 > 시계열 차트
- 속성 패널 > 측정기준 > 드릴다운 : 그리고 나서 차트 오른쪽 위의 ‘드릴 업’ 누르면 차트가 연결된다.
- 실습에서는 날짜 parse_date 제거할 수 있음.
- 하지만 실습에서는 parse_date 의 데이터 유형을 ‘연도분기’로 하겠음
- 스타일에서 ‘점표시’ 와 ‘ 데이터 라벨’ 표기할 수 있음
- 소수점 정밀도는 0으로 하겠음
- 추세선을 선택하면 추세까지 볼 수 있음
- 속성의 설정에서 ‘운영형태별’을 추가하여 그래프 선을 2개를 볼 수 있음.

# Looker로 만들어보는 시장 동향 대시보드

- 시계열 차트 만들고 그래프를 2가지 선으로 만든다
- ‘측정항목’을 추가하여 ‘누적 거래액’의 집계는 ‘합계’, 계산 실행은 ‘실행 중인 SUM 함수’ 클릭
- Looker Studio  는 ‘교차 필터링’이 기본 값이다.
- 아래의 선 그래프는 세부 측정기준을 ‘상품군별’로 할 것
- 🍓컨트롤 을 일부 차트만 먹게 하고싶으면
    - 컨트롤 박스 + 차트 선택
    - 오른쪽 클릭 > 그룹
- 데이터소스 추가하고싶으면 > 리소스 > 추가된 데이터 소스 관리 > 추가 …
- 만약에 데이터 소스가 잘못 되었으면 > 데이터 필드 > 데이터 소스 수정 에서 수정

# BigQuery

# 실습환경 준비 - 데이터세트와 테이블 만들기

[[BigQuery – My First Project – Google Cloud Console](https://console.cloud.google.com/bigquery?project=analytical-park-367715)](https://console.cloud.google.com/bigquery?project=analytical-park-367715)

- 프로젝트 먼저 생성
- 그다음 데이터세트 생성
- 세트 정보보기 에서 > 테이블 만들기
- 스키마: CSV 자동감지함 > 설정

# 이커머스 비즈니스 분석지표 1 - 매출

## ‘매출’

- 들어온 주문 수(주문건수)
- 건당 주문 금액

**우리 얼마 벌었지 ? = 몇 건 팔았지? * 건당 평균 얼마지?**

## ‘주문건수’는 다시 두개로 쪼갤 수 있다.

- 고객수 d명
- 주문빈도 e명

**우리몇건팔았지?=몇명이샀지?*몇번샀지?**

## ’건당 주문 금액’은 다시 두개로 쪼갤 수 있다.

- 판매품목 수 f개
- 물품 평균 가격 g원

**평균 얼마 정도 주문? = 몇 개 샀지? * 개당 얼마쯤?**

| 매출 a*b | 얼마를 벌었나? |
| --- | --- |
| a. 주문수 (c*d) | 몇 건을 팔았나? |
|     c. 주문고객수 | 몇 명이 샀나? |
|     d. 주문 빈도 | 몇 번이나 샀나? |
| b. 건당 평균 금액 (e*f) | 한 건에 얼마 정도? |
|     e. 평균 단가 | 하나당 얼마 정도? |
|     f. 평균 구매 수량 | 몇 개나 샀나? |

# 테이블 정보와 실전 쿼리

### ‘총 매출’과 ‘주문건수’ 구하기

```
select 
  sum(price) AS ord_amt, -- 총 매출
  COUNT(DISTINCT order_id) AS ord_cnt -- 주문 건수
from `olist.olist_order_items`
;
```

### ‘총 매출’과 ‘주문건수’를 나눠서 ‘주문 1건당 평균 가격’ 구하기

### ‘총 매출’과 ‘주문건수’

```sql
select 
  sum(price) AS ord_amt, -- 총 매출
  COUNT(DISTINCT order_id) AS ord_cnt, -- 주문 건수
  sum(price) / COUNT(DISTINCT order_id) AS amount_per_order -- 주문 1건당 평균 가격
from `olist.olist_order_items`
;
```

### 먼저 두 테이블 조인 `olist.olist_orders` + `olist.olist_customers`

```sql
select
  ord.order_id,
  ord.customer_id,
  cust.customer_unique_id
from `olist.olist_orders` AS ord
LEFT JOIN `olist.olist_customers` AS cust
  on ord.customer_id = cust.customer_id
```

### order_id가 유니크한 값인지 확인하기 위한 구문

```sql
select
  count(order_id),
  count(distinct order_id)
from `olist.olist_orders` AS ord
```

- 상세 정보
    
    값이 동일하여 유니크한 값이다
    
    

### ‘주문 건수’, ‘고객 Id’ ,’고객 고유 Id’세기

```sql
select
  count(distinct ord.order_id), -- 주문건수 세기
  count(distinct ord.customer_id),  -- 고객 Id 세기
  count(cust.customer_unique_id) -- 고객 고유 Id 세기
from `olist.olist_orders` AS ord
LEFT JOIN `olist.olist_customers` AS cust
  on ord.customer_id = cust.customer_id
```

### 주문 빈도 카운트

```sql
select
  count(distinct ord.order_id) AS `주문건수`, -- 주문건수 세기
  
  count(distinct cust.customer_unique_id) AS `주문고객수`, -- 고객 고유 Id 세기
  count(distinct ord.order_id) / count(distinct cust.customer_unique_id) AS `주문빈도` -- 주문 빈도
from `olist.olist_orders` AS ord
LEFT JOIN `olist.olist_customers` AS cust
  on ord.customer_id = cust.customer_id
```

### 필요한 모든 지표 구하기

```sql
/* 총 매출, 주문건수 > 주문 1건당 평균 가격 */
select
  sum(price) as `총 매출`,
  count(distinct order_id) as `총 주문수`,
  sum(price) / count(distinct order_id) as `주문당평균가격`
from `olist.olist_order_items` as ord
;

/* 총 판매상품수, 총 주문건수 > 주문 1건당 평균 판매상품 수 */
select
  count(order_item_id) as `총 판매상품수`,
  count(distinct order_id) as `총 주문수`,
  count(order_item_id) / count(distinct order_id) as `평균판매상품수`
from `olist.olist_order_items` as ord
;

/* 총 매출, 총 판매상품수 > 판매제품 1개당 평균 가격*/
select
  sum(price) as `총 매출`,
  count(order_item_id) as `총 판매상품수`,
  sum(price) / count(order_item_id) as `제품개당평균가격`
from `olist.olist_order_items` as ord
;

/*합치기*/
select

  sum(price) as `총 매출`,
  count(distinct order_id) as `총 주문수`,
  count(order_item_id) as `총 판매상품수`,

  sum(price) / count(distinct order_id) as `주문당평균가격`,
  count(order_item_id) / count(distinct order_id) as `평균판매상품수`,
  sum(price) / count(order_item_id) as `제품개당평균가격`

from `olist.olist_order_items` as ord
;

```

### check

```sql
/*check - 작은 단위부터 큰단위로 만들어보기*/
with tb as ( -- 이 결과물들을 tb로 계속 활용하겠다.
select

  sum(price) as `총 매출`,
  count(distinct order_id) as `총 주문수`,
  count(order_item_id) as `총 판매상품수`,

  sum(price) / count(distinct order_id) as `주문당평균가격`,
  count(order_item_id) / count(distinct order_id) as `평균판매상품수`,
  sum(price) / count(order_item_id) as `제품개당평균가격`

from `olist.olist_order_items` as ord
)
select 
   tb.`주문당평균가격`,
   tb.`평균판매상품수` * tb.`제품개당평균가격` as check_1,
   tb.`총 판매상품수`,
   tb.`평균판매상품수` * tb.`총 주문수` as check_2,
   tb.`총 매출`,
   tb.`제품개당평균가격` * tb.`총 판매상품수` as check_3
from tb
;
```

### 종합 쿼리

```sql
/* 첫 번째 : 주문 1건당 주문금액, 판매상품의 수를 구합니다 */

with tb as (
  select
    item.order_id,
    sum(item.price) as ord_amt,
    count(item.order_item_id) as prd_cnt
  from`olist.olist_order_items` as item
  group by item.order_id
)

/* 두 번째 : 주문정보 테이블에 1번 결과와, 고객 unique ID를 붙입니다 */

, base as (
  select
    ord.order_id,
    ord.customer_id,
    cust.customer_unique_id,
    tb.ord_amt,
    tb.prd_cnt
  from `olist.olist_orders` as ord
  left join `olist.olist_customers` as cust
    on ord.customer_id = cust.customer_id
  inner join tb
    on ord.order_id = tb.order_id
)

/* 세 번째 : 2번 결과를 집계합니다 */
select
  sum(ord_amt) as `총매출`,
  count(distinct order_id) as `총주문수`,
  sum(prd_cnt) as `총판매상품수`,
  sum(ord_amt) / count(distinct order_id) as `주문당평균가격`,
  sum(prd_cnt) / count(distinct order_id) as `평균판매상품수`,
  sum(ord_amt) / sum(prd_cnt) as `제품개당평균가격`,
  count(distinct customer_unique_id) as `주문고객수` ,
  count(distinct order_id) / count(distinct customer_unique_id) as `주문빈도`
from base

```

---

*Studied from 제로베이스 데이터 스쿨*