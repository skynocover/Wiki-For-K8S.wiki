## 基本設定

必須要讓docker可以在非admin下執行

```
sudo usermod -a -G docker $USER
```

![](https://d1dwq032kyr03c.cloudfront.net/upload/images/20201005/20094570R6vGVF7e8j.png)

kubectl

- install

> https://kubernetes.io/docs/tasks/tools/install-kubectl/

## 指令

> kubectl cluster-info

```
Kubernetes control plane is running at https://127.0.0.1:16443
Metrics-server is running at https://127.0.0.1:16443/api/v1/namespaces/kube-system/services/https:metrics-server:/proxy
```

> kubectl get all

取得所有建立的物件

### get

> kubectl get node

```
NAME   STATUS   ROLES    AGE   VERSION
k8s    Ready    <none>   47h   v1.20.0-37+7ab055a22f5440
```

> kubectl get pods | po (-o wide)
```
NAME             READY   STATUS    RESTARTS   AGE   IP           NODE       NOMINATED NODE   READINESS GATES
hello-minikube   1/1     Running   0          2d    172.17.0.5   minikube   <none>           <none>
nginx            1/1     Running   0          47h   172.17.0.6   minikube   <none>           <none>
```

> kubectl get deploy

> kubectl get svc
```
NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.152.183.1     <none>        443/TCP        47h
nginx-svc    NodePort    10.152.183.242   <none>        80:30284/TCP   47h
```

> kubectl get endpoints

```
NAME         ENDPOINTS                         AGE
kubernetes   10.140.0.2:16443                  35d
mysql        10.1.77.39:3306                   20d
myweb        10.1.77.28:8080,10.1.77.38:8080   19d
```

endpoint 表示每個pod的ip加上內部container的port

> kubectl api-versions

取得當前用的api版本

### 部署
> kubectl apply -f pod.yml

> kubectl port-forward kubernetes-demo-pod 3000:3000

### production

> kubectl describe po nginx~~~

> kubeclt logs nginx~~~

> kubectl exec -it nginx bash

### others

> minikube service hello-minikube --url 

確認service的url


