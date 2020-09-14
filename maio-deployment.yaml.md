```
apiVersion: v1
kind: Service
metadata:
  name: maio
  labels:
    app: maio
spec:
  ports:
  - port: 7001
    name: tracker
  - port: 7500
    name: stored
  externalIPs:
  - [YOUR IP ADDRESS]
  selector:
    app: maio
---
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2
kind: Deployment
metadata:
  name: maio
spec:
  selector:
    matchLabels:
      app: maio
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: maio
    spec:
      containers:
      - image: hrchu/mogilefs-all-in-one
        name: maio
        env:
          # Use secret in real usage
        - name: DOMAIN_NAME
          value: testdomain
        - name: CLASS_NAMES
          value: testclass1 testclass2
        ports:
        - containerPort: 7001
        - containerPort: 7500
        volumeMounts:
        - name: maio-mysql-persistent-storage
          mountPath: /var/lib/mysql
        - name: mogdata-persistent-storage
          mountPath: /var/mogdata
      volumes:
      - name: maio-mysql-persistent-storage
        persistentVolumeClaim:
          claimName: maio-mysql-pv-claim
      - name: mogdata-persistent-storage
        persistentVolumeClaim:
          claimName: mogdata-pv-claim
```