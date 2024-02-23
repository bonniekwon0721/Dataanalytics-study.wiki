02/Feb/2024

***


**Database란?**
> * 여러 사람이 공유하여 사용할 목적으로 체계화해 통합, 관리하는 데이터의 집합체

**DBMS란?**
> * 사용자와 데이터베이스 사이에서 사용자의 요구에 따라 정보를 생성해주고 데이터베이스를 관리해주는 소프트웨어

**관계형데이터베이스란?**
> * 서로간에 관계가 있는 데이터 테이블들을 모아둔 데이터 저장공간

**SQL이란?**
> * 데이터베이스에서 데이터를 정의,조작,제어하기 위해 사용하는 언어

**; 뜻**
> * 이 명령을 즉시 실행해줘

### 데이터베이스 생성
> create

### 유저 생성
> * `create user ‘000’@’%’ identified by ‘PW’;`
> * `create user ‘000’@’localhost’ identified by ‘PW’;`
> * `select host, user from user;`
> * `drop user ‘000’@’%’`
> * `drop user’000’@’localhost’`
> > host - 위치라고 생각하면 됨.
> > 새로고침 `flush privilges;`

### 사용자에게 데이터베이스 권한 부여 혹은 제거
> * `grant all on dbname.* to ‘user’@’%’;`
> * `revoke all on dbname.* from 'user'@'%';`
> * 권한 확인: show grants for 'user'@'%';

### 테이블 생성 - 항상 데이터베이스부터 만들고 들어간 후 시작
> `create database zerobase default character set utf8mb4;`

### 테이블변경
> * 이름변경 `alter table 000 rename xxxx;`
> * 열추가 `alter table xxx add column uuu 문자타입;`
> * 문자타입 변경 `alter table xxx modify coulmn uuu 문자타입;`
> * 열이름변경 `alter table xxx change column uuu yyyy 문자타입;`
> * 열삭제 `alter table xxx drop column yyyy 문자타입;`
> * 내용삽입 `insert into 000 values(1, ‘권다영’, 33, ‘F’);`
> * 내용변경+특정조건 `update 000 set age=23 where name=’권다영’);`
> * 삭제+특정조건 `delete from 000 where name=’권다영’;`
> * 테이블 남기고 안에 내용 삭제 `delete from tablename;`


***

_Studied from 제로베이스 데이터 분석 스쿨_