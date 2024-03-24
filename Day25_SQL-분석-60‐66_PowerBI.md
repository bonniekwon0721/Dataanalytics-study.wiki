24/MAR/2024

---

# 영역형 차트

### 먼저 Release Year를 이용하여 Aging Year라는 열을 만든다 (현재가 2019 년이라 가정)

```sql
Aging_Year = 2019 - Inventory[ReleaseYear]
```

### 누적형 영역 차트보다는 영역형 차트가 이곳에는 더 어울린다.

<h1>Dax 3 - SWITCH와 SELECTEDVALUE</h1>
<h3>필터를 대시보드에 적용하여 SKU Count를 보고싶을땐 그래프가 SKU Count를 하고 Inventory Cost를 보고싶을 땐 Inventory Cost를 보여주는 Interactive한 대시보드를 만들고 싶다.</h3>
<p>: <strong>SWITH 함수</strong>가 필요해요. (SQL의 CASE WHEN 함수와 비슷하다)</p>
<p><a href="https://learn.microsoft.com/en-us/dax/switch-function-dax">SWITCH function (DAX) - DAX | Microsoft Learn</a></p>
<pre><code class="language-sql">SWITCH(&lt;expression&gt;, &lt;value&gt;, &lt;result&gt;[, &lt;value&gt;, &lt;result&gt;]…[, &lt;else&gt;])
</code></pre>

용어 | 정의
-- | --
식 | 식을 여러 번 계산할 단일 스칼라 값을 반환하는 DAX 식입니다(각 행/컨텍스트에 대해).
value | 식의 결과와 일치시킬 상수 값입니다.
result | 식의 결과가 해당 값과 일치하는지 평가할 스칼라 식입니다.
else | 식의 결과가 값 인수와 일치하지 않는 경우 계산할 스칼라 식입니다.


<p>: <strong>SELECTED VALUE</strong> 함수도 필요해요</p>
<p><a href="https://learn.microsoft.com/ko-kr/dax/best-practices/dax-selectedvalue">SELECTEDVALUE 함수 - DAX | Microsoft Learn</a></p>
<pre><code class="language-sql">Australian Sales Tax =
IF(
    HASONEVALUE(Customer[Country-Region]),
    IF(
        VALUES(Customer[Country-Region]) = &quot;Australia&quot;,
        [Sales] * 0.10
    )
)
</code></pre>
<!-- notionvc: 23206be9-7d8d-4260-9895-a2007b7256e3 --># Dax 3 - SWITCH와 SELECTEDVALUE

### 필터를 대시보드에 적용하여 SKU Count를 보고싶을땐 그래프가 SKU Count를 하고 Inventory Cost를 보고싶을 땐 Inventory Cost를 보여주는 Interactive한 대시보드를 만들고 싶다.

: **SWITH 함수**가 필요해요. (SQL의 CASE WHEN 함수와 비슷하다)

[[SWITCH function (DAX) - DAX | Microsoft Learn](https://learn.microsoft.com/en-us/dax/switch-function-dax)](https://learn.microsoft.com/en-us/dax/switch-function-dax)

```sql
SWITCH(<expression>, <value>, <result>[, <value>, <result>]…[, <else>])
```

| 용어 | 정의 |
| --- | --- |
| 식 | 식을 여러 번 계산할 단일 스칼라 값을 반환하는 DAX 식입니다(각 행/컨텍스트에 대해). |
| value | 식의 결과와 일치시킬 상수 값입니다. |
| result | 식의 결과가 해당 값과 일치하는지 평가할 스칼라 식입니다. |
| else | 식의 결과가 값 인수와 일치하지 않는 경우 계산할 스칼라 식입니다. |

: **SELECTED VALUE** 함수도 필요해요

[[SELECTEDVALUE 함수 - DAX | Microsoft Learn](https://learn.microsoft.com/ko-kr/dax/best-practices/dax-selectedvalue)](https://learn.microsoft.com/ko-kr/dax/best-practices/dax-selectedvalue)

```sql
Australian Sales Tax =
IF(
    HASONEVALUE(Customer[Country-Region]),
    IF(
        VALUES(Customer[Country-Region]) = "Australia",
        [Sales] * 0.10
    )
)
```

# Dax 3 - SWITCH와 SELECTEDVALUE 실습

### 1. 지표의 제목 역할을 할 수 있는 테이블을 하나 만들겠습니다.

- 도구 홈 > 데이터 입력
    - 테이블 안에 계산식 만들어뒀던 애들 제목을 Index와 함께 입력해준다.
    - 테이블 제목은 ‘D_indicator’

### 2. D_Indicator 테이블에 새 측정값을 추가하겠습니다.

```sql
Switch_Indicator = switch(SELECTEDVALUE(D_Indicator[Indicator])
                        , "SKU Count", [1. SKU_Count]
                        , "Inven Unit", [2. Inven_Unit]
                        , "Unit per SKU", [3. Unit_per_SKU]
                        , "Inven Cost", [4. Inven_Cost]
                        , "Inven Cost per Unit", [5. Inven_Cost_per_Unit]
                        , "Month of Coverage", [6. Month of Coverage]
)
```

### 3. Dashboard로 돌아와서 ‘슬라이서’ 하나 만들고 거기에 ‘Indicator’열을 추가합니다.

### 4. 영역형 그래프의 Y축에 아까만든 ‘Switch_Indicator’를 적용합니다.

### 5. 이제는 슬라이서에서 값을 선택하면 그래프가 Interactive(인터렉티브)하게 움직입니다.

# Dashboard 레이아웃 꾸미기

### 슬라이서를 타일모양으로 변경하겠습니다.

# SKU Grade 테이블 및 관계 생성

### 1. SQL에서 만들어두었던 테이블 SKU_grade 가져올게요.

### 2. 키값이 될 수 있는 열을 두 테이블에(SKU_Grade 와 Inventory) 만들어줄게요 (join_key)

- 열추가 > 사용자 지정 열

```sql
[File_Type_2]&"_"&[SKU_number]

-- 이때 두 열의 데이터 타입은 같아야 한다 (문자형)
```

### 3. 모델보기를 가서 join_key 를 연결해준다.

: 아마 자동으로 연결이 될 것이다.

# SKU Grade Slicer

### 1. 슬라이서에 ‘SKU_Grade를 놓을건데, 순서가 S부터 나와야 하니까 참조열을 추가하겠습니다.

- 데이터 변환 > 열추가 > 조건열 추가
- 데이터타입 > 정수

### 2. 대시보드에 적용.

- ‘SKU_Grade’열 선택 > 열 도구 > 열 기준 정렬 ‘grade_index’선택

# 페이지 이동 단추

### 1. 비어있는 단추를 하나 추가합니다

- 삽입 > 단추 > 비어있음

### 2. 스타일 메뉴에서 글씨 및 효과도 버튼에 넣어줍니다.

### 3. ‘작업’에 가서 페이지 이동 설정을 해줍니다.

# Chapter6

# SCM Deepdive Project 담당자가 된 나!

### 주류 오프라인 유통업체 SCM 프로젝트 데이터 분석 담당자가 된 나!

: 유통/물류 Process Innovation Deepdive Project

### SCM 이란?

**Supply Chain Management - 공급망 관리**

생산자, 공급자, 고객에 이르는 물류의 흐름을 하나의 가치사슬 관점에서 파악하고 공급망의 구성요소들 간에 이루어지는 전체 프로세스 최적화를 달성 하고자 하는 경영 혁신 기법

# 유통 Workflow 이해하기

### 유통 Workflow

- 상품 구매, 발주 (Purchase Order)
- 입고
- 재고 (Inventory)
- 판매 (Sales - 고객 결제, 할인, 마케팅, 배송…)
- 출고 (Outbound)

### Supply chain Stakeholder

- 브랜드사 (Brand)
- 공급업체 (Vendor)
- 운송업체 (Logistics)
- 물류창고 (Fulfullment)

### 목표

- 구매 데이터: Vendor별 실적 모니터링
- 재고 데이터: 기초재고와 기말재고 Gap 모니터링
- 고객 판매 데이터: 날짜, 요일별 판매 트렌드 모니터링

# 데이터 불러오기

### 구매 데이터

1. InvoicePurchases
2. Purchases

### 재고 데이터

1. BegInv : 기초 재고
2. EndInv : 기말 재고

### 고객 판매 데이터

1. Sales

# 데이터셋 살펴보기 1 - 구매 데이터

### *PO*

물류업에서 PO는 '**Purchase Order**'의 약자로, 한국어로는 '**구매 주문서**'를 의미합니다. 구매 주문서는 구매자가 판매자에게 특정 상품이나 서비스를 **일정 가격과 조건으로 구매하겠다는 의사를 공식적으로 표시하는 문서**입니다. 이 문서에는 구매하려는 상품의 명세, 수량, 가격, 배송 일정, 결제 조건 등이 포함되어 있습니다. 물류업에서는 이러한 구매 주문서가 상품의 주문, 입고, 재고 관리, 결제 처리 등 다양한 물류 관련 활동의 기초가 됩니다. 구매 주문서는 구매자와 판매자 간의 거래를 명확하게 하고, 양측의 권리와 의무를 명시함으로써 상호간의 오해를 줄이는 역할을 합니다.

# InvoicePurchase 와 Purchase 테이블의 관계

- ‘InvoicePurchase’ 테이블과 ‘Purchases’테이블간에 조인을 해줍니다.
    - 이때 key는 POnumber
    - 이렇게 join을 하게되면 ‘InvoicePurchses’가 1, ‘Purchases’가 ‘다’ 로 ‘1:다’ 조합으로 조인됩니다.

# 여러 테이블이 있을 때 Slicer 는 어떻게 추가할까?

### 테이블간의 조인이 ‘1:다중’으로 되어있다면 슬라이서 필터 선택시 값을 ‘1’에 해당하는 테이블에서 가져와야 합니다.

: 실습에서는 1에 해당하는 테이블이 ‘InvoicePurchases’.

# 꺾은선형 차트로 시계열 추세 확인하기

### PODate로 시계열 데이터를 만들자

# 다중 카드 - 주요 지표 시각화 (1)

- Vendor Count
- PO Count
- Brand Count
- AVG Qty per PO: PO 한개당 몇 개의 상품을 평균적으로 가져오는 지 = 총 수량 PO count
- AVG Amount per PO: 총 Amount / PO count
- AVG Freight per PO: 총 Freight / PO count

### 0. 빈 테이블 만들기

```sql
Calc = {blank()}
```

### 1. Vendor Count

```sql
V1_Vendor Count = DISTINCTCOUNT(InvoicePurchases[VendorName])
```

### 2. PO Count

```sql
V2_PO Count = DISTINCTCOUNT(InvoicePurchases[PONumber])
```

### 3. Brand Qty

```sql
V3_Brand = DISTINCTCOUNT(Purchases[Brand])
```

### 4. AVG Qty per PO

```sql
V4_AVG Qty per PO = DIVIDE(SUM(InvoicePurchases[Quantity]),[V2_PO Count])
```

### 5. AVG Amount per PO

```sql
V5_AVG Amount per PO = DIVIDE(SUM(InvoicePurchases[Dollars]),[V2_PO Count])
```

### 6. AVG Freight per PO

```sql
V6_AVG Frieght per PO = DIVIDE(SUM(InvoicePurchases[Freight]),[V2_PO Count])
```

# 주요 Vendor사 TOP N Filter

필드

- VendorName
- Amount
- PO Count : POnumber 고유값으로 카운트

필터

- VendorName
- 상위 N
- 위쪽 3
- 값 합계 Dollars개

<h1>Power BI Dax - Datediff (1)</h1>
<p><a href="https://learn.microsoft.com/en-us/dax/datediff-function-dax">DateDiff Function - Microsoft Support</a></p>
<p>Power BI에서 <code>DATEDIFF</code> 함수는 두 날짜 사이의 차이를 계산하는 데 사용됩니다. 이 함수는 시작 날짜와 종료 날짜를 입력으로 받고, 두 날짜 사이의 차이를 일(day), 월(month), 년(year) 등의 단위로 반환합니다. 사용자는 계산하고자 하는 시간 단위를 세 번째 인자로 지정할 수 있습니다. 이 기능은 시간 경과 분석, 연령 계산, 기한까지 남은 시간 계산 등 다양한 분석에서 유용하게 사용됩니다.</p>
<p><code>DATEDIFF</code> 함수의 기본 문법은 다음과 같습니다:</p>
<pre><code class="language-sql">DATEDIFF(start_date, end_date, interval)

</code></pre>
<ul>
<li><code>start_date</code>: 시작 날짜를 지정합니다.</li>
<li><code>end_date</code>: 종료 날짜를 지정합니다.</li>
<li><code>interval</code>: 두 날짜 사이의 차이를 계산할 때 사용할 시간 단위를 지정합니다. 예를 들어, 'day', 'month', 'year' 등이 될 수 있습니다.</li>
</ul>
<p>예를 들어, 두 날짜 사이의 일수 차이를 계산하려면 다음과 같이 작성할 수 있습니다:</p>
<pre><code class="language-sql">DATEDIFF('2023-01-01', '2023-01-31', 'day')

</code></pre>
<p>이 함수는 Power BI의 DAX(Data Analysis Expressions) 언어에 포함되어 있으며, 데이터 모델링, 측정값 계산, 보고서 생성 시 다양한 날짜 관련 계산을 위해 사용됩니다.</p>
<ol>
<li><strong>Syntax</strong>:</li>
</ol>
<pre><code class="language-sql">DATEDIFF(&lt;Date1&gt;, &lt;Date2&gt;, &lt;Interval&gt;)
</code></pre>
<ol>
<li>
<p><strong>Parametors:</strong></p>

Term | Definition
-- | --
Date1 | A scalar datetime value.
Date2 | A scalar datetime value.
Interval | The interval to use when comparing dates. The value can be one of the following:- SECOND- MINUTE- HOUR- DAY- WEEK- MONTH- QUARTER- YEAR


</li>
</ol>
<h3>1. PO - RCV(PODate와 ReceivingDate 격차)를 알아보자</h3>
<pre><code class="language-sql">PO_RCV_datediff = DATEDIFF(Purchases[PODate],Purchases[ReceivingDate],DAY)
</code></pre>
<h3>2. RCV - Invoice(ReceivingDate 와 InvoiceDate의 격차)를 알아보자</h3>
<pre><code class="language-sql">RCV_Invoice_datediff = DATEDIFF(Purchases[ReceivingDate],Purchases[InvoiceDate],DAY)
</code></pre>
<h3>3. Invoice - Pay(InvoiceDate와 PayDate의 격차)를 알아보자</h3>
<pre><code class="language-sql">Invoice_Pay_datediff = DATEDIFF(Purchases[InvoiceDate], Purchases[PayDate], DAY)
</code></pre>
<h3>4. PO - Pay(POdate부터 PayDate 까지의 격차)를 알아보자</h3>
<pre><code class="language-sql">PO_Pay_datediff = DATEDIFF(Purchases[PODate], Purchases[PayDate], Day)
</code></pre>
<!-- notionvc: 65b5e4ab-e5fb-4680-bfb6-7b741469e9c4 --># Power BI Dax - Datediff (1)

[[DateDiff Function - Microsoft Support](https://learn.microsoft.com/en-us/dax/datediff-function-dax)](https://learn.microsoft.com/en-us/dax/datediff-function-dax)

Power BI에서 `DATEDIFF` 함수는 두 날짜 사이의 차이를 계산하는 데 사용됩니다. 이 함수는 시작 날짜와 종료 날짜를 입력으로 받고, 두 날짜 사이의 차이를 일(day), 월(month), 년(year) 등의 단위로 반환합니다. 사용자는 계산하고자 하는 시간 단위를 세 번째 인자로 지정할 수 있습니다. 이 기능은 시간 경과 분석, 연령 계산, 기한까지 남은 시간 계산 등 다양한 분석에서 유용하게 사용됩니다.

`DATEDIFF` 함수의 기본 문법은 다음과 같습니다:

```sql
DATEDIFF(start_date, end_date, interval)

```

- `start_date`: 시작 날짜를 지정합니다.
- `end_date`: 종료 날짜를 지정합니다.
- `interval`: 두 날짜 사이의 차이를 계산할 때 사용할 시간 단위를 지정합니다. 예를 들어, 'day', 'month', 'year' 등이 될 수 있습니다.

예를 들어, 두 날짜 사이의 일수 차이를 계산하려면 다음과 같이 작성할 수 있습니다:

```sql
DATEDIFF('2023-01-01', '2023-01-31', 'day')

```

이 함수는 Power BI의 DAX(Data Analysis Expressions) 언어에 포함되어 있으며, 데이터 모델링, 측정값 계산, 보고서 생성 시 다양한 날짜 관련 계산을 위해 사용됩니다.

1. **Syntax**:

```sql
DATEDIFF(<Date1>, <Date2>, <Interval>)
```

1. **Parametors:**
    
    
    | Term | Definition |
    | --- | --- |
    | Date1 | A scalar datetime value. |
    | Date2 | A scalar datetime value. |
    | Interval | The interval to use when comparing dates. The value can be one of the following:- SECOND- MINUTE- HOUR- DAY- WEEK- MONTH- QUARTER- YEAR |

### 1. PO - RCV(PODate와 ReceivingDate 격차)를 알아보자

```sql
PO_RCV_datediff = DATEDIFF(Purchases[PODate],Purchases[ReceivingDate],DAY)
```

### 2. RCV - Invoice(ReceivingDate 와 InvoiceDate의 격차)를 알아보자

```sql
RCV_Invoice_datediff = DATEDIFF(Purchases[ReceivingDate],Purchases[InvoiceDate],DAY)
```

### 3. Invoice - Pay(InvoiceDate와 PayDate의 격차)를 알아보자

```sql
Invoice_Pay_datediff = DATEDIFF(Purchases[InvoiceDate], Purchases[PayDate], DAY)
```

### 4. PO - Pay(POdate부터 PayDate 까지의 격차)를 알아보자

```sql
PO_Pay_datediff = DATEDIFF(Purchases[PODate], Purchases[PayDate], Day)
```

# Inventory 기초, 기말재고 데이터 전처리 - 쿼리 추가

### 1. 먼저 데이터 변환에서 ‘빈쿼리’ 생성

```sql
= BegInv
```

### 2. 쿼리추가 버튼으로 ‘EndInv’테이블과 합치기

### 3. 어느것이 Beg 이고 어느것이 End 인지 알기 쉽게 하기 위하여 날짜열을 참조하여 조건열을 추가할것임.

### 3. 그룹 ‘Inven’을 하나 만들어서 ‘Inventory’ 테이블 및 ‘BegInv’, ‘EndInv’테이블 모두 집어넣기

: 주의 ‘Inventory’ 테이블은 ‘BegInv’와 ‘EndInv’를 합쳐 만든 테이블임으로 BegInv 와 EndInv다음으로 테이블이 순서해야함.

# Inventory 데이터 살펴보기

### 1. Inventory 열에 ‘Amount’열 추가

: Quantity * Price

```sql
Amount = Inventory[Quantity] * Inventory[Price]
```

### 2. 46번 스토어에는 결측치가 있음으로 이에대한 보강이 필요하다.

# 결측치 보강

### 1. 46번 스토어가 Begin Inv에는 City 가 있는데 End Inv에는 City 값이 없다.

: Begin Inv에 적용되어있는 City 이름을 똑같이 적용해줄것임.

### 2. 데이터 변환 > City열 우클릭 > 값 바꾸기

- 현재값 : 공란
- 바꿀값: TYWARDREATH
- 완료

# 주요 지표 계산식 Dax 작업

### Inventory 테이블에 대한 측정값을 만들어 주겠습니다. (Calc 테이블에다가)

1. Inventory 고유갯수

```sql
Inv1_Store count = DISTINCTCOUNT(Inventory[Store])
```

1. Inventory 총 갯수

```sql
Inv2_Inventory Quantity = sum(Inventory[Quantity])
```

1. 총 Amount

```sql
Inv3_Amount = sum(Inventory[Amount])
```

# Appendix. Waterfall Chart

### Waterfall Chart란?

- 비교하고자 하는 Column이 어떠한 요인으로 Gap이 나게 되는지 표현하는 데이터 시각화
- X축에는 Gap의 요인이 되는 항목(시계열, 카테고리 등)
- 순차적인 **양수 또는 음수 Gap의 누적 효과를 이해하는데 효과적**
- Waterfall Chart 또는 Bridge Chart라고 불리움

# Waterfall 차트로 보는 기초, 기말 재고

# 매개변수를 활용한 시각화 업그레이드 1

- 매개변수는 **Switch / SelectedValue 와 비슷한 역할**을 한다.

## 여러개의 데이터를 하나의 매개변수에 묶어서  하나의 그래프에 여러개의 데이터를 클릭해서 볼 수 있도록 할것이야.

### 1. 모델링 > 새 매개변수

- 계산식 열 3가지 추가하기

### 2. 데이터필드에 ‘매개변수 - Inventory’가 생겼다.

: 이때에 테이블에 값을 매개변수로 바꿔주면 아까 좌측에 일일히 Inv1, Inv2, Inv3을 값으로 넣어줬던 테이블과 동일해진다.

### 3. 마찬가지로 폭포형 그래프 Y축에 매개변수를 넣으면 매개변수 선택할때마다 다른 값이 한 그래프에 표현된다.

### 4. 스토어 네임과 City 까지 매개변수로 만들어서 폭포차트의 ‘분석 결과’를 갈아끼우자.

- City 와 Store를 새로운 매개변수로 만들고 WaterFall Chart의  X축으로 설정해보자.

# Invnentory 대시보드 완성

### 1. City 테이블의 소계를 위로 올려주고 Store 부분합은 꺼줍니다.

---

*Studied from 제로베이스 데이터스쿨*

