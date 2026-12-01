# 13주차 - GitOps (Argo CD)

Git(`main`의 `guestbook/k8s/`)을 원하는 상태로 두고, Argo CD가 클러스터를 계속 Git과 같게 맞춘다.

이번 주부터 클러스터 변경은 kubectl이 아니라 PR로만 한다.

## 1. Argo CD 설치 및 Application 등록

[`argocd-application.yaml`](../argocd-application.yaml)

| 항목 | 값 |
| --- | --- |
| `repoURL` | `https://github.com/fli-ck/devops.git` |
| `path` | `guestbook/k8s` |
| `automated.prune` | Git에서 지운 오브젝트를 클러스터에서도 삭제 |
| `automated.selfHeal` | 클러스터를 손으로 바꾸면 Git 상태로 되돌림 |

![1](./1.png)

```
$ kubectl get application -n argocd
NAME        SYNC STATUS   HEALTH STATUS
guestbook   Synced        Healthy
```

## 2. 실습 기록 (PR)

모든 변경을 PR로만 했고, 클러스터에 kubectl로 배포하지 않았다.

| PR | 내용 | 실습 |
| --- | --- | --- |
| [#9](https://github.com/fli-ck/devops/pull/9) | Argo CD Application 기록 | 등록 |
| [#10](https://github.com/fli-ck/devops/pull/10) | replicas 2 → 4 | 실습 1. Git 변경으로 스케일 |
| [#11](https://github.com/fli-ck/devops/pull/11) | #10 revert (replicas 4 → 2) | 실습 3. git revert로 롤백 |
| [#12](https://github.com/fli-ck/devops/pull/12) | `hello.yaml` ConfigMap 추가 | 실습 4. prune |
| [#13](https://github.com/fli-ck/devops/pull/13) | `hello.yaml` 삭제 | 실습 4. prune |
| [#14](https://github.com/fli-ck/devops/pull/14) | 제목에 `CI/CD` 추가 → CI가 `210477b` 이미지 게시 | 실습 5. 이미지 배포 |
| [#15](https://github.com/fli-ck/devops/pull/15) | `image:`를 `210477b`로 변경 | 실습 5. 이미지 배포 |

```
$ git log --oneline -7
13563ff deploy: 210477b (#15)
210477b chore: add 'CI/CD' on index.html heading (#14)
85bdcd8 chore: remove hello.yaml ConfigMap (#13)
9d9adcb feat: add hello.yaml ConfigMap (#12)
d5bb573 Revert "chore: change deployment replicas to 4 (#10)" (#11)
683aec7 chore: change deployment replicas to 4 (#10)
57b8580 feat: add Argo CD Application record (#9)
```

## 3. 현재 배포 상태

![3](./3.png)

현재 클러스터는 `13563ff`(#15) 커밋 상태이고, 배포한 주체는 사람이 아니라
Argo CD의 자동 동기화(`automated sync policy`)다.

```
$ kubectl get pods
NAME                         READY   STATUS    RESTARTS      AGE
guestbook-7fd4bbb68f-dvrrn   1/1     Running   0             11h
guestbook-7fd4bbb68f-jbgwc   1/1     Running   0             11h
redis-57d7f66958-zcr5h       1/1     Running   1 (13h ago)   35h
```

#11(revert) 이후 replicas 2개 상태가 유지되고 있다.

## 4. 손으로 바꾼 변경은 되돌아감 (실습 2, selfHeal)

```
$ kubectl scale deployment guestbook --replicas=10
deployment.apps/guestbook scaled
$ kubectl get pods
NAME                         READY   STATUS              RESTARTS      AGE
guestbook-7fd4bbb68f-6vspq   0/1     Pending             0             0s
guestbook-7fd4bbb68f-8g6d9   0/1     Pending             0             0s
guestbook-7fd4bbb68f-ddsbf   0/1     ContainerCreating   0             0s
guestbook-7fd4bbb68f-dvrrn   1/1     Running             0             11h
guestbook-7fd4bbb68f-jbgwc   1/1     Running             0             11h
guestbook-7fd4bbb68f-kdj8h   0/1     Pending             0             0s
guestbook-7fd4bbb68f-l5thm   0/1     Pending             0             0s
guestbook-7fd4bbb68f-lvsft   0/1     Pending             0             0s
guestbook-7fd4bbb68f-ntl62   0/1     Pending             0             0s
guestbook-7fd4bbb68f-wbljz   0/1     ContainerCreating   0             0s
redis-57d7f66958-zcr5h       1/1     Running             1 (13h ago)   35h

$ kubectl get pods   # 15초 뒤
NAME                         READY   STATUS        RESTARTS      AGE
guestbook-7fd4bbb68f-6vspq   1/1     Terminating   0             15s
guestbook-7fd4bbb68f-8g6d9   1/1     Terminating   0             15s
guestbook-7fd4bbb68f-ddsbf   1/1     Terminating   0             15s
guestbook-7fd4bbb68f-dvrrn   1/1     Running       0             11h
guestbook-7fd4bbb68f-jbgwc   1/1     Running       0             11h
guestbook-7fd4bbb68f-kdj8h   1/1     Terminating   0             15s
guestbook-7fd4bbb68f-l5thm   1/1     Terminating   0             15s
guestbook-7fd4bbb68f-lvsft   1/1     Terminating   0             15s
guestbook-7fd4bbb68f-ntl62   1/1     Terminating   0             15s
guestbook-7fd4bbb68f-wbljz   1/1     Terminating   0             15s
redis-57d7f66958-zcr5h       1/1     Running       1 (13h ago)   35h
```

Git에는 2개로 적혀 있어서, selfHeal이 클러스터를 다시 2개로 되돌렸다. Git에 없는 변경은 유지되지 않는다.

## 5. Git에서 지우면 클러스터에서도 삭제 (실습 4, prune)

`hello.yaml`을 추가한 #12가 배포된 뒤(`9d9adcb`), 삭제한 #13을 머지하자(`85bdcd8`) 클러스터의 ConfigMap도 사라졌다.

```
$ kubectl get cm hello
Error from server (NotFound): configmaps "hello" not found
```

kubectl로 지운 것이 아니라, `prune: true` 설정에 따라 Argo CD가 지웠다.

## 6. 새 이미지 배포 (실습 5)

1. `index.html` 제목을 바꾸는 #14를 머지 → CI가 `ghcr.io/fli-ck/guestbook:210477b` 게시 (`210477b` = #14 머지 커밋의 해시)
2. `deployment.yaml`의 `image:`를 `210477b`로 바꾸는 #15를 머지
3. Argo CD가 변경을 감지해 롤링 업데이트

```
$ git show 13563ff -- guestbook/k8s/deployment.yaml
-          image: ghcr.io/fli-ck/guestbook:v1
+          image: ghcr.io/fli-ck/guestbook:210477b
```

롤링 업데이트 결과로 이미지별 ReplicaSet이 남아 있다. `v1`은 0개, `210477b`는 Pod를 실행 중이다.

```
$ kubectl get rs -o wide
NAME                   DESIRED   CURRENT   READY   AGE   CONTAINERS   IMAGES                             SELECTOR
guestbook-5bb5cf6746   0         0         0       35h   web          ghcr.io/fli-ck/guestbook:v1        app=guestbook,pod-template-hash=5bb5cf6746
guestbook-5d584c5b55   0         0         0       37h   web          ghcr.io/fli-ck/guestbook:v1        app=guestbook,pod-template-hash=5d584c5b55
guestbook-7486f78985   0         0         0       35h   web          ghcr.io/fli-ck/guestbook:v1        app=guestbook,pod-template-hash=7486f78985
guestbook-74f5c596b7   0         0         0       35h   web          ghcr.io/fli-ck/guestbook:v1        app=guestbook,pod-template-hash=74f5c596b7
guestbook-75d96976f9   0         0         0       40h   web          ghcr.io/fli-ck/guestbook:v1        app=guestbook,pod-template-hash=75d96976f9
guestbook-75fbc697d8   0         0         0       13h   web          ghcr.io/fli-ck/guestbook:d6d2866   app=guestbook,pod-template-hash=75fbc697d8
guestbook-79d5fc9f6    0         0         0       36h   web          ghcr.io/fli-ck/guestbook:v1        app=guestbook,pod-template-hash=79d5fc9f6
guestbook-7f7c9ddcbc   0         0         0       36h   web          ghcr.io/fli-ck/guestbook:v1        app=guestbook,pod-template-hash=7f7c9ddcbc
guestbook-7fd4bbb68f   2         2         2       11h   web          ghcr.io/fli-ck/guestbook:210477b   app=guestbook,pod-template-hash=7fd4bbb68f
guestbook-9dc5b49c5    0         0         0       35h   web          ghcr.io/fli-ck/guestbook:v1        app=guestbook,pod-template-hash=9dc5b49c5
guestbook-cb4c4ff6b    0         0         0       40h   web          ghcr.io/fli-ck/guestbook:v2        app=guestbook,pod-template-hash=cb4c4ff6b
redis-57d7f66958       1         1         1       37h   redis        redis:7-alpine                     app=redis,pod-template-hash=57d7f66958
```

![6](./6.png)

이미지를 ghcr.io에 올리는 것만으로는 배포되지 않는다. Git의 `image:` 값이 바뀌어야 Argo CD가 배포한다.