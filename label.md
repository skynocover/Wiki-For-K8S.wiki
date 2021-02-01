# label

> 一組key=value鍵值對

- 可以被增加到任意數量的資源物件上
- 可以在一個資源上添加任意數量的label
- 可以動態增加與減少
- 定義中繼資料(metadata)

## 常用

### 版本標籤

- release:stable
- release:canary

### 環境標籤

- environment:dev
- environment:qa
- environment:production

### 架構標籤

- tier:frontend
- tier:backend
- tier:middleware

### 分區標籤

- partition:customerA
- partition:customerB

### 品管標籤

- track:daily
- track:weekly

## 標籤選擇器

### 等式基礎(equality-based)

- name=redis-slave
- env!=production

### 集合基礎(set-based)

- name in (redis-master,redis-slave)
- name not in (php-frontend)

###  組合使用

- name=redis-slave,env!=production

## 設定與選擇器

### 設定

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myweb
  labels: 
    app: myweb
```

### RC及service的selector

```yaml
apiVersion: v1
kind: RC
metadata:
  name: myweb
spec:
  replicas: 1
  selector:
    app: myweb
```

### 其餘管理的matchlabel

```yaml
selector: 
  matchLabels: 
    app: myweb
  matchExpressions:
    - {key: tier, operator: In, values: [frontend]}
    - {key: environment, operator: Notin, values: [dev]}
```
- matchLabels 作用與selector相同
- matchExpressions 定義以及和為基礎的篩選條件 可使用in,NotIn,Exists,DoesNotExist



