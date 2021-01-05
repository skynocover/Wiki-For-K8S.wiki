# controller

> 推薦使用 Deployment 來取代 Replication Controller(rc)

## Replication Controller 

> 用來管理Pod的數量以及狀態的controller

```yaml
apiVersion: v1
kind: ReplicationController
metadata: #與pod相同
  name: my-replication-controller
spec:
  replicas: 3 #定義pod數量 
  selector: #定義選擇的條件
    app: hello-pod-v1 
  template: #定義pod的資訊
    metadata:
      labels: #需要包含在selector內
        app: hello-pod-v1
    spec: # 定義container 這裡只有一個
      containers:
      - name: my-pod
        image: zxcvbnius/docker-demo
        ports:
        - containerPort: 3000
```

> kubectl create -f control.yml

```
replicationcontroller/my-replication-controller created
```

> kubectl get rc

```
NAME                        DESIRED   CURRENT   READY   AGE
my-replication-controller   3         3         1       5m59s
```


