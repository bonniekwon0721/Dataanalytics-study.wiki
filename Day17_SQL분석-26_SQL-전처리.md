05/Mar/2024

---

# Adhoc 4 - 우리 고객들의 월 객단가는?

### 요청사항 #4

우리 고객들은 우리 서비스에서 매월 평균적으로 얼마를 쓰고 있나요?

**고객들이 얼마나 사지? = 주문빈도 * 건당 주문 금액**

- 고객 A가 1개월 동안 4번 샀고, 한번에 평균 2만원 구매했다 > 8만원 사용
- 참고.
    
    ARPU : Average Revenue Per User (매출 / 사용자 수)
    ARPPU : Average Revenue Per Paid User (매출 / 구매자 수)
    

```sql

/*
우리 고객들은 매월 평균 얼마를 쓰고 있나요?
1. 월별 지표
2. +) SAFE_DIVIDE 사용 (일반 나눗셈 연산 : /)
*/

SELECT
  DATE_TRUNC(DATE(ord.order_approved_at) , MONTH) AS ord_month,
  SUM(item.price) AS ord_amt,
  COUNT(DISTINCT cust.customer_unique_id) AS cust_cnt,
  SAFE_DIVIDE(SUM(item.price) ,COUNT(DISTINCT cust.customer_unique_id)) AS avg_amt
FROM `olist.olist_orders` AS ord
INNER JOIN `olist.olist_order_items` AS item
  ON ord.order_id = item.order_id
LEFT JOIN `olist.olist_customers` AS cust
  ON ord.customer_id = cust.customer_id
GROUP BY 1
ORDER BY 1
;

```

# Adhoc 5 - CASE로 고객 그룹 나누기

### 요청사항 #5

고객들의 월별 구입금액에 기반해서 그룹을 나누고,
각 그룹별 비중이 변화하는지/유지되는지를 확인하려고 합니다.
월 - 고객 unique ID- 해당 월의 구매금액-그룹 순서로 보여주세요.
(300 BRL 이상은 A, 150 BRL 이상 300 BRL 미만은 B, 그 외 C입니다.)

- `조건 유지!
WHERE 1=1
AND order_status IN ('delivered', 'shipped')
AND order_approved_at IS NOT NULL`

### 조건에 따라 값을 주어야 한다! CASE

- CASE
    
         WHEN [조건 1] THEN [조건 1해당 시 결과]
         WHEN [조건 2] THEN [조건 2해당 시 결과]
    
    ELSE [모두 해당하지 않을 때 결과]
    
    END
    

```sql
/*
고객들의 월별 구입금액에 기반해서 그룹을 나누고,
각 그룹별 비중이 변화하는지/유지되는지를 확인하려고 합니다.
월 - 고객 unique ID - 해당 월의 구매금액 - 그룹 순서로 보여주세요.
300 BRL 이상은 A, 150 BRL 이상 300 BRL 미만은 B, 그 외 C입니다.
*/

SELECT
  DATE_TRUNC(DATE(ord.order_approved_at), MONTH) AS ord_month,
  cust.customer_unique_id,
  SUM(item.price) AS ord_amt,
  CASE WHEN SUM(item.price) >= 300 THEN 'A'
    WHEN SUM(item.price) >= 150 AND SUM(item.price) < 300 THEN 'B'
    ELSE 'C' END AS level
FROM `olist.olist_orders` AS ord
INNER JOIN `olist.olist_order_items` AS item
  ON ord.order_id = item.order_id
LEFT JOIN `olist.olist_customers` AS cust
  ON ord.customer_id = cust.customer_id
WHERE 1=1
  AND order_approved_at IS NOT NULL
GROUP BY 1, 2
ORDER BY ord_month ASC, ord_amt DESC

;
```

---

*Studied from 제로베이스 데이터 스쿨*