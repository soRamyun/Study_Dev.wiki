# Git에 대하여
## 0. 목차
1. [Git과 GitHub](#1-Git과-GitHub)
2. [Git과 SVN](#2-Git과-SVN)
3. [Workflow](#3-Workflow)
4. [Git 기초 문법](#4-Git-기초-문법)
5. [유용한 사이트](#5-유용한-사이트)
---------------------------------------------
## 1. Git과 GitHub

- Git은 형상관리도구(버전 관리 시스템) 중 하나이다.

+ GitHub는 Git의 원격 저장소이다. 즉, 웹 저장소(repository)를 통하여 언제, 어디서나 파일을 내려받고 올릴 수 있도록 지원한다.

+ GitHub와 비슷한 사이트로는 GitLab, Bitbuket이 있다.

## 2. Git과 SVN

- SVN은 하나의 저장소를 가지고 모든 사용자가  작업을 수행.
- Git은 분산형 관리 시스템으로 서버저장소와 사용자의 저장소를 독립적으로 가져갈 수 있다.

## 3. Workflow

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F0J7mY%2FbtqEDSbcba0%2FHLkzIo3MgEr4ZzMKWrOS21%2Fimg.jpg" width="450px" height="300px" title="Git Workflow" alt="Git Workflow"></img><br/>

## 4. Git 기초 문법

### 4.1 초기 설정

-------------------------------------------------------

#### 4.1.1 최초 user,  email 설정

```
# user_name에 공백이 있을 시 "user name" 

git config --global user.name [user_name]
git config --global user.email [user_email]
```

#### 4.1.2 CRLF, LF 개행문자 차이를 위한 설정

window 개행문자는  \t\n

Linux, Max 개행문자는 \n이다.

이로인한 에러 발생이 생길 수 있기 때문에 동시에 다른 운영체제에서 사용하는 경우 설정해야한다.

```
# window
git config --global core.autocrlf true

#Linux, Max
git config --global core.autocrlf input
```

#### 4.1.3 설정 값 확인

```
git config --global -e
```

### 4.2 git 초기화와 삭제

----------------------------------------------

#### 4.2.1 빈 저장소를 새로 초기화

```
git init
```

#### 4.2.2 git 삭제 

git 파일 삭제하면 git저장소가 아니게 된다.

```
rf -rf .git
```

### 4.3 git 상태 확인

-------------------------------------

#### 4.3.1 git 현재 파일, 폴더 상태 확인

```
git status

#상태를 요약해서 보여준다.
git status -s
```

#### 4.3.2 git 변경이력 확인

```
git diff

#staging area 변경상태 확인
git diff --staged
```

### 4.4 Staging Area

---------------------------------------------

#### 4.4.1 Staging Area 추가

```
git add 

#특정 확장자 전부
git add *.txt

#directory내 모든 파일 add
git add .
```

#### 4.4.2 Statging Area에서 제거

```
git rm --cached 
```

### 4.5 .gitignore

git에 저장되지 않았으면 하는 것을 추가해 놓으면 git에 add되지 않는다.

```
ex>

#.log확장자를 가진 모든 파일은 git에 add되지 않는다.
echo *.log >> gitignore
```

### 4.6 git diretory 

------------------------------------------------------

#### 4.6.1 git diretory 추가

```
git commit -m "message"

# 특정 파일, 폴더만 commit
git commit -m "message" 파일or폴더 경로
```

#### 4.6.2  git commit log 확인

```
git log
```

#### 4.6.3 git 되돌리기 

```
# 이전상태로 돌아갔을 시, 원래 상태로 복원 불가
git reset --hard [commit hash]

# 이전상태로 돌아갔을 시, 여전히 남아있다.
git revert [commit hash]

```

### 4.7 branch 

-------------------------------------

#### 4.7.1 branch 생성

```
git branch [branch name]
```

#### 4.7.2 branch 목록 확인

```
git branch
```

#### 4.7.3 branch 바꾸기

```
git checkout [branch name]

#branch 생성 후 바로 branch 바꾸기
git checkout -b [branch name]
```

#### 4.7.4  branch 합치기

```
git merge [branch name]
```

#### 4.7.5  분기된 branch 시각화

```
git log --graph --all --decorate
```

#### 4.7.6 branch 병합

```
git rebase [branch_name]
```

#### 4.7.7 branch 삭제

```
git branch -D [branch_name]
```

### 4.8 원격 저장소(GitHub)

------------

#### 4.8.1 원격 저장소에 추가

```
git push [branch_name]
```

#### 4.8.2 Local에 내려받기

```
# 다운 + 병합
git pull [branch_name]

# 다운
git fetch
```

#### 4.8.4  원격 branch 확인

```
#loca과 remote 전체 확인
git branch -a
```

 #### 4.8.5 원격 branch 내려받기

원력 branch 내용을 지정한 branch로 받아온다.

```
git checkout -b [브랜치명] [원격 브랜치 명]
```



### 4.9 Tip

#### 4.9.1 자주사용하는 명령어 typedef

```
# status를 st만 쳐도 사용가능하게 한다.
git config --global alias.st status
```
## 5. 유용한 사이트
- [git pro](https://git-scm.com/book/ko/v2)