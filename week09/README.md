# 9주차

## Kubernetes란?

- 컨테이너화된 애플리케이션 배포, 확장, 관리를 자동으로 처리해주는 오픈소스 프로그램
- 2015년 7월 정식 버전 출시

## 용어 정리

- Cluster → Node → Pod → Container

### 클러스터 (Cluster)

- Node를 묶는 단위

### Node (Worker Node)

- 컨테이너가 실제로 도는 서버(물리 머신 또는 VM)
- **실제 Pod와 Container를 띄워 애플리케이션을 실행하는 위치**
    - 실제 실행은 Node내의 Kubelet이 진행함.
- 한 Node에는 여러개의 Pod를 올릴 수 있음.
- kubelet (지시를 받아 실행 관리)
- containerd (실제 실행)
- kube-proxy (Service 연결)

### Control Plane (Controller Node)

- Kubernetes의 두뇌.
- API Server: kubectl이 말을 거는 창구
- Scheduler: Pod를 어떤 Node에 둘 지 정하는 도구
- Controller: 원하는 시스템 상태와 다를 때 자동으로 이를 조정하는 도구
    - 조정 루프(Reconciliation Loop)가 있어, 지속적으로 관찰하다가 장부에서 선언된 요구한 Pod 개수가 Mismatch될 경우 새로 생성하거나 삭제
- etcd: 이 모든 상태를 저장하는 DB, 하나의 거대한 장부

### Pod

- Kubernetes의 가장 작은 컴퓨팅 단위. Pod는 여기서 다시 한 번 더 Container를 묶는다.
- 같은 Pod 안의 Container는 네트워크와 스토리지를 공유, 항상 동일한 노드에 배치됨.
- 보통 Container의 개수가 1개지만 긴밀히 협력하는 여러 개의 컨테이너를 생성할 수 있음.

### Namespace

- 한 클러스터를 여러 구역으로 나누어 쓰는 칸막이 역할
- 클러스터들의 격리된 공간을 담당함

### `kubectl`

- Cluster를 제어하는 명령 도구이며, 클러스터 그 자체는 아님.

## `kubectl get nodes` 결과

```
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   27d   v1.37.0
 ```

 ## `get pods -w` 화면 (자연 치유)

`kubectl delete pod mynginx-668c4f948b-bqk7g` 와 `kubectl delete pod --all`을 사용했음.

 ```
 NAME                       READY   STATUS    RESTARTS   AGE
mynginx-668c4f948b-bqk7g   1/1     Running   0          21s
mynginx-668c4f948b-dcnr5   1/1     Running   0          87s
mynginx-668c4f948b-xz8m7   1/1     Running   0          87s
mynginx-668c4f948b-bqk7g   1/1     Terminating   0          33s
mynginx-668c4f948b-rs2qj   0/1     Pending       0          0s
mynginx-668c4f948b-bqk7g   1/1     Terminating   0          33s
mynginx-668c4f948b-rs2qj   0/1     Pending       0          0s
mynginx-668c4f948b-rs2qj   0/1     ContainerCreating   0          0s
mynginx-668c4f948b-bqk7g   0/1     Completed           0          33s
mynginx-668c4f948b-bqk7g   0/1     Completed           0          33s
mynginx-668c4f948b-bqk7g   0/1     Completed           0          33s
mynginx-668c4f948b-rs2qj   0/1     ContainerCreating   0          0s
mynginx-668c4f948b-rs2qj   1/1     Running             0          2s
mynginx-668c4f948b-dcnr5   1/1     Terminating         0          116s
mynginx-668c4f948b-665n6   0/1     Pending             0          0s
mynginx-668c4f948b-rs2qj   1/1     Terminating         0          17s
mynginx-668c4f948b-dcnr5   1/1     Terminating         0          116s
mynginx-668c4f948b-665n6   0/1     Pending             0          0s
mynginx-668c4f948b-xz8m7   1/1     Terminating         0          116s
mynginx-668c4f948b-7csgz   0/1     Pending             0          0s
mynginx-668c4f948b-rs2qj   1/1     Terminating         0          17s
mynginx-668c4f948b-7csgz   0/1     Pending             0          0s
mynginx-668c4f948b-xz8m7   1/1     Terminating         0          116s
mynginx-668c4f948b-f54fq   0/1     Pending             0          0s
mynginx-668c4f948b-665n6   0/1     ContainerCreating   0          0s
mynginx-668c4f948b-f54fq   0/1     Pending             0          0s
mynginx-668c4f948b-7csgz   0/1     ContainerCreating   0          0s
mynginx-668c4f948b-f54fq   0/1     ContainerCreating   0          0s
mynginx-668c4f948b-rs2qj   0/1     Completed           0          17s
mynginx-668c4f948b-dcnr5   0/1     Completed           0          116s
mynginx-668c4f948b-xz8m7   0/1     Completed           0          116s
mynginx-668c4f948b-665n6   0/1     ContainerCreating   0          1s
mynginx-668c4f948b-7csgz   0/1     ContainerCreating   0          1s
mynginx-668c4f948b-f54fq   0/1     ContainerCreating   0          1s
mynginx-668c4f948b-xz8m7   0/1     Completed           0          117s
mynginx-668c4f948b-xz8m7   0/1     Completed           0          117s
mynginx-668c4f948b-dcnr5   0/1     Completed           0          117s
mynginx-668c4f948b-dcnr5   0/1     Completed           0          117s
mynginx-668c4f948b-rs2qj   0/1     Completed           0          18s
mynginx-668c4f948b-rs2qj   0/1     Completed           0          18s
mynginx-668c4f948b-665n6   1/1     Running             0          2s
mynginx-668c4f948b-7csgz   1/1     Running             0          3s
mynginx-668c4f948b-f54fq   1/1     Running             0          4s
```

## 내 방명록이 Kubernetes에서 뜬 브라우저 화면

![Image](./1.png)

## "선언형"이란?

"선언형 (Declarative)"은 "명령형 (Imperative)"와는 다르게 내가 원하는 상태를 "선언"하고 지속적으로 유지할 수 있는 것을 선언형이라고 한다.

Docker처럼 어떻게 해야한다를 매번 지시하는 명령형 구조도 사용할 수 있지만, Kubernetes는 "무엇을"만을 선언하면 지속적으로 해당 상태를 유지하기 위해 동작한다.