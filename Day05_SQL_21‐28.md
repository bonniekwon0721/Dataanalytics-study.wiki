14/Feb/2024

***

<h1><strong>Primary Key (기본키)</strong></h1>
<ul>
<li>테이블의 각 레코드를 식별</li>
<li>중복되지 않은 고유값을 포함</li>
<li>NULL 값을 포함할 수 없음</li>
<li>테이블 당 하나의 기본키를 가짐</li>
</ul>
<p><code>…</code></p>
<p><code>CONSTRAINT constraint_name</code></p>
<p><code>PRIMARY KEY (column1, column2, …)</code></p>
<p><code>…</code></p>
<h3><strong>Primary Key 삭제</strong></h3>
<ul>
<li>하나의 혹은 여러개의 컬럼이 기본키로 설정된 경우</li>
</ul>
<p><code>ALTER TABLE person</code></p>
<p><code>DROP PRIMARY KEY;</code></p>
<h3><strong>Primary Key 생성</strong></h3>
<p><code>ALTER TABLE tablename</code></p>
<p><code>ADD PRIMARY KEY (column1, column2, …);</code></p>
<h1><strong>Forein Key (외래키)</strong></h1>
<p>한 테이블을 다른 테이블과 연결해주는 역할이며, 참조되는 테이블의 항목은 그 테이블의 기본키(혹은 단일값)</p>
<p><code>…</code></p>
<p><code>CONSTRAINT constraint_name</code></p>
<p><code>FOREIGN KEY (column3, column4, …) REFERENCE REF_tablename(REF_column)</code></p>
<p><code>…</code></p>
<h3><strong>CREATE TABLE 에서 FOREIGN KEY 를 지정하는 경우, CONSTRAINT 를 생략할 수 있다.</strong></h3>
<h3><strong>자동 생성된 CONSTRAINT 를 확인하는 법</strong></h3>
<p><code>SHOW CREATE TABLE tablename;</code></p>
<h3><strong>FOREIGN KEY 삭제 문법</strong></h3>
<p><code>ALTER TABLE table name</code></p>
<p><code>DROP FOREIGN KEY FK_constraint;</code></p>
<h3><strong>Table이 생성된 이후에도 ALTER TABLE을 통해 FOREIGN KEY를 지정할 수 있다</strong></h3>
<p><code>ALTER TABLE tablename</code></p>
<p><code>ADD FOREIGN KEY (column) REFERENCES REF_table(REF_column);</code></p>
<h1><strong>Aggregate Functions (집계함수)</strong></h1>

Function | Description
-- | --
COUNT | 총 갯수를 계산해주는 함수
SUM | 합계를 계산해주는 함수
AVG | 평균을 계산해주는 함수
MIN | 가장 작은 값을 찾아주는 함수
MAX | 가장 큰 값을 찾아주는 함수
FIRST | 첫번째 결과값을 리턴하는 함수
LAST | 마지막 결과값을 리턴하는 함수


<h3>UCASE</h3>
<p><code>SELECT UCASE(string);</code></p>
<h3>LCASE</h3>
<p><code>SELECT LCASE(string);</code></p>
<h3>MID</h3>
<p><code>SELECT MID(string, start_position, lenth);</code></p>
<ul>
<li>string: 원본 문자열</li>
<li>start: 문자열 반환 시작 위치. (첫글자는 1, 마지막글자는 -1)</li>
<li>length: 반환할 문자열 길이</li>
</ul>
<h3>LENGTH</h3>
<p><code>SELECT LENGTH(string);</code></p>
<h3>ROUND</h3>
<p><code>SELECT ROUND(number, decimals_place);</code></p>
<ul>
<li>number: 반올림할 대상</li>
<li>decimals: 반올림할 소수점 위치 (Option)</li>
</ul>
<h3>NOW</h3>
<p><code>SELECT NOW();</code></p>
<h3>FORMAT</h3>
<p><code>SELECT FORMAT(number, decimal_place);</code></p>
<h1>SQL Subquery</h1>
<p>하나의 SQL문 안에 포함되어 있는 또 다른 SQL 문을 말한다.</p>
<p>메인쿼리가 서브쿼리를 포함하는 종속적인 관계다.</p>
<ul>
<li>서브쿼리는 메인쿼리의 칼럼 사용 가능</li>
<li>메인쿼리는 서브쿼리의 칼럼 사용 불가</li>
</ul>
<h3>Subquery 사용시 주의</h3>
<ul>
<li>Subquery는 괄호로 묶어서 사용</li>
<li>단일 행 혹은 복수 행 비교 연산자와 함께 사용 가능</li>
<li>Subquery 에서는 order by 를 사용 안한다.</li>
</ul>
<h3>Subquery 종류</h3>
<ul>
<li>스카라 서브쿼리(Scalar Subquery) - SELECT 절에 사용</li>
<li>인라인 뷰(Inline View) - FROM절에 사용</li>
<li>중첩 서브쿼리 (Nested Subquery) - WHERE 절에 사용</li>
</ul>
<h3>스카라 서브쿼리 (Scala Subquery) - 값 형태</h3>
<ul>
<li>SELECT 절에 사용하는 서브쿼리. 결과는 하나의 Column이어야 한다.</li>
</ul>
<p><code>SELECT column1, (SELECT column2 FROM table2 WHERE condition)</code></p>
<p><code>FROM table1</code></p>
<p><code>WHERE condition;</code></p>
<h3>인라인 뷰 (Inline View) - 테이블형태</h3>
<ul>
<li>FROM 절에 사용하는 서브쿼리. 메인쿼리에서는 인라인 뷰에서 조회한 Column 만 사용 가능하다.</li>
</ul>
<p><code>SELECT a.column, b.column</code></p>
<p><code>FROM table1 a, (SELECT column1, column2 FROM table2) b</code></p>
<p><code>WHERE condition;</code></p>
<h3>중첩 서브쿼리 (Nested Subquery)</h3>
<ul>
<li>Single Row - 하나의 열을 검색하는 서브쿼리</li>
<li>Multiple Row - 하나 이상의 열을 검색하는 서브쿼리</li>
<li>Multiple Column - 하나 이상의 행을 검색하는 서브쿼리</li>
</ul>
<p><strong>Single Row Subquery</strong></p>
<p>서브쿼리가 비교연산자 (=, &gt;, ≥, &lt;, ≤, &lt;&gt;, ≠)와 사용되는 경우,</p>
<p>서브쿼리의 검색 결과는 한 개의 결과값을 가져야 한다. (두개 이상인 경우 에러)</p>
<p><code>SELECT column_names</code></p>
<p><code>FROM table_name</code></p>
<p><code>WHERE column_name = (SELECT column_name FROM table_name WHERE condition)</code></p>
<p><code>ORCER BY column_name;</code></p>
<p><strong>Multiple Row - IN (행 단위)</strong></p>
<p>서브쿼리 결과 중에 포함 될 때</p>
<p><code>SELECT column_names</code></p>
<p><code>FROM table_name</code></p>
<p><code>WHERE column_name IN (SELECT column_name FROM table_name WHERE condition)</code></p>
<p><code>ORDER BY column_names;</code></p>
<p><strong>Multiple Row - EXISTS (행 단위)</strong></p>
<p>서브쿼리 결과에 값이 있으면 반환</p>
<p><code>SELECT column_names</code></p>
<p><code>FROM table_name</code></p>
<p><code>WHERE EXISTS (SELECT column_name FROM table_name WHERE condition)</code></p>
<p><code>ORDER BY column_names;</code></p>
<p><strong>Multiple Row - ANY (행 단위)</strong></p>
<p>서브쿼리 결과 중에 최소한 하나라도 만족하면 (비교연산자 사용)</p>
<p><code>SELECT column_names</code></p>
<p><code>FROM table_name</code></p>
<p><code>WHERE column_name = ANY (SELECT column_name FROM table_name WHERE condition)</code></p>
<p><code>ORDER BY column_names;</code></p>
<p><strong>Multiple Row - ALL (행 단위)</strong></p>
<p>서브쿼리 결과를 모두 만족하면 (비교연산자 사용)</p>
<p><code>SELECT column_names</code></p>
<p><code>FROM table_name</code></p>
<p><code>WHERE column_name = ALL (SELECT column_name FROM table_name WHERE condition)</code></p>
<p><code>ORDER BY column_names;</code></p>
<p><strong>Multi Column Subquery - 연관서브쿼리 (열 단위)</strong></p>
<p>서브쿼리 내에 메인쿼리 칼럼이 같이 사용되는 경우.</p>
<p><code>SELECT column_names</code></p>
<p><code>FROM tablename a</code></p>
<p><code>WHERE (a.column1, a.column2, …) IN (SELECT b.column1, b.column2, … FROM tablename b WHERE a.column_name = b.column_name)</code></p>
<p><code>ORDER BY column_names;</code></p>
<hr>
<p><em>Studied from 제로베이스 데이터 분석 스쿨</em></p>
<!-- notionvc: f36fd6ed-ceec-47c1-b08d-2472a8c26632 -->