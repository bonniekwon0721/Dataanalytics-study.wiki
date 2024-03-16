16/Mar/2024

---

# TABLE CREATE 1

1. 기존 존재하는 원천 테이블로부터 새로운 2개의 Mini Table 생성
    - 먼저 STRING Type을 담고 있는 컬럼을 모은 테이블부터~
2. 그 다음에 그 테이블에 Data INSERT~!

<h1>Data Type에 대한 이해 - Numeric</h1>
<p>SQL 사이트 참조: <a href="https://dev.mysql.com/doc/refman/8.3/en/data-types.html">https://dev.mysql.com/doc/refman/8.3/en/data-types.html</a></p>
<p><em><strong>Numeric Data - INT</strong></em></p>

Type | Storage(Bytes) | Minimum Value Signed | Maximum Value Signed
-- | -- | -- | --
TINYINT | 1 | -128 | 127
SMALLINT | 2 | -32768 | 32767
MEDIUMINT | 3 | -8388608 | 8388607
INT | 4 | -2147483648 | 2147483647
BIGINT | 8 | -2^63 | 2^63-1


<p><em><strong>Numeric Data - Float</strong></em></p>

Type | Storage(Bytes) | 연산속도 | 소수점 타입
-- | -- | -- | --
FLOAT | 4 | 하 | 부동소수점
DOUBLE | 8 | 중 | 부동소수점
DECIMAL | 16 | 상 | 고정소수점

<h1>Data Type에 대한 이해 - String</h1>

Value | CHAR(4) | Storage Required | VARCHAR(4) | Storage Required
-- | -- | -- | -- | --
‘’ | ‘   ‘ | 4 bytes | ‘’ | 1 byte
‘ab’ | ‘ab ‘ | 4 bytes | ‘ab’ | 3 bytes
‘abcd’ | ‘abcd’ | 4 bytes | ‘abcd’ | 5 bytes
‘abcdefgh’ | ‘abcd’ | 4 bytes | ‘abcd’ | 5 bytes


<ul>
<li>CHAR(4): (4) 라고 하면 무조건 공란이라고 하더라도 4칸을 먹음.</li>
<li>VARCHAR(4): CHAR 보다 변동성이 있는 느낌. 이친구는 4칸을 다 차지 않하고 공란이 있으면 그 만큼은 저장소를 쓰지 않음.</li>
</ul>
<p><em><strong>SQL DB - 대소문자에 대한 고민</strong></em></p>
<ul>
<li>Windows - 구분 X</li>
<li>Linux - 구분 O</li>
</ul>
<p><em><strong>My SQL 설정값 확인</strong></em></p>
<pre><code class="language-sql">SHOQ variables LIKE 'lower'
</code></pre>
<ul>
<li>
<p>결과값</p>
<p>lower_case_file_system : ON</p>
<p>lower_case_table_names : 1</p>
<ul>
<li>0: 구분 O (대문자 ≠ 소문자)</li>
<li>1: 구분 X (대문자 = 소문자)</li>
</ul>
</li>
</ul>


# TABLE CREATE 2

1. 원천 테이블이 있는 경우에 가능한 또 다루는 방법!
    - CREATE TABLE 을 하며 곧바로 SELECT QUERY 문을 넣어서 입력.

# TABLE CREATE 실습

### 원본테이블에서 자료 가져올 Mini Table 만들기 (실습에선 Objet Table 과 Numeric Table 두가지를 만들 것이다.)

```sql
/*TABLE CREATE
 *  1. CREATE TABLE; -> INSERT INTO;
 *  2. SOURCE TABLE -> CREATE (SELECT FROM );
 */

-- 1. Object (TEXT) Table

CREATE TABLE hr.hr_cate
(
	  EmplyeeNumber int(11)
	, Attrition VARBINARY(50)
	, BusinessTravel VARBINARY (50)
	, Department VARBINARY (50)
	, EducationField VARBINARY (50)
	, Gender VARBINARY (50)
	, JobRole VARBINARY (50)
	, MaritalStatus VARBINARY (50)
	, OverTime VARBINARY (50)
);

-- 1_2. 데이터 넣기

INSERT INTO HR.hr_cate 
(
SELECT EmployeeNumber
	, Attrition 
	, BusinessTravel 
	, Department
	, EducationField
	, Gender
	, JobRole
	, MaritalStatus
	, OverTime
FROM HR.HR_Employee_Attrition hea 
)
;

-- 2. Numeric Table
-- 한번에 데이터셋 만들고 CREATE TABLE 까지 할 것임.
-- 테이블에서 좌상단 우측 클릭 > Advanced Copy > 컬럼명 복사 
-- > 옵션은 전부 , 로 구분으로 셋팅 하게 되면 컬럼명이 전부 복사됨.

CREATE TABLE HR.hr_number
(
SELECT 
EmployeeNumber
,Age,DailyRate,DistanceFromHome
,Education,EmployeeCount
,EnvironmentSatisfaction,HourlyRate,JobInvolvement
,JobLevel,JobSatisfaction,MonthlyIncome
,MonthlyRate,NumCompaniesWorked,PercentSalaryHike
,PerformanceRating,RelationshipSatisfaction,StandardHours,StockOptionLevel
,TotalWorkingYears,TrainingTimesLastYear,WorkLifeBalance,YearsAtCompany
,YearsInCurrentRole,YearsSinceLastPromotion,YearsWithCurrManager
FROM HR.HR_Employee_Attrition hea 
)
;

-- 3. Objet Table 과 Numeric Table 은 Key 값 EmployeeNumber 가 공통으로 있다.

```

### 테이블 조인하기

- 두 테이블에 같은 Key Column 이 있으면 Join 가능! (실습에서 Key 값은 EmployeeNumber)
    - 엔티티 관계도에 Join 하고싶은 테이블을 긁어오면 Join 가능하다.
   
# Table Join 1

### 간단한 설명

Join: 두개의 테이블 합체!

### Join 종류

1. INNER JOIN
2. FULL OUTER JOIN
3. LEFT JOIN
4. RIGHT JOIN

### 1. INNER JOIN

```sql
SELECT Columns
FROM TableL L    -- L 이라고 Alias 지정
INNER JOIN TableR R     -- R 이라고 Alias 지정
ON L.key = R.key
```

### 2. FULL OUTER JOIN

```sql
SELECT Columns
FROM TableL L    -- L 이라고 Alias 지정
FULL OUTER JOIN TableR R     -- R 이라고 Alias 지정
ON L.key = R.key
```

### 3. LEFT JOIN

```sql
SELECT Columns
FROM TableL L    -- L 이라고 Alias 지정
LEFT JOIN TableR R     -- R 이라고 Alias 지정
ON L.key = R.key
```

### 4. RIGHT JOIN

```sql
SELECT Columns
FROM TableL L    -- L 이라고 Alias 지정
LEFT JOIN TableR R     -- R 이라고 Alias 지정
ON L.key = R.key
```

### 5. CROSS JOIN / CARTESIAN JOIN

```sql
SELECT Columns
FROM TableR R   
CROSS JOIN TableL L.   -- JOIN KEY 필요 없다.
```

- 상세 설명
    
    우리가 가지고 있는 모든 경우의 수에 조인을 할 것이라 Key 가 필요 없다.
    
    결과값은 무조건 모든 열의 경우의 수를 곱할거라서 “열R갯수 * 열L갯수” 가 됨.


# Table Join 2

***사실 우리가 만든 ‘hr_number’ 와 ‘hr_cate’ 두 테이블의 조인은 너무나 쉽다. 다 같은 행의 갯수를 가지고 있기 때문 :** INNER JOIN / LEFT JOIN / RIGHT JOIN 모두 다 같은 결과값을 가져올것이다.*

```sql
SELECT *
FROM hr_cate C
JOIN hr_number N
ON C.EmployeeNumber = N.EmployeeNumber -- Column 명이 완벽히 일치해야 한다!
```

### USING

*두 테이블의 Key Column 명이 같을 경우는 USING을 사용할 수 있다.*

```sql
SELECT *
FROM hr_cate C
JOIN hr_number N
USING (EmployeeNumber)
```

: 현업에서는 어떤 테이블과 어떤테이블을 어떻게 조인했는지 명확히 하면 좋음으로 USING을 많이 활용하지는 않는다.

# Table Join 실습

```sql
-- hr_cate & hr_number
-- Join Key : EmployeeNumber

SELECT *
FROM HR.hr_cate hc  -- hc 가 alias
INNER JOIN HR.hr_number hn   -- hn 이 alias
ON hc.EmplyeeNumber = hn.EmployeeNumber 
;

SELECT hc.EmplyeeNumber
	 , hc.Attrition
 	 , hc.Gender
	 , hn.JobSatisfaction 
FROM HR.hr_cate hc  -- hc 가 alias
INNER JOIN HR.hr_number hn   -- hn 이 alias
ON hc.EmplyeeNumber = hn.EmployeeNumber 
;

-- USING JOIN KEY
-- JOIN KEY Column 이름이 완벽하게 동일!!
SELECT *
FROM HR.hr_cate hc 
LEFT JOIN HR.hr_number hn 
USING (EmployeeNumber)
;

```

# LIMIT & HAVING

### LIMIT

*인원이 가장 많은 Department, EducationField 조합 top5는?*

```sql
SELECT Department, EducationField, count(*) AS hc
FROM HR.hr_cate hc
LEFT JOIN HR.hr_number hn
ON hc.EmployeeNumber = hn.EmployeeNumber
GROUP By 1,2
ORDER BY 3 DESC
LIMIT 5    -- 위에서 5번째 까지만 보여 줌
```

### HAVING

*동일한 Department에 EducationField을 가진 사람들끼리 그룹군을 나눈다고 합니다. 한 그룹군에 30명 이하인 그룹군만 보여주세요

```sql
SELECT Department, EducationField, count(*) AS hc
FROM HR.hr_cate hc
LEFT JOIN HR.hr_number hn
ON hc.EmployeeNumber = hn.EmployeeNumber
GROUP By 1,2
HAVING hc <= 30    -- 조건에 집계함수를  쓸때는 HAVING
ORDER BY 3 DESC    -- ORDER BY 는 HAVING 이후에 나와야 한다.
```

# LIMIT & HAVING 실습

```sql
-- DATASET

SELECT Department, EducationField
	, count(DISTINCT EmplyeeNumber) AS hc -- 고유한 사번을 카운트합니다.
FROM HR.hr_cate hc 
LEFT JOIN HR.hr_number hn 
ON hc.EmplyeeNumber = hn.EmployeeNumber 
WHERE Attrition = 'No'
GROUP BY 1,2
;

-- LIMIT : 결과값에 대하여 상위 N번째 ROW 까지 보여주도록 필터

SELECT Department, EducationField
	, count(DISTINCT EmplyeeNumber) AS hc -- 고유한 사번을 카운트합니다.
FROM HR.hr_cate hc 
LEFT JOIN HR.hr_number hn 
ON hc.EmplyeeNumber = hn.EmployeeNumber 
WHERE 1=1 
AND Attrition = 'No'
GROUP BY 1,2
ORDER BY 3 DESC
LIMIT 10
;

-- HAVING

SELECT Department, EducationField
	, count(DISTINCT EmplyeeNumber) AS hc -- 고유한 사번을 카운트합니다.
FROM HR.hr_cate hc 
LEFT JOIN HR.hr_number hn 
ON hc.EmplyeeNumber = hn.EmployeeNumber 
WHERE 1=1
AND Attrition = 'No'
GROUP BY 1,2
HAVING hc >= 300  -- 집계된 열 에다가 조건을달아줄 수 있다.
ORDER BY 3 DESC 
;

```

# Window Function 1 - 집계함수

### Window Function(윈도우 함수)란?

- 집계된 결과값을 기존 데이터에 추가하여 보여줌
- 합계, 평균, 순위 매기기, 순서 조작 등…
- 결과를 Show 해주되, 결과 건수가 줄어들지 않음!!

### Window Function과 Group By는 공통점이 있다.

- Sum, Avg, Min, Max, Count 집계함수를 활용하여 특정 컬럼을 기준으로 집계된 결과를 산출!

### 하지만 Window Function과 Group By 는 엄연히 다른 함수.

***WINDOW FUNCTION***

: 결과를 Show 해주되, 결과 건수가 줄어들지 않는다. 기존 데이터에 집계된 값을 추가하여 보여줌!

***GROUP BY***

: 집계된 결과만 보여주기 때문에 최종 결과 건수가 줄어든다.

# Window Function 2 - 집계함수 실습

```sql
/* WINDOW FUNCTION : 기존 데이터에 집계된 값을 추가하여 SHOW! 결과 건수에 변동이 없음

SELECT WINDOW_FUNCTION(     )
	   OVER (PARTION BY <Column>   -- 집계 기준 Column 
	            ORDER BY <Column>)  -- 정렬 기준 Column 
*/

-- Job Level, PerformanceRating 별 HC 
-- GROUP BY : 집계된 결과값으로 요약해서 보여주는 쿼리 (1,233 ROW -> 10 ROW)

SELECT hn.JobLevel
	 , hn.PerformanceRating 
	 , COUNT(DISTINCT hn.EmployeeNumber) AS HC
FROM HR.hr_number hn 
LEFT JOIN HR.hr_cate hc 
ON hn.EmployeeNumber = hc.EmplyeeNumber 
WHERE Attrition = 'No'
GROUP BY 1,2
ORDER BY 1,2
;

-- (1) JobLevel 별 인원수 합계

SELECT hn.JobLevel
	 , COUNT(DISTINCT hn.EmployeeNumber) AS HC
FROM HR.hr_number hn 
LEFT JOIN HR.hr_cate hc 
ON hn.EmployeeNumber = hc.EmplyeeNumber 
WHERE Attrition = 'No'
GROUP BY 1
ORDER BY 1
;

-- (2) PerformanceRating별 인원수의 합계도 각각 궁금해진다면?

SELECT hn.PerformanceRating
	 , COUNT(DISTINCT hn.EmployeeNumber) AS HC
FROM HR.hr_number hn 
LEFT JOIN HR.hr_cate hc 
ON hn.EmployeeNumber = hc.EmplyeeNumber 
WHERE Attrition = 'No'
GROUP BY 1
ORDER BY 1
;

-- WINDOW FUNCTION

SELECT hn.JobLevel, hn.PerformanceRating 
	 , COUNT(DISTINCT hn.EmployeeNumber) AS HC
	 , SUM(COUNT(DISTINCT hn.EmployeeNumber)) OVER (PARTITION BY hn.JobLevel) AS hc_job_level
	 , SUM(COUNT(DISTINCT hn.EmployeeNumber)) OVER (PARTITION BY hn.PerformanceRating) AS hc_perform_level
FROM HR.hr_number hn 
LEFT JOIN HR.hr_cate hc 
ON hn.EmployeeNumber = hc.EmplyeeNumber 
WHERE Attrition = 'No'
GROUP BY 1,2
ORDER BY 1,2
;

```

# Window Function 3 - LEAD & LAG (1)

### LEAD ↗️

: 안내하다, 이끌다 >> **다음에 있는 걸 당겨 옴**

### LAG ↘️

: 뒤 떨어지다 >> **뒤에 있는 걸 데려 옴**

```sql
SELECT LEAD or LAG (<Column>)
		   OVER ( ORDER BY <Column>)
FROM Table
```

### LEAD & LAG ( <Column>, N )

N 에다가 ***‘다음에 있는 걸 몇칸을 댕겨올지’***, ***‘뒤에있는 걸 몇칸을 데려올지**’* 그 정도를 정할 수 있다.

# Window Function 4 - LEAD & LAG (2)

### 그룹핑을 해야하는 경우의 LEAD와 LAG

: Partition By 와 Order by 모두 나와야 한다.

```sql
SELECT LEAD or LAG (<Column>)   -- 순서 조작 대상 Column
			 OVER ( PARTION BY <Column>  -- 그룹핑 대상 Column
							ORDER BY <Column>)   -- 순서 정렬 기준 Column
FROM Table
```


# Window Function 5 - LEAD & LAG 실습 (1)

```sql
/* LEAD & LAG
	LEAD : 앞에 있는 데이터를 당겨
	LAG : 뒤에 있는 데이터를 끌고옴 

SELECT LEAD or LAG (<Column>)   -- 순서 조작 대상 Column
	   OVER ( ORDER BY <Column>)  -- 순서 정렬 기준 Column
FROM Table
*/

-- LEAD & LAG
SELECT hn.JobLevel
	 , count(DISTINCT hn.EmployeeNumber) AS HC
	 , lead(count(DISTINCT hn.EmployeeNumber)) OVER (ORDER BY hn.JobLevel) AS Lead_HC
	 , lag(count(DISTINCT hn.EmployeeNumber)) OVER (ORDER BY hn.JobLevel) AS Lag_HC
FROM HR.hr_cate hc 
LEFT JOIN HR.hr_number hn 
ON hc.EmplyeeNumber = hn.EmployeeNumber 
GROUP BY 1
ORDER BY 1
;

-- LEAD & LAG : N개 ROW 조작
SELECT hn.JobLevel
	 , count(DISTINCT hn.EmployeeNumber) AS HC
	 , lead(count(DISTINCT hn.EmployeeNumber), 2) OVER (ORDER BY hn.JobLevel) AS Lead_HC
	 , lag(count(DISTINCT hn.EmployeeNumber), 2) OVER (ORDER BY hn.JobLevel) AS Lag_HC
FROM HR.hr_cate hc 
LEFT JOIN HR.hr_number hn 
ON hc.EmplyeeNumber = hn.EmployeeNumber 
GROUP BY 1
ORDER BY 1
;

```

# Window Function 6 - LEAD & LAG 실습 (2)

```sql
/*

SELECT LEAD or LAG (<Column>)   -- 순서 조작 대상 Column
			 OVER ( PARTION BY <Column>  -- 그룹핑 대상 Column
					ORDER BY <Column>)   -- 순서 정렬 기준 Column
FROM Table

 */

SELECT Department , JobLevel
	 , count(DISTINCT hn.EmployeeNumber) AS hc
	 , lead(count(DISTINCT hn.EmployeeNumber)) OVER (PARTITION BY Department ORDER BY JobLevel) AS LEAD_HC
	 , lag(count(DISTINCT hn.EmployeeNumber)) OVER (PARTITION BY Department ORDER BY JobLevel) AS LEAD_HC
FROM hr.hr_cate hc 
LEFT JOIN hr.hr_number hn ON hc.EmplyeeNumber = hn.EmployeeNumber
GROUP BY 1,2
ORDER BY 1,2
;

```


---

*Studied from 제로베이스 데이터스쿨*


