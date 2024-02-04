3/FEB/2024

***

# **테이블 속성**
> Field, Type, Null, Key, Default, Extra

# **Order by 문법**
> * ASC(Ascending): 오름차순으로 정렬
> * DESC(Descending): 내림차순으로 정렬
> * >열마다 다른 기준으로 정렬이 가능

# **Comparison Operators**
> * A=B : A와 B가 같은
> * A>B : A가 B보다 큰 (초과)
> * A<B : A가 B보다 작은 (미만)
> * A≥B : A가 B보다 크거나 같은 (이상)
> * A≤B : A가 B보다 작거나 같은 (이하)
> * A<> : A가 B보다 크거나 작은 (같지 않은)
> * A≠B : A가 B가 같지 않은

# **Logical Operators (논리연산자)**
> * And : 조건을 모두 만족하는 경우 TRUE
> * OR : 하나의 조건이라도 만족하는 경우
> * NOT : 조건을 만족하지 않는 경우 TRUE
> * BETWEEN : 조건값이 범위 사이에 있으면 TRUE
> * IN : 조건값이 목록에 있으면 TRUE
> * LIKE : 조건값이 패턴에 맞으면 TRUE

# **^c : 명령문 종료**

# **홀수값 짝수값 찾는 구문**
> * 홀수값 : (열이름%2)=1
> * 짝수값 : (열이름%2)=0

# **Like** 
> * %: 어떤 단어가 와도 괜찮다.

# **UNION (수직 결합)**
> * 여러 개의 SQL문을 합쳐서 하나의 SQL 문으로 만들어주는 방법 *(주의. 칼럼의 개수는 같아야 함)*
> * UNION: 중복된 값을 제거하여 알려준다.
> >select column1, column2… from test1
> >UNION
> >select column1, column2… from test1
> * UNION ALL: 중복된 값도 모두 보여준다.
> >select column1, column2… from test1
> >UNION ALL
> >select column1, column2… from test1

# **JOIN (수평 결합)**
> * 두 개 이상의 테이블을 결합하는 것
> * INNER JOIN : 테이블의 공통된 부분만 결합
> >select column1, colum2,…
> >from tableA
> >INNER JOIN tableB
> >ON tableA.column = tableB.column
> >where conditions;
> * LEFT JOIN : 공통된 부분 + left 테이블 only 도 결합
> >select column1, colum2,…
> >from tableA
> >LEFT JOIN tableB
> >ON tableA.column = tableB.column
> >where conditions;
> * RIGHT JOIN : 공통된 부분 + right 테이블 only 도 결합
> >select column1, colum2,…
> >from tableA
> >RIGHT JOIN tableB
> >ON tableA.column = tableB.column
> >where conditions;
> * FULL OUTER JOIN : 테이블의 모든 부분이 결합 >> mysqul에서는 지원을 하지 않음으로 LEFT JOIN + UNION + RIGHT JOIN으로 사용할 수 있음.
>select column1, colum2,…
>from tableA
> >LEFT JOIN tableB
> >ON tableA.column = tableB.column
> >UNION
> >select column1, colum2,…
> >from tableA
> >RIGHT JOIN tableB
> >ON tableA.column = tableB.column
> * SELF JOIN : 열 데이터 여러 테이블에서 가져올 수 있음
> >SELECT column1, column2,…
> >FROM tableA, tableB,…
> >WHERE conditions;


***

다음주는 출장 및 설연휴를 이용한 여행이 잡혀있는 통에 이번주 주말을 이용해서 왕창 진도를 나가본다. 피곤하지만 내일도 한번 더 잘 해보자!

***
Studid from 제로베이스 데이터 분석 스쿨