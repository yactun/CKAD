Prise de note kubernetes for developers

Docker images :

docker build Dokerfile -t  yactun/monimage
docker push  yactun/monimage
docker run ubuntu
docker ps -a

docker run -p <host_port>:<container_port> <image_name>
Docker run –entry-point sleep2.0  ubuntu-sleeper 10

Kubernetes pod arguments

`code
`

`code`  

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
 volumes:
 - name: app-config-volume
   configMap:
    name: app_config_map   
```



``` yaml
apiVersion: v1
kind ConfigMap
metadate:
 name: theconfigmap
data:
 letest: letest
```

kubectl create secret generic lesecret 
--from*-literal=key=value

docker security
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

Ressources request:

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

service accounts
default service account for each namespace is by default
added to each new pod. you can specify another service account 
by adding inder spec serviceAccountName.

# Taint nodes #

kubectl taint nodes lenode key=value:effect
effect = NoSchedule, PreferNoSchudle, NoExecute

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

Services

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

Network policies
Ingress / Egress ( relative to a pod or group of pods )

``` yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
 name: networkpolicy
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

Kustomize
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
- file1.yaml
- file2.yaml
- file3.yaml
commonLabels:
 company: test

```

Kubectl Kustomize // to build
kubectl apply -k // to apply
kubectl delete -k // to delete

base config, default values
overlays

Ingress 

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

Storage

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

Persistent Volumes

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
  - ReadOnlyMany
  - ReadWriteMany
 hostPath:
   path: /tmp/data 

```
one access mode is needed. I put all possibilities in the same yaml file for reference.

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

Readiness and liveness probes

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