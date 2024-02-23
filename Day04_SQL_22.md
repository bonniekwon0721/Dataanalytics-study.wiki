06/Feb/2024 

(원래 오늘은 SQL CSV 예제 2 (SQL 21) 부터 들어야 하나, 사이트에 예제가 등록되어 있지 않아 먼저 ~~22강 원래 22강 부터 들으려고 했는데 이 역시 CSV 가 필요했다 ㅠㅠ 25강 부터 듣기로 한다.) 예제파일이 없으니 전부 강의듣기가 불가능하여 오늘은 이만… 종료~~

---

# Primary Key (기본 키)

- 테이블의 각 레코드를 식별
- 중복되지 않은 고유값을 포함
- NULL 값을 포함할 수 없음
- 테이블 당 하나의 기본키를 가짐

문법 `CREATE TABLE tablename  ( column1 datatype NOT NULL, column2 datatype NOT NULL, ... **CONSTRAINT** constraint_name **PRIMARY KEY** (column1, column2, …) );`

# Primary Key 삭제 

`ALTER TABLE tablename DROP PRIMARY KEY;`

# Primary Key 추가

`ALTER TABLE tablename ADD PRIMARY KEY (column1, column2, …);`

# Foreign Key (외래키)

한 테이블을 다른 테이블과 연결해주는 역할이며, 참조되는 테이블의 항목은 그 테이블의 기본키 (혹은 단일 값)

`CREATE TABLE tablename
(
column1 datatype NOT NULL,` 

`column2 datatype NOT NULL,` 

`column3 datatype,` 

`column4 datatype,`

…
`CONSTRAINT constraint_name
PRIMARY KEY (column1, column2, ...),
CONSTRAINT constraint_name
FOREIGN KEY (column3, column4, ...) REFERENCES REF_tablename (REF_column)
);`

CREATE TABLE 에서 FOREIGN KEY를 지정하는 경우, CONSTRAINT 를 생략할 수 있다.

`CREATE TABLE tablename
(
column1 datatype NOT NULL,` 

`column2 datatype NOT NULL,` 

`column3 datatype,` 

`column4 datatype,
CONSTRAINT constraint_name
PRIMARY KEY (column1, column2, ...),
FOREIGN KEY (column3, column4, ...) REFERENCES REF_tablename (REF_column)
);`

# FOREIGN KEY 삭제 문법

`ALTER TABLE tablename`

`DROP FOREIGN KEY FK_constraint;`

# FOREIGN KEY 확인 법

`Show create table orders;`

# 자동 생성된 CONSTRAINT를 확인하는 방법

`SHOW CREATE TABLE tablename;`

# TABLE 이 생성된 이후에도 Alter Table을 통해 Foreign Key 를 지정할 수 있다.

`ALTER TABLE tablename`

`ADD FOREIGN KEY (column) REFERENCE REF_tablename (REF_column);`



***
_Studied from 제로베이스 데이터 분석 스쿨_