# Git Submodule 기본 사용법

## 1. Submodule 추가하기

### 기본 명령어

```bash
git submodule add <저장소-URL> <경로>
```

### 실습 예제

```bash
# 1. 프로젝트 디렉토리로 이동
cd my-project

# 2. Submodule 추가
git submodule add https://github.com/example/utils.git libs/utils

# 3. 생성된 파일 확인
ls -la

# 결과:
# .gitmodules  ← Submodule 정보 파일
# libs/utils/  ← 실제 Submodule 디렉토리
```

### 무슨 일이 일어났나요?

```bash
# .gitmodules 파일이 생성됨
cat .gitmodules
```

```ini
[submodule "libs/utils"]
    path = libs/utils
    url = https://github.com/example/utils.git
```

```bash
# Git 상태 확인
git status
```

```
Changes to be committed:
  new file:   .gitmodules
  new file:   libs/utils
```

### 커밋하기

```bash
# Submodule 추가를 커밋
git add .gitmodules libs/utils
git commit -m "feat: Add utils library as submodule"

# 원격 저장소에 푸시
git push origin main
```

## 2. Submodule이 포함된 저장소 클론하기

### 방법 1: 한 번에 클론하기 (권장)

```bash
# --recurse-submodules 옵션 사용
git clone --recurse-submodules https://github.com/yourname/my-project.git
```

이 방법이 **가장 간단**합니다!

### 방법 2: 단계별로 클론하기

```bash
# 1. 메인 저장소만 클론
git clone https://github.com/yourname/my-project.git
cd my-project

# 2. Submodule 디렉토리 확인 (비어있음!)
ls libs/utils/
# (출력 없음 - 빈 디렉토리)

# 3. Submodule 초기화
git submodule init

# 4. Submodule 내용 가져오기
git submodule update
```

### 방법 3: 이미 클론한 경우

```bash
# 메인 저장소를 이미 클론한 상태에서
cd my-project

# Submodule 초기화 및 업데이트를 한 번에
git submodule update --init --recursive
```

## 3. Submodule 업데이트하기

### 시나리오: Submodule이 업데이트되었을 때

다른 팀원이 Submodule을 최신 버전으로 업데이트했습니다.

```bash
# 1. 메인 프로젝트 변경사항 가져오기
git pull origin main

# 2. Submodule도 업데이트
git submodule update --remote
```

### Submodule을 최신 커밋으로 업데이트

```bash
# 특정 Submodule을 최신 버전으로
git submodule update --remote libs/utils

# 모든 Submodule을 최신 버전으로
git submodule update --remote --merge
```

### 변경사항 확인 및 커밋

```bash
# Submodule 업데이트 후 상태 확인
git status

# 출력:
# modified:   libs/utils (new commits)

# 업데이트를 커밋
git add libs/utils
git commit -m "chore: Update utils submodule to latest version"
git push origin main
```

## 4. Submodule 상태 확인하기

### 기본 확인

```bash
# Submodule 목록 보기
git submodule status

# 출력 예시:
# abc1234 libs/utils (v1.2.3)
# def5678 libs/common (v2.0.1)
```

### 상세 정보 확인

```bash
# Submodule 요약 정보
git submodule summary

# 각 Submodule의 원격 URL 확인
git config --file .gitmodules --list

# 특정 Submodule 정보
git submodule status libs/utils
```

## 5. Submodule 내에서 작업하기

### Submodule로 이동

```bash
# Submodule 디렉토리로 이동
cd libs/utils

# 현재 브랜치 확인 (보통 Detached HEAD 상태)
git branch
# * (HEAD detached at abc1234)
```

### 브랜치 체크아웃

```bash
# main 브랜ch로 전환
git checkout main

# 최신 변경사항 가져오기
git pull origin main
```

### 메인 프로젝트에 반영

```bash
# 메인 프로젝트 디렉토리로 돌아가기
cd ../..

# Submodule 변경사항 확인
git status
# modified:   libs/utils (new commits)

# 커밋하기
git add libs/utils
git commit -m "chore: Update utils to include new features"
git push origin main
```

## 6. 일상적인 작업 흐름

### 매일 아침 시작할 때

```bash
# 1. 메인 프로젝트 업데이트
git pull origin main

# 2. Submodule도 함께 업데이트
git submodule update --init --recursive

# 이제 작업 시작!
```

### 작업 중

```bash
# Submodule 변경사항이 있는지 확인
git submodule foreach git status

# 특정 Submodule 업데이트
cd libs/utils
git pull origin main
cd ../..

# 메인 프로젝트에 반영
git add libs/utils
git commit -m "chore: Update utils submodule"
```

### 퇴근 전

```bash
# 모든 변경사항 커밋 및 푸시
git push origin main
```

## 7. 실전 예제

### 예제 1: React 프로젝트에 공통 컴포넌트 추가

```bash
# 1. React 프로젝트 디렉토리
cd my-react-app

# 2. 공통 컴포넌트를 Submodule로 추가
git submodule add https://github.com/company/react-components.git src/components/shared

# 3. 커밋
git add .gitmodules src/components/shared
git commit -m "feat: Add shared React components as submodule"

# 4. 컴포넌트 사용
# src/App.js
import Button from './components/shared/Button';
```

### 예제 2: 설정 파일 공유

```bash
# 1. Node.js 프로젝트
cd backend-service

# 2. 공통 설정 파일 추가
git submodule add https://github.com/company/config.git config/shared

# 3. 설정 사용
# src/index.js
const sharedConfig = require('../config/shared/database.json');
```

### 예제 3: 문서 사이트에 API 스펙 포함

```bash
# 1. 문서 저장소
cd docs-website

# 2. API 스펙을 Submodule로 추가
git submodule add https://github.com/company/api-specs.git content/api

# 3. 문서 빌드 시 API 스펙 자동 포함
npm run build
```

## 자주 사용하는 명령어 정리

| 명령어 | 설명 |
|--------|------|
| `git submodule add <URL> <PATH>` | Submodule 추가 |
| `git clone --recurse-submodules <URL>` | Submodule 포함 클론 |
| `git submodule init` | Submodule 초기화 |
| `git submodule update` | Submodule 업데이트 |
| `git submodule update --remote` | 최신 버전으로 업데이트 |
| `git submodule status` | Submodule 상태 확인 |
| `git submodule foreach <명령어>` | 모든 Submodule에 명령 실행 |

## 체크리스트

새로운 팀원을 위한 체크리스트:

- [ ] 저장소를 `--recurse-submodules` 옵션으로 클론했나요?
- [ ] `.gitmodules` 파일을 확인했나요?
- [ ] Submodule 디렉토리가 비어있지 않나요?
- [ ] `git submodule status`로 상태를 확인했나요?
- [ ] 각 Submodule이 어떤 역할을 하는지 이해했나요?

## 다음 단계

기본 사용법을 익혔다면:
1. [고급 사용법](./03-advanced-usage.md)에서 더 복잡한 시나리오 학습
2. [자주 발생하는 문제](./04-common-issues.md)에서 문제 해결 방법 확인

---

**핵심 기억할 점**
- 클론할 때는 `--recurse-submodules` 사용
- 업데이트할 때는 `git submodule update` 실행
- Submodule 변경 후 메인 프로젝트도 커밋 필요

---

## 문서 네비게이션

← [이전: 개념 소개](./01-introduction.md) | **다음:** [고급 사용법](./03-advanced-usage.md) →
