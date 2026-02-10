# Git Worktree 개념 소개

## Worktree란?

Git Worktree는 **하나의 저장소에서 여러 개의 작업 디렉토리를 동시에 사용**할 수 있게 해주는 기능입니다.

쉽게 말해, 같은 프로젝트의 여러 브랜치를 **동시에 열어놓고** 작업할 수 있습니다!

### 실생활 비유

요리를 한다고 생각해보세요:
- **일반 Git** = 하나의 조리대에서 한 요리씩 완성
- **Git Worktree** = 여러 조리대를 동시에 사용해서 여러 요리 병렬 작업

한 조리대(메인 작업)에서 스테이크를 굽다가, 급하게 샐러드(핫픽스)를 만들어야 할 때 다른 조리대로 이동하면 됩니다!

## 기존 방식의 문제점

### 시나리오: 긴급 핫픽스 요청

```bash
# 상황: feature 브랜치에서 작업 중
git status
# Changes not staged for commit:
#   modified:   src/app.js
#   modified:   src/utils.js
# ... (많은 수정사항)

# 갑자기 main 브랜치의 버그를 고쳐야 함!
# 어떻게 해야 할까요?
```

### 기존 해결 방법들의 단점

#### 방법 1: Stash 사용

```bash
git stash save "WIP: feature work"
git checkout main
# ... 버그 수정 ...
git checkout feature
git stash pop
```

**단점**:
- 복잡한 변경사항은 stash 복원 시 충돌 가능
- 여러 번 왔다갔다하면 헷갈림
- IDE 인덱싱이 매번 다시 실행됨

#### 방법 2: 임시 커밋

```bash
git add -A
git commit -m "WIP: temporary"
git checkout main
# ... 버그 수정 ...
git checkout feature
git reset HEAD~1
```

**단점**:
- 커밋 히스토리 오염
- reset 잊으면 WIP 커밋이 남음
- 여전히 브랜치 전환 필요

#### 방법 3: 저장소 복제

```bash
cd ..
git clone project project-hotfix
cd project-hotfix
git checkout main
# ... 버그 수정 ...
```

**단점**:
- 디스크 공간 낭비
- .git 디렉토리 중복
- 두 복사본 동기화 어려움

## Worktree 해결 방법

### 간단하고 깔끔한 해결

```bash
# feature 브랜치에서 작업 중...
# 그대로 두고!

# 새로운 작업 디렉토리 생성
git worktree add ../hotfix main

# hotfix 디렉토리로 이동
cd ../hotfix

# main 브랜치에서 작업 (feature 브랜치는 그대로!)
# ... 버그 수정 ...
git commit -m "fix: Critical bug"
git push origin main

# 다시 feature 작업으로 돌아가기
cd ../project
# 내 작업이 그대로 남아있음!
```

**장점**:
- ✅ 작업 디렉토리 독립적
- ✅ 브랜치 전환 불필요
- ✅ .git 저장소 공유 (디스크 절약)
- ✅ IDE에서 두 프로젝트 동시 열기 가능

## 언제 사용하나요?

### 1. 긴급 핫픽스

```
프로젝트 구조:
~/projects/
├── myapp/           ← main 작업 (feature 브랜치)
└── myapp-hotfix/    ← 핫픽스 (main 브랜치)
```

### 2. 여러 기능 동시 개발

```
~/projects/
├── myapp/              ← 기본 (main)
├── myapp-feature-a/    ← 기능 A
├── myapp-feature-b/    ← 기능 B
└── myapp-review/       ← 코드 리뷰용
```

### 3. 버전 비교

```bash
# 현재 버전과 이전 버전 비교
git worktree add ../myapp-v1.0 v1.0.0
git worktree add ../myapp-v2.0 v2.0.0

# 두 디렉토리를 diff 도구로 비교
```

### 4. 빌드 테스트

```bash
# 개발 중인 브랜치
cd ~/project

# 릴리스 브랜치 빌드 테스트
git worktree add ../project-release release/v2.0
cd ../project-release
npm run build

# 개발 작업 계속
cd ~/project
```

## Worktree의 핵심 개념

### 1. 공유 저장소

모든 Worktree는 **하나의 .git 디렉토리**를 공유합니다:

```
~/projects/
├── myapp/
│   ├── .git/          ← 실제 Git 저장소
│   └── src/
└── myapp-hotfix/
    ├── .git           ← 파일 (심볼릭 링크)
    └── src/
```

### 2. 독립적인 체크아웃

각 Worktree는 다른 브랜치를 체크아웃할 수 있습니다:

```
myapp/          → feature-login 브랜치
myapp-hotfix/   → main 브랜치
myapp-review/   → feature-payment 브랜치
```

### 3. 브랜치 잠금

한 Worktree에서 사용 중인 브랜치는 다른 Worktree에서 체크아웃할 수 없습니다:

```bash
cd myapp
git checkout main  ← main 사용 중

cd ../myapp-hotfix
git checkout main  ← 오류! main이 이미 사용 중
```

## 작동 원리

### 일반 Git

```
~/project/
└── .git/
    ├── HEAD           ← 현재 브랜치
    ├── refs/
    └── objects/
```

### Git Worktree

```
~/project/
├── .git/
│   ├── HEAD           ← 메인 Worktree의 브랜치
│   ├── refs/
│   ├── objects/
│   └── worktrees/
│       ├── hotfix/    ← 추가 Worktree 정보
│       └── review/
│
~/project-hotfix/
└── .git               ← 파일 (project/.git/worktrees/hotfix를 가리킴)

~/project-review/
└── .git               ← 파일 (project/.git/worktrees/review를 가리킴)
```

## 장단점

### ✅ 장점

1. **생산성 향상**: 브랜치 전환 없이 병렬 작업
2. **안전함**: 각 작업이 독립적, 충돌 없음
3. **효율적**: .git 저장소 공유로 디스크 절약
4. **빠름**: 클론보다 훨씬 빠르게 생성
5. **편리함**: IDE에서 여러 프로젝트 동시 열기

### ❌ 단점

1. **디렉토리 관리**: 여러 디렉토리 추적 필요
2. **초보자 혼란**: 개념 이해에 시간 필요
3. **정리 필요**: 사용 후 제거해야 함
4. **경로 의존성**: 절대 경로 이동 시 문제 가능

## Worktree vs 다른 방법

| 방법 | 속도 | 디스크 | 브랜치 전환 | 동시 작업 |
|------|------|--------|-------------|-----------|
| **Worktree** | ⭐⭐⭐ | ⭐⭐⭐ | 불필요 | ✅ |
| **Stash** | ⭐⭐ | ⭐⭐⭐ | 필요 | ❌ |
| **Clone** | ⭐ | ⭐ | 불필요 | ✅ |
| **커밋** | ⭐⭐ | ⭐⭐⭐ | 필요 | ❌ |

## 실제 사용 사례

### 사례 1: 프론트엔드 개발자

```bash
# 메인 작업: 새 기능 개발
cd ~/work/webapp

# 디자이너가 UI 확인 요청
git worktree add ../webapp-demo develop
cd ../webapp-demo
npm start  # 데모 서버 실행

# 동시에 계속 개발
cd ~/work/webapp
# 작업 계속...
```

### 사례 2: 백엔드 개발자

```bash
# API v2 개발 중
cd ~/work/api-server

# 긴급: v1 버그 수정
git worktree add ../api-hotfix release/v1
cd ../api-hotfix
# 버그 수정 및 배포

# v2 개발 계속
cd ~/work/api-server
```

### 사례 3: 코드 리뷰어

```bash
# 내 작업
cd ~/work/project

# PR 리뷰를 위한 Worktree
git worktree add ../project-pr-123 pr/feature-auth
cd ../project-pr-123
npm test
npm start  # 로컬에서 테스트

# 리뷰 완료 후 삭제
cd ..
git worktree remove project-pr-123
```

## 다음 단계

Worktree의 개념을 이해했다면:
1. [기본 사용법](./02-basic-usage.md)에서 실제로 생성하고 사용하는 방법 학습
2. 실제 프로젝트에서 간단한 시나리오로 실습

---

**핵심 요약**
- Worktree = 하나의 저장소, 여러 작업 디렉토리
- 브랜치 전환 없이 병렬 작업 가능
- .git 디렉토리 공유로 효율적
- 긴급 작업 시 매우 유용

---

## 문서 네비게이션

**다음:** [기본 사용법](./02-basic-usage.md) →
