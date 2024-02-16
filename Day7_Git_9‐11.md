15/Feb/2024

---

# Merge and Conflict

## Git Merge

`**git merge <branch_name>**`

- 현재 위치한 버전에 다른 버전을 병합하는 작업
- Branch 를 병합하거나
- Push Pull 할때도 일어난다

## Conflict

- 두 Branch 에서 같은 버전의 같은 부분을 수정하는 경우, Auto Merge가 불가능한 상황에서 발생
- 개발자가 직접 해결해야 한다.

### Conflict가 발생한 파일

- Conflict Message와 Git Status로 파악할 수 있다.
- Merge과정에서 충돌 발생시 가운데 =======를 기준으로 충돌 부분을 보여주는데 이를 기준으로 코드 수정

### Conflict 해결

1. **파일 수정** : `print(”<수정하고자 하는 내용>”)`
2. **Git Add** : `git add <conflict_file_name>`
3. **Git Commit** : `git commit -m <merge_message>`
- Git Commit까지 완료되면 Conflict 상태가 해지되어 Merge할 수 있다.
- 참고. Git Commit이 실패하는 경우 ‘`git commit -i`’로 강제 commit 할 수 있다
- Merge 도 완료된다.

### Push Pull 중에 Conflict가 발생하면,

**Push 동작 중 Conflict 상황이 발생하면,**

- Push가 실패함
- Pull을 해서 Conflict 에러를 확인할 수 있음

**Pull 동작 중 Conflict 상황이 발생하면,**

- Fetch 만 되고 Merge 가 실패한 Conflict 상태가 됨
- Conflict를 해결하면 Merge Commit 이 완료 됨

### 🥰그래서, 바로 Push 하지말고 항상 Pull 먼저 하는 습관이 좋다!!🥰

### `Git Fetch`: 서버(Remote)의 정보를 로컬로 다운 받지만 내 정보에는 변화가 없다.

### `Git Branch`: 로 내 브랜치 위치를 수시로 확인!

### Vi 모드에서 파일 수정하기

- `vi <filename>`
- `i`  or `a` (입력모드)
- `d+방향키` (해당글자가 지워짐)
- `dd` (줄 삭제)
- `esc` (모드 빠져나가기)
- `:wq` (쓰고 나가라)

# Git Tag

## Git Tag란

- 특정 버전에 Tag를 달아놓을 필요가 있을 때 사용 (예 - Version Relgiease)
- Tag 이름으로 Checkout 할 수 있다

## Tag 생성하기 - 현재버전

`git tag <tag_name>`

## Tag 생성하기 - 특정버전

`git tag <tag_name> <commit_id>`

## Tag 배포하기 - Remote

`git push origin <tag_name>`

## Tag 상세보기

`git show <tag_name>`

## Tag 삭제하기 - Local

`git tag -—delete <tag_name>`

`git tag -—delete <tag_name1> <tag_name2> <tag_name3>` (한꺼번에 여러개 태그 지울 때)

## Tag 삭제하기 - Remote

`git push origin —-delete <tag_name>`

## Git에 Remote가 있는지 없는지 확인 및 수정

`git remote -v` (fetch 와 puch 두개 확인 가능)

`**git remote add origin <remote_repo_url>` (리모트 추가)**

# [README.md](http://readme.md/)

## README란

- 프로젝트에 대한 설명, 사용방법, 라이센스, 설치법 과 같은 부분에 대해 기술하는 파일
- 나, 직장동료, 프로그램 사용자를 위해 존재

## 여러분은?

- 포트폴리오 관리!!

## 

---

*Studied from 제로베이스 데이터 분석 스쿨*