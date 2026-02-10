# Git Worktree 기본 사용법

## 1. Worktree 생성하기

### 기본 명령어

```bash
git worktree add <경로> <브랜치>
```

### 실습 예제

```bash
# 1. 메인 프로젝트 디렉토리
cd ~/projects/myapp

# 2. 현재 브랜치 확인
git branch
# * feature-login
#   main

# 3. main 브랜치를 위한 Worktree 생성
git worktree add ../myapp-main main

# 4. 생성 확인
ls ../
# myapp/
# myapp-main/  ← 새로 생성됨!
```

### 무슨 일이 일어났나요?

```bash
# myapp-main 디렉토리가 생성되고
# main 브랜치가 자동으로 체크아웃됨
cd ../myapp-main
git branch
# * main

# 파일 확인
ls
# README.md  src/  package.json  ...
```

## 2. 다양한 Worktree 생성 방법

### 방법 1: 기존 브랜치 사용

```bash
# develop 브랜치를 위한 Worktree
git worktree add ../myapp-develop develop
```

### 방법 2: 새 브랜치 생성과 동시에

```bash
# -b 옵션으로 새 브랜치 생성
git worktree add -b feature-payment ../myapp-payment

# 출력:
# Preparing worktree (new branch 'feature-payment')
# HEAD is now at abc1234 Latest commit
```

### 방법 3: 특정 커밋 기반

```bash
# 특정 커밋에서 새 브랜치 생성
git worktree add -b hotfix-123 ../myapp-hotfix abc1234

# 또는 태그 기반
git worktree add ../myapp-v1.0 v1.0.0
```

### 방법 4: Detached HEAD (읽기 전용)

```bash
# 브랜치 없이 특정 커밋만
git worktree add --detach ../myapp-test abc1234
```

## 3. Worktree 목록 확인

### 기본 목록 보기

```bash
git worktree list
```

```
/Users/you/projects/myapp           abc1234 [feature-login]
/Users/you/projects/myapp-main      def5678 [main]
/Users/you/projects/myapp-develop   ghi9012 [develop]
```

### 상세 정보 보기

```bash
git worktree list --porcelain
```

```
worktree /Users/you/projects/myapp
HEAD abc1234567890abcdef1234567890abcdef12345
branch refs/heads/feature-login

worktree /Users/you/projects/myapp-main
HEAD def5678901234567890abcdef1234567890abcd
branch refs/heads/main

worktree /Users/you/projects/myapp-develop
HEAD ghi9012345678901234567890abcdef123456789
branch refs/heads/develop
```

## 4. Worktree 간 이동하기

### 디렉토리 이동

```bash
# feature-login 브랜치에서 작업 중
cd ~/projects/myapp
# ... 작업 ...

# main 브랜치로 전환 (Worktree 사용)
cd ../myapp-main
# main 브랜치에서 작업

# 다시 feature-login으로
cd ../myapp
# 내 작업이 그대로 남아있음!
```

### IDE에서 동시에 열기

```bash
# VSCode 예시
code ~/projects/myapp
code ~/projects/myapp-main

# 두 창이 동시에 열림!
```

## 5. Worktree에서 작업하기

### 일반적인 Git 작업

```bash
# Worktree로 이동
cd ~/projects/myapp-main

# 파일 수정
vim src/app.js

# 스테이징 및 커밋
git add src/app.js
git commit -m "fix: Critical bug in app.js"

# 푸시
git push origin main
```

### 브랜치 전환

```bash
# Worktree 내에서도 브랜치 전환 가능
cd ~/projects/myapp-main

# 다른 브랜치로 전환 (다른 Worktree에서 사용 중이 아니면)
git checkout develop
# Switched to branch 'develop'
```

## 6. Worktree 제거하기

### 방법 1: 안전하게 제거

```bash
# 1. Worktree 디렉토리로 이동
cd ~/projects/myapp-main

# 2. 변경사항 확인
git status
# nothing to commit, working tree clean

# 3. 메인 프로젝트로 이동
cd ~/projects/myapp

# 4. Worktree 제거
git worktree remove ../myapp-main

# 5. 확인
git worktree list
# /Users/you/projects/myapp  abc1234 [feature-login]
```

### 방법 2: 강제 제거

```bash
# 변경사항이 있어도 강제로 제거
git worktree remove --force ../myapp-main
```

### 방법 3: 디렉토리 삭제 후 정리

```bash
# 실수로 디렉토리만 삭제한 경우
rm -rf ../myapp-main

# Git에 알려주기
git worktree prune

# 또는 목록에서 확인 후 제거
git worktree list
git worktree remove ../myapp-main
```

## 7. 실전 예제

### 예제 1: 긴급 핫픽스

```bash
# 상황: feature 브랜치에서 작업 중
cd ~/projects/webapp
git branch
# * feature-new-ui
#   main

# 긴급 버그 리포트!
# 1. main 브랜치 Worktree 생성
git worktree add ../webapp-hotfix main

# 2. 핫픽스 디렉토리로 이동
cd ../webapp-hotfix

# 3. 버그 수정
vim src/auth.js
git add src/auth.js
git commit -m "fix: Authentication timeout issue"

# 4. 테스트
npm test

# 5. 푸시
git push origin main

# 6. Worktree 제거
cd ../webapp
git worktree remove ../webapp-hotfix

# 7. feature 작업 계속 (중단 없이!)
# 내 작업이 그대로 있음
```

### 예제 2: 병렬 기능 개발

```bash
# 메인 작업: 로그인 기능
cd ~/projects/api

# 추가 작업: 결제 기능
git worktree add -b feature-payment ../api-payment main
cd ../api-payment
# ... 결제 기능 개발 ...

# 동시에 로그인 기능 개발
cd ~/projects/api
# ... 로그인 기능 개발 ...

# 두 기능 모두 커밋 및 푸시
cd ~/projects/api
git push origin feature-login

cd ../api-payment
git push origin feature-payment
```

### 예제 3: 코드 리뷰

```bash
# PR #42 리뷰
git fetch origin pull/42/head:pr-42
git worktree add ../myapp-pr42 pr-42

cd ../myapp-pr42
npm install
npm test
npm start

# 브라우저에서 확인 후
# 리뷰 완료하면 제거
cd ../myapp
git worktree remove ../myapp-pr42
git branch -d pr-42
```

### 예제 4: 버전 비교

```bash
# 현재 작업 (v2.0 개발)
cd ~/projects/app

# v1.0 코드 확인 필요
git worktree add ../app-v1.0 v1.0.0

# 두 버전 비교
diff -r ~/projects/app/src ~/projects/app-v1.0/src

# 또는 IDE에서 비교
code ~/projects/app
code ~/projects/app-v1.0

# 확인 완료 후 제거
git worktree remove ../app-v1.0
```

## 8. 일상적인 작업 흐름

### 아침에 출근해서

```bash
# 1. 메인 저장소로 이동
cd ~/projects/myapp

# 2. 최신 변경사항 가져오기
git fetch origin

# 3. Worktree 목록 확인
git worktree list

# 4. 필요한 Worktree 생성
git worktree add ../myapp-review feature-new-dashboard

# 5. 작업 시작
cd ../myapp-review
```

### 작업 중

```bash
# 여러 Worktree에서 작업
cd ~/projects/myapp          # 메인 작업
cd ~/projects/myapp-review   # 리뷰
cd ~/projects/myapp-hotfix   # 핫픽스

# 각각 독립적으로 커밋
```

### 퇴근 전

```bash
# 1. 모든 변경사항 커밋 및 푸시
cd ~/projects/myapp
git push origin feature-main

cd ~/projects/myapp-review
git push origin feature-new-dashboard

# 2. 완료된 Worktree 제거
git worktree remove ../myapp-review

# 3. 내일 계속할 작업은 그대로 두기
cd ~/projects/myapp
# feature-main 작업 디렉토리 유지
```

## 9. 유용한 팁

### 팁 1: Worktree 이름 규칙

```bash
# 프로젝트명-용도 패턴 사용
myapp-main        # main 브랜치
myapp-develop     # develop 브랜치
myapp-hotfix      # 핫픽스용
myapp-pr-123      # PR 리뷰용
myapp-review      # 일반 리뷰용
```

### 팁 2: 절대 경로 vs 상대 경로

```bash
# 상대 경로 (권장)
git worktree add ../myapp-main main

# 절대 경로
git worktree add /Users/you/projects/myapp-main main

# 같은 레벨에 생성 권장
projects/
├── myapp/
├── myapp-main/
├── myapp-hotfix/
└── myapp-review/
```

### 팁 3: 자동화 스크립트

```bash
#!/bin/bash
# create-worktree.sh

PROJECT_NAME="myapp"
BRANCH_NAME=$1
WORKTREE_PATH="../${PROJECT_NAME}-${BRANCH_NAME}"

if [ -z "$BRANCH_NAME" ]; then
  echo "Usage: ./create-worktree.sh <branch-name>"
  exit 1
fi

git worktree add "$WORKTREE_PATH" "$BRANCH_NAME"
cd "$WORKTREE_PATH"
```

사용법:
```bash
./create-worktree.sh develop
# myapp-develop Worktree 생성 및 이동
```

## 자주 사용하는 명령어 정리

| 명령어 | 설명 |
|--------|------|
| `git worktree add <path> <branch>` | Worktree 추가 |
| `git worktree add -b <new-branch> <path>` | 새 브랜치로 Worktree 추가 |
| `git worktree list` | Worktree 목록 보기 |
| `git worktree remove <path>` | Worktree 제거 |
| `git worktree remove --force <path>` | 강제 제거 |
| `git worktree prune` | 삭제된 Worktree 정리 |
| `git worktree lock <path>` | Worktree 잠금 |
| `git worktree unlock <path>` | Worktree 잠금 해제 |

## 체크리스트

Worktree 사용 전 확인사항:

- [ ] 프로젝트에 여러 브랜치가 있나요?
- [ ] 동시에 작업해야 할 브랜치가 있나요?
- [ ] 디스크 공간이 충분한가요?
- [ ] Worktree를 생성할 디렉토리 위치를 정했나요?
- [ ] 작업 완료 후 제거할 계획이 있나요?

## 다음 단계

기본 사용법을 익혔다면:
1. [고급 사용법](./03-advanced-usage.md)에서 더 복잡한 시나리오 학습
2. [자주 발생하는 문제](./04-common-issues.md)에서 문제 해결 방법 확인

---

**핵심 기억할 점**
- `git worktree add <경로> <브랜치>`로 생성
- `git worktree list`로 목록 확인
- `git worktree remove <경로>`로 제거
- 각 Worktree는 독립적인 작업 공간

---

## 문서 네비게이션

← [이전: 개념 소개](./01-introduction.md) | **다음:** [고급 사용법](./03-advanced-usage.md) →
