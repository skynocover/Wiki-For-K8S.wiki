# Mark

## label

- Pods的標籤
- 每個物件可以同時擁有許多個labels(multiple labels)
- Selector 搜尋用

> kubectl get pods

可以取得

> kubectl label pods my-pod env=production

新增label

## Annotations 

- 不會被K8S使用
- 紀錄pod發行時間版本等

```yml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: webserver
    tier: backend   
  annotations:
    version: latest
    release_date: 2017/12/28
    contact: zxcvbnius@gmail.com
spec:
  containers:
  - name: pod-demo
    image: zxcvbnius/docker-demo
    ports:
    - containerPort: 3000        
```

> kubectl describe pods my-pod

可以取得