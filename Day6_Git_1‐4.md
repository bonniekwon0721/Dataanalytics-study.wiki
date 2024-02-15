15/Feb/2024

---

# Version Control System

### 아주 오래 전…

- Source Folder + 실행파일을 버전별로 카피하여 관리
- 하루종일 개발한 코드가 컴퓨터가 다운 되면서 날아가버림.
- 백업을 수동으로 했음.

### 프로젝트 개발은…

- 하나의 프로젝트를 여러명이 동시에 개발
- 개발 중 문제가 발생하면, 문제의 전후 상황을 파악하여 특정 시점의 버전으로 돌아갈 수 있어야 한다.
- 버전별로 소스가 관리되어야 한다.
- 여러 개발 시스템이 연동되어야 한다.

### 그래서 꾸준히 노력해온 버전관리시스템

- 형상 관리 시스템 (Configuration Management Systems)
- 버전 관리 시스템 (Version Control Systems)
- Source Data + History
- 협업, 작업추적, 복구 등이 가능

### Distributed Version Control Systems

- Commit 하더라도 개인저장소 내에 적용됨
- 원하는 순간에 배포(Push) 가능
- 오프라인에서도 작업 가능
- 자신만의 version history를 가짐

### Git은 형상 관리 시스템 (Configuration Management Systems)이며 Commit 하더라도 개인저장소 내에 적용 됨. (Distributed Version Control Systems)

### Git (Global Information Tracker)

- https://git-scm.com/
- SVN 보다 빠른 속도와 많은 기능을 지원
- 요즘 기업들은 대부분 Git 을 사용 중.

### Git의 데이터 저장 방식

- 파일을 저장하는 순간의 스냅샷을 저장
- 파일의 변경사항이 없는 경우, 파일을 새로 저장하지 않음 (성능을 위해)

### Git구성 요소

- Working Directory : 이곳에만 있으면 Git은 아무것도 모름.
- Staging Area (Index) : 버전을 매기기 전단계의 단계.
- Git Directory (Repository) : 버전을 매기는 것. Commit 을 하는 것.
- Checkout : 이것을 하면 Git Directory에서 Working Directory로 바뀌며 특정 버전으로 바뀐다.

### Git에서 파일의 상태

- Untracked vs Tracked
- Tracked: Staged > Committed (Unmodified) > Modified
- Git에서 파일이 삭제되면 디렉토리 (Untracked)에서도 삭제가 됨. 반대는 불가.

### Git의 작업 순서

- Working Directory 에서 파일을 수정
- Staging Area (Index)에 파일을 Staged하여 Commit할 스냅샷을 만든다.
- Staging Area (Index)에 있는 파일들을 Commit하여 .git Directory (Repository)에 스냅샷을 저장한다.

### Git 기반 서비스

**Github**

- https://github.com/
- Git을 호스팅해주는 웹 서비스, 협업을 위한 기능을 제공.
- 참고 - 소스코드 보안이 중요한 경우 사용을 기피함.

**Gitlab**

- https://gitlab.com/
- 설치형 버전관리 시스템 - 소스코드 보안이 중요한 기업에서 주로 사용
- 클라우드 버전 관리 시스템 - 10명 이하 무료 (Github와 유사)
- Issue tracker, Git Remote Repository, API, Team, Group 기능 제공

### Git 설치

**Homebrew**

- http://brew.sh/
- 사이트에서 Install Command 복사
- 터미널에 붙여넣어서 실행
- 설치 후: brew —version 타이핑하여 확인

**Homebrew 설치 후 브루를 통한 Git설치 가능**

- 설치 후: git —version 타이핑하여 확인

# Git 설정

### Git 설정 범위

**System Config**

- 시스템의 모든 사용자와 모든 저장소에 적용
- `git config —system`

**Global Config** 

- 시스템의 특정 사용자에 적용
- `git config —global`

**Local Config**

- 특정 저장소에 적용
- `git config —local`

### User Name & Email

- `git config [user.name](http://user.name) <user_name>`
- `git config [user.email](http://user.email) <email_address>`

### CRLF (End of Line)

- `git cofig core.autocrlf <value>`

**참고. CRLF**

- 쉽게 말해 줄바꿈 문자를 말한다.
- Windows에서는 CR(\r) + LF (\n) 모두 사용
- Unic or Mac 에서는 LF (\n)만 사용

**주의. 서로 다른 OS 에서 함께 Git 으로 작업한다면 core.autocrlf = true 사용**

- `core.autocrlf = false` 파일에 적용된 줄바꿈 문자와 상관없이 작업한 환경의 줄바꿈 문자를 적용한다.
- `core.autocrlf = true` 파일에 적용된 줄바꿈 문자를 CRLF에서 LF로 변경한다.
- `core.autocrfl = input` Commit 할때만 CRLF 를 LF로 변경한다.
- 오류 발생 시: `git config --global --replace-all core.autocrlf true`gi

### Editor

- `git config core.editor <editor_name>`
- `git config —global core.editor <edit_name>`

### Default Branch

- `git config init.defaultBranch <branch_name>`
- `git config --global init.defaultBranch <branch_name>`

### Git 전체 설정 확인

- `git config -l`
- `git config —-list`

### Git 범위별 설정 확인

- `git config —l -—show-origin`
- `git config —-list —show-origin`

### Git 항목별 설정 확인 >> 외우기

- `git confit <key>`

> `git config [user.name](http://user.name)`
> 

> `git config [user.email](http://user.email)`
> 

> `git config core.autocrlf`
> 

> `git config core.editor`
> 

> `git config init.defaultbranch`
> 

### 설정 삭제

- `git config —-global —-unset <key>`

### 디렉토리 설정

- 폴더 만들기 : `mkdir git_test`
- 폴더로 가기 : `cd git_test`
- 디렉토리로 만들기 : `git init`

# Git Repository

## Git Repository 기본 문법

### Git 저장소

- Repository 는 Git으로 관리하는 프로젝트 저장소
- 파일과 디렉토리가 포함될 수 있고, 버전관리를 시작할 수 있다.

### Local 저장소와 Remote 저장소

- Local Repository - 사용자의 컴퓨터 저장소
- Remote Repository - 원격서버의 저장소

### Git 저장소 생성

- Git Init - 아직 버전관리를 하지않는 프로젝트 폴더를 Git저장소로 만들 수 있다.
- Git Clone - Remote 저장소를 Local 에 복사하여 사용할 수 있다.

### Git Init

- `git init`

(반드시 폴더 안으로 들어와서 git init 해주어야 함)

### Remote Repository URL

- `https://github.com/<organization>/<project_name>.git`
- `https://github.com/<user_name>/<project_name>.git`

### Git Clone

- `git clone <remote_repository_url>`
- `git clone https://github.com/<organization>/<project_name>.git`

### Git Clone with Token : 매우유용

- `git clone https://<token>@github.com/<user_name>/<project_name>.git`

(Local repository와 Remote repository는 수시로 동기화작업을 한다. 만약에 git clone을 할 때 아무것도 하지 않으면 접속할 때 마다 권한에 대해 체크를 한다.)

(token을 발행해서 비밀번호 대신 입력하여 지속하여 비밀번호를 입력하지 않아도 되도록 하는 것.)

## Local 저장소를 만들기

### 프로젝트 파일 관리를 체계적으로 잘할 것

### 프로젝트 폴더를 저장소로 만들기

- **해당 폴더 안으로 들어가서** `git init`할 것
- 실수했다면 `rm -rf .git`으로 지우고 다시 해당 폴더로 가서 실행.
- config 를 보고싶으면 `vi config`  (빠져나올 땐 `:q` / 수정한거 저장하면서 빠져나올 땐 `:wq` / 수정했는데 수정내용이 실수여서 강제로 빠져나올 땐 `:q!` )

### .git

- 잘 만들어졌는지 확인 + .git 구경
- `cd .git`
- `ls`
- `ls -all`

## Remote 저장소를 Local저장소로 복사하기

### Git Hub 에서 Remote 저장소 만들기

- GitHub에서 New Repository 선택 or Create Repository
- 저장소 이름 및 기타 설정 후, Create!
- README file: 파일을 설명하는 문서
- .gitignore: Git이 처리해야하지 않고 무시해야 하는 파일들을 등록해서 사용할 수 있는 설정

### GitHub에서 New Repository 선택

- Code 를 누르면 주소가 있음 그 주소를 가지고 Remote Repository 주소임.

### GitHub에서 Token 발행

- User Setting으로 이동.
- Developer Setting 으로 이동.
- Personal access tokens > Tokens (classic) 선택
- Generate new token (classic) 선택
- 기한 선택 > Repo 선택 > Generate
- 생성된 Token 복사 후 저장 (해당 페이지가 없어지면 Token 을 다시는 볼 수 없음)
- Remote 저장소 복사

### 경로 바꾸는 구문

- 내위치 확인:  `pwd`
- 경로에서 나오기: `cd ..`
- 경로에서 한번 더 나오기 `cd ../..`

## Git 기본 사용법

### Git Status 😘🥰🤩🥳😻

- `git status`
- Working Directory 와 Staging Area의 상태를 표시
- 보통 파일의 상태를 확인할 때 사용

### Git Add

- `git add <file_name>`
- Working Directory 에서 생성된 파일을 Staging Area (Index)에 추가
- Modified 상태의 파일을 Staged 상태로 변경

### Git Commit

- `git commit -m "<commit_message>"`
- `git commit -a -m "<commit_message>"`
- Working Directory 에서 생성된 파일을 Staging Area (Index)에 추가
- Modified 상태의 파일을 Staged상태로 변경
- -a옵션으로 Staged 상태를 생략가능 (Modified 상태에서 바로 Committed 상태로 변경)

### Git Ignore

Git에서 무시해야 하는 파일 패턴을 관리

**확장자가 .a 인 파일 무시**

- `*.a`

**윗 라인에서 확장자가 .a인 파일은 무시하게 했지만 lib.a는 무시하지 않음**

- `!lib.a`

**현재 디렉토리에 있는 TODO파일은 무시하고 subdir/TODO처럼 하위디렉토리에 있는 파일은 무시하지 않음**

- `/TODO`

**build/ 디렉토리에 있는 모든 파일은 무시**

- `build/`

**doc/notes.txt 파일은 무시하고 doc/server/arch.txt 파일은 무시하지 않음**

- `doc/*.txt`

**doc 디렉토리 아래의 모든 .pdf 파일을 무시**

- `doc/**/*.pdf`

### Git RM

- `git rm <file_name>`
- Git 에서 관리하는 파일 삭제
- Staging Area의 파일을 삭제하고 Commit
- Working Directory 에서도 삭제됨

### Git MV - 파일 이름 변경할 때 사용 🥰

- `git mv <old_name> <new_name>`
- Git 에서 파일이름 변경시 사용

### Git MV 와 같은 동작

- `cp <old_name> <new_name>`
- `git rm <old_name>`
- `git add <new_name>`
- 파일을 복사하고, 원본 파일을 삭제한 뒤 Git Add 하는 동작과 같다.

### 저장소에 파일 추가 (add)

- Git Repository 를 하나 만들고 (`mkdir <filename.txt>`)
- 잘 만들어졌는지 체크 (`git status`)
- 파일을 하나 생성하고 (`touch <filename.txt`) : filename.txt라는 빈 파일 생성)
- 파일을 add 하면 ( `git add <filename.txt>` )
- 이제 commit 시도 ( `git commit -m "<commit_message>"` )
- 조심하자 ( `git add*` )

### 저장소에서 파일 수정 (-a)

- 아래 타이핑한 내용으로 파일을 덮어써라:  `cat > <filename.txt>`
- 그냥 `cat <filename.txt>` 하면 파일의 내용을 보여줌.
- 저장: ctrl + d
- 덮어쓰지 말고 파일에 아래있는 내용 추가해줘라: `cat >> <filename.txt>`
- 이렇게 staging area 를 생략할 수 있다.: `git commit -a -m <commit_message>`

### Git 에서 무시할 파일 등록

- git ignore 파일 생성 (`touch .gitignore`)
- `git add .gitignore`
- 확장자가 csv인 파일을 무시하도록 편집 `cat > .gitignore` / `*.csv`
- 이때 그냥 파일을 commit하면 unstaged는 해결이 안된다.
- 다시 Add 후 Staged상태로 만들고 Commit해야 해결 됨. (`git commit -a -m "<commit_message>"` )

### 저장소에서 파일 삭제

- 이번에는 파일을 삭제해보자: `git rm <filename.txt>`
- 파일삭제도 변경사항이어서 commit 해주어야 함 `git commit -m "<commit_message>"`
- Git에서 삭제한 것이 아니고 디렉토리에서 바로 삭제: `rm <filename.txt>` >> 이 경우 `git rm` 으로 한번 더 삭제해줘야 함.
- 파일 을 src 폴더 밑으로 이동시켜라: `mv <filename.txt> src/`
- `ls` : 현재 폴더에 있는 파일 확인

---

*Studied from 제로베이스 데이터 분석 스쿨*