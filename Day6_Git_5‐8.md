15/Feb/2024

---

# Git History

## Git Log 문법

### Git Log - 저장소의 Commit이력을 시간순으로 보여준다.

- `git log`
- `git log -2` : 최근 2개의 로그만 보여줌
- `git log —-skip 5` : 생략할 Commit개수 지정
- `git log -p` : Git Log - Commit 마다 변경내용 출력 (diff)
- `git log —-oneline` : Git Log - 한줄로 출력
- `git log -—author=<user_name or user_email>` : Git Log - 사용자 정보로 검색 (부분만 작성해도 보임)
- `git log -S <검색어>` : Git Log - 파일 변경내용으로 검색
- `git log —-grep <검색어>` : Git Log - Commit Message 로 검색

### Add를 생략하고 Commit을 할 수 있는 2가지 명령어 🍇😍

- `git commit -a -m "<commit_message>"`
- `git commit -m “<commit_message>” <filename.txt>`

# Remote Repository

## Remote 저장소 관련 문법

### Remote 저장소

- 우리는 Git Hub에서 Remote 저장소를 생성한다.
- 앞에서 Git Clone하여 사용해봤다.
- Local Repository에서 Push, Pull (Fetch)하여 동기화할 수 있다.

### Remote 저장소 추가

- `git remote add <remote_repo_name> <remote_repo_url>`
- `git remote add origin <remote_repo_url>`

### Remote 저장소 주소 수정 😊☺️🤩 (만들고자 하는 폴더의 Mother 폴더에서 실행)

- `git remote **set-url** <remote_repo_name> <remote_repo_new_url>`
- `git remote **set-url** origin <remote_repo_new_url>`

### Remote 저장소 이름 수정

- `git remote rename <old_name> <new_name>`

### Remote 저장소 삭제

- `git remove <remote_repo_name>`
- `git remote remove origin`

### Remote 저장소 정보 확인 😊☺️🤩

- `git remote -v`

### Remote 저장소 상세보기

- `git remote show <remote_repo_name>`
- `git remote show origin`

### Pull 😘

- `git pull <remote_repo_name> <branch_name>`
- `**git pull origin main**`
1. Remote Repository 의 작업 내용을 Local Repository에 동기화하기
2. 사실은 Fetch 와 Merge의 과정
- `git fetch origin main` : Pull 하고 나서 fetch - 그렇지만 git log 로 보면 수정사항 없음. 이유는 수정사항을 받아만 좋고 적용은 아직 안했기 때문

### Push

- `git push <remote_repo_name> <branch_name>`
- **`git push origin main`**  😍 로컬에서 작업한 것을 리모트로 배포
1. Local Repository 에서 작업한 내용을 Remote Repository에 배포하고 싶을 때 

### Remote 할때는…

- 비어있는 Remote 저장소(Repository)를 만들기.
- ReadMe 파일과 .gitignore 파일도 만들지 말기

# Checkout and Branch

## Git Checkout

### Git Checkout 이란?

- `git checkout <commit_id>`
- 특정버전으로 이동

### Commit Id (HashCode)

- log를 보면 commit 옆에 긴 코드 - HashCode. 앞의 7자리만 써도 구분 됨.

### Git Checkout 하면 벌어지는 일

- 그 버전의 상태로 Working Directory 가 변경
- HEAD가 Checkout 한 버전을 가리킴

## Git Branch

### 개발을 하다 보면

코드를 여러개로 복사해서 작업하는 경우가 종종 생김

- 원래 코드와 상관없이 독립적으로 개발할 필요
- 개발 후, 원래 코드와 병합할 필요

### Git Branch 란

- 원래 코드를 복사하여 독립적으로 개발할 때 사용
- 특정 버전에서 새로운 Branch 를 만들어서 작업하다가 병합할 수 있다.
- Repository를 생성하면 main branch 가 기본으로 만들어진다.

### Git Branch 목록보기 - Local

- `git branch`

### Git Branch 목록보기 - Remote

- `git branch -r`

### Git Branch 목록보기 - All

- `git branch -a`

### Git Branch 생성 - Local

- `git branch < branch _name >`

### Git Branch 배포 - Remote

- `git push origin <branch_name>`

### Git Branch 삭제 - Local

- `git branch -—delete <branch_name>`

### Git Branch 간 이동

- `git checkout <branch_name>`

### 현재 위치 확인

- `git branch`

## Default Branch 구경

### 1. 일단 Remote Repository를 하나 생성하고

### 2. 주소 + Token 복사

### 3. Local Repository 로 Clone

### 4. Git Status로 상태 확인

### 5. Branch 정보를 확인해보면 (`git branch`)

### 6. Remote Branch 도 같이 해보자 ( `git branch -r` )

### 7. Git Log에서도 보인다.

## Branch 만들고 지우기

- `git checkout -b <branch_name>` : 이렇게 하면 간단히 브랜치 만들고 바로 그 브랜치로 이동할 수도 있다. 😍😍😍
- `git push origin <branch_name>`: 해당 브랜치를 Remote 에다가 배포할 수 있다.**(`git push` 로 “`origin <branch_name>`” 생략 가능)**
- `git branch -a` : 브랜치 전체목록 보기
- `git branch —-delete <branch_name>` : 해당 브랜치를 바로 삭제할 수 있다. >> 내가 브랜치 안에 있으면 해당 브랜치를 삭제할 수 없다. (단, 브랜치에 내용이 있어야 해당 구문 사용 가능 / 로컬에서만 삭제됨)
- `git checkout main` : main 브랜치로 이동 🍎🍊🍋
- `git branch -D <branch_name>` : 만들어놓고 해당 브랜치가 비어있는 최초의 상태일때는 해당 구문으로 지워야 한다. (로컬에서만 삭제됨)
- Remote 로 Push 되어있는 브랜치 삭제 : `git push origin -—delete <branch_name>`
- 로컬에는 없는 브랜치 땡겨오기 : `git pull origin <branch_name>`

---

*Studied from 제로베이스 데이터 분석 스쿨*