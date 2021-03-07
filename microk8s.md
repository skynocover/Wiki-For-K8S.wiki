# microk8s

## install

> https://microk8s.io/docs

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

> proxy

```
microk8s kubectl port-forward -n kube-system service/kubernetes-dashboard 10443:443
```

### nginx

```nginx
server {
    listen 8443;
    listen [::]:8443;

    access_log /var/log/nginx/reverse-access.log;
    error_log /var/log/nginx/reverse-error.log;

    location / {
        proxy_pass https://localhost:10443;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection upgrade;
        proxy_set_header Accept-Encoding gzip;
    }
}
```

### token

```
token=$(microk8s kubectl -n kube-system get secret | grep default-token | cut -d " " -f1)
microk8s kubectl -n kube-system describe secret $token
```

```
eyJhbGciOiJSUzI1NiIsImtpZCI6ImhsVGloell3Vjc1cnc5U091NnRQSHJPWGRmc0NVdU10cklCNl9EZ0ltNU0ifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJjb3JlZG5zLXRva2VuLXJ6Y2NsIiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQubmFtZSI6ImNvcmVkbnMiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiIyYzRmZDdjYi1jMWFmLTQ1Y2YtOGExMC1lMzFjYzE1OTk0ODIiLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6a3ViZS1zeXN0ZW06Y29yZWRucyJ9.JoVkhWFaWXChUMGUwikNE9aCDEjXH4X0-LIf9Im2ALSkJdVuWzPfP2XFAu73aYgr3Z0VMyFck_K_KU3BUH3WN0MWi8opLC4jX12nTL2N2TTGSgYFU1olSKcnV1OuAI3MBvTV7FjlWjhOgZ_PB3i0Fay1x2R2wdTczI3D4ZOs2zt1H0Kzlvrgvwl6ELJBuGEspfvaNm_RF2KkpXjb3cZneOvGIIuLmNmb00uQiIs6_WNSnfhztYnihu1fYRdpB5A3xRgpPTBok9Ep1NTiEPTv1P9tzlyBpsXI9iJ-8qfMnoJc9ZGKR9Lv7L4cQL7mZk1jNNlpefKk2si35kQiW77TLw
```

### skip login


> microk8s.kubectl edit deployment/kubernetes-dashboard --namespace=kube-system


```
spec:
      containers:
      - args:
        - --auto-generate-certificates
        - --enable-skip-login
        image: k8s.gcr.io/kubernetes-dashboard-amd64:v1.10.1
"/tmp/kubectl-edit-snu9z.yaml" 102L, 4077C    
```