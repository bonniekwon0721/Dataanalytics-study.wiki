<p>07/MAR/2024</p>
<hr>
<h1>대시보드 상호작용을 위한 매개변수 동작</h1>
<ul>
<li>상호작용 하려면 모든 행 선반의 값이 ‘지표선택’ 이어야 함.</li>
<li>대시보드 &gt;&gt; 동작 &gt;&gt; 매개변수 변경
<ul>
<li>매개 변수 동작 추가 &gt;&gt; “이름 : 지표 선택” &gt;&gt; 원본시트  &gt;&gt; 상단요약 만 선택</li>
<li>대상 매개 변수: P_지표선택</li>
<li>원본 필드: 측정값 이름</li>
</ul>
</li>
</ul>
<h1>매개변수로 날짜범위 바꾸는 방법</h1>
<ul>
<li>데이터패널 &gt;&gt; 오른쪽 클릭 &gt;&gt; 매개 변수 만들기
<ul>
<li>이름: P_시작일</li>
<li>데이터유형: 날짜</li>
<li>허용 가능한 값: 범위</li>
<li>값 범위: 통합 문서가 열릴 때
<ul>
<li>Ord_Date 선택</li>
</ul>
</li>
</ul>
</li>
<li>종료일 매개변수 만들기
<ul>
<li>P_시작일 복제 &gt;&gt; 편집</li>
<li>이름: P_종료일</li>
<li>끝</li>
</ul>
</li>
<li>계산된 필드 만들기
<ul>
<li>이름: 날짜지정</li>
<li><code>[P_시작일] &lt;= [Ord Date] AND [Ord Date] &lt;= [P_종료일]</code></li>
</ul>
</li>
<li>P_시작일, P_종료일 매개변수 동작하게 하기
<ul>
<li>두 매개변수를 ‘표시’하기</li>
<li>날짜지정을 ‘필터’에 올리기 &gt;&gt; 참 선택 &gt;&gt; 확인
<ul>
<li>해당 필터 오른쪽 클릭 &gt;&gt; 워크시트에 적용 &gt;&gt; 이 데이터를 사용하는 모든 항목 클릭</li>
</ul>
</li>
<li>P_시작일, P_종료일 를 오른쪽 패널에서 조절하며 확인해보기</li>
</ul>
</li>
</ul>
<h1>Tableau 세일즈 대시보드 마무리</h1>
<ul>
<li>대시보드 &gt;&gt; 트랜드 그래프 제목 편집 &gt;&gt; ‘삽입’ &gt;&gt; ‘&lt;매개 변수.P_지표선택&gt;’ 클릭 &gt;&gt; ‘<code>&lt;매개 변수.P_지표선택&gt; 연도별 월별 트랜드</code>’ 작성 &gt;&gt; 확인</li>
<li>차이 그래프도 제목 변환 ‘<code>&lt;매개 변수.P_지표선택&gt; 전월 대비 차이</code>’</li>
<li>매개변수 P_시작일, P_종료일 꺼내기</li>
</ul>
<h1>Appendix. 시각화 팁 1 - IF, IIF</h1>
<h3>그래프에서 특정 값이 넘어갈 때 색을 다르게 하고 싶다면?</h3>
<ul>
<li>
<p>계산된 필드 만들기 - 이름: 월 평균 고객(IF)</p>
<p><code>IF avg([Cust Cnt]) &gt;= 200 THEN '200명 이상'   ELSE '200명 미만'   END</code></p>
<ul>
<li>월 평균 고객(IF) 필드 ‘색상’에 적용.</li>
</ul>
</li>
<li>
<p>계산된 필드 만들기 - 이름: 일 평균 고객(IIF)</p>
<ul>
<li><code>IIF(AVG([Cust Cnt])&gt;=200, '200명 이상', '200명 미만')</code>
<ul>
<li>해당 구문이 윗 구문보다 간결 (조건이 하나일 경우 사용)</li>
</ul>
</li>
<li>일 평균 고객(IIF) 필드 ‘색상’에 적용.</li>
</ul>
</li>
<li>
<p>계산된 필드 만들기 - 이름: 일 평균 고객(TF) - 참거짓 판별</p>
<ul>
<li><code>AVG([Cust Cnt]) &gt;= 200</code>
<ul>
<li>참거짓만 판별하면 되면 위처럼!</li>
</ul>
</li>
<li>일 평균 고객(TF) 필드 ‘색상’에 적용.</li>
</ul>
</li>
<li>
<p>계산된 필드 만들기 - 이름: 월 평균 고객(IF-Multi)</p>
</li>
</ul>
<p><code>[IF avg([Cust Cnt]) &gt;= 200 THEN '200명 이상' ELSEIF avg([Cust Cnt]) &gt;= 100 AND avg([Cust Cnt]) &lt; 200 THEN '100~200' ELSE '100명 미만'</code></p>
<p><code>END</code></p>
<ul>
<li>월 평균 고객(IF-Multi) 필드 ‘색상’에 적용.</li>
</ul>
<h1>Appendix. 시각화 팁 2 - 매개변수</h1>
<h3>‘매개 변수’ 를 활용하면 ‘계산된 필드’ 에서 고정된 숫자의 색 차이를 보는 것과 다르게 숫자를 사용자가 지정할 수 있다.</h3>
<ul>
<li>
<p>데이터필드 - 매개변수 만들기 - 이름: P_기준</p>
<ul>
<li>데이터유형: 정수</li>
<li>허용 가능한 값: 목록</li>
<li>값범위 0 / 500</li>
<li>단계 크기 50</li>
</ul>
</li>
<li>
<p>매개변수 표시</p>
</li>
<li>
<p>계산된 필드 만들기 - 이름: 일 평균 고객(P)</p>
<p><code>AVG([Cust Cnt]) &gt;= [P_기준]</code></p>
</li>
<li>
<p>색상에 계산된 필드 적용</p>
</li>
<li>
<p>왼쪽축 오른쪽클릭 - ‘참조선 추가’ - 값: ‘P_기준’ / 레이블: ‘값’</p>
</li>
</ul>
<h1>Appendix. 시각화 팁 3 - First, Last</h1>
<ul>
<li>
<p>먼저 선형 그래프로 라인과 원 그래프 이중축으로 합쳐 만들기</p>
</li>
<li>
<p>계산된 필드 만들기 - 이름: First / Last</p>
<p><code>IF First() = 0 THEN 'FIRST'   ELSEIF LAST() = 0 THEN 'LAST'   ELSE 'NORMAL'   END</code></p>
</li>
<li>
<p>원 그래프 색상에 적용</p>
</li>
</ul>
<h1>Appendix. Fixed</h1>
<h3>연도별 매출을 표에 삽입하기</h3>
<ul>
<li>
<p>계산된 필드 만들기 - 이름: 고정매출</p>
<p><code>{ FIXED DATETRUNC('year', [Ord Date]) : SUM([Ord Amt]) }</code></p>
</li>
</ul>
<h1>Looker Studio 대시보드 준비 1</h1>
<pre><code class="language-sql">--주별, 도시별
--일별
--매출 / 주문수 / 판매상품 수를 집계합니다
-- WHERE 1=1
-- AND order_status IN ('delivered', 'shipped')
-- AND order_approved_at IS NOT NULL

-- 내가 작성한 쿼리...
SELECT
  cust.customer_state AS STATE,
  cust.customer_city AS CITY,
  SUM(price) AS PRICE,
  COUNT(DISTINCT ord.order_id) AS ORD_Qty,
  COUNT(item.order_item_id) AS SELLED_Prd_Qty
FROM `olist.olist_orders` AS ord
LEFT JOIN `olist.olist_order_items` AS item
  ON ord.order_id = item.order_id
INNER JOIN `olist.olist_customers` AS cust
  ON ord.customer_id = cust.customer_id
  WHERE 1=1
  AND order_status IN ('delivered', 'shipped')
  AND order_approved_at IS NOT NULL
GROUP BY 1, 2
;
-- 내가 작성한 쿼리... 끝

-- 강사가 작성한 쿼리
WITH tb AS (
  SELECT
    item.order_id,
    SUM(item.price) AS ord_amt,
    COUNT (item.order_item_id) AS prd_cnt
  FROM `olist.olist_order_items` AS item
  GROUP BY item.order_id
)
, base AS (
  SELECT
  DATE(ord.order_approved_at) as ord_date, 
  cust.customer_state, 
  cust.customer_city, 
  ord.order_id,
  tb.ord_amt,
  tb.prd_cnt,
  FROM `olist.olist_orders` AS ord
  LEFT JOIN `olist.olist_customers` AS cust
    ON ord.customer_id = cust.customer_id
  INNER JOIN tb
    ON ord.order_id = tb.order_id
  WHERE 1=1
    AND ord.order_approved_at IS NOT NULL
    AND ord.order_status IN('delivered','shipped')
)
SELECT
  ord_date,
  customer_state,
  customer_city,
  ROUND(SUM(base.ord_amt), 2) AS ord_amt,
  COUNT(DISTINCT order_id) AS ord_cnt,
  SUM(prd_cnt) AS prd_cnt
FROM base
GROUP BY 1, 2, 3
ORDER BY 1, 2, 3
;

</code></pre>
<ul>
<li>
<p>상세 설명</p>
<p>이 쿼리는 <code>olist</code>의 주문 데이터에 대해 상세한 분석을 제공합니다. 쿼리는 두 개의 Common Table Expressions (CTE)를 사용해 구성되며, 최종 결과로 주문 날짜, 고객의 주와 도시 별로 주문 금액, 주문 수, 그리고 주문된 상품 수를 집계합니다.</p>
<ol>
<li><strong>첫 번째 CTE (<code>tb</code>)</strong>: <code>olist_order_items</code> 테이블에서 각 <code>order_id</code>별로 총 주문 금액(<code>ord_amt</code>)과 주문된 상품 수(<code>prd_cnt</code>)를 계산합니다. 이 과정은 각 주문에 대한 금액과 상품 수의 총합을 파악하기 위한 것입니다.</li>
<li><strong>두 번째 CTE (<code>base</code>)</strong>: 이 부분에서는 <code>olist_orders</code> 테이블과 <code>olist_customers</code> 테이블을 결합합니다. 그리고 첫 번째 CTE인 <code>tb</code>와 내부 조인을 사용하여 각 주문의 금액(<code>ord_amt</code>)과 상품 수(<code>prd_cnt</code>)를 추가합니다. 여기서는 주문이 승인된 날짜(<code>ord_date</code>), 고객의 주(<code>customer_state</code>), 고객의 도시(<code>customer_city</code>) 그리고 주문 ID를 선택합니다. 이 단계에서는 주문 승인 날짜가 null이 아니고, 주문 상태가 'delivered'(배송 완료) 또는 'shipped'(배송 중)인 주문들만 필터링합니다.</li>
<li><strong>최종 SELECT 문</strong>: <code>base</code> CTE에서 얻은 데이터를 기반으로, 주문 날짜(<code>ord_date</code>), 고객의 주(<code>customer_state</code>), 고객의 도시(<code>customer_city</code>)를 기준으로 그룹화하고, 그룹별 총 주문 금액(<code>ord_amt</code>), 고유 주문 수(<code>ord_cnt</code>), 그리고 총 상품 수(<code>prd_cnt</code>)를 집계합니다. 결과는 주문 날짜, 고객의 주, 고객의 도시 순으로 정렬됩니다.</li>
</ol>
<p>이 쿼리는 특히 e-commerce 플랫폼에서의 판매 분석에 유용하며, 지역별, 시간별 판매 트렌드와 고객의 구매 행동을 이해하는 데 도움을 줄 수 있습니다. 하지만, <code>base</code> CTE 정의의 마지막에서 쉼표(,)를 사용한 후 <code>FROM</code> 문이 바로 나오는 것은 문법 오류입니다. <code>tb.prd_cnt,</code> 다음에 나오는 쉼표를 제거해야 합니다.</p>
</li>
</ul>
<h1>대시보드 준비 2</h1>
<h3>LookerStudio 에서 빅쿼리 가져오기</h3>
<ul>
<li>데이터 추가&gt; Big Query&gt; 맞춤 검색어로 추가 &gt; 아까 적어둔 구문 붙여넣기</li>
</ul>
<h1>스코어 카드</h1>
<h3>Looker Studio - 테마 및 레이아웃 이용하기</h3>
<p>원하는 테마를 ‘테마 및 레이아웃’ 에서 선택</p>
<ul>
<li>데이터 필드에서 ord_amt / ord_cnt / prd_cnt 드래스하여 스코어카드 생성</li>
</ul>
<h1>주별 시계열 차트</h1>
<ul>
<li>시계열 차트 ord_amt 를 이용하여 만들고</li>
<li>‘컨트롤’ 을 메뉴바에서 추가
<ul>
<li>컨트롤 필드는 ‘customer_state’
<ul>
<li>측정항목은 ‘order_amt’</li>
</ul>
</li>
</ul>
</li>
</ul>
<h1>도시별 차트</h1>
<ul>
<li>차트 추가
<ul>
<li>측정기준: customer_city</li>
<li>측정항목: ord_amt</li>
<li>집계 &gt;&gt; 비교계산 &gt;&gt; 총계 백분율 (하면 해당 State가 100%로 각 도시의 비율이 나온다)</li>
</ul>
</li>
<li>100% 누적차트 추가
<ul>
<li>측정기준 - 드릴다운</li>
<li>년, 연도 월 은 남기고 ord_date삭제. (너무 복잡하니까)</li>
</ul>
</li>
</ul>
<h1>매개변수를 활용한 대시보드 상호작용</h1>
<ul>
<li>
<p>데이터필드 &gt;&gt; 매개변수 추가</p>
<ul>
<li>
<p>이름: p_metric</p>
</li>
<li>
<p>데이터유형: 텍스트</p>
</li>
<li>
<p>허용된 값: 값 목록</p>

값 | 라벨
-- | --
매출 | 매출
주문수 | 주문수
판매량 | 판매량

- 저장 >> 완료
- 데이터필드>>필드추가 >> 계산된필드추가
    - 이름: p_지표변경
        
        `CASE p_metric
        WHEN '매출' THEN SUM(ord_amt)
        WHEN '주문수' THEN SUM(ord_cnt)
        WHEN '판매량' THEN SUM(prd_cnt)
        END`
        
- 계산된 필드로 바꾸고싶은 테이블 혹은 그래프에 ‘측정항목: p_지표변경’ 으로 변경
- `컨트롤 추가 > 드롭다운 목록 > p_metric`

# 기간 컨트롤 적용

- 컨트롤 추가 > 기간 컨트롤
- 속성 > 고정 > **시작일 / 종료일** 설정

# 비교 시점 설정

- 스코어카드 ord_amt / ord_cnt / prd_cnt 드래그
- 비교기간 선택 > 이전연도 > 적용
- 다른 차트도 비교기간 > 이전연도 > 적용
- 스타일에서 >> 비교시점 대비 증감량을 ‘절대 변경 표시’ 로 변경도 가능하다.

# Looker 세일즈 대시보드 마무리

- 대시보드에 타이틀 추가하고…
- 원하는 ‘타이틀’ 혹은 ‘컨트롤’ 클릭하고 >> 오른쪽 클릭 >> ‘보고서 수준으로 만들기’
- 각종 타이틀을 만들고 스타일 정리하고 마무리
- 오른쪽 클릭으로 ‘스타일만 붙여넣기’가 가능

# Appendix. 기간 매개변수 사용법

- 리소스 > 데이터 소스 > 수정 > 연결 수정
    - 매개변수 > 기간매개변수 사용 설정 클릭
    - 쿼리 수정
        
        `WITH tb AS (
        SELECT
        item.order_id,
        SUM(item.price) AS ord_amt,
        COUNT (item.order_item_id) AS prd_cnt
        FROM olist.olist_order_items AS item
        GROUP BY item.order_id
        )
        , base AS (
        SELECT
        DATE(ord.order_approved_at) as ord_date,
        cust.customer_state,
        cust.customer_city,
        ord.order_id,
        tb.ord_amt,
        tb.prd_cnt,
        FROM olist.olist_orders AS ord
        LEFT JOIN olist.olist_customers AS cust
        ON ord.customer_id = cust.customer_id
        INNER JOIN tb
        ON ord.order_id = tb.order_id
        WHERE 1=1
        AND DATE(ord.order_approved_at) BETWEEN **PARSE_DATE('%Y%m%d', @DS_START_DATE) AND PARSE_DATE('%Y%m%d', @DS_END_DATE)**
        AND ord.order_approved_at IS NOT NULL
        AND ord.order_status IN('delivered','shipped')
        )
        SELECT
        ord_date,
        customer_state,
        customer_city,
        ROUND(SUM(base.ord_amt), 2) AS ord_amt,
        COUNT(DISTINCT order_id) AS ord_cnt,
        SUM(prd_cnt) AS prd_cnt
        FROM base
        GROUP BY 1, 2, 3
        ;`
        
- 다시연결 클릭

### 이 방법은 최근 데이터를 불러올때 권장!

# 주제 선정 이유

### 여기서부터 Chapter03

- 폭 넒게 사용되는 고객 행동 데이터
- 고객 행동 분석을 통한 서비스 헬스 체크

<h1>데이터셋 소개</h1>

컬럼명 | 의미
-- | --
Event time | 이벤트 발생 시각
Event type | 이벤트 유형(상품조회, 장바구니담기, 장바구니삭제, 구매)
Product id | 상품 ID
Category id | 카테고리 ID
Category_code | 카테고리명** 대체로 Null로 기재되어 있음
Brand | 브랜드명  브랜드명  브랜드명  브랜드명  브랜드명
Price | 상품 가격
User id | 고객 ID
User session | 세션 ID(세션 : 고객의 1회 방문, 동일 세션은 동일 세션 ID를 가짐)


<!-- notionvc: 662090e2-97ea-4ae1-a2c6-60cc9c39f0b2 -->

<h1>고객 행동 지표</h1>
<h3>Funnel : 사용자의 방문~구매까지의 과정을 단계별로 보는 방법</h3>
<p>최종 전환까지의 과정을 단계별로 보자</p>
<h3>AARRR 프레임워크</h3>

Acquisition | 유입: 고객들을 얼마나 획득하는가
-- | --
Activation | 활성화: 고객들이 주요 기능을 사용했는가
Retention | 유지: 고객은 우리 서비스를 꾸준히 이용하는가
Referral | 추천: 고객이 자발적으로 우리 서비스를 추천하는가
Revenue | 수익:고객들로부터 수익이 창출되는가


<!-- notionvc: c990b627-a6c2-4575-bdf6-35a15884b9f4 -->


<h3>활성화(activiation): 고객들이 주요 기능을 사용했는가?</h3>

주요 확인 지표 | 의미
-- | --
평균 Page View(PV) | 고객들이 둘러본 평균 페이지 수 (전체 PV / 활성 유저)
평균 체류시간 | 고객이 우리 서비스에 평균적으로 머무른 시간 (전체 세션시간 / 활성 유저)
회원가입 고객 수 | 서비스 신규 가입 고객 수
전환율 (conversion rate) | 특정 행동 주로 중요한 행동)을 한 고객의 비율
이탈률 (bounce rate) | 아무 행동 없이 서비스를 떠난 세션의 비율


<h3>유지(retention): 고객은 우리 서비스를 꾸준히 이용하는가?</h3>

주요 확인 지표 | 의미
-- | --
잔존율 |  
(Retention Rate) | 고객이 떠나지 않고 유지되는 비율 (재방문고객 / 특정 시점의 방문고객)
동질 집단(코호트)을 기준으로 확인하는 경우가 많음 |  
*1월 가입자 100명이 2월에 60명 방문했다면? 60% |  
사용자 고착도 |  
(Stickness) | 고객들이 우리 서비스에 얼마나 자주 방문하는가?
DAU / WAU (%) #& DAU / MAU (%) |  


<ul>
<li>DAU 대비 WAU 가 크다면? : 계속 새로운 사람들이 들어온다!</li>
<li>DAU 와 WAU 가 비슷하다면? : 기존 사람들이 계속 들어온다!</li>
</ul>
<!-- notionvc: 2c842a6a-bd0a-45b6-9752-f252b1be9f3f -->


<h3>추천(referral): 고객이 자발적으로 우리 서비스를 추천하는가?</h3>

주요 확인 지표 | 의미
-- | --
공유하기 수, 리뷰 수, 친구 초대 등 | SNS 등 공유된 횟수 / 리뷰 수 / 친구 초대 발송건수 등
바이럴 계수 | 기존 고객이 만들어내는 신규 고객의 수
(고객 수 * 고객 1명당 평균 추천 수 * 추천 받은 고객의 가입전환율)/ 고객 수 |  


<!-- notionvc: dc2d00fe-d80f-421b-8191-b5f1d43e68ff -->

<h3>수익(revenue): 고객들로부터 수익이 창출되는가?</h3>

주요 확인 지표 | 의미
-- | --
GMV |  
총 거래액 (모든 구매된 거래건의 총액) |  
구매전환율 | 실제 구매한 고객은 얼마나 되는가?
구매횟수 / 상세조회 수(유입 수) |  
LTV | 고객 생애 가치
한 명의 고객으로부터 얻을 것으로 기대되는 수익 |  
ARPU /ARPPU | ARPU= 고객당 평균 매출
ARPPU = 구매고객(paid user) 당 평균 매출 |  

<h1>쇼핑몰 헬스체크 대시보드 제작 개요</h1>

1. 우선 우리 쇼핑몰에 몇 명이 들어오는지 확인해야 해요 | 활성 유저 숫자 확인
-- | --
2. 우리에게 중요한 행동은 몇 명이나 |  
하는지도 알고 싶어요! | 중요한 행동이 뭘까?
모수와 비율을 전부 제공하자 |  
3. 그리고 그래서 발생하는 거래액이 |  
얼마인지도 보고 싶어요! | 전체 규모
(가능하다면) 상세 정보 |  


<ul>
<li>요청자와 충분한 검토를 거침(집계 방식, 기준)</li>
<li>요청자에 따라 용어 숙지가 동반되기도 함</li>
</ul>
<hr>
<p><em>Studied from 제로베이스 데이터 스쿨</em></p>
<!-- notionvc: 7dacdf6b-85c6-4b49-a2e9-3a2801b0ad2f -->