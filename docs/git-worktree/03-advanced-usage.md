# Git Worktree 고급 사용법

## 1. Worktree 잠금 (Lock)

### 언제 사용하나요?

외부 드라이브나 네트워크 드라이브에 Worktree를 만들었을 때, 연결이 끊어져도 Git이 자동으로 정리하지 않도록 방지합니다.

### 잠금 설정

```bash
# 1. 외부 드라이브에 Worktree 생성
git worktree add /Volumes/ExternalDrive/myapp-backup main

# 2. 잠금 설정
git worktree lock /Volumes/ExternalDrive/myapp-backup

# 3. 잠금 이유 추가 (선택사항)
git worktree lock --reason "External drive - do not prune" \
  /Volumes/ExternalDrive/myapp-backup
```

### 잠금 확인

```bash
git worktree list

# 출력:
# /Users/you/myapp                           abc1234 [main]
# /Volumes/ExternalDrive/myapp-backup        def5678 [main] locked
```

### 잠금 해제

```bash
git worktree unlock /Volumes/ExternalDrive/myapp-backup
```

## 2. 임시 Worktree 패턴

### 빠른 테스트를 위한 일회용 Worktree

```bash
# 1. 임시 Worktree 생성
git worktree add --detach /tmp/quick-test

# 2. 테스트 실행
cd /tmp/quick-test
npm test

# 3. 즉시 제거
cd -
git worktree remove /tmp/quick-test
```

### 자동 정리 스크립트

```bash
#!/bin/bash
# quick-test.sh

TEMP_DIR="/tmp/worktree-$(date +%s)"

# Worktree 생성
git worktree add --detach "$TEMP_DIR"

# 테스트 실행
cd "$TEMP_DIR"
npm install
npm test
TEST_RESULT=$?

# 정리
cd -
git worktree remove "$TEMP_DIR"

exit $TEST_RESULT
```

## 3. 여러 브랜치 동시 작업

### 시나리오: 3개 기능을 동시에 개발

```bash
# 1. 프로젝트 구조 설정
cd ~/projects

# 2. 메인 저장소
git clone https://github.com/company/app.git
cd app

# 3. 각 기능별 Worktree 생성
git worktree add -b feature-auth ../app-auth main
git worktree add -b feature-payment ../app-payment main
git worktree add -b feature-notification ../app-notification main

# 4. 프로젝트 구조
ls ../
# app/               ← 메인 (main 브랜치)
# app-auth/          ← 인증 기능
# app-payment/       ← 결제 기능
# app-notification/  ← 알림 기능
```

### IDE에서 멀티 프로젝트 설정

```bash
# VSCode Workspace 생성
cat > ~/projects/app-workspace.code-workspace << 'EOF'
{
  "folders": [
    { "path": "app", "name": "Main" },
    { "path": "app-auth", "name": "Auth" },
    { "path": "app-payment", "name": "Payment" },
    { "path": "app-notification", "name": "Notification" }
  ],
  "settings": {}
}
EOF

# Workspace 열기
code ~/projects/app-workspace.code-workspace
```

## 4. Worktree로 핫픽스 워크플로우

### 프로덕션 긴급 수정

```bash
# 현재: develop 브랜치에서 v2.0 개발 중
cd ~/projects/app
git branch
# * develop

# 프로덕션(v1.5) 긴급 버그 발견!

# 1. 현재 프로덕션 버전 Worktree 생성
git worktree add -b hotfix/critical-bug ../app-hotfix release/v1.5

# 2. 핫픽스 작업
cd ../app-hotfix
vim src/security.js
git add src/security.js
git commit -m "fix: Critical security vulnerability"

# 3. 프로덕션에 배포
git push origin hotfix/critical-bug
# (CI/CD가 자동 배포 또는 수동 배포)

# 4. main 브랜치에 머지
git checkout main
git merge hotfix/critical-bug
git push origin main

# 5. develop에도 머지 (메인 저장소에서)
cd ../app
git checkout develop
git merge hotfix/critical-bug
git push origin develop

# 6. 정리
git worktree remove ../app-hotfix
git branch -d hotfix/critical-bug
```

## 5. 릴리스 관리

### 멀티 버전 지원

```bash
# v1.0, v2.0, v3.0을 동시에 유지보수
cd ~/projects/app

# 각 버전별 Worktree
git worktree add ../app-v1 release/v1.0
git worktree add ../app-v2 release/v2.0
git worktree add ../app-v3 release/v3.0

# 버전별 패치 작업
cd ../app-v1
# v1.0 패치...
git commit -m "fix: v1.0 security patch"
git push origin release/v1.0

cd ../app-v2
# v2.0 패치...
git commit -m "fix: v2.0 bug fix"
git push origin release/v2.0
```

### 릴리스 준비

```bash
# develop 브랜치에서 작업 중
cd ~/projects/app

# 릴리스 브랜치 생성 및 Worktree
git worktree add -b release/v2.0 ../app-release develop

# 릴리스 준비 작업
cd ../app-release
npm version 2.0.0
vim CHANGELOG.md
git commit -am "chore: Prepare v2.0 release"

# 개발은 계속
cd ../app
# develop 브랜치 작업 계속...
```

## 6. 대규모 리팩토링

### 안전한 리팩토링

```bash
# 메인 작업: 새 기능 개발
cd ~/projects/app

# 별도 Worktree에서 리팩토링
git worktree add -b refactor/architecture ../app-refactor main

cd ../app-refactor
# 대규모 리팩토링 작업...

# 테스트
npm test  # 메인 작업에 영향 없음!

# 리팩토링 완료 후 머지
cd ../app
git merge refactor/architecture
```

## 7. CI/CD 통합

### GitHub Actions에서 병렬 테스트

```yaml
name: Parallel Testing with Worktree

on: [push, pull_request]

jobs:
  test-versions:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        branch: [main, develop, release/v1.0]
    steps:
      - uses: actions/checkout@v3

      - name: Create worktree for ${{ matrix.branch }}
        run: |
          git worktree add ../test-${{ matrix.branch }} ${{ matrix.branch }}
          cd ../test-${{ matrix.branch }}
          npm install
          npm test
```

### 배포 파이프라인

```yaml
name: Deploy with Worktree

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build in separate worktree
        run: |
          git worktree add --detach ../build
          cd ../build
          npm install
          npm run build

      - name: Deploy
        run: |
          cd ../build
          # 배포 명령어...
```

## 8. 스크립트 자동화

### Worktree 관리 스크립트

```bash
#!/bin/bash
# worktree-manager.sh

PROJECT_NAME="myapp"
BASE_DIR="$HOME/projects"

create_worktree() {
  local branch=$1
  local path="${BASE_DIR}/${PROJECT_NAME}-${branch}"

  git worktree add "$path" "$branch"
  echo "Created: $path"
}

remove_worktree() {
  local branch=$1
  local path="${BASE_DIR}/${PROJECT_NAME}-${branch}"

  git worktree remove "$path"
  echo "Removed: $path"
}

list_worktrees() {
  git worktree list
}

case "$1" in
  create)
    create_worktree "$2"
    ;;
  remove)
    remove_worktree "$2"
    ;;
  list)
    list_worktrees
    ;;
  *)
    echo "Usage: $0 {create|remove|list} [branch]"
    exit 1
    ;;
esac
```

사용법:
```bash
./worktree-manager.sh create develop
./worktree-manager.sh list
./worktree-manager.sh remove develop
```

### 모든 Worktree 업데이트

```bash
#!/bin/bash
# update-all-worktrees.sh

git worktree list | while read -r line; do
  WORKTREE_PATH=$(echo "$line" | awk '{print $1}')

  if [ -d "$WORKTREE_PATH" ]; then
    echo "Updating: $WORKTREE_PATH"
    cd "$WORKTREE_PATH"
    git pull --rebase
    cd -
  fi
done
```

## 9. 고급 브랜치 관리

### 특정 커밋에서 실험

```bash
# 버그가 언제 도입되었는지 확인
git bisect start
git bisect bad HEAD
git bisect good v1.0.0

# 각 커밋을 Worktree로 테스트
git bisect run sh -c '
  COMMIT=$(git rev-parse HEAD)
  git worktree add --detach /tmp/bisect-$COMMIT
  cd /tmp/bisect-$COMMIT
  npm test
  RESULT=$?
  cd -
  git worktree remove /tmp/bisect-$COMMIT
  exit $RESULT
'
```

### 브랜치 비교 도구

```bash
#!/bin/bash
# compare-branches.sh

BRANCH1=$1
BRANCH2=$2

# 두 브랜치를 Worktree로 생성
git worktree add /tmp/compare-$BRANCH1 $BRANCH1
git worktree add /tmp/compare-$BRANCH2 $BRANCH2

# 비교 도구 실행
code --diff /tmp/compare-$BRANCH1 /tmp/compare-$BRANCH2

# 정리 (사용자가 닫으면)
read -p "Press enter to cleanup..."
git worktree remove /tmp/compare-$BRANCH1
git worktree remove /tmp/compare-$BRANCH2
```

## 10. 팀 협업 패턴

### 코드 리뷰 워크플로우

```bash
# 1. PR 브랜치를 Worktree로 체크아웃
git fetch origin pull/123/head:pr-123
git worktree add ../myapp-pr123 pr-123

# 2. 리뷰 스크립트
cd ../myapp-pr123
npm install
npm test
npm run lint

# 3. 로컬에서 수정 제안
vim src/component.js
git commit -m "review: Suggested improvement"
git push origin pr-123

# 4. 리뷰 완료
cd ../myapp
git worktree remove ../myapp-pr123
git branch -d pr-123
```

### 페어 프로그래밍

```bash
# 개발자 A의 작업
cd ~/projects/app-alice
git checkout feature-new-ui

# 개발자 B도 같은 브랜치 작업 (Worktree로)
cd ~/projects/app
git worktree add ../app-bob feature-new-ui
# 오류! 브랜치가 이미 사용 중

# 해결: 별도 브랜치에서 작업 후 머지
git worktree add -b bob/feature-new-ui ../app-bob feature-new-ui
```

## 11. 성능 최적화

### Sparse Checkout과 함께 사용

```bash
# 대용량 레포에서 특정 디렉토리만
git worktree add --no-checkout ../app-frontend main
cd ../app-frontend

git sparse-checkout init --cone
git sparse-checkout set src/frontend
git checkout main
```

### Shallow Clone 최적화

```bash
# 메인 저장소를 shallow clone
git clone --depth 1 https://github.com/company/app.git
cd app

# Worktree도 shallow하게
git worktree add --detach ../app-test HEAD
```

## 12. 모니터링 및 디버깅

### Worktree 상태 확인

```bash
# 상세 정보
git worktree list --porcelain

# 커스텀 포맷
git worktree list | awk '{
  printf "%-40s %-10s %s\n", $1, $2, $3
}' | column -t
```

### 문제 Worktree 찾기

```bash
# 변경사항이 있는 Worktree 찾기
git worktree list | while read -r path rest; do
  if [ -d "$path" ]; then
    cd "$path"
    if [ -n "$(git status --porcelain)" ]; then
      echo "Uncommitted changes in: $path"
    fi
  fi
done
```

## 고급 팁

### 1. 환경별 설정

```bash
# 개발/스테이징/프로덕션 환경
git worktree add ../app-dev develop
git worktree add ../app-staging staging
git worktree add ../app-prod main

# 각 환경별 .env 파일
cp .env.development ../app-dev/.env
cp .env.staging ../app-staging/.env
cp .env.production ../app-prod/.env
```

### 2. 데이터베이스 마이그레이션 테스트

```bash
# 마이그레이션 테스트용 Worktree
git worktree add ../app-migration feature-db-migration

cd ../app-migration
docker-compose up -d postgres-test
npm run migrate:up
npm test

# 실패하면 롤백 테스트
npm run migrate:down
```

### 3. 문서 사이트 빌드

```bash
# docs 브랜ch를 별도로 관리
git worktree add ../app-docs gh-pages

cd ../app-docs
# 메인 프로젝트에서 문서 생성
cd ../app
npm run docs:generate

# docs 브랜치에 복사
cp -r docs/dist/* ../app-docs/
cd ../app-docs
git add .
git commit -m "docs: Update documentation"
git push origin gh-pages
```

## 다음 단계

- [자주 발생하는 문제](./04-common-issues.md)에서 문제 해결 방법 확인
- [실습 예제](../examples/practical-scenarios.md)로 실전 연습

---

**핵심 요약**
- Worktree 잠금으로 안전하게 관리
- 임시 Worktree로 빠른 테스트
- 스크립트로 자동화하여 효율성 향상
- CI/CD 파이프라인에 통합 가능

---

## 문서 네비게이션

← [이전: 기본 사용법](./02-basic-usage.md) | **다음:** [자주 발생하는 문제](./04-common-issues.md) →
