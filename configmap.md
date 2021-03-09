# configmap

- 容器內的環境變數
- 啟動指令的啟動參數(需設定為環境變數)
- 以Volume形式掛載為容器內的檔案或目錄
- 只有相同namespace的可以使用config

## 建立 

- yaml
- from literal
- from file

### yaml檔

> kubectl create -f appvars.yml

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: appvars
data:
  applogLevel: info
```

### 逐條指定

> kubectl create configmap mysql-host --from-literal=ip=127.0.0.1 --from-literal=env=dev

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

### volumeMounts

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

### env

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  containers:
  - name: test-pod
  image: busybox
  command: ["/bin/sh","-c","env | grep APP"]
  env:
  - name: APPLOGLEVEL
    valueFrom:
      configMapKeyRef:
        name: cm-appvars
        key: apploglevel
  - name: APPDATADIR
    valueFrom:
      configMapKeyRef:
        name: cm-appvars
        key: appdatadir
  restartPolicy: Never
```


## 在pod中使用

- configMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cm-appvars
data:
  apploglevel: info
  appdatadir: /var/data
```

### valueFrom

-  Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cm-test-pod
spec: 
  containers:
  - name: cm-test
  image: busybox
  command: ["/bin/sh", "-c", "env | grep APP"]
  env:
  - name: APPLOGLEVEL # 指定環境變數名稱
    valueFrom:        # configMape key
      configMapKeyRef:
        name: cm-appvars # 取自cm-appvars
        key: apploglevel # key為apploglevel
  - name: APPDATADIR
    valueFrom:
      configMapKeyRef:
        name: cm-appvars
        key: appdatadir
  restartPolicy: Never
```

- result

```
APPDATADIR=/var/data
APPLOGLEVEL=info
```

### envFrom

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cm-test-pod2
spec: 
  containers:
  - name: cm-test
    image: busybox
    command: ["/bin/sh", "-c", "env | grep app"]
    envFrom:
    - configMapRef:
       name: cm-appvars # 根據cm-appvars自動產生環境變數
  restartPolicy: Never
```

- result

```
apploglevel=info
appdatadir=/var/data
```

### 透過volumnMount來使用configMap

- configMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: volconfig
data:
  key-server: |
    <?xml version:'1.0>
    <Server>
    <.Server>
  key-log: "adfasdf
   adsfsadfsa"
```

- pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volpod
spec:
  containers:
  - name: volcontainer
    image: kubeguide/tomcat-app:v1
    ports:
    - containerPort: 8080
    volumeMounts:
    - name: serverxml
      mountPath: /configfiles
  volumes:
  - name: serverxml
    configMap:
      name: volconfig
      items: ### 若不使用items 可以為每一個config都建立檔案
        - key: key-server
          path: server.xml
        - key: key-log
          path: log.xml   
```

- result

```
kubectl exec -it volpod -- bash

root@volpod:/usr/local/tomcat# cat /configfiles/server.xml
<?xml version:'1.0>
<Server>
<.Server>
```


