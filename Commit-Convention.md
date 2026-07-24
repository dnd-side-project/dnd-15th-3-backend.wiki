# Commit Convention

[Conventional Commits](https://www.conventionalcommits.org/) 규칙을 따릅니다.
`commitlint` + `lefthook`이 **커밋 시 자동으로 검증**하므로, 규칙을 지키지 않으면 커밋이 거부됩니다.

## 형식

```
type(scope?): subject
```

- **type**: 커밋의 종류 (필수)
- **scope**: 변경 범위 (선택, 도메인명 권장)
- **subject**: 변경 내용 요약 (필수)

## 타입

| type | 설명 | 예시 |
| --- | --- | --- |
| `feat` | 새로운 기능 추가 | `feat(user): add signup endpoint` |
| `fix` | 버그 수정 | `fix(auth): resolve token refresh error` |
| `docs` | 문서 수정 | `docs: update API documentation` |
| `style` | 코드 포맷팅 (기능 변경 없음) | `style: apply biome formatting` |
| `refactor` | 리팩토링 (기능 변경 없음) | `refactor(user): extract validation logic` |
| `perf` | 성능 개선 | `perf: add query caching` |
| `test` | 테스트 추가/수정 | `test(user): add service unit tests` |
| `build` | 빌드 시스템/의존성 변경 | `build: upgrade nestjs to v11` |
| `ci` | CI 설정 변경 | `ci: add deploy workflow` |
| `chore` | 기타 잡무 | `chore: update gitignore` |
| `revert` | 이전 커밋 되돌리기 | `revert: feat(user): add signup endpoint` |

## 규칙

- subject는 **영어**로 작성
- subject는 **소문자**로 시작
- subject는 **명령형**으로 작성 (`add` ✅ / `added` ❌ / `adds` ❌)
- subject 끝에 **마침표 금지**
- header(type + scope + subject)는 **100자 이내**
- scope는 선택 사항, 도메인명 사용 권장

## 예시

### ✅ Good

```
feat: add user profile endpoint
feat(user): add signup endpoint
fix(auth): resolve token expiration bug
docs: update folder structure guide
refactor: extract common validation pipe
```

### ❌ Bad

```
Add user profile          # type 누락
feat: Add user profile    # 대문자로 시작
feat: added user profile  # 과거형
feat: add user profile.   # 마침표
FEAT: add user profile    # type 대문자
```

## 검증 도구

| 단계 | 도구 | 설정 파일 |
| --- | --- | --- |
| `commit-msg` 훅 | commitlint | `commitlint.config.js` |
| Git 훅 매니저 | lefthook | `lefthook.yml` |
| 규칙 프리셋 | `@commitlint/config-conventional` | - |

