# IP

## 種類

- Node IP: node的IP
- Pod IP: Pod的IP
- Cluster IP: Service的IP

### Node IP

> 表示實體IP,只要屬於同一網路不管節點是否屬於這個cluster都可以存取

同時,叢集外部的服務要存取內部節點只能使用node IP

### Pod IP

> 通常為虛擬的二層網路

由於k8s要求不同node上的pod可以彼此直接通訊,因此內部的溝通都是使用這層虛擬網路

### Cluster IP

> 偽造的虛擬IP

- Cluster IP無法被Ping
- Cluster只能結合ServicePort組成實際通訊連接阜
- NodeIP, PodIP, ClusterIP採用k8s特殊的路由規則

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-service # 全域唯一
spec:
  type: NodePort # or LoadBalancer
  ports:
  - port: 3000 #service提供的port
    nodePort: 30390  # 未指定會隨機 只有3000~32767
  selector: #選擇對應pod的標籤
    app: my-deployment
```

nodePort 跟 clusterIP 結合才是一個可以被外部訪問的服務


