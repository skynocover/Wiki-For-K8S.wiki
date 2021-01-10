
> 官方建議使用 replication controller 或是 daemonSet建立pod

依照yml建立pods
> kubectl create -f kubernetes-demo.yaml

## get

> kubectl get pods
```
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   6          9d
```

> kubectl describe pod nginx 

```
顯示詳細資訊
```

> kubectl port-forward kubernetes-demo-pod 3000:3000

```
將在k8s內的ports export出去
```

> kubectl attach nginx -i

> kubectl exec <pod> -- <command>

```
執行一個指令
```

> kubectl get pod --show-labels

```
查看label 

NAME    READY   STATUS    RESTARTS   AGE   LABELS
nginx   1/1     Running   6          9d    app=concept-terms
```

> kubectl label pods my-pod version=latest

```
新增label
```

> kubectl delete pod nginx

```
pod "nginx-7f6b4f6485-nvnpv" deleted
```

## yml

```yml
apiVersion: v1
 kind: Pod
 metadata:
   name: kubernetes-demo-pod
   labels:
     app: demoApp
 spec:
   containers:
     - name: kubernetes-demo-container
       image: hcwxd/kubernetes-demo
       ports:
         - containerPort: 3000
```

### kind

> Pod、Node、Service、Namespace、ReplicationController

### metadata

- name pod的名稱
- labels pad的標籤
  - k8s會透過label selector 將pod分群管理
- annotations pod的附加資訊
  - 版本號
  - 發布日期

### spec

- container
  - name 名稱
  - image 使用的鏡像
  - ports 允許外部資源存取


