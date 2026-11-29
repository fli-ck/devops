# 10주차

## Kubernetes Object

YAML 파일(매니페스트)에 원하는 상태를 적고 kubectl apply하면, 그 내용이 클러스터에 저장된다. 이렇게 저장된 것을 오브젝트라고 부른다. Deployment, ReplicaSet, Service, Pod는 모두 오브젝트의 종류(kind)다.

아래는 예제

```yml
apiVersion: apps/v1 # API 버전 (Deployment는 apps/v1, Service와 ConfigMap은 v1)
kind: Deployment # 오브젝트의 종류 (예: Deployment, Service, ConfigMap, Secret, Pod)
metadata:
  name: nginx-deployment # 이 Deployment 오브젝트의 이름
spec: # Deployment의 원하는 상태
  selector: # 관리할 Pod를 레이블로 찾는 조건
    matchLabels:
      app: nginx # 레이블 app=nginx를 가진 Pod
  replicas: 2 # 유지할 Pod 개수 (최대가 아니라 정확히 이 개수를 유지)
  template: # 새 Pod를 만들 때 쓰는 Pod 설계도
    metadata:
      labels: # 새로 만들 Pod에 붙일 레이블
        app: nginx # selector의 값과 같아야 함
    spec: # Pod의 원하는 상태
      containers: # Pod 안에서 실행할 컨테이너 목록
      - name: nginx # 컨테이너 이름 (set image에서 `nginx=이미지`로 지정하는 이름)
        image: nginx:1.14.2 # 실행할 이미지
        ports:
        - containerPort: 80 # 앱이 쓰는 포트 정보 (외부 노출은 Service가 담당)
```

## Deployment, ReplicaSet, Service

### Deployment

사용자가 직접 작성하는 오브젝트. Pod 개수(`replicas`)와 Pod 설계도(`template`)를 적는다.

`set image`로 이미지를 바꾸면 롤링 업데이트가 일어나고, `rollout undo`로 롤백한다.

### ReplicaSet

Deployment가 자동으로 만드는 오브젝트. template 하나당 ReplicaSet 하나가 생기고,  template으로 만든 Pod의 개수를 기록한다.

롤링 업데이트 때 v1용과 v2용 ReplicaSet이 따로 생겨서, 한쪽은 0으로 줄고 다른 쪽은 2로 늘어난다 (`kubectl get rs` 결과 참고).

### Service

Pod들 앞에 고정된 이름(`guestbook`)과 IP를 하나 만들고, 레이블로 찾은 Pod들에요청을 나눠 보내는 오브젝트.

Pod가 지워지고 새로 생겨도 같은 주소로 접속할 수 있다(서로 다른 hostname 결과 참고).

## v1 → v2 롤링 업데이트

```
$ kubectl set image deployment/guestbook web=ghcr.io/fli-ck/guestbook:v2
deployment.apps/guestbook image updated

$ kubectl rollout status deployment/guestbook
deployment "guestbook" successfully rolled out

$ kubectl get rs
NAME                   DESIRED   CURRENT   READY   AGE
guestbook-75d96976f9   0         0         0       3m38s
guestbook-cb4c4ff6b    2         2         2       31s
```

### 업데이트 중 Pod 변화 (`kubectl get pods -w`, 중복 줄 생략)

```
NAME                         READY   STATUS              RESTARTS   AGE
guestbook-75d96976f9-qdqlq   1/1     Running             0          2m59s
guestbook-75d96976f9-x9swd   1/1     Running             0          2m59s
guestbook-cb4c4ff6b-j2wtc    0/1     Pending             0          0s
guestbook-cb4c4ff6b-j2wtc    0/1     ContainerCreating   0          0s
guestbook-cb4c4ff6b-j2wtc    1/1     Running             0          0s
guestbook-75d96976f9-qdqlq   1/1     Terminating         0          3m7s
guestbook-cb4c4ff6b-rvx4b    0/1     Pending             0          0s
guestbook-cb4c4ff6b-rvx4b    0/1     ContainerCreating   0          0s
guestbook-cb4c4ff6b-rvx4b    1/1     Running             0          1s
guestbook-75d96976f9-x9swd   1/1     Terminating         0          3m8s
guestbook-75d96976f9-qdqlq   0/1     Error               0          3m37s
guestbook-75d96976f9-x9swd   0/1     Error               0          3m38s
```

v2 Pod가 하나 Running이 되면 v1 Pod를 하나 내리는 순서로 교체됨.

### 업데이트 중 서비스 응답 (`kubectl logs -f rollout-check`)

```
Sun Nov 29 13:39:03 UTC 2026
Connecting to guestbook (10.104.102.18:80)
  HTTP/1.1 200 OK
  Server: Werkzeug/3.1.9 Python/3.12.15
  Content-Type: application/json
  Content-Length: 56
```

## rollout history (업데이트 후)

```
$ kubectl rollout history deployment/guestbook
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

## 롤백

```
$ kubectl rollout undo deployment/guestbook
deployment.apps/guestbook rolled back

$ kubectl rollout status deployment/guestbook
deployment "guestbook" successfully rolled out

$ kubectl get rs
NAME                   DESIRED   CURRENT   READY   AGE
guestbook-75d96976f9   2         2         2       4m52s
guestbook-cb4c4ff6b    0         0         0       105s

$ kubectl rollout history deployment/guestbook
REVISION  CHANGE-CAUSE
2         <none>
3         <none>
```

v1의 ReplicaSet(`75d96976f9`)이 다시 2개로 올라가고, 리비전 1이 3으로 바뀜.

### 롤백 중 Pod 변화 (`kubectl get pods -w`, 중복 줄 생략)

```
guestbook-75d96976f9-dpxdb   0/1     Pending             0          0s
guestbook-75d96976f9-dpxdb   1/1     Running             0          0s
guestbook-cb4c4ff6b-rvx4b    1/1     Terminating         0          89s
guestbook-75d96976f9-d9lp7   0/1     Pending             0          0s
guestbook-75d96976f9-d9lp7   1/1     Running             0          1s
guestbook-cb4c4ff6b-j2wtc    1/1     Terminating         0          90s
guestbook-cb4c4ff6b-rvx4b    0/1     Error               0          119s
guestbook-cb4c4ff6b-j2wtc    0/1     Error               0          2m
```

## change-cause 기록

```
$ kubectl annotate deployment/guestbook kubernetes.io/change-cause="v1: 롤백 완료"
$ kubectl annotate rs guestbook-cb4c4ff6b kubernetes.io/change-cause="v2: 제목 변경" --overwrite

$ kubectl rollout history deployment/guestbook
REVISION  CHANGE-CAUSE
2         v2: 제목 변경
3         v1: 롤백 완료
```

## replicas 5

```
$ kubectl scale deployment guestbook --replicas=5
deployment.apps/guestbook scaled

$ kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
guestbook-75d96976f9-8qtpk   1/1     Running   0          2s
guestbook-75d96976f9-cwpxz   1/1     Running   0          2s
guestbook-75d96976f9-d9lp7   1/1     Running   0          6m24s
guestbook-75d96976f9-dpxdb   1/1     Running   0          6m24s
guestbook-75d96976f9-wd2pv   1/1     Running   0          2s
```

## Service를 통한 요청 분산 (서로 다른 hostname)

```
$ kubectl run lb-check --rm -i --restart=Never --image=busybox:1.37 -- \
  sh -c 'for i in $(seq 10); do wget -q -O- http://guestbook/healthz; echo; done'
{"hostname":"guestbook-75d96976f9-cwpxz","status":"ok"}
{"hostname":"guestbook-75d96976f9-d9lp7","status":"ok"}
{"hostname":"guestbook-75d96976f9-wd2pv","status":"ok"}
{"hostname":"guestbook-75d96976f9-cwpxz","status":"ok"}
{"hostname":"guestbook-75d96976f9-wd2pv","status":"ok"}
{"hostname":"guestbook-75d96976f9-d9lp7","status":"ok"}
{"hostname":"guestbook-75d96976f9-d9lp7","status":"ok"}
{"hostname":"guestbook-75d96976f9-cwpxz","status":"ok"}
{"hostname":"guestbook-75d96976f9-d9lp7","status":"ok"}
```

같은 주소(`http://guestbook`)로 보낸 요청이 서로 다른 Pod 3개에 나뉘어 도착함.

## Pod 삭제 후 자동 재생성

```
$ kubectl delete pod guestbook-75d96976f9-8qtpk
pod "guestbook-75d96976f9-8qtpk" deleted

$ kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
guestbook-75d96976f9-cwpxz   1/1     Running   0          116s
guestbook-75d96976f9-d9lp7   1/1     Running   0          8m18s
guestbook-75d96976f9-dpxdb   1/1     Running   0          8m18s
guestbook-75d96976f9-wd2pv   1/1     Running   0          116s
guestbook-75d96976f9-xznwl   1/1     Running   0          34s
```

`8qtpk`가 사라지고 `xznwl`이 새로 생겨 5개가 유지됨.