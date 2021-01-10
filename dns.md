# DNS

> microk8s kubectl enable dns

查看 
> microk8s.kubectl get all --all-namespaces

```
NAMESPACE     NAME                                TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                  AGE
default       service/kubernetes                  ClusterIP   10.152.183.1     <none>        443/TCP                  10d
kube-system   service/metrics-server              ClusterIP   10.152.183.132   <none>        443/TCP                  10d
kube-system   service/kubernetes-dashboard        ClusterIP   10.152.183.95    <none>        443/TCP                  10d
kube-system   service/dashboard-metrics-scraper   ClusterIP   10.152.183.30    <none>        8000/TCP                 10d
default       service/nservice                    NodePort    10.152.183.174   <none>        80:30000/TCP             128m
kube-system   service/kube-dns                    ClusterIP   10.152.183.10    <none>        53/UDP,53/TCP,9153/TCP   18m
```

查看k8s為每個pod建立的config

> kubectl run -i --tty apline --image=alpine --restart=Never -- sh


```
/ # cat /etc/resolv.conf
search default.svc.cluster.local svc.cluster.local cluster.local asia-east1-b.c.k8stest-299810.internal c.k8stest-299810.internal google.internal
nameserver 10.152.183.10
options ndots:5
```
10.152.183.10就是dns的位置



