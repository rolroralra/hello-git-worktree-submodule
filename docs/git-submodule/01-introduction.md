# Git Submodule 개념 소개

## Submodule이란?

Git Submodule은 **하나의 Git 저장소 안에 다른 Git 저장소를 포함**시킬 수 있는 기능입니다.

쉽게 말해, 여러분의 프로젝트 안에 다른 프로젝트를 "부품"처럼 끼워 넣을 수 있는 것입니다.

### 실생활 비유

레고 조립을 생각해보세요:
- **메인 프로젝트** = 큰 레고 작품 (예: 성)
- **Submodule** = 미리 만들어진 레고 부품 세트 (예: 문, 탑)

성을 만들 때마다 문과 탑을 처음부터 만들지 않고, 이미 완성된 부품을 가져다 쓰는 것과 같습니다.

## 언제 사용하나요?

### 1. 공통 라이브러리 관리

```
회사 프로젝트 구조:
├── frontend-app/
│   └── libs/
│       └── ui-components/  ← Submodule (공통 UI 컴포넌트)
├── admin-app/
│   └── libs/
│       └── ui-components/  ← 같은 Submodule
└── mobile-app/
    └── libs/
        └── ui-components/  ← 같은 Submodule
```

**장점**: UI 컴포넌트를 수정하면 모든 앱에 자동으로 반영 가능!

### 2. 외부 라이브러리 버전 고정

```bash
# npm install은 버전이 바뀔 수 있지만
# Submodule은 특정 커밋을 고정할 수 있습니다
my-project/
└── vendor/
    └── awesome-library/  ← v1.2.3 커밋에 고정
```

### 3. 대형 프로젝트 모듈화

```
enterprise-system/
├── auth-service/       ← Submodule (인증 서비스)
├── payment-service/    ← Submodule (결제 서비스)
├── notification-service/ ← Submodule (알림 서비스)
└── main-app/          ← 메인 애플리케이션
```

## Submodule의 핵심 개념

### 1. 독립적인 저장소

각 Submodule은 자체 Git 히스토리를 가집니다:

```
메인 저장소의 커밋 히스토리: A → B → C
Submodule의 커밋 히스토리:   X → Y → Z
```

### 2. 특정 커밋 참조

메인 프로젝트는 Submodule의 **특정 커밋**을 가리킵니다:

```
메인 프로젝트 (커밋 C)
  ↓
Submodule (커밋 Y를 참조)  ← Z가 아닌 Y!
```

### 3. .gitmodules 파일

Submodule 정보는 `.gitmodules` 파일에 저장됩니다:

```ini
[submodule "libs/ui-components"]
    path = libs/ui-components
    url = https://github.com/company/ui-components.git
```

## 장단점

### ✅ 장점

1. **코드 재사용성**: 같은 코드를 여러 프로젝트에서 사용
2. **버전 관리**: 각 Submodule의 버전을 독립적으로 관리
3. **모듈화**: 큰 프로젝트를 작은 단위로 분리
4. **권한 분리**: Submodule별로 다른 접근 권한 설정 가능

### ❌ 단점

1. **복잡성**: 초보자에게는 다소 복잡함
2. **추가 명령어**: `git submodule update` 등 추가 명령어 필요
3. **충돌 가능성**: 메인 프로젝트와 Submodule 간 버전 불일치
4. **느린 클론**: Submodule이 많으면 클론 속도 느려짐

## 대안 기술 비교

| 방법 | 장점 | 단점 |
|------|------|------|
| **Submodule** | 버전 고정, 독립적 관리 | 복잡함, 추가 명령어 |
| **Copy-Paste** | 간단함 | 동기화 어려움, 중복 코드 |
| **npm/pip** | 자동 관리 | 버전 충돌, 공개 필요 |
| **Monorepo** | 통합 관리 | 저장소 크기 증가 |

## 실제 사용 사례

### 사례 1: 테마 프레임워크

```bash
# WordPress 사이트에 테마를 Submodule로 추가
cd wp-content/themes/
git submodule add https://github.com/theme/awesome-theme.git

# 테마 업데이트 시
git submodule update --remote awesome-theme
```

### 사례 2: 공통 설정 파일

```bash
# 여러 마이크로서비스에서 공통 설정 사용
cd config/
git submodule add https://github.com/company/shared-config.git
```

### 사례 3: 문서 사이트

```bash
# API 문서를 실제 코드 저장소에서 가져오기
cd docs/api/
git submodule add https://github.com/company/api-server.git
```

## 작동 원리 이해하기

### 일반 파일 vs Submodule

```bash
# 일반 파일
my-project/
└── utils.js  ← 파일 내용이 저장됨

# Submodule
my-project/
└── libs/common/  ← 커밋 해시만 저장됨 (예: abc123)
```

메인 프로젝트는 Submodule의 **실제 코드를 저장하지 않고**, **어떤 커밋을 참조하는지**만 기억합니다.

### 확인해보기

```bash
# Submodule 정보 확인
git ls-tree HEAD libs/common

# 출력 예시:
# 160000 commit abc123  libs/common
#        ↑ Submodule을 나타내는 특별한 모드
```

## 다음 단계

이제 Submodule의 개념을 이해했다면:
1. [기본 사용법](./02-basic-usage.md)에서 실제로 추가하고 사용하는 방법 학습
2. 간단한 예제 프로젝트로 직접 실습해보기

---

**핵심 요약**
- Submodule = 저장소 안의 저장소
- 특정 커밋을 참조하여 버전 고정
- 코드 재사용과 모듈화에 유용
- 다소 복잡하지만 강력한 기능

---

## 문서 네비게이션

**다음:** [기본 사용법](./02-basic-usage.md) →
