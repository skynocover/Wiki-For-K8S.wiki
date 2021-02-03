# deploy

> 內部使用replica set來實現目的

- 可以確認目前部署進度
- 更新deploy來建立新的pod
- 可以回復版本

## 建立

- 目標pod
- 監控目標的標籤(label)
- 備份數量(replicas)

> kubectl create deployment kubernetes-bootcamp --image=gcr.io/google-samples/kubernetes-bootcamp:v1

>  kubectl create -f ./my-deployment.yaml

- yaml

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      service: http-server # 選擇器的標籤
  template:
    metadata:
      labels:
        service: http-server # 建立pod的標籤
    spec:
      containers:
      - name: nginx
        image: nginx:1.10.2
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 80
```

## Info

> 詳細的條件過濾

matchExpressions

https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/

> kubectl get deployments

```
AME    READY   UP-TO-DATE   AVAILABLE   AGE
nginx   3/3     3            3           74s
```

- UP-TO-DATE 表示輪流升級的過程中已完成的數量

> kubectl get pods

```
NAME                     READY   STATUS    RESTARTS   AGE
nginx-7f6b4f6485-nvnpv   1/1     Running   0          98s
nginx-7f6b4f6485-6hmpk   1/1     Running   0          98s
nginx-7f6b4f6485-jbqbq   1/1     Running   0          98s
```

> kubectl describe deploy nginx

```
查看詳細資料
```

> kubectl get rs

```
建立的Replication Set 可以查看控制器目前的狀態

NAME               DESIRED   CURRENT   READY   AGE
nginx-7f6b4f6485   3         3         3       20m
```


## 版本

- 指定升級特定的版本

```
kubectl set image deploy/ <deployment-name> <pod-name>: <image-path>: <version>
```

- 編輯

```
kubectl edit deploy <deployment-name>
```

- 查詢升級狀況

```
kubectl rollout status deploy <deployment-name>
```

- 查詢升級歷史紀錄

```
kubectl rollout history deploy <deployment-name>
```

- 回滾到前一版

```
kubectl rollout undo deploy <deployment-name>
```

- 回滾到某版本

```
kubectl rollout undo deploy <deployment-name> --to-revision=n
```

