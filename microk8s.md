
## dashboard

> microk8s.enable dashboard dns

> microk8s.kubectl get all --all-namespaces

- 找尋dashboard的IP

```
NAMESPACE     NAME                                TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                  AGE
default       service/kubernetes                  ClusterIP   10.152.183.1     <none>        443/TCP                  38d
kube-system   service/metrics-server              ClusterIP   10.152.183.132   <none>        443/TCP                  38d
kube-system   service/kubernetes-dashboard        ClusterIP   10.152.183.95    <none>        443/TCP                  38d
kube-system   service/dashboard-metrics-scraper   ClusterIP   10.152.183.30    <none>        8000/TCP                 38d
```

### nginx

```nginx
server {
    listen 3310;
    listen [::]:3310;

    access_log /var/log/nginx/reverse-access.log;
    error_log /var/log/nginx/reverse-error.log;

    location / {
        proxy_pass https://10.152.183.95;
    }
}
```

