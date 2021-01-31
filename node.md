# node

## 取得資訊

> kubectl get node

```
NAME   STATUS   ROLES    AGE   VERSION
k8s    Ready    <none>   35d   v1.20.1-34+e7db93d188d0d1
```

> kubectl describe node k8s

```
Name:               k8s
Roles:              <none>
Labels:             beta.kubernetes.io/arch=amd64
                    beta.kubernetes.io/os=linux
                    kubernetes.io/arch=amd64
                    kubernetes.io/hostname=k8s
                    kubernetes.io/os=linux
                    microk8s.io/cluster=true
Annotations:        node.alpha.kubernetes.io/ttl: 0
                    projectcalico.org/IPv4Address: 192.168.49.1/24
                    projectcalico.org/IPv4VXLANTunnelAddr: 10.1.77.0
                    volumes.kubernetes.io/controller-managed-attach-detach: true
CreationTimestamp:  Sat, 26 Dec 2020 15:09:49 +0000
Taints:             <none>
Unschedulable:      false
Lease:
  HolderIdentity:  k8s
  AcquireTime:     <unset>
  RenewTime:       Sun, 31 Jan 2021 04:29:57 +0000
Conditions:
  Type                 Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----                 ------  -----------------                 ------------------                ------                       -------
  NetworkUnavailable   False   Thu, 28 Jan 2021 02:14:53 +0000   Thu, 28 Jan 2021 02:14:53 +0000   CalicoIsUp                   Calico is running on this node
  MemoryPressure       False   Sun, 31 Jan 2021 04:29:17 +0000   Sat, 26 Dec 2020 15:09:48 +0000   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure         False   Sun, 31 Jan 2021 04:29:17 +0000   Sat, 26 Dec 2020 15:09:48 +0000   KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure          False   Sun, 31 Jan 2021 04:29:17 +0000   Sat, 26 Dec 2020 15:09:48 +0000   KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready                True    Sun, 31 Jan 2021 04:29:17 +0000   Thu, 28 Jan 2021 02:14:49 +0000   KubeletReady                 kubelet is posting ready status. AppArmor enabled
Addresses:
  InternalIP:  10.140.0.2
  Hostname:    k8s
Capacity:
  cpu:                2
  ephemeral-storage:  20145724Ki
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             4029904Ki
  pods:               110
Allocatable:
  cpu:                2
  ephemeral-storage:  19097148Ki
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  memory:             3927504Ki
  pods:               110
System Info:
  Machine ID:                 8e91419af8970617479c9ff51ef510cf
  System UUID:                8e91419a-f897-0617-479c-9ff51ef510cf
  Boot ID:                    bdaf17fd-c985-4146-9e42-4df9fef89023
  Kernel Version:             5.4.0-1034-gcp
  OS Image:                   Ubuntu 18.04.5 LTS
  Operating System:           linux
  Architecture:               amd64
  Container Runtime Version:  containerd://1.3.7
  Kubelet Version:            v1.20.1-34+e7db93d188d0d1
  Kube-Proxy Version:         v1.20.1-34+e7db93d188d0d1
Non-terminated Pods:          (9 in total)
  Namespace                   Name                                          CPU Requests  CPU Limits  Memory Requests  Memory Limits  AGE
  ---------                   ----                                          ------------  ----------  ---------------  -------------  ---
  kube-system                 metrics-server-8bbfb4bdb-cc88z                0 (0%)        0 (0%)      0 (0%)           0 (0%)         35d
  kube-system                 kubernetes-dashboard-7ffd448895-q6qr7         0 (0%)        0 (0%)      0 (0%)           0 (0%)         35d
  kube-system                 dashboard-metrics-scraper-6c4568dc68-fk8nm    0 (0%)        0 (0%)      0 (0%)           0 (0%)         35d
  default                     myweb-7c4f6559cd-rjgxf                        0 (0%)        0 (0%)      0 (0%)           0 (0%)         19d
  kube-system                 calico-kube-controllers-847c8c99d-g6rpm       0 (0%)        0 (0%)      0 (0%)           0 (0%)         35d
  default                     mysql-5fd99bf785-wk268                        0 (0%)        0 (0%)      0 (0%)           0 (0%)         19d
  default                     myweb-7c4f6559cd-8gwn8                        0 (0%)        0 (0%)      0 (0%)           0 (0%)         19d
  kube-system                 calico-node-25nqx                             250m (12%)    0 (0%)      0 (0%)           0 (0%)         35d
  kube-system                 coredns-86f78bb79c-796f8                      100m (5%)     0 (0%)      70Mi (1%)        170Mi (4%)     25d
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests    Limits
  --------           --------    ------
  cpu                350m (17%)  0 (0%)
  memory             70Mi (1%)   170Mi (4%)
  ephemeral-storage  0 (0%)      0 (0%)
  hugepages-1Gi      0 (0%)      0 (0%)
  hugepages-2Mi      0 (0%)      0 (0%)
Events:
  Type     Reason               Age   From     Message
  ----     ------               ----  ----     -------
  Warning  FreeDiskSpaceFailed  21m   kubelet  failed to garbage collect required amount of images. Wanted to free 843866931 bytes, but freed 159290808 bytes
```



