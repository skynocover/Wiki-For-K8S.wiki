# Pod

pod具有根容器(pause)  
- 與業務內容無關且不易死亡的容器狀態代表容器組的狀態  
- pod內所有容器共用ip及檔案
- 一個pod內的容器可以輕易地與另外一個容器通訊

## create

> 官方建議使用 replication controller 或是 daemonSet建立pod

依照yml建立pods
> kubectl create -f kubernetes-demo.yaml

## get

> kubectl get pods
```
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   6          9d
```

READY 表示裡面有幾個container

> kubectl describe pod nginx 

```
顯示詳細資訊
```

> kubectl port-forward kubernetes-demo-pod 3000:3000

```
將在k8s內的ports export出去
```

> kubectl attach nginx -i

> kubectl exec <pod> -- <command>

```
執行一個指令
```

> kubectl get pod --show-labels

```
查看label 

NAME    READY   STATUS    RESTARTS   AGE   LABELS
nginx   1/1     Running   6          9d    app=concept-terms
```

> kubectl label pods my-pod version=latest

```
新增label
```

> kubectl delete pod nginx

```
pod "nginx-7f6b4f6485-nvnpv" deleted
```

## yml

```yml
apiVersion: v1
kind: Pod
metadata:
  name: kubernetes-demo-pod
  namespace: string
  labels:
    app: demoApp
  annotations: 
    name: string
spec:
  containers:
    - name: kubernetes-demo-container
      image: hcwxd/kubernetes-demo
      imagePullPolicy: [Always,Never,IfNotPresent]
      command: [string]
      args: [string]
      workingDir: string
      volumeMounts:
      - name: string
        mountPath: string
        readOnly: boolean
      resources:
        requests:
          memory: "64Mi"
          cpu: "250m"
        limits:
          memory: "128Mi"
          cpu: "500m"
      ports:
      - name: string
        containerPort: 3000
        hostPort: int
        protocol: string
      env:
      - name: string
        value: string
      
```

### kind

> Pod、Node、Service、Namespace、ReplicationController

### metadata

- name pod的名稱
- labels pad的標籤
  - k8s會透過label selector 將pod分群管理
- annotations pod的附加資訊
  - 版本號
  - 發布日期

### spec

- container
  - name 名稱
  - image 使用的鏡像
  - ports 允許外部資源存取
  - resources 定義配額限定
  
> resources

必須同時設定requests及limits
- requests 表資源最小申請量,系統必須滿足需求
- limits 表資源最大允許量,若容器試圖超過則會被k8s消除並重啟

> cpu: m

- cpu最小切割單位為1/1000
- 250m表示使用0.25個CPU


## volume

[volume](volume)

```yaml
spec: 
  contianers:
  - name: tomcat
    image: tomcat
    volumeMounts:
    - name: app-logs
      mountPath: /usr/local/tomcat/logs
  - name: busybox
    image: busybox
    volumeMounts:
    - name: app-logs
      mountPath: /logs
  volumes:
  - name: app-logs
    emptyDir: {}
```

## 在container內取得pod資訊

> Downward API

可以使container內取得pod的ip位址及namespace的名稱

- 環境變數
- Volume掛載

### 環境變數

- 將pod資訊給到環境變數

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dapi
spec:
  containers:
    - name: test-container
      image: busybox
      command: ["/bin/sh", "-c", "env"]
      env:
        - name: MY_POD_NAME
          valueFrom: # Downward api特殊寫法
            fieldRef:
              fieldPath: metadata.name # pod 名稱

        - name: MY_POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace # pod namespace
        - name: MY_POD_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP # pod ip
```

- result

```
MY_POD_NAMESPACE=default
MY_POD_IP=10.1.77.15x
MY_POD_NAME=dapi
```

- 將容器資源資訊給到環境變數

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dapi
spec:
  containers:
    - name: test-container
      image: busybox
      command: ["sh","-c"]
      args:
      - while true; do
          echo -en '\n';
          printenv MY_CPU_REQUEST MY_CPU_LIMIT;
          printenv MY_MEM_REQUEST MY_MEM_LIMIT;
          sleep 3600;
        done;
      resources:
        requests:
          memory: "32Mi"
          cpu: "125m"
        limits:
          memory: "64Mi"
          cpu: "250m"
      env:
        - name: MY_CPU_REQUEST
          valueFrom: # Downward api特殊寫法
            resourceFieldRef:
              containerName: test-container
              resource: requests.cpu # downward api
        - name: MY_CPU_LIMIT
          valueFrom:
            resourceFieldRef:
              containerName: test-container
              resource: limits.cpu
        - name: MY_MEM_REQUEST
          valueFrom:
            resourceFieldRef:
              containerName: test-container
              resource: requests.memory
        - name: MY_MEM_LIMIT
          valueFrom:
            resourceFieldRef:
              containerName: test-container
              resource: limits.memory
```

- result

```
1
1
33554432
67108864
```


### Volume掛載

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mount
  labels:
    zone: us-est-coast
    cluster: test-cluster1
    rack: rack-22
  annotations:
    build: two
    builder: john-doe
spec:
  containers:
    - name: test-container
      image: busybox
      command: ["sh","-c"]
      args:
      - while true; do
          if [[ -e /etc/labels ]]; then
            echo -en '\n\n'; cat /etc/labels; fi;
          if [[ -e /etc/annotations ]]; then
            echo -en '\n\n'; cat /etc/annotations; fi;
          sleep 3600;
        done;
      volumeMounts:
        - name: podinfo
          mountPath: /etc
          readOnly: false
  volumes:
    - name: podinfo
      downwardAPI:
        items:
          - path: "labels" # 在容器內產生/etc/labels檔案
            fieldRef:
              fieldPath: metadata.labels # 包含所有metatada.labels的全部label清單
          - path: "annotations"
            fieldRef:
              fieldPath: metadata.annotations
```
  