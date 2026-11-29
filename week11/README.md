## 11주차

## Secret 디코딩

```
$ kubectl get secret guestbook-secret -o yaml
apiVersion: v1
data:
  REDIS_PASSWORD: ZGV2b3BzMTIzNA==
kind: Secret
...
type: Opaque

$ kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d; echo
devops1234
```

Secret의 값은 base64로 인코딩만 되어 있을 뿐, 암호화되어 있지 않다.

`base64 -d` 한 번이면 누구나 원래 비밀번호를 볼 수 있다.

## ConfigMap만 변경해서 제목/색 바꾸기

```
$ kubectl edit configmap guestbook-config
configmap/guestbook-config edited

$ kubectl rollout restart deployment guestbook
deployment.apps/guestbook restarted

$ kubectl rollout status deployment/guestbook
Waiting for deployment "guestbook" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "guestbook" rollout to finish: 1 old replicas are pending termination...
deployment "guestbook" successfully rolled out
```

변경 전

![변경 전](./1.png)

변경 후

![변경 후](./2.png)

환경변수는 컨테이너가 시작될 때 한 번만 읽힌다. 그래서 ConfigMap을 바꾼 뒤 `rollout restart`로 Pod를 새로 띄워야 반영된다.

## readiness 실패 (READY 0/1)

```
$ kubectl scale deployment redis --replicas=0

$ kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
guestbook-7486f78985-6tvj6   0/1     Running   0          2m44s
guestbook-7486f78985-kgqd2   0/1     Running   0          2m50s

$ kubectl describe pod guestbook-7486f78985-6tvj6 | tail -5
  ...
  Warning  Unhealthy  3s (x18 over 85s)  kubelet  spec.containers{web}: Readiness probe failed: HTTP probe failed with statuscode: 503

$ kubectl scale deployment redis --replicas=1

$ kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
guestbook-7486f78985-6tvj6   1/1     Running   0          3m30s
guestbook-7486f78985-kgqd2   1/1     Running   0          3m36s
redis-57d7f66958-zcr5h       1/1     Running   0          27s
```

Redis가 없으면 `/readyz`가 503을 반환해서 READY가 0/1이 된다.

컨테이너는 재시작되지 않고(RESTARTS 0), Redis가 돌아오면 자동으로 1/1로 복구된다.

## liveness 실패 (RESTARTS 증가)

```
$ kubectl patch deployment guestbook --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/livenessProbe/httpGet/path","value":"/devops"}]'
deployment.apps/guestbook patched

$ kubectl get pods -w   (중복 줄 생략)
guestbook-5bb5cf6746-zhzlt   1/1     Running   0             8s
guestbook-5bb5cf6746-2c5qd   1/1     Running   0             6s
guestbook-5bb5cf6746-zhzlt   0/1     Running   1 (0s ago)    63s
guestbook-5bb5cf6746-2c5qd   0/1     Running   1 (0s ago)    61s

$ kubectl describe pod guestbook-5bb5cf6746-zhzlt | tail -5
  Normal   Killing    48s               kubelet  spec.containers{web}: Container web failed liveness probe, will be restarted
  ...
  Warning  Unhealthy  6s (x4 over 68s)  kubelet  spec.containers{web}: Liveness probe failed: HTTP probe failed with statuscode: 404
```

없는 경로(`/devops`)라 404가 나서 liveness가 실패하고, 컨테이너가 재시작되어 RESTARTS가 증가한다.