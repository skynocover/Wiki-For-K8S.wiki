# services

> 建立外部服務與Pods的溝通管道

> kubectl port-forward 是將 pod 的 port mapping 到本機端上，而 kubectl expose 則是將 pod 的 port 與 Kubernetes Cluster 的 port number 做 mapping。

## 功能

- 建立clusterIP

- 建立NodePort 
  - 讓在 Kubernetes Cluster外但在同一個 Node 上的其他服務，可以透過這個 NodePort 訪問到 Kubernetes Cluster 內正在運行中的 Pods
- 建立--type=LoadBalancer


## 建立

建立 my-pod-service的物件

> kubectl expose pod my-pod --type=NodePort --name=my-pod-service

>  kubectl create -f ngsvc.yml

```yml
apiVersion: v1
kind: Service
metadata:
  name: hello-service # 全域唯一
spec:
  type: NodePort # or LoadBalancer
  ports:
  - port: 3000 #service提供的port
    nodePort: 30390  # 未指定會隨機 只有3000~32767
    protocol: TCP
    targetPort: 3000 #內部port
  - port: 3001
    name: service-port
  selector: #選擇對應pod的標籤
    app: my-deployment
```
- targetPort 未指定會跟port相同
- type NodePort 表示開啟nodeport外網存取模式
- node port 表示透過這個來存取
- type 改成LoadBalancer會自動建立對應的loadbalancer

查看service

> kubectl get services

```
NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.152.183.1     <none>        443/TCP        9d
nginx-svc    NodePort    10.152.183.242   <none>        80:30284/TCP   9d
```

- 可以看到clusterIP
- 其他pod可以透過這個ip存取服務

查看URL

> microk8s.kubectl get all --all-namespaces

```
default       service/apiserver                   NodePort    10.152.183.44    <none>        80:31586/TCP             2m14s
```

