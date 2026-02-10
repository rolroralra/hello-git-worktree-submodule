# Git Submodule 고급 사용법

## 1. 특정 브랜치 추적하기

### 기본 동작

기본적으로 Submodule은 **특정 커밋**을 가리킵니다. 브랜치를 추적하지 않습니다.

```bash
# 일반적인 Submodule 추가
git submodule add https://github.com/example/lib.git libs/lib

# libs/lib는 기본 브랜치의 최신 커밋을 참조
```

### 특정 브랜치 추적 설정

```bash
# 1. Submodule 추가 시 브랜치 지정
git submodule add -b develop https://github.com/example/lib.git libs/lib

# 또는

# 2. 기존 Submodule에 브랜치 설정
git config -f .gitmodules submodule.libs/lib.branch develop
```

### .gitmodules 파일 확인

```ini
[submodule "libs/lib"]
    path = libs/lib
    url = https://github.com/example/lib.git
    branch = develop  ← 추가됨!
```

### 브랜치 추적으로 업데이트

```bash
# develop 브랜치의 최신 커밋으로 업데이트
git submodule update --remote --merge

# 변경사항 확인
git diff libs/lib

# 커밋
git add libs/lib
git commit -m "chore: Update lib submodule to latest develop"
```

## 2. Submodule 내에서 개발하기

### 시나리오: Submodule 코드 수정이 필요한 경우

```bash
# 1. Submodule 디렉토리로 이동
cd libs/lib

# 2. 작업 브랜치 생성
git checkout -b feature/add-new-function

# 3. 코드 수정
vim src/utils.js

# 4. 커밋
git add src/utils.js
git commit -m "feat: Add new utility function"

# 5. 원격에 푸시
git push origin feature/add-new-function
```

### 메인 프로젝트에 반영

```bash
# 1. 메인 프로젝트로 돌아가기
cd ../..

# 2. Submodule 변경사항 확인
git status
# modified:   libs/lib (new commits)

# 3. 메인 프로젝트에 커밋
git add libs/lib
git commit -m "chore: Update lib submodule with new features"
git push origin main
```

## 3. 여러 Submodule 한번에 관리하기

### 모든 Submodule에 명령 실행

```bash
# 모든 Submodule의 상태 확인
git submodule foreach 'git status'

# 모든 Submodule을 main 브랜치로 전환
git submodule foreach 'git checkout main'

# 모든 Submodule의 최신 변경사항 가져오기
git submodule foreach 'git pull origin main'

# 모든 Submodule의 브랜치 목록
git submodule foreach 'git branch -a'
```

### 조건부 명령 실행

```bash
# 변경사항이 있는 Submodule만 커밋
git submodule foreach '
  if [ -n "$(git status --porcelain)" ]; then
    git add -A
    git commit -m "chore: Auto commit"
  fi
'
```

## 4. Submodule 제거하기

### 완전히 제거하는 방법

```bash
# 1. Submodule 등록 해제
git submodule deinit -f libs/old-lib

# 2. Git 인덱스에서 제거
git rm -f libs/old-lib

# 3. .git/modules 디렉토리에서 제거
rm -rf .git/modules/libs/old-lib

# 4. 변경사항 커밋
git commit -m "chore: Remove old-lib submodule"
```

### 일시적으로 비활성화

```bash
# Submodule을 초기화 해제 (디렉토리는 남김)
git submodule deinit libs/lib

# 다시 활성화
git submodule update --init libs/lib
```

## 5. Submodule URL 변경하기

### 시나리오: 저장소 위치가 변경된 경우

```bash
# 1. .gitmodules 파일 수정
git config -f .gitmodules submodule.libs/lib.url https://github.com/neworg/lib.git

# 2. 로컬 설정 동기화
git submodule sync

# 3. Submodule 업데이트
git submodule update --init --recursive

# 4. 변경사항 커밋
git add .gitmodules
git commit -m "chore: Update submodule URL"
```

## 6. 중첩된 Submodule 관리

### Submodule 안에 또 다른 Submodule이 있는 경우

```
my-project/
└── libs/
    └── framework/  ← Submodule
        └── vendor/
            └── utils/  ← 중첩 Submodule
```

### 재귀적으로 초기화 및 업데이트

```bash
# 모든 중첩 Submodule 포함 클론
git clone --recurse-submodules https://github.com/example/my-project.git

# 또는 기존 저장소에서
git submodule update --init --recursive

# 재귀적으로 최신 버전 가져오기
git submodule update --remote --recursive
```

## 7. Submodule 병합 전략

### 업데이트 시 병합 vs 리베이스

```bash
# 병합 전략 (기본)
git submodule update --remote --merge

# 리베이스 전략
git submodule update --remote --rebase

# .gitmodules에 기본 전략 설정
git config -f .gitmodules submodule.libs/lib.update merge
```

### .gitmodules 예시

```ini
[submodule "libs/lib"]
    path = libs/lib
    url = https://github.com/example/lib.git
    branch = develop
    update = merge  ← 병합 전략 설정
```

## 8. Shallow Clone으로 속도 향상

### 히스토리 깊이 제한

```bash
# 최근 1개 커밋만 가져오기
git submodule update --init --depth 1

# 또는 클론 시
git clone --recurse-submodules --shallow-submodules https://github.com/example/repo.git
```

이 방법은 **대용량 Submodule**에 유용합니다!

## 9. Submodule 차이점 확인

### 변경된 Submodule 확인

```bash
# Submodule 변경사항 요약
git diff --submodule

# 출력 예시:
# Submodule libs/lib abc1234..def5678:
#   > feat: Add new feature
#   > fix: Bug fix

# 상세 차이점
git diff --submodule=diff
```

## 10. CI/CD에서 Submodule 사용

### GitHub Actions 예시

```yaml
name: Build with Submodules

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code with submodules
        uses: actions/checkout@v3
        with:
          submodules: recursive  # 중요!

      - name: Update submodules
        run: |
          git submodule update --remote --merge

      - name: Build
        run: npm run build
```

### GitLab CI 예시

```yaml
variables:
  GIT_SUBMODULE_STRATEGY: recursive  # 중요!

build:
  script:
    - git submodule update --remote
    - npm run build
```

## 11. 실전 시나리오

### 시나리오 1: 핫픽스 적용

```bash
# 1. Submodule에서 긴급 수정
cd libs/lib
git checkout main
git pull origin main
git checkout -b hotfix/critical-bug
# ... 수정 작업 ...
git commit -m "fix: Critical bug"
git push origin hotfix/critical-bug

# 2. PR 생성 및 병합 (GitHub/GitLab에서)

# 3. 메인 프로젝트에 반영
cd ../..
git submodule update --remote libs/lib
git add libs/lib
git commit -m "fix: Update lib with critical bugfix"
git push origin main
```

### 시나리오 2: 여러 프로젝트에서 동일한 Submodule 사용

```bash
# 프로젝트 A
cd project-a
git submodule add https://github.com/company/shared-lib.git libs/shared
git commit -m "feat: Add shared library"

# 프로젝트 B
cd ../project-b
git submodule add https://github.com/company/shared-lib.git libs/shared
git commit -m "feat: Add shared library"

# shared-lib 업데이트 시 두 프로젝트 모두 업데이트
cd ../project-a
git submodule update --remote

cd ../project-b
git submodule update --remote
```

### 시나리오 3: 버전별 Submodule 관리

```bash
# v1.0 릴리스 브랜치
git checkout release/v1.0
cd libs/lib
git checkout v1.0-stable
cd ../..
git add libs/lib
git commit -m "chore: Pin lib to v1.0-stable"

# v2.0 개발 브랜치
git checkout develop
cd libs/lib
git checkout develop
cd ../..
git add libs/lib
git commit -m "chore: Use lib develop branch"
```

## 고급 팁

### 1. Submodule 자동 업데이트 스크립트

```bash
#!/bin/bash
# update-submodules.sh

echo "Updating all submodules..."
git submodule foreach '
  echo "Updating $name..."
  git checkout main
  git pull origin main
'

echo "Committing submodule updates..."
git add -A
git commit -m "chore: Update all submodules to latest" || echo "No changes"

echo "Done!"
```

### 2. Pre-commit Hook 설정

```bash
# .git/hooks/pre-commit
#!/bin/bash

# Submodule이 최신인지 확인
git submodule foreach '
  if [ -n "$(git status --porcelain)" ]; then
    echo "Error: Submodule $name has uncommitted changes"
    exit 1
  fi
'
```

### 3. Submodule 상태 대시보드

```bash
# 모든 Submodule의 상태를 테이블로 출력
git submodule foreach --quiet '
  printf "%-30s %-15s %-40s\n" \
    "$name" \
    "$(git rev-parse --short HEAD)" \
    "$(git log -1 --pretty=format:"%s")"
'
```

## 다음 단계

- [자주 발생하는 문제](./04-common-issues.md)에서 문제 해결 방법 확인
- [실습 예제](../examples/practical-scenarios.md)로 실전 연습

---

**핵심 요약**
- 브랜치 추적으로 자동 업데이트 가능
- `foreach` 명령으로 일괄 관리
- 중첩 Submodule은 `--recursive` 옵션 필수
- CI/CD 설정 시 Submodule 옵션 명시 필요

---

## 문서 네비게이션

← [이전: 기본 사용법](./02-basic-usage.md) | **다음:** [자주 발생하는 문제](./04-common-issues.md) →
