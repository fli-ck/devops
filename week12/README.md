# 12주차 - GitHub Actions (CI)

## 워크플로 개요

[`.github/workflows/build.yml`](../.github/workflows/build.yml)

| 구분 | 내용 |
| --- | --- |
| 트리거 | `main`으로 push (`guestbook/**`, 워크플로 파일이 바뀐 경우), `main` 대상 PR, 수동 실행 |
| 1. 코드 검사 | `ruff check --select=E9,F`: 구문 오류(E9), 정의되지 않은 이름과 사용하지 않는 import 등(F, Pyflakes) |
| 2. 테스트 | `REDIS_HOST=""`(메모리 모드)로 `guestbook/tests/`를 `python -m unittest`로 실행 |
| 3. 빌드 | QEMU + Buildx로 `linux/amd64`, `linux/arm64` 이미지 빌드 |
| 4. 게시 | ghcr.io 로그인 후, `main` push일 때만 커밋 해시(7자리)와 `latest` 태그로 이미지 push |

PR에서는 빌드까지만 하고 이미지를 올리지 않는다.

검증되지 않은 코드의 이미지가 레지스트리에 올라가지 않게 하기 위해서다.

## 1. CI 실행 결과

![1](./1.png)

[`actions/runs/46468072756`](https://github.com/fli-ck/devops/actions/runs/46468072756)

[`actions/runs/46468319543`](https://github.com/fli-ck/devops/actions/runs/46468319543)

- `pull_request`: `feature/ci-setup` 브랜치의 PR에서 실행됨 (검사, 테스트, 빌드)
- `push`: PR(#5)을 `main`에 머지한 뒤 실행됨 (검사, 테스트, 빌드, ghcr.io push)

두 실행 모두 성공.

## 2. main 브랜치 보호 규칙 확인 (Ruleset)

![2-1](./2-1.png)

![2-2](./2-2.png)

`main`에 적용된 규칙 목록이다.

| 규칙 | 의미 |
| --- | --- |
| `deletion` | `main` 브랜치 삭제 금지 |
| `non_fast_forward` | 강제 push(`--force`)로 이력을 덮어쓰는 것 금지 |
| `pull_request` | `main` 변경은 PR을 통해서만 가능 |
| `required_status_checks` | `build` 검사를 통과해야 머지 가능 |

## 3. main 브랜치 보호 확인 (branches API)

![3-1](./3-1.png)

![3-2](./3-2.png)

`main` 브랜치의 `protected` 값이 `true`이다.

## 4. main 직접 push 거부

![4](./4.png)

`main`에서 커밋한 뒤 바로 push하자 GitHub가 거부. (`GH013: Repository rule violations`)

- `Changes must be made through a pull request.`: PR 없이 `main`을 바꿀 수 없음
- `Required status check "build" is expected.`: `build` 검사를 거치지 않은 커밋은 받지 않음

`git reset --hard origin/main`으로 로컬 변경 사항을 되돌렸음을 확인 가능.

## 5. 깨진 코드 PR 머지 차단 → 수정 후 머지 가능

### 문법 오류가 있는 코드로 PR

![5-1](./5-1.png)

[`#7`](https://github.com/fli-ck/devops/pull/7)

[`actions/runs/46472334332`](https://github.com/fli-ck/devops/actions/runs/46472334332)

`build` 검사가 실패해서 `Required checks failing`이 표시되고, 머지 버튼이 비활성화된다. (`Merging is blocked due to failing merge requirements`)

### 오류를 고친 커밋 추가

![5-2](./5-2.png)

[`actions/runs/46472653252`](https://github.com/fli-ck/devops/actions/runs/46472653252)

같은 PR에 수정 커밋(`44ab191`)을 push하자 검사가 자동으로 다시 실행되었고, 통과 후 `Ready to merge`로 바뀌었다.

CI 검사가 실패를 찾아내고, 브랜치 보호 규칙이 그 결과를 근거로 머지를 막는다.

그래서 검사를 통과하지 못한 코드는 `main`에 들어갈 수 없다.

## 6. ghcr.io에 게시된 이미지

![6](./6.png)

[`d6d2866`](https://github.com/fli-ck/devops/pkgs/container/guestbook/1666002359?tag=d6d2866)

`main` push로 실행된 CI가 이미지를 올렸다. 태그는 두 개다.
- `d6d2866`: 이미지를 만든 커밋의 해시(7자리)
- `latest`: 가장 최근 이미지

`v1`, `v2`는 이전 주차에 직접 빌드해서 올린 이미지다.

커밋 해시 태그는 이미지가 어느 커밋에서 만들어졌는지 알려 준다.

`latest`처럼 덮어써지지 않기 때문에, 특정 버전으로 배포하거나 롤백할 때 쓸 수 있다.

`d6d2866`은 PR #5를 squash 머지한 커밋이다.

이후 머지한 #6, #7은 깨뜨린 코드와 고친 코드가 서로 상쇄되어 `guestbook/` 변경이 없다.

그래서 `paths` 조건에 걸리지 않아 새 이미지가 빌드되지 않았고, `latest`는 여전히 `d6d2866`이다.