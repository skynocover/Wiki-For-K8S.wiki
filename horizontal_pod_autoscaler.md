# HPA

> 水平自動擴充

定義pod requests為0.4  
使用量為0.2  
則使用率為50%

## yaml

```yaml
apiVersion: autoscaling/v1
kind: HorizontalPodAutoacaler
metadata:
  name: php-apache
  namespace:  default
spec: 
  maxReplicas: 10
  minReplicas: 1
  scaleTargetRef:
    kind: Deployment
    name: php-apache
  targetCPUUtilizationPercentage: 90
```

超過90%後就會自動擴充



