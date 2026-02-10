# Git Worktree 자주 발생하는 문제

## 1. 같은 브랜치를 여러 Worktree에서 사용

### 증상

```bash
cd ~/projects/app
git checkout main

git worktree add ../app-hotfix main
# fatal: 'main' is already checked out at '/Users/you/projects/app'
```

### 원인

Git은 한 브랜치를 동시에 여러 Worktree에서 체크아웃하는 것을 방지합니다.

### 해결 방법

#### 방법 1: 다른 브랜치 사용

```bash
# main에서 새 브랜치 생성
git worktree add -b hotfix-branch ../app-hotfix main
```

#### 방법 2: Detached HEAD 사용 (읽기 전용)

```bash
# 브랜치 없이 커밋만 체크아웃
git worktree add --detach ../app-hotfix main
```

#### 방법 3: 강제로 허용 (비추천)

```bash
# 위험! 동일한 브랜치를 여러 곳에서 수정하면 충돌 가능
git worktree add --force ../app-hotfix main
```

### 예방법

```bash
# 각 Worktree에 고유한 브랜치 할당
git worktree add -b feature-auth ../app-auth main
git worktree add -b feature-payment ../app-payment main
```

## 2. Worktree 디렉토리 삭제 후 문제

### 증상

```bash
# 실수로 디렉토리 삭제
rm -rf ../app-hotfix

# Git은 여전히 Worktree가 있다고 생각
git worktree list
# /Users/you/projects/app         abc1234 [main]
# /Users/you/projects/app-hotfix  def5678 [hotfix]  ← 실제로는 없음!

# 같은 이름으로 다시 생성 시도
git worktree add ../app-hotfix hotfix
# fatal: '/Users/you/projects/app-hotfix' already exists
```

### 원인

Git의 Worktree 메타데이터가 실제 디렉토리와 동기화되지 않았습니다.

### 해결 방법

#### 방법 1: Prune 사용 (권장)

```bash
# 삭제된 Worktree 정리
git worktree prune

# 확인
git worktree list
# /Users/you/projects/app  abc1234 [main]
```

#### 방법 2: 수동 제거

```bash
# Worktree 강제 제거
git worktree remove --force ../app-hotfix

# 또는 .git/worktrees 직접 삭제
rm -rf .git/worktrees/app-hotfix
```

### 예방법

```bash
# 항상 Git 명령어로 제거
git worktree remove ../app-hotfix

# rm 대신 항상 git worktree remove 사용!
```

## 3. 잠긴 Worktree

### 증상

```bash
git worktree remove ../app-backup
# error: Worktree is locked
```

### 원인

Worktree가 `lock`되어 있어서 보호되고 있습니다.

### 해결 방법

```bash
# 1. 잠금 해제
git worktree unlock ../app-backup

# 2. 제거
git worktree remove ../app-backup
```

### 잠금 상태 확인

```bash
# 잠긴 Worktree 찾기
git worktree list
# /Users/you/projects/app-backup  abc1234 [main] locked

# 잠금 이유 확인
cat .git/worktrees/app-backup/locked
# External drive - do not prune
```

## 4. Worktree 경로 이동 문제

### 증상

```bash
# Worktree를 다른 위치로 이동
mv ../app-hotfix ../new-location/app-hotfix

# Git은 찾을 수 없음
git worktree list
# /Users/you/projects/app-hotfix  abc1234 [hotfix] (error)

cd ../new-location/app-hotfix
git status
# fatal: not a git repository
```

### 원인

Worktree는 절대 경로로 참조되므로, 이동하면 연결이 끊어집니다.

### 해결 방법

#### 방법 1: 제거 후 재생성 (권장)

```bash
# 1. 변경사항 커밋
cd ../new-location/app-hotfix
git add .
git commit -m "WIP: save work"
git push origin hotfix

# 2. 기존 Worktree 제거
cd ~/projects/app
git worktree prune

# 3. 새 위치에 재생성
git worktree add ../new-location/app-hotfix hotfix
```

#### 방법 2: 수동으로 경로 수정

```bash
# .git 파일 수정 (고급 사용자만)
cd ../new-location/app-hotfix
vim .git
# gitdir: /Users/you/projects/app/.git/worktrees/app-hotfix

# .git/worktrees/app-hotfix/gitdir 수정
vim ~/projects/app/.git/worktrees/app-hotfix/gitdir
# /Users/you/new-location/app-hotfix/.git
```

## 5. 변경사항이 있는 Worktree 제거

### 증상

```bash
git worktree remove ../app-hotfix
# error: Worktree contains modified or untracked files, use --force to delete it
```

### 원인

Worktree에 커밋되지 않은 변경사항이 있습니다.

### 해결 방법

#### 방법 1: 변경사항 커밋

```bash
cd ../app-hotfix
git add .
git commit -m "fix: Save changes before removing worktree"
git push origin hotfix

cd ../app
git worktree remove ../app-hotfix
```

#### 방법 2: 변경사항 Stash

```bash
cd ../app-hotfix
git stash save "WIP: work in progress"
# 나중에 다른 Worktree에서 적용
cd ../app
git stash pop

# Worktree 제거
git worktree remove ../app-hotfix
```

#### 방법 3: 강제 제거 (주의!)

```bash
# 변경사항을 포기하고 제거
git worktree remove --force ../app-hotfix
```

## 6. 디스크 공간 부족

### 증상

```bash
df -h
# Filesystem      Size   Used  Avail Capacity
# /dev/disk1     500Gi  480Gi   20Gi    96%

# Worktree가 많아서 디스크 가득 참
git worktree list
# (수십 개의 Worktree...)
```

### 원인

너무 많은 Worktree를 생성하고 정리하지 않았습니다.

### 해결 방법

#### 불필요한 Worktree 제거

```bash
# 모든 Worktree 확인
git worktree list

# 필요 없는 것 제거
git worktree remove ../app-old-feature
git worktree remove ../app-completed-task

# 한 번에 여러 개 제거
for dir in ../app-old-*; do
  git worktree remove "$dir"
done
```

#### node_modules 정리

```bash
# 각 Worktree의 node_modules 삭제
find ../app-* -name "node_modules" -type d -exec rm -rf {} +

# 또는 스크립트로
git worktree list | awk '{print $1}' | while read dir; do
  if [ -d "$dir/node_modules" ]; then
    echo "Removing: $dir/node_modules"
    rm -rf "$dir/node_modules"
  fi
done
```

## 7. Worktree에서 Push 실패

### 증상

```bash
cd ../app-hotfix
git push origin hotfix
# error: failed to push some refs to 'origin'
# hint: Updates were rejected because the tip of your current branch is behind
```

### 원인

원격 브랜치가 로컬보다 앞서 있습니다.

### 해결 방법

```bash
# 1. 최신 변경사항 가져오기
git fetch origin

# 2. 리베이스
git rebase origin/hotfix

# 또는 머지
git merge origin/hotfix

# 3. 다시 푸시
git push origin hotfix
```

## 8. 브랜치 이름 충돌

### 증상

```bash
git worktree add -b hotfix ../app-hotfix main
# fatal: A branch named 'hotfix' already exists.
```

### 원인

같은 이름의 브랜치가 이미 존재합니다.

### 해결 방법

#### 방법 1: 다른 이름 사용

```bash
git worktree add -b hotfix-v2 ../app-hotfix main
```

#### 방법 2: 기존 브랜치 사용

```bash
# 기존 브랜치 체크아웃
git worktree add ../app-hotfix hotfix
```

#### 방법 3: 기존 브랜치 삭제 후 재생성

```bash
# 주의: 기존 브랜치 작업 손실 가능!
git branch -d hotfix  # 또는 -D (강제)
git worktree add -b hotfix ../app-hotfix main
```

## 9. Worktree에서 Submodule 문제

### 증상

```bash
git worktree add ../app-feature feature
cd ../app-feature
ls libs/
# (빈 디렉토리 - Submodule이 없음!)
```

### 원인

Worktree는 자동으로 Submodule을 초기화하지 않습니다.

### 해결 방법

```bash
# Worktree 생성 후 Submodule 초기화
cd ../app-feature
git submodule update --init --recursive

# 또는 Worktree 생성 시 자동화
git worktree add ../app-feature feature
cd ../app-feature
git submodule update --init --recursive
```

### 자동화 스크립트

```bash
#!/bin/bash
# create-worktree-with-submodules.sh

BRANCH=$1
PATH=$2

git worktree add "$PATH" "$BRANCH"
cd "$PATH"
git submodule update --init --recursive
cd -
```

## 10. Permission Denied 오류

### 증상

```bash
git worktree add ../app-hotfix hotfix
# fatal: could not create leading directories of '../app-hotfix'
# Permission denied
```

### 원인

디렉토리 생성 권한이 없습니다.

### 해결 방법

```bash
# 1. 상위 디렉토리 확인
ls -la ..

# 2. 권한 있는 위치에 생성
git worktree add ~/projects/app-hotfix hotfix

# 또는 sudo (비추천)
sudo git worktree add ../app-hotfix hotfix
```

## 트러블슈팅 체크리스트

문제 발생 시 순서대로 확인:

### 1. 기본 진단

```bash
# Worktree 목록
git worktree list

# 상세 정보
git worktree list --porcelain

# .git 디렉토리 확인
ls -la .git/worktrees/
```

### 2. 정리 작업

```bash
# 삭제된 Worktree 정리
git worktree prune -v

# 잠긴 Worktree 해제
git worktree unlock <path>

# 강제 제거
git worktree remove --force <path>
```

### 3. 재생성

```bash
# 문제 있는 Worktree 제거
git worktree remove <path>

# 다시 생성
git worktree add <path> <branch>
```

## 예방 가이드

### 좋은 습관

```bash
# ✅ 사용 후 항상 제거
git worktree remove ../app-temp

# ✅ 정기적으로 정리
git worktree prune

# ✅ 명확한 이름 사용
git worktree add ../app-feature-auth feature-auth

# ✅ 변경사항 커밋
cd ../app-hotfix
git commit -am "Work done"
```

### 나쁜 습관

```bash
# ❌ 디렉토리 직접 삭제
rm -rf ../app-hotfix

# ❌ 너무 많은 Worktree 방치
git worktree list  # 20개 이상...

# ❌ 변경사항 방치
# 여러 Worktree에 uncommitted changes

# ❌ 같은 브랜치 강제 체크아웃
git worktree add --force ../app2 main
```

## 유용한 명령어 모음

### 상태 확인

```bash
# 모든 Worktree의 상태
git worktree list | awk '{print $1}' | while read dir; do
  if [ -d "$dir" ]; then
    echo "=== $dir ==="
    cd "$dir"
    git status --short
    cd -
  fi
done
```

### 일괄 정리

```bash
# 모든 Worktree 제거 (메인 제외)
git worktree list | grep -v "$(git rev-parse --show-toplevel)" | \
  awk '{print $1}' | xargs -I {} git worktree remove {}

# 프롬프트와 함께
git worktree list | tail -n +2 | awk '{print $1}' | \
  xargs -I {} sh -c 'read -p "Remove {}? (y/n) " ans && [ "$ans" = "y" ] && git worktree remove {}'
```

### 건강 검사

```bash
#!/bin/bash
# check-worktrees.sh

echo "=== Worktree Health Check ==="

# 존재하지 않는 Worktree 찾기
git worktree list | while read path rest; do
  if [ ! -d "$path" ]; then
    echo "⚠️  Missing: $path"
  fi
done

# 변경사항 있는 Worktree
git worktree list | awk '{print $1}' | while read dir; do
  if [ -d "$dir" ]; then
    cd "$dir"
    if [ -n "$(git status --porcelain)" ]; then
      echo "⚠️  Uncommitted changes: $dir"
    fi
  fi
done

echo "=== Check Complete ==="
```

## 복구 방법

### 실수로 Worktree 삭제한 경우

```bash
# 1. reflog에서 커밋 찾기
git reflog

# 2. 새 Worktree에서 복구
git worktree add ../app-recovered hotfix
cd ../app-recovered
git reset --hard <커밋-해시>
```

### .git/worktrees 손상

```bash
# 백업
cp -r .git .git.backup

# 손상된 worktree 제거
rm -rf .git/worktrees/<손상된-이름>

# prune 실행
git worktree prune

# 필요시 재생성
git worktree add <path> <branch>
```

## 다음 단계

- [실습 예제](../examples/practical-scenarios.md)에서 실전 연습
- 팀 내 Worktree 사용 가이드라인 수립

---

**핵심 기억할 점**
- 같은 브랜치는 한 Worktree에서만
- 제거는 항상 `git worktree remove`
- 정기적으로 `git worktree prune`
- 변경사항은 커밋하고 제거

---

## 문서 네비게이션

← [이전: 고급 사용법](./03-advanced-usage.md)
