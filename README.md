# Git Submodule & Git Worktree 학습 가이드

> Git의 고급 기능인 Submodule과 Worktree를 처음 배우는 개발자를 위한 실습 중심 교육 자료

## 📚 소개

이 레포지토리는 Git의 두 가지 강력한 기능을 학습하기 위한 교육 자료입니다:

- **Git Submodule**: 다른 Git 저장소를 현재 저장소의 하위 디렉토리로 포함시키는 기능
- **Git Worktree**: 하나의 저장소에서 여러 작업 트리를 동시에 관리하는 기능

## 🎯 학습 목표

이 문서를 통해 다음을 배울 수 있습니다:

1. Git Submodule과 Worktree의 개념과 필요성 이해
2. 실제 프로젝트에서 활용할 수 있는 실습 예제
3. 자주 발생하는 문제와 해결 방법
4. 실무에서의 베스트 프랙티스

## 📖 문서 구조

### Git Submodule

1. [개념 소개](./docs/git-submodule/01-introduction.md)
   - Submodule이란?
   - 언제 사용하나요?
   - 장단점

2. [기본 사용법](./docs/git-submodule/02-basic-usage.md)
   - Submodule 추가하기
   - Submodule 클론하기
   - Submodule 업데이트하기

3. [고급 사용법](./docs/git-submodule/03-advanced-usage.md)
   - 특정 브랜치 추적하기
   - Submodule 내에서 작업하기
   - Submodule 제거하기

4. [자주 발생하는 문제](./docs/git-submodule/04-common-issues.md)
   - 빈 디렉토리 문제
   - Detached HEAD 상태
   - 충돌 해결

### Git Worktree

1. [개념 소개](./docs/git-worktree/01-introduction.md)
   - Worktree란?
   - 언제 사용하나요?
   - 기존 방식과의 차이점

2. [기본 사용법](./docs/git-worktree/02-basic-usage.md)
   - Worktree 추가하기
   - Worktree 목록 보기
   - Worktree 삭제하기

3. [고급 사용법](./docs/git-worktree/03-advanced-usage.md)
   - 여러 브랜치 동시 작업
   - Worktree로 핫픽스 처리하기
   - 임시 Worktree 활용

4. [자주 발생하는 문제](./docs/git-worktree/04-common-issues.md)
   - 잠긴 Worktree 처리
   - 경로 문제
   - 정리 방법

### 실습 예제

- [실전 시나리오](./docs/examples/practical-scenarios.md)
  - 공통 라이브러리 관리 (Submodule)
  - 동시 다발적 작업 (Worktree)
  - 두 기능 함께 사용하기

## 🚀 빠른 시작

### Git Submodule 체험하기

```bash
# 1. Submodule 추가
git submodule add https://github.com/example/library.git libs/library

# 2. Submodule 포함해서 클론
git clone --recurse-submodules https://github.com/yourname/your-repo.git

# 3. Submodule 업데이트
git submodule update --remote
```

### Git Worktree 체험하기

```bash
# 1. 새로운 Worktree 생성
git worktree add ../feature-branch feature-branch

# 2. Worktree 목록 확인
git worktree list

# 3. Worktree 삭제
git worktree remove ../feature-branch
```

## 💡 학습 팁

1. **순서대로 학습하세요**: 각 주제의 01번 문서부터 순서대로 읽는 것을 권장합니다.
2. **직접 실습하세요**: 각 문서의 예제를 직접 따라해보세요.
3. **문제 해결 섹션을 확인하세요**: 막힐 때는 04번 문서를 참고하세요.
4. **실전 예제로 마무리하세요**: 모든 개념을 익힌 후 실습 예제를 진행하세요.

## 🤔 언제 무엇을 사용할까요?

### Git Submodule을 사용하는 경우

- ✅ 여러 프로젝트에서 공통으로 사용하는 라이브러리가 있을 때
- ✅ 외부 의존성을 특정 버전으로 고정하고 싶을 때
- ✅ 큰 프로젝트를 작은 모듈로 분리하고 싶을 때

### Git Worktree를 사용하는 경우

- ✅ 여러 브랜치에서 동시에 작업해야 할 때
- ✅ 긴급 핫픽스를 현재 작업을 중단하지 않고 처리해야 할 때
- ✅ 같은 저장소의 다른 버전을 동시에 비교해야 할 때

## 🔗 참고 자료

- [Git 공식 문서 - Submodules](https://git-scm.com/book/ko/v2/Git-%EB%8F%84%EA%B5%AC-%EC%84%9C%EB%B8%8C%EB%AA%A8%EB%93%88)
- [Git 공식 문서 - Worktree](https://git-scm.com/docs/git-worktree)
- [Pro Git Book (한국어)](https://git-scm.com/book/ko/v2)

## 📝 기여하기

이 문서를 개선하고 싶으신가요? Pull Request를 환영합니다!

1. Fork this repository
2. Create your feature branch (`git checkout -b docs/improve-something`)
3. Commit your changes (`git commit -m 'docs: Improve explanation of X'`)
4. Push to the branch (`git push origin docs/improve-something`)
5. Open a Pull Request

## 📜 라이선스

이 문서는 교육 목적으로 자유롭게 사용할 수 있습니다.

---

**Happy Learning! 🎉**
