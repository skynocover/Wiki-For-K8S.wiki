
依照yml建立pods
> kubectl create -f kubernetes-demo.yaml

將在k8s內的ports export出去
> kubectl port-forward kubernetes-demo-pod 3000:3000

```yml
apiVersion: v1
 kind: Pod
 metadata:
   name: kubernetes-demo-pod
   labels:
     app: demoApp
 spec:
   containers:
     - name: kubernetes-demo-container
       image: hcwxd/kubernetes-demo
       ports:
         - containerPort: 3000
```

## kind

> Pod、Node、Service、Namespace、ReplicationController

## metadata

- name pod的名稱
- labels pad的標籤

## spec

- container
  - name 名稱
  - image 使用的鏡像
  - ports 允許外部資源存取


