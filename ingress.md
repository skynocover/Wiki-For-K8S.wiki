# ingress

> 透過 Ingress 不但能使 Node 對外開放的 port 統一，結合 Ingress Controller 更能在 Kubernetes Cluster 中實現負載平衡 的功能。

## 建立

- ingress.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-1
spec:
  rules:
  - http:
      paths:
      - path: /test
        backend:
          serviceName: test #將path到test的給test的port 80
          servicePort: 80
```

> kubectl create -f ./ingress.yaml




- 對應至不同的service物件

ingress2.yml

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-2
spec:
  rules:
  - host: helloworld-v1.example.com
    http:
      paths:
      - path: /
        backend:
          serviceName: hellworld-v1
          servicePort: 80
  - host: helloworld-v2.example.com
    http:
      paths:
      - path: /
        backend:
          serviceName: helloworld-v2
          servicePort: 80
```

> microk8s kubectl get ing

```
NAME        CLASS    HOSTS                                                 ADDRESS   PORTS   AGE
example-1   <none>   *                                                               80      3m51s
example-2   <none>   helloworld-v1.example.com,helloworld-v2.example.com             80      52s

```

## 終止ssl


- secret.yaml

```yaml
apiVersion: v1
data:
  tls.crt: base64_encoded_cert
  tls.key: base64_encoded_key
kind: Secret
metadata:
  name: ssh-secret
  namespace: default
type: Opaque
```


掛載憑證

- ingress3.yaml


```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-3
spec:
  tls:
  - secretName: ssh-secret
  backend:
    serviceName: apiservice
    servicePort: 80
```

## loadBalancer

> Ingress 本身並沒有提供負載平衡的功能，還需要透過 Ingress Controller 來實現。

### 創建pod

- helloworld-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: helloworld-pod
  labels:
    app: helloworld-pod
    tier: backend
spec:
  containers:
  - name: api-server
    image: zxcvbnius/docker-demo
    ports:
    - containerPort: 3000
```

### 創建service

- helloworld-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: helloworld-service
spec:
  ports:
  - port: 3000
    protocol: TCP
    targetPort: 3000
  selector:
    app: helloworld-pod
```







