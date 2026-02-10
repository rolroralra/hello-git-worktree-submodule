# Git Submodule 자주 발생하는 문제

## 1. 빈 Submodule 디렉토리

### 증상

```bash
git clone https://github.com/example/project.git
cd project
ls libs/utils/
# (출력 없음 - 디렉토리가 비어있음!)
```

### 원인

Submodule은 자동으로 클론되지 않습니다.

### 해결 방법

#### 방법 1: 초기화 및 업데이트

```bash
git submodule init
git submodule update
```

#### 방법 2: 한 번에 해결

```bash
git submodule update --init --recursive
```

#### 방법 3: 처음부터 올바르게 클론

```bash
# 저장소 클론 시작 전에!
git clone --recurse-submodules https://github.com/example/project.git
```

### 예방법

팀 README에 클론 명령어 명시:

```markdown
## 설치 방법
\`\`\`bash
git clone --recurse-submodules https://github.com/example/project.git
\`\`\`
```

## 2. Detached HEAD 상태

### 증상

```bash
cd libs/utils
git branch
# * (HEAD detached at abc1234)
#   main
```

### 원인

Submodule은 기본적으로 특정 커밋을 체크아웃합니다 (브랜치가 아님).

### 해결 방법

#### 읽기 전용으로 사용 시 (문제 없음)

```bash
# 그냥 사용해도 됩니다!
# 파일을 읽거나 빌드만 하면 OK
```

#### Submodule 수정이 필요한 경우

```bash
# 1. 브랜치로 전환
cd libs/utils
git checkout main

# 2. 최신 변경사항 가져오기
git pull origin main

# 3. 작업 후 커밋
git add .
git commit -m "feat: Add new feature"
git push origin main

# 4. 메인 프로젝트로 돌아가서 반영
cd ../..
git add libs/utils
git commit -m "chore: Update utils submodule"
```

## 3. Submodule 충돌

### 증상

```bash
git pull origin main
# Auto-merging .gitmodules
# CONFLICT (content): Merge conflict in libs/utils
```

### 원인

두 명의 개발자가 같은 Submodule을 다른 커밋으로 업데이트했습니다.

### 해결 방법

```bash
# 1. 충돌 확인
git status
# both modified:   libs/utils

# 2. 원하는 버전 선택
# 우리 버전 (ours) 사용
git checkout --ours libs/utils
git add libs/utils

# 또는 그들 버전 (theirs) 사용
git checkout --theirs libs/utils
git add libs/utils

# 3. Submodule 업데이트
git submodule update libs/utils

# 4. 병합 완료
git commit -m "chore: Resolve submodule conflict"
```

### 수동으로 해결

```bash
# 1. Submodule로 이동
cd libs/utils

# 2. 원하는 커밋으로 체크아웃
git checkout abc1234  # 원하는 커밋 해시

# 3. 메인 프로젝트로 돌아가기
cd ../..

# 4. 커밋
git add libs/utils
git commit -m "chore: Resolve to specific commit"
```

## 4. 변경사항이 사라짐

### 증상

```bash
# Submodule에서 작업
cd libs/utils
# ... 파일 수정 ...

# 메인 프로젝트에서 업데이트 실행
cd ../..
git submodule update

# 다시 Submodule 확인하면 변경사항이 사라짐!
cd libs/utils
git status
# nothing to commit, working tree clean
```

### 원인

`git submodule update`는 메인 프로젝트가 가리키는 커밋으로 **강제** 체크아웃합니다.

### 해결 방법

#### 변경사항 복구 (가능한 경우)

```bash
cd libs/utils
git reflog
# abc1234 HEAD@{0}: checkout: moving to abc1234
# def5678 HEAD@{1}: commit: My changes  ← 여기!

# 복구
git checkout def5678
```

#### 예방법

```bash
# Submodule에서 작업 시 항상 커밋 및 푸시
cd libs/utils
git add .
git commit -m "feat: My changes"
git push origin main

# 메인 프로젝트에 반영
cd ../..
git add libs/utils
git commit -m "chore: Update utils"
```

## 5. 'reference is not a tree' 오류

### 증상

```bash
git submodule update
# error: reference is not a tree: abc1234
# fatal: not a valid object name: 'abc1234'
```

### 원인

메인 프로젝트가 참조하는 커밋이 Submodule 저장소에 없습니다.

### 해결 방법

```bash
# 1. Submodule 디렉토리로 이동
cd libs/utils

# 2. 원격 저장소에서 최신 정보 가져오기
git fetch origin

# 3. 특정 커밋 체크아웃 시도
git checkout abc1234

# 실패하면 최신 main 브랜치 사용
git checkout main
git pull origin main

# 4. 메인 프로젝트에 반영
cd ../..
git add libs/utils
git commit -m "fix: Update submodule to available commit"
```

## 6. 'Already exists in the index' 오류

### 증상

```bash
git submodule add https://github.com/example/lib.git libs/lib
# 'libs/lib' already exists in the index
```

### 원인

디렉토리가 이미 Git에 추적되고 있습니다.

### 해결 방법

```bash
# 1. 캐시에서 제거
git rm --cached libs/lib

# 2. 디렉토리 삭제 (필요한 경우 백업)
rm -rf libs/lib

# 3. Submodule 추가
git submodule add https://github.com/example/lib.git libs/lib
```

## 7. Permission Denied (SSH 키 문제)

### 증상

```bash
git submodule update --init
# Permission denied (publickey).
# fatal: Could not read from remote repository.
```

### 원인

SSH 키가 설정되지 않았거나 권한이 없습니다.

### 해결 방법

#### 방법 1: HTTPS로 변경

```bash
# .gitmodules 파일 수정
vim .gitmodules

# 변경 전:
# url = git@github.com:example/lib.git

# 변경 후:
# url = https://github.com/example/lib.git

# 설정 동기화
git submodule sync
git submodule update --init
```

#### 방법 2: SSH 키 추가

```bash
# SSH 키 생성 (없는 경우)
ssh-keygen -t ed25519 -C "your_email@example.com"

# 공개키 복사
cat ~/.ssh/id_ed25519.pub

# GitHub/GitLab에 SSH 키 등록 후
git submodule update --init
```

## 8. Submodule이 최신이 아님 경고

### 증상

```bash
git status
# On branch main
# Changes not staged for commit:
#   modified:   libs/utils (new commits)
```

### 원인

Submodule이 메인 프로젝트가 가리키는 커밋보다 앞서 있습니다.

### 해결 방법

#### 의도적인 경우 (Submodule 업데이트 반영)

```bash
git add libs/utils
git commit -m "chore: Update utils to latest version"
```

#### 실수인 경우 (원래 버전으로 되돌리기)

```bash
git submodule update libs/utils
```

## 9. 느린 클론 속도

### 증상

```bash
git clone --recurse-submodules https://github.com/example/big-project.git
# (매우 오래 걸림...)
```

### 원인

Submodule이 많거나 히스토리가 큽니다.

### 해결 방법

#### 방법 1: Shallow Clone

```bash
git clone --recurse-submodules --shallow-submodules --depth 1 \
  https://github.com/example/big-project.git
```

#### 방법 2: 병렬 다운로드

```bash
git clone --recurse-submodules --jobs 8 \
  https://github.com/example/big-project.git
```

#### 방법 3: 필요한 Submodule만 초기화

```bash
git clone https://github.com/example/big-project.git
cd big-project

# 특정 Submodule만 초기화
git submodule update --init libs/utils
```

## 10. 실수로 Submodule을 일반 디렉토리로 커밋

### 증상

```bash
# Submodule 대신 전체 파일이 커밋됨
git add libs/utils
git commit -m "Add utils"

# 나중에 확인하면 Submodule이 아닌 일반 폴더
git ls-tree HEAD libs/utils
# 040000 tree abc1234  libs/utils  ← Submodule이면 160000이어야 함!
```

### 해결 방법

```bash
# 1. 마지막 커밋 되돌리기
git reset HEAD~1

# 2. 디렉토리 제거
rm -rf libs/utils

# 3. Submodule로 올바르게 추가
git submodule add https://github.com/example/utils.git libs/utils
git commit -m "feat: Add utils as submodule"
```

## 트러블슈팅 체크리스트

문제가 발생했을 때 확인할 사항:

### 기본 확인

```bash
# 1. Submodule 상태 확인
git submodule status

# 2. .gitmodules 파일 확인
cat .gitmodules

# 3. Submodule 설정 확인
git config --list | grep submodule

# 4. Submodule 디렉토리 확인
ls -la libs/
```

### 고급 디버깅

```bash
# Submodule 상세 정보
git ls-tree HEAD | grep libs

# Submodule 원격 URL 확인
cd libs/utils
git remote -v
cd ../..

# Git 로그 확인
git log --oneline --graph --all -- libs/utils
```

## 예방 가이드

### 팀 협업 시 규칙

1. **문서화**: README에 Submodule 사용법 명시
2. **자동화**: CI/CD에서 자동 업데이트 설정
3. **알림**: Submodule 업데이트 시 팀에 공지
4. **테스트**: Submodule 변경 후 빌드 확인

### 개발자 체크리스트

- [ ] 클론 시 `--recurse-submodules` 사용
- [ ] Submodule 수정 후 메인 프로젝트 커밋
- [ ] Pull 후 `git submodule update` 실행
- [ ] Detached HEAD 상태 주의
- [ ] 정기적으로 `git submodule status` 확인

## 유용한 명령어 모음

```bash
# 모든 Submodule 강제 초기화
git submodule update --init --force --recursive

# Submodule 캐시 정리
git submodule foreach --recursive git clean -xfd

# 모든 Submodule을 최신 main으로
git submodule foreach 'git checkout main && git pull'

# Submodule 디버그 모드
GIT_TRACE=1 git submodule update --init
```

## 다음 단계

- [실습 예제](../examples/practical-scenarios.md)에서 실전 연습
- 팀 내 Submodule 사용 가이드라인 수립

---

**핵심 기억할 점**
- 문제의 80%는 초기화 및 업데이트 누락
- Detached HEAD는 정상이지만 수정 시 주의
- 항상 Submodule 변경을 메인 프로젝트에 커밋
- `git submodule status`로 상태 확인 습관화

---

## 문서 네비게이션

← [이전: 고급 사용법](./03-advanced-usage.md)
