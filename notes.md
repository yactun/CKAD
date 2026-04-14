Prise de note kubernetes for developers

### Docker images


docker build Dokerfile -t  yactun/monimage  
docker push  yactun/monimage  
docker run ubuntu  
docker ps -a  # pour voir tous les containers  
docker run -p <host_port>:<container_port> <image_name>  
Docker run –entry-point sleep2.0  ubuntu-sleeper 10  

### Kubernetes pod arguments

``` yaml
apiVersion: v1
King: Pod
metadata:
 name: the_name
spec:
 containers:
 - name: docker-sleeper
   image: docker-sleeper
   command: entrypoint
   args: ”10”
   env:
    - name: laValue
      value: value
    - name: lavalue2
      valueFrom:
       configMapKeyRef:
        name: laconfigMap
        key: lacle
    - name: lavalue2
      valueFrom:
       secretKeyRef:
         name: test
         key: test
   envFrom:
   - configMapRef:
      name: laconfigMap
   - secretRef:
      name: lasecret
   volumeMounts:
    - name: app-config-volume
      mountPath: /var/config
    - name: secret-volume
      mountPath: /var/secret
 volumes:
 - name: app-config-volume
   configMap:
    name: app_config_map
 - name:  secret-volume 
   secret:
    secretName: lesecret
```

``` yaml
apiVersion: v1
kind ConfigMap
metadata:
 name: theconfigmap
data:
 letest: letest
```

kubectl create secret generic lesecret 
--from-literal=key=value  

#### docker security

cat /usr/include/linux/capability.h  
docker run --privileged  
docker run --cap-add  
docker run --user

``` yaml
apiVersion: v1
King: Pod
metadata:
 name: the_name
spec:
 securityContext:
    runAsUser: 1000
 containers:
 - name: docker-sleeper
   image: docker-sleeper
   securityContext:
    runAsUser: 1000
    capabilities:
     add:
      - MAC_ADMIN
```
you can't add capabilities to POD

### Resources request

``` yaml
apiVersion: v1
King: Pod
metadata:
 name: the_name
spec:
 containers:
 - name: docker-sleeper
   image: docker-sleeper
   resources:
    requests:
     memory: "1Gi"
     cpu: 1
    limits:
     memory: 1Gi
     cpu: 1
    
```

resources requests and limits are set by container  

Does ANY container have CPU or memory requests or limits?  
│  
├─ NO → BestEffort  
│  
└─ YES  
  │  
  ├─ Do ALL containers set CPU+memory requests AND limits?  
  │   AND requests == limits for BOTH?  
  │  
  ├─ YES → Guaranteed  
  │  
  └─ NO → Burstable  

### service accounts

default service account for each namespace is by default
added to each new pod. you can specify another service account 
by adding under spec serviceAccountName.

### Taint nodes

kubectl taint nodes lenode key=value:effect  
effect = NoSchedule, PreferNoSchedule, NoExecute  

``` yaml
apiVersion: v1
King: Pod
metadata:
 name: the_name
spec:
 containers:
 - name: docker-sleeper
   image: docker-sleeper
 tolerations:
  - key: "app"
    operator: "Equal"
    value: "blue"
    effect: "NoSchedule"
     
```
Tolerations Pod level, all double quote

### Node affinity

``` yaml
# simple and recommanded
nodeSelector:
 disktype: ssd
 
nodeName: foo-node # schedule pod to specific node

```
### Services

``` yaml
apiVersion: v1
kind: Service
metadata:
 name: the_service
spec:
 type: NodePort
 ports:
   - targetPort: 80
     port: 80
     nodePort: 3008
 selector:
   app: myapp     
```

### Network policies

Ingress / Egress (relative to a pod or group of pods)

``` yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
 name: networkpolicy
 namespace: default
spec:
 podSelector:
  matchLabels:
   role: db
 policyTypes:
 - Ingress
 - Egress
 ingress:
 - from:
   - podSelector:
      matchLabels:
       name: api-pod
     namespaceSelector:
      matchLabels:
       name: prod
   - ipBlock:
      cidr: 192.168.5.10/32 
   ports:
   - protocol: TCP
     port: 3306
 egress:
 - to:
   - ipBlock:
   ports:
   - protocol: TCP
     port:   
```

### Kustomize

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - test.yaml
# list resources here
commonLabels:
 company: test

```

Kubectl Kustomize // to build  
kubectl apply -k // to apply  
kubectl delete -k // to delete  

base config, default values  
overlays  

### Ingress

``` yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
 name: the_service
 annotations:
   nginx.ingress.kubernetes.io/rewrite-target: /
spec:
 rules:
  - host: "foo.bar.com"
    http:
      paths:
      - pathType: Prefix
        path: "/bar"
        backend:
          service:
            name: service1
            port:
              number: 80
     
```

### Storage

``` yaml
apiVersion: v1
King: Pod
metadata:
 name: the_name
spec:
 containers:
 - name: docker-sleeper
   image: docker-sleeper
   volumeMounts:
    - name: app-config-volume
      mountPath: /etc/app-config

 volumes:
  - name: app-config-volume
    hostPath:
      path: /etc/app-config
      type: Directory
 
```

### Persistent Volumes

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
 name: pv-volume
spec:
 capacity:
  storage: 5Gi
 persistentVolumeReclaimPolicy: Retain
 accessModes:
  - ReadWriteOnce
  # - ReadOnlyMany
  # - ReadWriteMany
 hostPath:
   path: /tmp/data 

```

### PVC

``` yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
 name: pvc-volume
spec:
 accessModes:
  - ReadWriteOnce
 selector:
  matchLabels:
   release: stable
 storageClassName: manual  
 resources:
  requests:
   storage: 5Gi

```


```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
    - name: myfrontend
      image: nginx
      volumeMounts:
      - mountPath: "/var/www/html"
        name: mypd
  volumes:
    - name: mypd
      persistentVolumeClaim:
        claimName: myclaim
```

### Readiness and liveness probes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: myfrontend
    image: nginx
    ports:
    - containerPort: 80
    readinessProbe:
     httpGet:
      path: /
      port: 80
     initialDelaySeconds: 5
     periodSeconds: 5
     failureThreshold: 3
    livenessProbe:
     tcpSocket:
      port: 80
     initialDelaySeconds: 15
     periodSeconds: 20
    
```

### Selector and label


kubectl get pods -l app=myapp  
kubectl get pods --selector app=myapp  


### deployment

kubectl -n kube-system rollout history  deployment coredns  
kubectl -n kube-system rollout status coredns  
kubectl -n kube-system rollout undo coredns  
kubectl -n kube-system set  image deployment/coredns coredns=coredns/coredns:1.6.7  
kubectl rollout undo deployment nginx --to-revision=1  
kubectl create deployment nginx --image=nginx:1.14.2 --record  
kubectl rollout status deployment nginx  

```yaml
 strategy:
   type: RollingUpdate
   rollingUpdate:
     maxUnavailable: 1
     maxSurge: 1
```

### jobs
it creates pods and executes them until completion. The number of pods with successful execution is defined by completions. 
The number of pods to create simultaneously is defined by parallelism. 
BackoffLimit is the number of times the job will be retried.

``` yaml 
apiVersion: batch/v1
kind: Job
metadata:
  name: pi
spec:
  completions: 3
  parallelism: 2
  template:
    spec:
      containers:
      - name: pi
        image: perl:5.34.0
        command: ["perl",  "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
  backoffLimit: 4
  activeDeadlineSeconds: 100

```

### Cronjob

need to check the scheduling syntax.

``` yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello
spec:
  schedule: "* * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: hello
            image: busybox:1.28
            imagePullPolicy: IfNotPresent
            command:
            - /bin/sh
            - -c
            - date; echo Hello from the Kubernetes cluster
          restartPolicy: OnFailure
 ```

### Kubeconfig
you can specify the namespace in the context section.  
certificate-authority-data and client-certificate-data are base64 encoded.  
to decode: echo -n "base64encodedstring" | base64 --decode

``` yaml
apiVersion: v1
kind: Config
clusters:
- cluster:
    certificate-authority: /path/to/ca.pem
    server: https://192.168.99.100:8443
  name: kubernetes
contexts:
- context:
    cluster: kubernetes
    user: kubernetes-admin
    namespace: default 
  name: kubernetes   
users:
 - name: kubernetes-admin
   user:
     client-certificate: /path/to/client-certificate.pem
     client-key: /path/to/client-key.pem
current-context: kubernetes 
 
```

### Authentication and Authorization

Kubelets uses node authorizer to authorize requests.
It uses the node name in the client certificate to determine if the request is allowed.  
RBAC : Role Based Access Control  
ClusterRole and Role  
ClusterRoleBinding and RoleBinding  

``` yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
 name: pod-reader
 namespace: default
rules:
 - apiGroups: [""]
   resources: ["pods"]
   verbs: ["get", "watch", "list"]
``` 
``` yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
 name: read-pods
 namespace: default
subjects:
 - kind: User
   name: jane
   apiGroup: rbac.authorization.k8s.io
roleRef:
 kind: Role
 name: pod-reader
 apiGroup: rbac.authorization.k8s.io
``` 

kubectl auth can-i create pods --as=jane -n default  