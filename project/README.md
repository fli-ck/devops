# 방명록 (DevOps)

Flask 방명록 앱을 코드 수정부터 쿠버네티스 배포까지 Git과 PR만으로 흘러가게 만든 프로젝트이다.

## 1. 아키텍처

```
코드 수정 ──PR──▶ GitHub (fli-ck/devops, main 보호: PR + build 통과 필수)
                     │ 머지
                     ▼
               GitHub Actions ──검사·테스트·빌드──▶ ghcr.io/fli-ck/guestbook:<커밋해시>
                                                         │
          deployment.yaml image: 변경 PR 머지 ──────────────┘
                     │
                     ▼
               Argo CD (Git ↔ 클러스터 비교, selfHeal, prune)
                     │
┌────────────────────▼──────── Kubernetes (minikube) ─────────────┐
│ [Service guestbook, NodePort 30080] ── selector app=guestbook    │
│        │                                                        │
│ [Deployment guestbook, replicas 2] Pod Pod ◀── ConfigMap, Secret│
│        │                                                        │
│ [Service redis, ClusterIP] ── [Deployment redis] Pod            │
└─────────────────────────────────────────────────────────────────┘
          ▲
사용자 ── 브라우저
```

## 2. 기술 스택

| 영역 | 사용한 것 |
| --- | --- |
| 앱 | Python 3.12, Flask, Redis 7 |
| 컨테이너 | Docker, Buildx (amd64/arm64) |
| CI | GitHub Actions (ruff, unittest, 빌드, ghcr.io 게시) |
| 레지스트리 | ghcr.io |
| 오케스트레이션 | Kubernetes (minikube, Docker 드라이버) |
| CD | Argo CD (GitOps) |

## 3. 실행 방법

1. `minikube start --driver=docker`
2. `gh repo clone fli-ck/devops && cd devops/guestbook`
3. `cp k8s/secret.yaml.example k8s/secret.yaml` 후 비밀번호 수정
4. `kubectl apply -f k8s`
5. `kubectl get pods` (확인: guestbook Pod 2개, redis Pod 1개가 1/1 Running)
6. `minikube service guestbook`
7. (GitOps) Argo CD 설치 후 저장소 루트에서 `kubectl apply -f argocd-application.yaml`

## 4. 배포 절차

1. 코드 수정 브랜치에서 PR → CI 통과(초록 체크) 후 머지
2. CI가 `ghcr.io/fli-ck/guestbook:<커밋해시>` 게시
3. `guestbook/k8s/deployment.yaml`의 `image:`를 새 태그로 바꾸는 PR 머지
4. Argo CD가 감지해서 롤링 업데이트
5. 문제가 생기면 3번 커밋을 `git revert`한 PR 머지

자세한 기록: [12주차](../week12/) · [13주차](../week13/)

## 5. 설정

| 이름 | 종류 | 키 | 용도 |
| --- | --- | --- | --- |
| `guestbook-config` | ConfigMap | `APP_TITLE`, `THEME_COLOR` | 화면 제목, 색 |
| | | `REDIS_HOST`, `REDIS_PORT` | Redis 접속 주소 |
| `guestbook-secret` | Secret | `REDIS_PASSWORD` | Redis 비밀번호 |

- `secret.yaml`은 `.gitignore`로 커밋하지 않고, `secret.yaml.example`(`CHANGE_ME`)만 저장소에 둔다. Secret은 base64 인코딩일 뿐 암호화가 아니기 때문이다. ([11주차](../week11/))
- Argo CD는 `.yaml` 파일만 읽기 때문에 `.example` 파일은 배포되지 않는다. Secret은 클러스터에 직접 만들어 둔 것을 사용한다.
- ConfigMap 값은 Pod가 시작될 때 환경변수로 읽힌다. 그래서 값을 바꾼 뒤에는 Pod가 다시 떠야 반영된다.

## 6. 트러블슈팅

### Pod가 삭제될 때 `Error`로 표시됨

- **증상:** replicas를 줄이거나 롤링 업데이트를 하면, 지워지는 Pod가 `Terminating` 뒤에 `Error`로 표시됨
- **확인:** `kubectl get pods -w`에서 `Terminating`부터 `Error`까지 정확히 30초
- **원인:** 쿠버네티스는 종료 요청(SIGTERM)을 보낸 뒤 30초를 기다리고 강제 종료(SIGKILL)한다. 컨테이너의 PID 1인 `python app.py`가 SIGTERM 처리기를 등록하지 않아서 종료 요청이 무시되었다.
- **조치:** 삭제될 Pod라 서비스에는 영향이 없어서 그대로 둠
- **배운 점:** 애플리케이션 종료 시점이 늦어짐에 따라 Pod 삭제 결과가 달라져서 혼란이 발생할 수 있으므로, 타임아웃 시간을 늘리는 옵션이나 애플리케이션이 빠르게 종료될 수 있도록 종료 최적화가 필요할 수 있다는걸 알게 됨.

### 11주차 설정 적용 후 Pod가 계속 죽음

- **증상:** 11주차 `deployment.yaml`을 `kubectl apply`하자 Pod가 `1/2`, `Error`를 반복하며 재시작됨 (`kubectl get deployments`의 READY `0/2`)
- **확인:**
  - apply 출력의 경고: `missing the kubectl.kubernetes.io/last-applied-configuration annotation`
  - YAML에는 컨테이너가 1개인데 READY 분모가 2 → Pod 안에 컨테이너가 2개 생김
  - Deployment를 지우고 다시 만든 뒤에도 `0/1`로 1초 만에 종료 (`kubectl describe pod` → `Exit Code: 1`). `kubectl logs --previous`로는 로그를 가져오지 못함
- **원인:** 첫 번째(`1/2`)는 9주차에 `kubectl create`로 만든 Deployment에 `apply`를 적용하면서, 기존 컨테이너가 지워지지 않고 새 컨테이너와 병합된 것으로 추정. 두 번째(`0/1`)는 원인을 찾지 못함
- **조치:** minikube 클러스터와 작업 디렉터리를 초기화하고, 10주차부터 YAML을 한 단계씩 다시 작성해 적용
- **배운 점:** 실제 프로덕션 배포에서도 가능하면 한 차례에 하나의 변경사항을 적용할 수 있다면 이 방향을 유지하는것이 좋다는것을 배웠음. 한 오브젝트를 `create`와 `apply`로 섞어 관리하지 않아야 한다는 것도 알게 됨.

## 7. 느낀 점

기본적인 Docker 사용 방법은 알고 있었기에, Kubernetes와 ArgoCD를 중점으로 느낀 점을 작성함.

DevOps 수업을 통해 Kubernetes를 최대한 빠르게 접하고 습득할 수 있다는 점은 꽤나 큰 도움이 되었음.

인프라 직군을 희망하고 있는 상황에서 한 번 쯤은 맞닥뜨려야 할 개념이라고 생각했고, 이번 과목을 통해 최소한이나마 개념을 이해할 수 있던 점은 매우 좋았음.

다만 솔직한 감상으로, Kubernetes의 구조는 아직까지 완전히 이해하지는 못하였음.

아직도 Controller/Node/Namespace/Pod 의 "용어" 개념이 혼잡하고, Pod/Container 복합적인 통신 개념에 대해서도 이해하지 못한 부분이 많음. (예: Controller는 어디에 위치해 있고 각 Controller와 Pod는 성능이 얼마나 중요해야하며 Deployment, ConfigMap, Secret은 내부적으로 어디에서 저장되고 관리되는것인지 등.)

배우는 도중에 어려웠던 걸 하나 꼽아보자면,

```yml
metadata:
  name: guestbook
```

```yml
selector:
  matchLabels:
    app: guestbook
```

```yml
template:
  metadata:
    labels:
      app: guestbook
```

이런 식으로, 한 YAML 파일에 들어가는 동일하거나 유사하게 생긴 Key-Value가 많고 각각의 역할이 다르니 혼동이 발생하기 너무 쉬운 구조에 비직관적이라는 생각이 들었음.

스스로의 심화 과정으로 Pod간 통신을 위해 CNI에 대해 알아보거나 Production-level의 환경을 상정하여 인프라 시스템을 구축해보고 있는데 난이도가 상당함.

Kubernetes의 자가 치유(self-healing) 기능과 선언형 형식을 이용해 원하는대로 인프라를 만들 수 있다는 건 굉장한 이점이라고는 생각하고 있으나 완벽하게 이해하기 위해서는 상당히 고생해야 하기에,

존재의 이유(Google이 시초고, 이후 확장된 방식의 규모가 어마무시함)와 작동 구조는 나름 이해 할 순 있어도 이것이 인프라 초심자를 위한 도구라고는 전혀 생각되지 않았음. (사견으로 굉장히 부정적으로 보고 있음) "극단적으로 말이 안되는 대규모의 서비스"를 운용한다면 이해가 되는 부분.

Argo CD와 GitOps에 대해서, 최근 GitOps 구조에 대해 관심을 가지고 있었고, "자료의 원천"을 두고 그 곳에서 유일하게 관리되어 자동으로 배포까지 이루어지는것을 최근 개인 환경에서 시도해보고 있고, 꽤나 재밌는 경험이라고 생각하고 있음. (Tailscale ACL 자동 설정)

이 과정에서 지금 잘 사용하고 있는 GitHub Actions를 활용하여 자동으로 프로덕션 배포까지 흐른다는 Argo CD를 이용하는 경험은 생각 이상으로 뜻깊었음.

향후에 이럴 일이 있을지는 모르겠지만 Kubernetes 애플리케이션을 이용한 배포 환경을 만든다면 Argo CD와 메트릭 도구(Prometheus/Grafana)를 긴밀하게 연결시켜 인프라 시스템을 구축하는것을 생각해보고 있음.

다만 개인 환경에서는 Kubernetes가 너무 과하다고(overkill) 생각하고 거의 필요 없는 수준이기에 (Docker만으로도 충분하다고 판단), Docker Container에도 적용할 수 있는 수단이 있는지 스스로 알아보고자 함.
