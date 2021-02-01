# Namespaces

> 抽象的 Cluster (virtual cluster) 的概念，讓我們能根據專案不同、執行團隊不同，或是商業考量，將原本擁有實體資源的單一 Kubernetes Cluster ，劃分成幾個不同的抽象的 Cluster (virtual cluster)

- 在同一個 Kubernetes Cluster 中，每個 Namespaces 的名稱都是要獨特的
- 當一個 Namespaces 被刪除時，在該 Namespace 裡的所有物件也會被刪除
- 可以透過 Resource Quotas 限制一個 Namespaces 所可以存取的資源

## information

> kubectl get namespaces

```
NAME              STATUS   AGE
kube-system       Active   14d
kube-public       Active   14d
kube-node-lease   Active   14d
default           Active   14d
```

### name

- default，過去我們產生的物件像是， Deployment， Services 等若沒特別指定 Namespace 都是存放在名稱為 default 的 namespaces 中
- kube-system ，較特別的資源都會存放在 kube-system 這個 namespace。若是用 kubectl get all -n kube-system 查看，可以發現先前介紹的 kube-dns 或是 heapster 都是存放在該 namepsace 中
- kube-public 也是個特殊的 namespace，存放在裡面的物件可被所有的使用者讀取。

## create

> kubectl create namespace newspace

```
NAME              STATUS   AGE
kube-system       Active   14d
kube-public       Active   14d
kube-node-lease   Active   14d
default           Active   14d
newspace          Active   8s
```
- yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: development
```

### 將pod放入namespace

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: busybox
  namespace: development
spec: 
  containers:
  - image: busybox
    command:
    - sleep
    - "3600"
  name: busybox
```

- 若不在default內,使用get無法顯示
- 必須加上namespace參數
```
kubectl get pods --namespace=development
```



查看當前namepaces

> kubectl config view | grep namespace:

設定namespaces

> kubectl config set-context newspace --namespace=newspace

```
namespace: newspace
```

刪除namespaces

>  kubectl delete namespaces newspace

- default及kube-system無法被刪除

## yaml

> 限制namespces使用的運算資源

- hellospace.yaml 

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: hellospace
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quotas
  namespace: hellospace
spec:
  hard:
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "1"
    requests.memory: 10Gi
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: object-quotas
  namespace: hellospace
spec:
  hard:
    services: "2" #最多兩個services
    services.loadbalancers: "1" #最多一個loadbalancers
    secrets: "1"
    configmaps: "1"
    replicationcontrollers: "10"
```

- 創建後查看resource quotas

> kubectl get resourcequotas -n hellospace






