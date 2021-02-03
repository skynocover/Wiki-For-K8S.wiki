# configmap

## 建立 

### create

> kubectl create configmap mysql-host --from-literal=ip=127.0.0.1

```
Name:         mysql-host
Namespace:    default
Labels:       <none>
Annotations:  <none>

Data
====
ip:
----
127.0.0.1
Events:  <none>
```

### 使用conf檔

- kubectl create configmap redis-config --from-file=redis.conf
- my-redis.conf

```
bind 127.0.0.1
port 6379
maxclients 10000
maxmemory 50mb
maxmemory-policy volatile-lru
syslog-enabled yes
dir /var/lib/redis
dbfilename redis.dump.rdb
databases 1
appendfsync everysec
save 600 10
```

## Info

> kubectl get configmap
```
NAME               DATA   AGE
redis-config       1      13s
```

> kubectl describe configmap/redis-config

```
Name:         redis-config
Namespace:    default
Labels:       <none>
Annotations:  <none>

Data
====
redis.conf:
----
bind 127.0.0.1
port 6379
maxclients 10000
maxmemory 50mb
maxmemory-policy volatile-lru
syslog-enabled yes
dir /var/lib/redis
dbfilename redis.dump.rdb
databases 1
appendfsync everysec
save 600 10


Events:  <none>
```

## 刪除

> microk8s kubectl delete configmap/mysql-host

## 實作

- nginx.conf

```nginx
server {
    listen            80;
    server_name       localhost;

    location / {
        proxy_bind 127.0.0.1;
        proxy_pass http://127.0.0.1:3000;
    }

    error_page 500 502 503 504    /50x.html;
    location = /50x.html {
        root    /usr/share/nginx/html;
    }
}
```

> kubectl create configmap nginx-conf --from-file=./my-nginx.conf

- pod.yml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: apiserver
  labels:
    app: webserver
    tier: backend
spec:
  containers:
  - name: nodejs-app
    image: zxcvbnius/docker-demo
    ports:
    - containerPort: 3000
  - name: nginx
    image: nginx:1.13
    ports:
    - containerPort: 80
    volumeMounts:
    - name: nginx-conf-volume
      mountPath: /etc/nginx/conf.d
  volumes:
  - name: nginx-conf-volume
    configMap:
      name: nginx-conf
      items:
      - key: nginx.conf
        path: nginx.conf
```

> kubectl create -f ./pod.yaml

- 將port export出來

> kubectl expose pod apiserver --port=80 --type=NodePort

- 查看port

> minikube service apiserver --url













