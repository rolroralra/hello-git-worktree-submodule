# 실전 시나리오와 실습 예제

## 시나리오 1: 공통 UI 라이브러리 관리 (Submodule)

### 배경

회사에서 여러 프로젝트(웹, 어드민, 모바일 웹)에서 사용하는 공통 UI 컴포넌트 라이브러리를 관리해야 합니다.

### 구조 설계

```
repositories/
├── ui-components/          # 공통 컴포넌트 저장소
│   ├── Button/
│   ├── Input/
│   └── Modal/
├── web-app/                # 웹 애플리케이션
│   └── libs/
│       └── ui-components/  ← Submodule
├── admin-app/              # 어드민 애플리케이션
│   └── libs/
│       └── ui-components/  ← Submodule
└── mobile-web/             # 모바일 웹
    └── libs/
        └── ui-components/  ← Submodule
```

### 실습: 단계별 구현

#### 1. UI 컴포넌트 저장소 생성

```bash
# 1. 공통 컴포넌트 저장소 생성
mkdir ui-components
cd ui-components
git init
git remote add origin https://github.com/company/ui-components.git

# 2. 기본 컴포넌트 추가
mkdir -p src/components/Button
cat > src/components/Button/index.js << 'EOF'
export default function Button({ children, onClick }) {
  return <button onClick={onClick}>{children}</button>;
}
EOF

cat > package.json << 'EOF'
{
  "name": "@company/ui-components",
  "version": "1.0.0",
  "main": "src/index.js"
}
EOF

# 3. 커밋 및 푸시
git add .
git commit -m "feat: Add Button component"
git push origin main
```

#### 2. 웹 앱에 Submodule로 추가

```bash
# 1. 웹 앱 디렉토리
cd ../web-app

# 2. Submodule 추가
git submodule add https://github.com/company/ui-components.git libs/ui-components

# 3. 커밋
git add .gitmodules libs/ui-components
git commit -m "feat: Add ui-components as submodule"

# 4. 컴포넌트 사용
# src/App.js
cat > src/App.js << 'EOF'
import Button from '../libs/ui-components/src/components/Button';

function App() {
  return <Button onClick={() => alert('Clicked!')}>Click Me</Button>;
}
EOF
```

#### 3. 어드민 앱과 모바일 웹에도 추가

```bash
# 어드민 앱
cd ../admin-app
git submodule add https://github.com/company/ui-components.git libs/ui-components
git commit -m "feat: Add ui-components as submodule"

# 모바일 웹
cd ../mobile-web
git submodule add https://github.com/company/ui-components.git libs/ui-components
git commit -m "feat: Add ui-components as submodule"
```

#### 4. UI 컴포넌트 업데이트

```bash
# 1. UI 컴포넌트 저장소에서 수정
cd ../ui-components
git checkout main

# 2. 새 컴포넌트 추가
mkdir -p src/components/Input
cat > src/components/Input/index.js << 'EOF'
export default function Input({ value, onChange, placeholder }) {
  return <input value={value} onChange={onChange} placeholder={placeholder} />;
}
EOF

# 3. 버전 업데이트
npm version patch  # 1.0.0 -> 1.0.1

# 4. 커밋 및 푸시
git add .
git commit -m "feat: Add Input component"
git push origin main
```

#### 5. 모든 앱에 업데이트 반영

```bash
# 웹 앱
cd ../web-app
git submodule update --remote libs/ui-components
git add libs/ui-components
git commit -m "chore: Update ui-components to v1.0.1"
git push origin main

# 어드민 앱
cd ../admin-app
git submodule update --remote libs/ui-components
git add libs/ui-components
git commit -m "chore: Update ui-components to v1.0.1"
git push origin main

# 모바일 웹
cd ../mobile-web
git submodule update --remote libs/ui-components
git add libs/ui-components
git commit -m "chore: Update ui-components to v1.0.1"
git push origin main
```

### 자동화 스크립트

```bash
#!/bin/bash
# update-all-ui-components.sh

PROJECTS=("web-app" "admin-app" "mobile-web")

for project in "${PROJECTS[@]}"; do
  echo "Updating $project..."
  cd "../$project"
  git checkout main
  git pull origin main
  git submodule update --remote libs/ui-components
  git add libs/ui-components
  git commit -m "chore: Update ui-components to latest" || echo "No changes"
  git push origin main
  cd -
done

echo "All projects updated!"
```

---

## 시나리오 2: 동시 다발적 기능 개발 (Worktree)

### 배경

한 프로젝트에서 3개의 큰 기능을 동시에 개발해야 합니다:
- 사용자 인증 (feature-auth)
- 결제 시스템 (feature-payment)
- 알림 기능 (feature-notification)

각 기능은 독립적이며, 빌드 테스트와 코드 리뷰를 병렬로 진행해야 합니다.

### 실습: 단계별 구현

#### 1. 프로젝트 구조 설정

```bash
# 1. 메인 저장소 클론
git clone https://github.com/company/api-server.git
cd api-server

# 2. 각 기능별 Worktree 생성
git worktree add -b feature-auth ../api-auth main
git worktree add -b feature-payment ../api-payment main
git worktree add -b feature-notification ../api-notification main

# 3. 구조 확인
cd ..
ls
# api-server/          ← 메인 (main 브랜치)
# api-auth/            ← 인증 기능
# api-payment/         ← 결제 기능
# api-notification/    ← 알림 기능
```

#### 2. VSCode Workspace 설정

```bash
cat > ~/projects/api-workspace.code-workspace << 'EOF'
{
  "folders": [
    {
      "path": "api-server",
      "name": "🏠 Main"
    },
    {
      "path": "api-auth",
      "name": "🔐 Authentication"
    },
    {
      "path": "api-payment",
      "name": "💳 Payment"
    },
    {
      "path": "api-notification",
      "name": "🔔 Notification"
    }
  ],
  "settings": {
    "files.exclude": {
      "**/node_modules": true
    }
  }
}
EOF

# Workspace 열기
code ~/projects/api-workspace.code-workspace
```

#### 3. 각 기능 개발

**인증 기능 개발:**
```bash
cd ~/projects/api-auth

# 코드 작성
mkdir -p src/auth
cat > src/auth/controller.js << 'EOF'
export async function login(req, res) {
  const { username, password } = req.body;
  // 로그인 로직...
  res.json({ token: 'abc123' });
}
EOF

# 테스트
npm test -- auth

# 커밋
git add .
git commit -m "feat: Implement user authentication"
git push origin feature-auth
```

**결제 기능 개발 (동시에):**
```bash
cd ~/projects/api-payment

# 코드 작성
mkdir -p src/payment
cat > src/payment/controller.js << 'EOF'
export async function processPayment(req, res) {
  const { amount, method } = req.body;
  // 결제 로직...
  res.json({ success: true, transactionId: 'txn123' });
}
EOF

# 테스트
npm test -- payment

# 커밋
git add .
git commit -m "feat: Implement payment processing"
git push origin feature-payment
```

**알림 기능 개발 (동시에):**
```bash
cd ~/projects/api-notification

# 코드 작성
mkdir -p src/notification
cat > src/notification/controller.js << 'EOF'
export async function sendNotification(req, res) {
  const { userId, message } = req.body;
  // 알림 로직...
  res.json({ success: true, notificationId: 'notif123' });
}
EOF

# 테스트
npm test -- notification

# 커밋
git add .
git commit -m "feat: Implement notification system"
git push origin feature-notification
```

#### 4. 긴급 핫픽스 처리

```bash
# 갑자기 프로덕션 버그 발견!
cd ~/projects/api-server

# 핫픽스 Worktree 생성
git worktree add -b hotfix/critical-bug ../api-hotfix main

cd ../api-hotfix

# 버그 수정
vim src/database/connection.js
git add .
git commit -m "fix: Database connection timeout"

# 테스트 및 배포
npm test
git push origin hotfix/critical-bug

# main에 머지
git checkout main
git merge hotfix/critical-bug
git push origin main

# 모든 기능 브랜치에도 머지
cd ../api-auth
git merge main

cd ../api-payment
git merge main

cd ../api-notification
git merge main

# 핫픽스 Worktree 제거
cd ../api-server
git worktree remove ../api-hotfix
git branch -d hotfix/critical-bug
```

#### 5. 코드 리뷰 및 병합

```bash
# PR 생성 (GitHub CLI 사용)
cd ~/projects/api-auth
gh pr create --title "feat: User Authentication" --body "Implements JWT-based auth"

cd ~/projects/api-payment
gh pr create --title "feat: Payment Processing" --body "Stripe integration"

cd ~/projects/api-notification
gh pr create --title "feat: Notification System" --body "Push notifications"

# 리뷰 후 머지
cd ~/projects/api-server
git checkout main
git pull origin main

# Worktree 정리
git worktree remove ../api-auth
git worktree remove ../api-payment
git worktree remove ../api-notification

# 로컬 브랜치 정리
git branch -d feature-auth
git branch -d feature-payment
git branch -d feature-notification
```

---

## 시나리오 3: Submodule + Worktree 함께 사용

### 배경

마이크로서비스 아키텍처에서:
- 공통 라이브러리는 Submodule로 관리
- 각 서비스는 Worktree로 병렬 개발

### 구조

```
microservices/
├── shared-lib/           # 공통 라이브러리 (Submodule)
├── main-repo/            # 메인 저장소
│   ├── auth-service/
│   │   └── lib/          ← shared-lib Submodule
│   ├── payment-service/
│   │   └── lib/          ← shared-lib Submodule
│   └── notification-service/
│       └── lib/          ← shared-lib Submodule
├── main-auth/            # Worktree (auth-service 개발)
│   └── lib/              ← shared-lib Submodule
└── main-payment/         # Worktree (payment-service 개발)
    └── lib/              ← shared-lib Submodule
```

### 실습

#### 1. 공통 라이브러리 설정

```bash
# 1. 공통 라이브러리 생성
mkdir shared-lib
cd shared-lib
git init
git remote add origin https://github.com/company/shared-lib.git

# 2. 유틸리티 추가
mkdir -p src/utils
cat > src/utils/logger.js << 'EOF'
export function log(message) {
  console.log(`[${new Date().toISOString()}] ${message}`);
}
EOF

git add .
git commit -m "feat: Add logger utility"
git push origin main
```

#### 2. 메인 저장소에 서비스 추가

```bash
cd ..
mkdir main-repo
cd main-repo
git init
git remote add origin https://github.com/company/main-repo.git

# 인증 서비스
mkdir -p auth-service/src
git submodule add https://github.com/company/shared-lib.git auth-service/lib

cat > auth-service/src/index.js << 'EOF'
import { log } from '../lib/src/utils/logger.js';

export function startAuthService() {
  log('Auth service started');
}
EOF

# 결제 서비스
mkdir -p payment-service/src
git submodule add https://github.com/company/shared-lib.git payment-service/lib

cat > payment-service/src/index.js << 'EOF'
import { log } from '../lib/src/utils/logger.js';

export function startPaymentService() {
  log('Payment service started');
}
EOF

git add .
git commit -m "feat: Add services with shared lib"
git push origin main
```

#### 3. Worktree로 병렬 개발

```bash
# 인증 서비스 개발용 Worktree
git worktree add -b feature/auth-improvements ../main-auth main

cd ../main-auth
git submodule update --init --recursive

# 개발
vim auth-service/src/index.js
git commit -am "feat: Improve auth service"

# 결제 서비스 개발용 Worktree
cd ../main-repo
git worktree add -b feature/payment-stripe ../main-payment main

cd ../main-payment
git submodule update --init --recursive

# 개발
vim payment-service/src/index.js
git commit -am "feat: Add Stripe integration"
```

#### 4. 공통 라이브러리 업데이트

```bash
# 공통 라이브러리 수정
cd ../shared-lib
git checkout main

# 새 기능 추가
cat > src/utils/validator.js << 'EOF'
export function validateEmail(email) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
EOF

git add .
git commit -m "feat: Add email validator"
git push origin main

# 모든 Worktree에 반영
cd ../main-auth
git submodule update --remote auth-service/lib
git add auth-service/lib
git commit -m "chore: Update shared lib"

cd ../main-payment
git submodule update --remote payment-service/lib
git add payment-service/lib
git commit -m "chore: Update shared lib"
```

---

## 연습 문제

### 문제 1: Submodule 실습

1. `my-lib`이라는 저장소를 생성하고 간단한 유틸리티 함수 추가
2. `my-app`이라는 저장소에 `my-lib`을 Submodule로 추가
3. `my-lib`에 새 함수 추가 후 `my-app`에 업데이트 반영
4. `my-app`을 클론했을 때 Submodule도 자동으로 가져오는 명령어 작성

<details>
<summary>정답 보기</summary>

```bash
# 1. my-lib 생성
mkdir my-lib && cd my-lib
git init
echo "export function hello() { return 'Hello'; }" > utils.js
git add . && git commit -m "feat: Add hello function"
git remote add origin <my-lib-url>
git push origin main

# 2. my-app에 Submodule 추가
cd ../my-app
git submodule add <my-lib-url> lib/my-lib
git commit -m "feat: Add my-lib as submodule"

# 3. my-lib 업데이트
cd ../my-lib
echo "export function goodbye() { return 'Goodbye'; }" >> utils.js
git commit -am "feat: Add goodbye function"
git push origin main

# my-app에 반영
cd ../my-app
git submodule update --remote lib/my-lib
git add lib/my-lib
git commit -m "chore: Update my-lib"

# 4. 클론 명령어
git clone --recurse-submodules <my-app-url>
```
</details>

### 문제 2: Worktree 실습

1. `feature-a` 브랜치를 위한 Worktree 생성
2. `feature-b` 브랜치를 위한 Worktree 생성
3. 두 Worktree에서 동시에 작업 후 각각 커밋
4. 핫픽스를 위한 임시 Worktree 생성 후 작업 완료 후 제거
5. 모든 Worktree 정리

<details>
<summary>정답 보기</summary>

```bash
# 1-2. Worktree 생성
git worktree add -b feature-a ../project-a main
git worktree add -b feature-b ../project-b main

# 3. 동시 작업
cd ../project-a
echo "Feature A" > feature-a.txt
git add . && git commit -m "feat: Add feature A"

cd ../project-b
echo "Feature B" > feature-b.txt
git add . && git commit -m "feat: Add feature B"

# 4. 핫픽스
cd ../project
git worktree add -b hotfix ../project-hotfix main
cd ../project-hotfix
echo "Fix" > fix.txt
git add . && git commit -m "fix: Critical fix"
cd ../project
git worktree remove ../project-hotfix

# 5. 정리
git worktree remove ../project-a
git worktree remove ../project-b
git branch -d feature-a feature-b hotfix
```
</details>

### 문제 3: 통합 실습

공통 설정 파일을 Submodule로 관리하면서, 3개의 마이크로서비스를 Worktree로 동시 개발하는 환경 구축

<details>
<summary>정답 보기</summary>

```bash
# 1. 공통 설정 저장소
mkdir shared-config && cd shared-config
git init
echo '{"db": "localhost"}' > config.json
git add . && git commit -m "feat: Add base config"
git remote add origin <shared-config-url>
git push origin main

# 2. 메인 저장소
cd ..
mkdir services && cd services
git init
mkdir -p service-a service-b service-c

# 각 서비스에 Submodule 추가
git submodule add <shared-config-url> service-a/config
git submodule add <shared-config-url> service-b/config
git submodule add <shared-config-url> service-c/config
git commit -m "feat: Add services with shared config"
git remote add origin <services-url>
git push origin main

# 3. Worktree로 병렬 개발
git worktree add -b dev/service-a ../services-a main
git worktree add -b dev/service-b ../services-b main
git worktree add -b dev/service-c ../services-c main

# 4. 각 Worktree에서 Submodule 초기화
cd ../services-a && git submodule update --init --recursive
cd ../services-b && git submodule update --init --recursive
cd ../services-c && git submodule update --init --recursive
```
</details>

---

## 다음 단계

이 실습을 완료했다면:
1. 실제 프로젝트에 적용해보기
2. 팀원들과 워크플로우 공유
3. CI/CD 파이프라인에 통합

**축하합니다! 🎉**
Git Submodule과 Worktree를 마스터했습니다!
