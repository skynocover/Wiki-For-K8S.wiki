# health check

## yaml

```yml
apiVersion: apps/v1beta2 # for kubectl versions >= 1.9.0 use apps/v1
kind: Deployment
metadata:
  name: hello-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-deployment
  template:
    metadata:
      labels:
        app: my-deployment
    spec:
      containers:
      - name: webapp
        image: zxcvbnius/docker-demo
        ports:
        - name: webapp-port
          containerPort: 3000 
        livenessProbe:
          httpGet:
            path: / ## 訪問的路徑
            port: webapp-port # 訪問的port
          initialDelaySeconds: 15
          periodSeconds: 15 # 間隔秒數
          timeoutSeconds: 30 
          successThreshold: 1 # 成功次數表正常
          failureThreshold: 3 # 失敗重試次數
```





