# Kubernetes (K8s) – Complete Learning Guide

Kubernetes aik open-source container orchestration platform hai jo containerized applications ko deploy, manage, scale aur monitor karne ke liye use hota hai.

Is documentation mein Kubernetes ke basic se advanced concepts tak cover kiye gaye hain, jin mein Architecture, Pods, Deployments, Services, Networking, Storage, Helm, Monitoring, Security aur Production Deployment shamil hain.

---

# Table of Contents

1. Kubernetes Kya Hai?
2. Container Orchestration Kya Hai?
3. Kubernetes Kyun Use Karte Hain?
4. Docker vs Kubernetes
5. Kubernetes Architecture
6. Kubernetes Cluster
7. Control Plane
8. Worker Nodes
9. API Server
10. etcd
11. Scheduler
12. Controller Manager
13. Kubelet
14. Kube Proxy
15. Container Runtime
16. Pods
17. ReplicaSets
18. Deployments
19. Namespaces
20. Services
21. ClusterIP
22. NodePort
23. LoadBalancer
24. Ingress
25. ConfigMaps
26. Secrets
27. Persistent Volumes
28. Persistent Volume Claims
29. Storage Classes
30. Kubernetes Networking
31. Labels and Selectors
32. Annotations
33. Health Checks and Probes
34. Resource Requests and Limits
35. Horizontal Pod Autoscaler
36. Vertical Pod Autoscaler
37. Jobs
38. CronJobs
39. StatefulSets
40. DaemonSets
41. Init Containers
42. Sidecar Containers
43. Rolling Updates
44. Rollbacks
45. Affinity and Anti-Affinity
46. Taints and Tolerations
47. Helm
48. Kubernetes Dashboard
49. Prometheus and Grafana
50. Logging
51. Kubernetes Security
52. RBAC
53. Network Policies
54. Kubernetes with Docker
55. Kubernetes with CI/CD
56. Production Deployment
57. Troubleshooting
58. Best Practices
59. Important kubectl Commands
60. Learning Roadmap
61. Practical Projects
62. Official Resources

---

# 1. Kubernetes Kya Hai?

Kubernetes aik open-source platform hai jo containerized applications ko automatically manage karta hai.

Jab hum Docker ki madad se application ko containers mein package karte hain, to Kubernetes un containers ko different servers par manage aur run karne mein madad karta hai.

Kubernetes ko short form mein K8s bhi kaha jata hai.

### Example

Maan lo hamari aik Full-Stack Application hai jis mein ye services hain:

- React Frontend
- Node.js Backend
- PostgreSQL Database
- Redis Cache
- Background Workers

Agar hum in tamam services ko Docker containers mein run karte hain, to Kubernetes in containers ko manage kar sakta hai.

Kubernetes ki madad se hum:

- Application ko automatically scale kar sakte hain.
- Crash hone wale containers ko dobara start kar sakte hain.
- Multiple servers par applications chala sakte hain.
- Network traffic distribute kar sakte hain.
- Application updates deploy kar sakte hain.
- Application ki health monitor kar sakte hain.

### Simple Architecture

```text
Application
    |
    |-- Frontend Container
    |
    |-- Backend Container
    |
    |-- PostgreSQL Container
    |
    |-- Redis Container
    |
    |-- Worker Container
             |
             |
        Kubernetes
             |
             |
       Container Management
```

---

# 2. Container Orchestration Kya Hai?

Container Orchestration aik automated process hai jis mein containers ko create, manage, scale aur monitor kiya jata hai.

Jab application choti hoti hai to hum Docker commands ki madad se containers manually manage kar sakte hain.

Lekin jab application mein hundreds ya thousands of containers hon, to manually manage karna mushkil ho jata hai.

Misal ke taur par:

```text
Application
    |
    |-- Frontend (5 Containers)
    |
    |-- Backend (10 Containers)
    |
    |-- Database (2 Containers)
    |
    |-- Redis (3 Containers)
    |
    |-- Workers (10 Containers)
```

Ab humein aik aise system ki zaroorat hoti hai jo automatically:

- Containers start kare.
- Containers stop kare.
- Failed containers ko restart kare.
- Traffic distribute kare.
- Resources manage kare.
- Application scale kare.

Isi process ko Container Orchestration kehte hain.

Kubernetes aik popular container orchestration platform hai.

---

# 3. Kubernetes Kyun Use Karte Hain?

Kubernetes modern applications ko manage karne ke liye bohat useful hai.

### 1. Automatic Scaling

Agar application par traffic increase ho jaye to Kubernetes additional Pods create kar sakta hai.

Misal:

```text
Normal Traffic:
Backend Pods = 2

High Traffic:
Backend Pods = 8
```

### 2. Self-Healing

Agar koi Pod ya container crash ho jaye to Kubernetes desired state maintain karne ke liye replacement create kar sakta hai.

### 3. Load Balancing

Kubernetes aik Service ke zariye traffic ko multiple Pods mein distribute kar sakta hai.

### 4. High Availability

Application ko multiple worker nodes par run kiya ja sakta hai.

Agar aik node fail ho jaye to Kubernetes available resources aur scheduling policies ke mutabiq workloads ko doosre nodes par run kar sakta hai.

### 5. Rolling Updates

Application ki new version ko gradually deploy kiya ja sakta hai.

### 6. Rollbacks

Agar new version mein issue aa jaye to previous deployment version par wapas ja sakte hain.

### 7. Service Discovery

Kubernetes DNS ki madad se aik service doosri service ko uske naam se access kar sakti hai.

### 8. Resource Management

CPU aur Memory ko containers ke liye allocate aur limit kiya ja sakta hai.

---

# 4. Docker vs Kubernetes

Docker aur Kubernetes dono container ecosystem ka hissa hain, lekin dono ka kaam different hai.

### Docker

Docker aik platform hai jo applications ko containers mein package aur run karne ke liye use hota hai.

### Kubernetes

Kubernetes aik orchestration platform hai jo multiple containers aur applications ko manage karta hai.

| Docker | Kubernetes |
|---|---|
| Containers create karta hai | Containerized workloads manage karta hai |
| Docker Images build karta hai | Images se Pods run karta hai |
| Individual containers run karta hai | Multiple Pods manage karta hai |
| Docker Compose support karta hai | Deployments aur Services provide karta hai |
| Container packaging | Container orchestration |
| Docker Engine provide karta hai | Cluster management provide karta hai |

### Dono Kaise Kaam Karte Hain?

```text
Developer
    |
    |
Application Code
    |
    |
Dockerfile
    |
    |
Docker Image
    |
    |
Container Registry
    |
    |
Kubernetes Cluster
    |
    |-- Pods
    |-- Deployments
    |-- Services
```

Important: Modern Kubernetes Docker Engine ko directly container runtime ke taur par use nahi karta. Ye containerd aur CRI-O jaise CRI-compatible runtimes use karta hai. Docker se banayi hui images Kubernetes mein run ho sakti hain.

---

# 5. Kubernetes Architecture

Kubernetes ki architecture distributed system par based hai.

Is architecture ke do major parts hain:

1. Control Plane
2. Worker Nodes

### Architecture Diagram

```text
                  Kubernetes Cluster
                          |
             --------------------------
             |                        |
         Control Plane            Worker Nodes
             |                        |
       -------------           -----------------
       |     |     |           |       |       |
      API   etcd  Scheduler   Node1   Node2   Node3
      Server       |
       |           |           |       |       |
       |       Controller     Pods    Pods    Pods
       |        Manager
       |
   Cluster Management
```

### Control Plane

Control Plane poore Kubernetes Cluster ko manage karta hai.

Iski responsibilities:

- Cluster state maintain karna.
- Pods schedule karna.
- API requests process karna.
- Resources monitor karna.
- Desired state maintain karna.

### Worker Nodes

Worker Nodes par actual application workloads run hote hain.

In mein:

- Kubelet
- Container Runtime
- Networking Components
- Pods

shamil hote hain.

---

# 6. Kubernetes Cluster

Kubernetes Cluster aik group of machines hota hai jo mil kar containerized applications run karta hai.

Ye machines physical servers ya virtual machines ho sakti hain.

Cluster ke andar:

- Control Plane
- Worker Nodes
- Pods
- Deployments
- Services
- Networking
- Storage

hote hain.

### Example

```text
Kubernetes Cluster
    |
    |-- Control Plane
    |
    |-- Worker Node 1
    |       |
    |       |-- Frontend Pod
    |       |-- Backend Pod
    |
    |-- Worker Node 2
    |       |
    |       |-- PostgreSQL Pod
    |       |-- Redis Pod
    |
    |-- Worker Node 3
            |
            |-- Worker Pod
```

### Cluster Check Karna

```bash
kubectl cluster-info
```

Nodes dekhne ke liye:

```bash
kubectl get nodes
```

---

# 7. Control Plane

Control Plane Kubernetes Cluster ka central management component hota hai.

Ye decide karta hai ke application kahan run hogi, kitne Pods run honge aur cluster ki current state kya hai.

Control Plane ke major components:

1. API Server
2. etcd
3. Scheduler
4. Controller Manager

### Example

Agar hum command run karte hain:

```bash
kubectl scale deployment backend --replicas=5
```

To Kubernetes desired replicas ki quantity 5 set karta hai.

Control Plane ensure karta hai ke 5 Pods available hon.

---

# 8. Worker Nodes

Worker Nodes wo machines hoti hain jin par application ke containers run hote hain.

Har Worker Node par aam tor par ye components hote hain:

### 1. Kubelet

API Server ke saath communicate karta hai aur Pods ko manage karta hai.

### 2. Container Runtime

Containers ko run karta hai.

### 3. Kube Proxy

Service networking ke liye network rules manage karta hai, agar cluster mein ye component use ho raha ho.

### 4. Pods

Application containers ko run karte hain.

### Example

```text
Worker Node
    |
    |-- Kubelet
    |
    |-- Container Runtime
    |
    |-- Networking
    |
    |-- Backend Pod
    |
    |-- Frontend Pod
    |
    |-- Redis Pod
```

---

# 9. API Server

API Server Kubernetes ka main communication component hai.

Kubernetes ke tamam resources API Server ke through manage kiye ja sakte hain.

Jab hum kubectl command execute karte hain to kubectl API Server ko request send karta hai.

### Example

```bash
kubectl get pods
```

Is command ka process:

1. kubectl request send karta hai.
2. API Server request receive karta hai.
3. Authentication aur Authorization check hoti hai.
4. Required information retrieve ki jati hai.
5. Result user ko return hota hai.

API Server Kubernetes cluster ka central interface hota hai.

---

# 10. etcd

etcd aik distributed key-value database hai jo Kubernetes ka cluster data store karta hai.

Is mein Kubernetes resources aur cluster state ki information hoti hai.

### etcd Kya Store Karta Hai?

- Nodes Information
- Pods Information
- Deployments
- Services
- Configurations
- Secrets
- Cluster Metadata

### Architecture

```text
Kubernetes
    |
    |
API Server
    |
    |
etcd Database
    |
    |-- Cluster State
    |-- Pod Information
    |-- Node Information
    |-- Deployment Information
```

etcd Kubernetes ke liye bohat important hai.

Production environment mein etcd ke regular backups aur recovery plan zaroori hain.

---

# 11. Scheduler

Kubernetes Scheduler decide karta hai ke new Pod kis Worker Node par run hona chahiye.

Ye different factors check karta hai:

- Available CPU
- Available Memory
- Node Health
- Node Affinity
- Pod Affinity
- Taints and Tolerations
- Scheduling Policies

### Example

```text
New Backend Pod
       |
       |
   Scheduler
       |
   -----------
   |    |    |
 Node1 Node2 Node3
       |
       |
   Selected Node
```

Scheduler available resources aur scheduling rules ko dekh kar suitable node select karta hai.

---

# 12. Controller Manager

Controller Manager Kubernetes ke multiple controllers ko manage karta hai.

Controllers continuously cluster ki current state aur desired state compare karte hain.

Agar dono mein difference ho to corrective action liya jata hai.

### Example

Desired State:

```text
Backend Replicas = 3
```

Current State:

```text
Backend Replicas = 2
```

Kubernetes aik additional Pod create karega.

Is process ko Reconciliation kehte hain.

---

# 13. Kubelet

Kubelet aik agent hai jo har Worker Node par run karta hai.

Ye API Server se instructions receive karta hai aur ensure karta hai ke assigned Pods properly run ho rahe hon.

### Responsibilities

- Containers start karwana.
- Pod lifecycle manage karna.
- Container Runtime se communicate karna.
- Health Checks execute karna.
- Node status report karna.

---

# 14. Kube Proxy

Kube Proxy Kubernetes ka networking component hai.

Ye Kubernetes Services ke network rules configure karta hai taake applications aik doosre ke saath communicate kar saken.

### Example

```text
Backend Service
       |
       |
   Kube Proxy
       |
   -----------
   |         |
 Backend 1  Backend 2
```

Kube Proxy traffic ko Service ke available backend Pods tak pohanchane mein madad karta hai.

Note: Kuch modern networking solutions Kube Proxy ki functionality ko apne data plane se replace kar sakte hain.

---

# 15. Container Runtime

Container Runtime wo software hai jo actual containers ko run karta hai.

Kubernetes Container Runtime Interface (CRI) ke zariye runtime ke saath communicate karta hai.

Popular container runtimes:

- containerd
- CRI-O

### Responsibilities

- Container Create Karna
- Container Start Karna
- Container Stop Karna
- Container Remove Karna
- Container Lifecycle Manage Karna

---

# 16. Pods

Pod Kubernetes ki sab se choti deployable unit hoti hai.

Pod ke andar aik ya aik se zyada containers ho sakte hain.

Pod ke containers:

- Same Network Namespace share karte hain.
- Same Pod IP use karte hain.
- Shared Volumes access kar sakte hain.

Aam tor par aik Pod mein aik main application container hota hai.

### Example

```text
Backend Pod
    |
    |-- Node.js Container
    |
    |-- Logging Sidecar Container
```

### Pod YAML File

File:

```text
pod.yaml
```

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: backend-pod

spec:
  containers:
    - name: backend
      image: nginx:alpine
      ports:
        - containerPort: 80
```

### Pod Create Karna

```bash
kubectl apply -f pod.yaml
```

### Pods List Karna

```bash
kubectl get pods
```

### Pod Details

```bash
kubectl describe pod backend-pod
```

### Pod Delete Karna

```bash
kubectl delete pod backend-pod
```

---

# 17. ReplicaSets

ReplicaSet ensure karta hai ke application ke specified number of Pods continuously run karte rahen.

Misal ke taur par agar humein backend ke 3 instances chahiye to ReplicaSet 3 Pods maintain karega.

### Architecture

```text
ReplicaSet
    |
    |-- Backend Pod 1
    |
    |-- Backend Pod 2
    |
    |-- Backend Pod 3
```

### YAML Example

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: backend-replicaset

spec:
  replicas: 3

  selector:
    matchLabels:
      app: backend

  template:
    metadata:
      labels:
        app: backend

    spec:
      containers:
        - name: backend
          image: nginx:alpine
          ports:
            - containerPort: 80
```

### Create ReplicaSet

```bash
kubectl apply -f replicaset.yaml
```

### Check ReplicaSets

```bash
kubectl get replicasets
```

Normally applications ke liye direct ReplicaSet ki bajaye Deployment use ki jati hai.

---

# 18. Deployments

Deployment Kubernetes ka aik important resource hai jo application ke Pods aur ReplicaSets ko manage karta hai.

Deployment ki madad se hum:

- Application deploy kar sakte hain.
- Replicas increase ya decrease kar sakte hain.
- Application update kar sakte hain.
- Previous version par rollback kar sakte hain.
- Rolling Updates perform kar sakte hain.

### Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: backend

spec:
  replicas: 3

  selector:
    matchLabels:
      app: backend

  template:
    metadata:
      labels:
        app: backend

    spec:
      containers:
        - name: backend
          image: nginx:alpine

          ports:
            - containerPort: 80
```

### Deployment Create Karna

```bash
kubectl apply -f deployment.yaml
```

### Deployments Check Karna

```bash
kubectl get deployments
```

### Replicas Increase Karna

```bash
kubectl scale deployment backend --replicas=5
```

### Image Update Karna

```bash
kubectl set image deployment/backend backend=nginx:1.27
```

### Deployment Status

```bash
kubectl rollout status deployment/backend
```

---

# 19. Namespaces

Namespaces Kubernetes Cluster ke andar resources ko logically separate karne ke liye use hote hain.

Agar aik cluster mein multiple projects ya teams kaam kar rahi hon to namespaces unke resources organize karne mein madad karte hain.

### Common Namespaces

- default
- kube-system
- kube-public
- kube-node-lease
- development
- staging
- production

### Namespace Create Karna

```bash
kubectl create namespace development
```

### Namespaces List Karna

```bash
kubectl get namespaces
```

### Specific Namespace Mein Pods Dekhna

```bash
kubectl get pods -n development
```

### Namespace Mein Deployment Create Karna

```bash
kubectl apply -f deployment.yaml -n development
```

Namespaces organization aur access control mein madad karte hain, lekin complete security isolation provide nahi karte.

---

# 20. Services

Kubernetes Service aik stable network endpoint provide karti hai jis ke zariye hum Pods ko access kar sakte hain.

Pods recreate hone par unki IP addresses change ho sakti hain.

Service aik stable address provide karti hai.

### Example

```text
Frontend
    |
    |
Backend Service
    |
    |-- Backend Pod 1
    |
    |-- Backend Pod 2
    |
    |-- Backend Pod 3
```

### Service YAML

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend-service

spec:
  selector:
    app: backend

  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000

  type: ClusterIP
```

### Service Create Karna

```bash
kubectl apply -f service.yaml
```

### Services Check Karna

```bash
kubectl get services
```

---

# 21. ClusterIP

ClusterIP Kubernetes Service ki default type hai.

Ye service ko sirf Kubernetes Cluster ke andar accessible banati hai.

External users directly ClusterIP ko access nahi kar sakte.

### Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend-service

spec:
  type: ClusterIP

  selector:
    app: backend

  ports:
    - port: 80
      targetPort: 3000
```

### Use Cases

- Backend APIs
- Internal Microservices
- PostgreSQL
- MongoDB
- Redis

---

# 22. NodePort

NodePort Service application ko Worker Node ke IP aur aik specific port ke zariye access karne ki permission deti hai.

### Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: frontend-service

spec:
  type: NodePort

  selector:
    app: frontend

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

### Access

```text
http://NODE_IP:30080
```

NodePort ka default port range 30000 se 32767 hota hai.

---

# 23. LoadBalancer

LoadBalancer Service application ko external load balancer ke zariye expose karti hai.

Ye zyada tar cloud environments mein use hoti hai.

### Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: frontend-service

spec:
  type: LoadBalancer

  selector:
    app: frontend

  ports:
    - port: 80
      targetPort: 80
```

### Use Cases

- Public Websites
- Backend APIs
- External Applications
- Cloud Deployments

Local Kubernetes cluster mein external LoadBalancer implementation ki zaroorat ho sakti hai.

---

# 24. Ingress

Ingress Kubernetes mein HTTP aur HTTPS traffic ko manage karne ke liye use hota hai.

Iski madad se aik hi domain ke through multiple applications access ki ja sakti hain.

### Features

- Domain Routing
- Path Routing
- HTTPS
- SSL/TLS Configuration
- Host-Based Routing

Ingress ko work karne ke liye Ingress Controller ki zaroorat hoti hai.

### Ingress YAML

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: app-ingress

spec:
  ingressClassName: nginx

  rules:
    - host: example.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: frontend-service

                port:
                  number: 80

          - path: /api
            pathType: Prefix

            backend:
              service:
                name: backend-service

                port:
                  number: 80
```

### Routing Example

```text
example.com
    |
    |-- /       -> Frontend Service
    |
    |-- /api    -> Backend Service
```

---

# 25. ConfigMaps

ConfigMap Kubernetes mein non-sensitive configuration data store karne ke liye use hota hai.

Iski madad se application configuration ko Docker Image se separate rakha ja sakta hai.

### Example

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: backend-config

data:
  NODE_ENV: production
  PORT: "3000"
  LOG_LEVEL: info
```

### Deployment Mein Use Karna

```yaml
spec:
  containers:
    - name: backend
      image: my-backend:v1

      envFrom:
        - configMapRef:
            name: backend-config
```

### ConfigMap Use Cases

- Environment Variables
- Application Settings
- API URLs
- Feature Flags
- Configuration Files

Passwords aur sensitive information ConfigMaps mein store nahi karni chahiye.

---

# 26. Secrets

Kubernetes Secrets sensitive information store karne ke liye use hote hain.

Examples:

- Database Passwords
- API Keys
- Authentication Tokens
- TLS Certificates

### Secret Create Karna

```bash
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=my-password
```

### Secrets List Karna

```bash
kubectl get secrets
```

### Deployment Mein Secret Use Karna

```yaml
spec:
  containers:
    - name: backend
      image: my-backend:v1

      env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: username

        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
```

### Important Security Points

- Secret data base64 encoded hota hai, automatically encrypted nahi.
- Encryption at rest enable karni chahiye.
- RBAC permissions restrict karni chahiye.
- Credentials GitHub par upload nahi karne chahiye.
- Production mein external secrets manager use kiya ja sakta hai.

---

# 27. Persistent Volumes (PV)

Persistent Volume Kubernetes mein storage represent karta hai.

Iska purpose application ka data permanently save rakhna hota hai.

Agar Pod delete ho jaye ya recreate ho jaye to persistent storage mein mojood data retain reh sakta hai.

### Use Cases

- PostgreSQL Database
- MongoDB Database
- Uploaded Files
- Application Data
- Persistent Logs

### Persistent Volume YAML

```yaml
apiVersion: v1
kind: PersistentVolume

metadata:
  name: postgres-pv

spec:
  capacity:
    storage: 5Gi

  accessModes:
    - ReadWriteOnce

  hostPath:
    path: /mnt/data/postgres
```

Ye `hostPath` example local testing ke liye hai. Production mein suitable network ya cloud storage use karna behtar hai.

---

# 28. Persistent Volume Claims (PVC)

Persistent Volume Claim aik application ki taraf se storage ki request hoti hai.

Pod directly storage infrastructure manage karne ki bajaye PVC use karta hai.

### PVC YAML

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: postgres-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 5Gi
```

### Pod Mein PVC Use Karna

```yaml
spec:
  containers:
    - name: postgres
      image: postgres:17

      volumeMounts:
        - mountPath: /var/lib/postgresql/data
          name: postgres-storage

  volumes:
    - name: postgres-storage
      persistentVolumeClaim:
        claimName: postgres-pvc
```

---

# 29. Storage Classes

StorageClass Kubernetes mein storage ki provisioning define karta hai.

Iski madad se Kubernetes automatically storage create kar sakta hai.

Popular storage options:

- AWS EBS
- Google Persistent Disk
- Azure Disk
- Ceph
- Local Storage

### Example

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass

metadata:
  name: fast-storage

provisioner: kubernetes.io/no-provisioner

volumeBindingMode: WaitForFirstConsumer
```

Production environment mein actual storage provider ka supported provisioner configure karna hota hai.

---

# 30. Kubernetes Networking

Kubernetes Networking different Pods, Services aur external clients ke darmiyan communication provide karti hai.

### Networking Types

1. Pod-to-Pod Communication
2. Container-to-Container Communication
3. Pod-to-Service Communication
4. External-to-Service Communication

### Architecture

```text
             Internet
                |
                |
             Ingress
                |
                |
             Service
                |
          ------------
          |          |
        Pod 1      Pod 2
          |          |
       Backend    Backend
```

### Important Concepts

**Pod Networking:**

Har Pod ko apna IP address milta hai.

**Service Networking:**

Services Pods ko stable network endpoint provide karti hain.

**DNS:**

Kubernetes DNS services ko unke names ke through discover karne mein madad karta hai.

**CNI:**

Container Network Interface Kubernetes mein networking implement karne ke liye use hota hai.

Popular CNI Plugins:

- Calico
- Cilium
- Flannel

---

# 31. Labels and Selectors

Labels Kubernetes resources ke saath attach hone wali key-value pairs hoti hain.

Ye resources ko organize aur identify karne ke liye use hoti hain.

### Example

```yaml
metadata:
  labels:
    app: backend
    environment: production
    version: v1
```

### Selectors

Selectors labels ki madad se specific resources ko identify karte hain.

```yaml
selector:
  matchLabels:
    app: backend
```

Services aur Deployments labels aur selectors ka bohat zyada use karte hain.

---

# 32. Annotations

Annotations Kubernetes resources ke saath additional information attach karne ke liye use hoti hain.

Labels ki tarah annotations bhi metadata hoti hain, lekin inka primary purpose resource selection nahi hota.

### Example

```yaml
metadata:
  annotations:
    description: "Production backend application"
    owner: "development-team"
```

### Use Cases

- Application Description
- Deployment Information
- Build Information
- Monitoring Configuration
- Tool Metadata

---

# 33. Health Checks and Probes

Kubernetes Probes application ki health aur readiness check karne ke liye use hoti hain.

Probes ki 3 main types hain.

### 1. Liveness Probe

Ye check karti hai ke application properly run kar rahi hai ya nahi.

Agar Liveness Probe repeatedly fail ho jaye to Kubernetes container restart kar sakta hai.

### 2. Readiness Probe

Ye check karti hai ke application traffic receive karne ke liye ready hai ya nahi.

Agar Readiness Probe fail ho to Pod ko Service ke traffic endpoints se temporarily remove kar diya jata hai.

### 3. Startup Probe

Ye check karti hai ke application startup process complete kar chuki hai ya nahi.

Ye un applications ke liye useful hai jinhein start hone mein zyada time lagta hai.

### Example

```yaml
containers:
  - name: backend
    image: my-backend:v1

    ports:
      - containerPort: 3000

    startupProbe:
      httpGet:
        path: /health
        port: 3000
      failureThreshold: 30
      periodSeconds: 10

    readinessProbe:
      httpGet:
        path: /ready
        port: 3000
      periodSeconds: 5

    livenessProbe:
      httpGet:
        path: /health
        port: 3000
      periodSeconds: 10
```

Application mein `/health` aur `/ready` endpoints implement hone chahiye.

---

# 34. Resource Requests and Limits

Kubernetes mein CPU aur Memory resources define kiye ja sakte hain.

### Requests

Requests batati hain ke container ko scheduling ke liye kitne minimum resources chahiye.

### Limits

Limits container ke resource consumption ki maximum boundary define karti hain.

### Example

```yaml
resources:

  requests:
    memory: "128Mi"
    cpu: "250m"

  limits:
    memory: "512Mi"
    cpu: "1000m"
```

### CPU Units

- 1000m = 1 CPU Core
- 500m = 0.5 CPU Core
- 250m = 0.25 CPU Core

### Memory Units

- Mi = Mebibytes
- Gi = Gibibytes

Resource limits application performance aur server resources manage karne mein madad karti hain.

---

# 35. Horizontal Pod Autoscaler (HPA)

Horizontal Pod Autoscaler application ke Pods ki quantity automatically increase ya decrease karta hai.

Ye CPU, Memory ya custom metrics ke basis par scaling kar sakta hai.

### Example

```text
Normal Traffic
      |
      |
  2 Backend Pods

High Traffic
      |
      |
  HPA Scaling
      |
      |
  8 Backend Pods
```

### HPA YAML

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler

metadata:
  name: backend-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend

  minReplicas: 2
  maxReplicas: 10

  metrics:
    - type: Resource

      resource:
        name: cpu

        target:
          type: Utilization
          averageUtilization: 70
```

HPA ko CPU aur Memory metrics ke liye Metrics Server ya suitable metrics source ki zaroorat hoti hai.

---

# 36. Vertical Pod Autoscaler (VPA)

Vertical Pod Autoscaler containers ke CPU aur Memory resource requests ko automatically recommend ya adjust karta hai.

Iska purpose application ko suitable resources provide karna hai.

### HPA vs VPA

| HPA | VPA |
|---|---|
| Pods ki quantity change karta hai | Resource requests adjust karta hai |
| Horizontal Scaling | Vertical Scaling |
| Traffic handle karta hai | Resource optimization karta hai |

VPA aik additional component hai jise cluster mein install karna hota hai.

---

# 37. Jobs

Kubernetes Job aik specific task ko execute karta hai aur successful completion tak usay manage karta hai.

### Use Cases

- Database Migration
- Data Processing
- One-Time Scripts
- Background Tasks
- Batch Processing

### YAML Example

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: database-migration

spec:
  template:
    spec:
      containers:
        - name: migration
          image: my-backend:v1
          command: ["npm", "run", "migrate"]

      restartPolicy: Never
```

### Jobs Check Karna

```bash
kubectl get jobs
```

---

# 38. CronJobs

CronJob scheduled tasks ko automatically execute karta hai.

Ye Linux Cron ki tarah schedule ke mutabiq Jobs run karta hai.

### Use Cases

- Daily Database Backup
- Daily Reports
- Temporary Files Cleanup
- Scheduled Tasks
- Data Processing

### YAML Example

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: daily-backup

spec:
  schedule: "0 2 * * *"

  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: backup-image:v1
              command: ["sh", "-c", "echo Running backup"]

          restartPolicy: OnFailure
```

Ye CronJob rozana 2:00 AM par run hoga. Default timezone UTC hota hai, jab tak explicitly doosra timezone configure na kiya jaye.

---

# 39. StatefulSets

StatefulSet stateful applications ko manage karne ke liye use hota hai.

Ye un applications ke liye useful hai jinhein stable identity aur persistent storage ki zaroorat hoti hai.

### Use Cases

- PostgreSQL
- MongoDB
- Kafka
- Distributed Databases

### Features

- Stable Pod Names
- Stable Network Identity
- Persistent Storage
- Ordered Deployment
- Controlled Scaling

### YAML Example

```yaml
apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: database

spec:
  serviceName: database
  replicas: 2

  selector:
    matchLabels:
      app: database

  template:
    metadata:
      labels:
        app: database

    spec:
      containers:
        - name: database
          image: postgres:17

          ports:
            - containerPort: 5432
```

Production mein database ke liye persistent storage, credentials, replication aur backups separately configure karne chahiye.

---

# 40. DaemonSets

DaemonSet ensure karta hai ke har eligible Worker Node par aik Pod run ho.

Ye infrastructure-level services ke liye useful hota hai.

### Use Cases

- Monitoring Agents
- Logging Agents
- Security Agents
- Networking Agents

### YAML Example

```yaml
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: monitoring-agent

spec:
  selector:
    matchLabels:
      app: monitoring-agent

  template:
    metadata:
      labels:
        app: monitoring-agent

    spec:
      containers:
        - name: agent
          image: nginx:alpine
```

---

# 41. Init Containers

Init Containers main application containers start hone se pehle execute hote hain.

Ye application initialization aur dependencies prepare karne ke liye use hote hain.

### Use Cases

- Database Readiness Check
- Configuration Preparation
- Initialization Scripts
- Dependency Checks

### YAML Example

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: backend

spec:
  initContainers:
    - name: initialization
      image: busybox
      command:
        - sh
        - -c
        - echo "Initializing application"

  containers:
    - name: backend
      image: nginx:alpine
```

Init Containers successful completion ke baad hi normal application containers start hote hain.

---

# 42. Sidecar Containers

Sidecar Container aik additional container hota hai jo main application container ke saath same Pod mein run karta hai.

Iska purpose main application ko additional functionality provide karna hota hai.

### Use Cases

- Logging
- Monitoring
- Proxy Services
- Security
- File Synchronization

### Example

```text
Backend Pod
    |
    |-- Main Backend Container
    |
    |-- Logging Sidecar
    |
    |-- Monitoring Sidecar
```

Same Pod ke containers localhost ke zariye communicate kar sakte hain.

---

# 43. Rolling Updates

Rolling Update application ki new version deploy karne ka aik process hai.

Is mein purane Pods ko gradually replace karke naye Pods run kiye jate hain.

Is se deployment ke waqt downtime kam karne mein madad milti hai.

### Example

```text
Old Version: backend:v1
        |
        |
   Rolling Update
        |
        |
New Version: backend:v2
```

### Update Command

```bash
kubectl set image deployment/backend backend=backend:v2
```

### Status Check

```bash
kubectl rollout status deployment/backend
```

### History Check

```bash
kubectl rollout history deployment/backend
```

---

# 44. Rollbacks

Rollback ka matlab application ko previous Deployment version par wapas le jana hai.

Agar new version mein bugs ya errors hon to previous stable version restore kiya ja sakta hai.

### Rollback Command

```bash
kubectl rollout undo deployment/backend
```

### Specific Revision

```bash
kubectl rollout undo deployment/backend --to-revision=2
```

### Status Check

```bash
kubectl rollout status deployment/backend
```

---

# 45. Affinity and Anti-Affinity

Affinity aur Anti-Affinity Kubernetes mein Pods ki scheduling control karne ke liye use hote hain.

### Node Affinity

Ye define karti hai ke Pod kis Node par run hona chahiye.

### Pod Affinity

Ye matching Pods ko aik doosre ke qareeb schedule karne ki preference deti hai.

### Pod Anti-Affinity

Ye matching Pods ko different Nodes par schedule karne ki preference deti hai.

### Use Cases

- High Availability
- Workload Separation
- Performance Optimization
- Zone Distribution

---

# 46. Taints and Tolerations

Taints aur Tolerations Kubernetes mein Pod scheduling control karne ke liye use hote hain.

### Taints

Taints kisi Node par Pods ki scheduling restrict karte hain.

### Tolerations

Tolerations kisi Pod ko matching taint wale Node par schedule hone ki permission dete hain.

### Taint Add Karna

```bash
kubectl taint nodes node1 dedicated=database:NoSchedule
```

### Taint Remove Karna

```bash
kubectl taint nodes node1 dedicated=database:NoSchedule-
```

### Taint Effects

- NoSchedule
- PreferNoSchedule
- NoExecute

Ye features specific workloads ko specific Nodes par run karne mein madad karte hain.

---

# 47. Helm

Helm Kubernetes ka Package Manager hai.

Iski madad se Kubernetes applications ko easily install, configure aur manage kiya ja sakta hai.

Helm packages ko Charts kaha jata hai.

Aik Helm Chart mein ye resources ho sakte hain:

- Deployments
- Services
- ConfigMaps
- Secrets
- Ingress
- Storage Configurations

### Helm Install Karna

Official Guide:

https://helm.sh/docs/intro/install/

### Chart Search Karna

```bash
helm search hub nginx
```

### Repository Add Karna

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

### Repository Update Karna

```bash
helm repo update
```

### Application Install Karna

```bash
helm install my-nginx bitnami/nginx
```

### Installed Releases Dekhna

```bash
helm list
```

### Application Upgrade Karna

```bash
helm upgrade my-nginx bitnami/nginx
```

### Application Uninstall Karna

```bash
helm uninstall my-nginx
```

Helm large Kubernetes applications ko manage karne mein bohat useful hai.

---

# 48. Kubernetes Dashboard

Kubernetes Dashboard aik web-based interface hai jis ke zariye Kubernetes Cluster ko visually manage kiya ja sakta hai.

Is mein hum:

- Pods dekh sakte hain.
- Deployments manage kar sakte hain.
- Services inspect kar sakte hain.
- Nodes monitor kar sakte hain.
- Namespaces manage kar sakte hain.
- Resources ki details dekh sakte hain.

Official Documentation:

https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/

Dashboard ko secure authentication aur authorization ke saath configure karna chahiye.

---

# 49. Monitoring with Prometheus and Grafana

Production applications mein monitoring bohat important hoti hai.

Prometheus aur Grafana Kubernetes monitoring ke liye popular tools hain.

### Prometheus

Prometheus aik monitoring aur time-series database system hai.

Ye different metrics collect karta hai.

Examples:

- CPU Usage
- Memory Usage
- Network Traffic
- Node Metrics
- Pod Metrics
- Application Metrics

### Grafana

Grafana collected metrics ko visual dashboards ki form mein display karta hai.

Features:

- Real-Time Dashboards
- Monitoring Graphs
- Alerts
- Performance Reports

### Architecture

```text
Kubernetes Cluster
       |
       |
   Prometheus
       |
       |
    Metrics
       |
       |
    Grafana
       |
       |
   Dashboards
```

Official Websites:

- https://prometheus.io/
- https://grafana.com/

---

# 50. Logging

Logging application ke errors aur activities record karne ke liye use hoti hai.

Kubernetes mein containers ke stdout aur stderr logs ko access kiya ja sakta hai.

Popular Logging Tools:

- Fluent Bit
- Fluentd
- Loki
- Elasticsearch
- OpenSearch

### Pod Logs Dekhna

```bash
kubectl logs backend-pod
```

### Live Logs Dekhna

```bash
kubectl logs -f backend-pod
```

### Previous Container Logs

```bash
kubectl logs backend-pod --previous
```

### Specific Container Logs

```bash
kubectl logs backend-pod -c backend
```

---

# 51. Kubernetes Security

Kubernetes Security ka purpose applications, containers aur cluster infrastructure ko secure rakhna hai.

### Important Security Areas

1. Authentication
2. Authorization
3. Network Security
4. Secrets Management
5. Container Security
6. Access Control
7. Resource Isolation

### Security Best Practices

- RBAC use karein.
- Secrets ko secure rakhein.
- Trusted Docker Images use karein.
- Container Images scan karein.
- Privileged containers avoid karein.
- Network Policies implement karein.
- API Server access restrict karein.
- Kubernetes regularly update karein.
- Credentials rotate karein.
- Pod Security Standards apply karein.

---

# 52. RBAC

RBAC ka full form Role-Based Access Control hai.

Iska purpose Kubernetes resources par users aur applications ki permissions control karna hai.

### Main Components

- Role
- ClusterRole
- RoleBinding
- ClusterRoleBinding
- ServiceAccount

### Role YAML

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  namespace: development
  name: pod-reader

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

### RoleBinding YAML

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: read-pods
  namespace: development

subjects:
  - kind: ServiceAccount
    name: developer
    namespace: development

roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Is example mein developer ServiceAccount ko development namespace ke Pods read karne ki permission milti hai.

---

# 53. Network Policies

Network Policies Kubernetes mein Pods ke darmiyan network traffic control karti hain.

Inki madad se hum define kar sakte hain ke kaun si application doosri application ke saath communicate kar sakti hai.

### Example

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: backend-policy

spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
```

Is configuration mein matching frontend Pods ko backend Pods tak incoming traffic bhejne ki permission milti hai.

Network Policies implement karne ke liye compatible CNI plugin ki zaroorat hoti hai.

---

# 54. Kubernetes with Docker

Docker aur Kubernetes ko aik hi development workflow mein use kiya ja sakta hai.

Docker application ki image banata hai aur Kubernetes us image ko deploy aur manage karta hai.

### Workflow

```text
Developer
    |
    |
Application Code
    |
    |
Dockerfile
    |
    |
Docker Build
    |
    |
Docker Image
    |
    |
Container Registry
    |
    |
Kubernetes Cluster
    |
    |
Deployment
    |
    |
Pods
```

### Docker Image Build Karna

```bash
docker build -t username/backend:v1 .
```

### Image Push Karna

```bash
docker push username/backend:v1
```

### Kubernetes Deployment Create Karna

```bash
kubectl create deployment backend \
  --image=username/backend:v1
```

### Application Scale Karna

```bash
kubectl scale deployment backend --replicas=3
```

---

# 55. Kubernetes with CI/CD

Kubernetes ko CI/CD pipelines ke saath integrate kiya ja sakta hai.

CI/CD ka matlab hai:

- Continuous Integration
- Continuous Delivery
- Continuous Deployment

### Workflow

```text
Developer
    |
    |
Git Push
    |
    |
GitHub Repository
    |
    |
GitHub Actions
    |
    |-- Run Tests
    |-- Build Docker Image
    |-- Scan Image
    |-- Push Image
    |
    |
Container Registry
    |
    |
Kubernetes Cluster
    |
    |
Application Deployment
```

### Popular CI/CD Tools

- GitHub Actions
- GitLab CI/CD
- Jenkins
- Argo CD
- Flux CD

### Deployment Command

```bash
kubectl set image deployment/backend \
  backend=username/backend:v2
```

### Deployment Verify Karna

```bash
kubectl rollout status deployment/backend
```

Production mein deployment credentials ko secure rakhna zaroori hai.

---

# 56. Kubernetes Production Deployment

Production environment mein Kubernetes aik large application architecture manage kar sakta hai.

### Production Architecture

```text
                 Internet
                    |
                    |
             Cloud Load Balancer
                    |
                    |
                  Ingress
                    |
          ---------------------
          |                   |
       Frontend             Backend
          |                   |
       Service              Service
                              |
                     ----------------
                     |              |
                  Backend Pod   Backend Pod
                                     |
                              --------------
                              |            |
                          PostgreSQL     Redis
```

### Production Deployment Steps

1. Kubernetes platform select karein.
2. Kubernetes Cluster create karein.
3. Worker Nodes configure karein.
4. Container Registry setup karein.
5. Docker Images build karein.
6. Deployments create karein.
7. Services configure karein.
8. Ingress setup karein.
9. ConfigMaps aur Secrets configure karein.
10. Persistent Storage setup karein.
11. CPU aur Memory limits configure karein.
12. Health Checks implement karein.
13. Monitoring setup karein.
14. Logging configure karein.
15. CI/CD implement karein.
16. Database backups configure karein.
17. Security Policies implement karein.

### Popular Managed Kubernetes Services

- Amazon EKS
- Google Kubernetes Engine
- Azure Kubernetes Service
- DigitalOcean Kubernetes

---

# 57. Kubernetes Troubleshooting

Kubernetes mein different problems aa sakti hain.

Unhein solve karne ke liye kubectl commands use ki jati hain.

### Problem 1: Pod Pending

Command:

```bash
kubectl describe pod pod-name
```

Possible Reasons:

- CPU available nahi.
- Memory available nahi.
- Storage available nahi.
- Scheduling restrictions hain.

### Problem 2: ImagePullBackOff

Command:

```bash
kubectl describe pod pod-name
```

Possible Reasons:

- Image name incorrect hai.
- Image tag incorrect hai.
- Private Registry authentication issue hai.
- Registry accessible nahi.

### Problem 3: CrashLoopBackOff

Logs:

```bash
kubectl logs pod-name
```

Previous Logs:

```bash
kubectl logs pod-name --previous
```

Possible Reasons:

- Application crash ho rahi hai.
- Environment variables missing hain.
- Startup command incorrect hai.
- Database connection fail ho raha hai.

### Problem 4: Service Not Working

Commands:

```bash
kubectl get services
```

```bash
kubectl get endpoints
```

```bash
kubectl describe service service-name
```

Possible Reasons:

- Service selector incorrect hai.
- Pod labels match nahi kar rahe.
- Application port incorrect hai.
- Readiness Probe fail ho rahi hai.

### Problem 5: Deployment Update Failed

```bash
kubectl rollout status deployment/backend
```

```bash
kubectl rollout history deployment/backend
```

---

# 58. Kubernetes Best Practices

1. Applications ke liye Deployments use karein.
2. Stateful applications ke liye StatefulSets use karein jab zaroorat ho.
3. CPU aur Memory requests define karein.
4. Resource limits configure karein.
5. Health Checks implement karein.
6. Namespaces use karein.
7. ConfigMaps mein non-sensitive configuration rakhein.
8. Secrets ko securely manage karein.
9. RBAC permissions configure karein.
10. Network Policies implement karein.
11. Trusted container images use karein.
12. Images ko vulnerability scan karein.
13. Persistent Storage configure karein.
14. Database backups maintain karein.
15. Prometheus aur Grafana se monitoring karein.
16. Helm use karein.
17. Rolling Updates implement karein.
18. Application logs monitor karein.
19. CI/CD pipeline implement karein.
20. Kubernetes regularly update karein.

---

# 59. Important kubectl Commands

## Cluster Commands

```bash
kubectl cluster-info
kubectl get nodes
kubectl describe node node-name
kubectl version
```

## Pod Commands

```bash
kubectl get pods
kubectl get pods -A
kubectl describe pod pod-name
kubectl logs pod-name
kubectl logs -f pod-name
kubectl exec -it pod-name -- sh
kubectl delete pod pod-name
```

## Deployment Commands

```bash
kubectl get deployments
kubectl describe deployment backend
kubectl apply -f deployment.yaml
kubectl delete deployment backend
kubectl scale deployment backend --replicas=5
kubectl rollout status deployment/backend
kubectl rollout history deployment/backend
kubectl rollout undo deployment/backend
```

## Service Commands

```bash
kubectl get services
kubectl describe service backend-service
kubectl expose deployment backend --port=80 --target-port=3000
kubectl delete service backend-service
```

## Namespace Commands

```bash
kubectl get namespaces
kubectl create namespace development
kubectl delete namespace development
kubectl get pods -n development
```

## ConfigMap Commands

```bash
kubectl get configmaps
kubectl describe configmap backend-config
kubectl create configmap app-config --from-literal=PORT=3000
```

## Secret Commands

```bash
kubectl get secrets
kubectl describe secret db-secret
kubectl create secret generic db-secret --from-literal=password=secret
```

## Resource Commands

```bash
kubectl top nodes
kubectl top pods
kubectl get events
kubectl get all
```

## YAML Commands

```bash
kubectl apply -f deployment.yaml
kubectl delete -f deployment.yaml
kubectl get pods -o yaml
kubectl get deployments -o wide
kubectl explain deployment
```

---

# 60. Kubernetes Learning Roadmap

Kubernetes ko beginner se advanced level tak seekhne ke liye ye sequence follow karein.

## Level 1: Fundamentals

- Kubernetes Introduction
- Container Orchestration
- Docker vs Kubernetes
- Kubernetes Architecture
- Kubernetes Cluster
- Control Plane
- Worker Nodes

## Level 2: Core Components

- API Server
- etcd
- Scheduler
- Controller Manager
- Kubelet
- Kube Proxy
- Container Runtime

## Level 3: Workloads

- Pods
- ReplicaSets
- Deployments
- StatefulSets
- DaemonSets
- Jobs
- CronJobs

## Level 4: Networking

- ClusterIP
- NodePort
- LoadBalancer
- Ingress
- DNS
- CNI
- Network Policies

## Level 5: Storage and Configuration

- ConfigMaps
- Secrets
- Persistent Volumes
- Persistent Volume Claims
- Storage Classes

## Level 6: Advanced Concepts

- Health Checks
- Resource Requests
- Resource Limits
- HPA
- VPA
- Affinity
- Anti-Affinity
- Taints
- Tolerations
- Init Containers
- Sidecar Containers

## Level 7: DevOps Tools

- Helm
- Prometheus
- Grafana
- Fluent Bit
- Argo CD
- GitHub Actions

## Level 8: Production

- Managed Kubernetes
- High Availability
- Cluster Security
- Load Balancing
- CI/CD
- Monitoring
- Logging
- Backup and Recovery
- Disaster Recovery

---

# 61. Practical Projects

Kubernetes ko properly samajhne ke liye practical projects banana zaroori hai.

## Project 1: Nginx Deployment

Is project mein seekhein:

- Pod create karna.
- Deployment create karna.
- Service expose karna.
- Application access karna.

## Project 2: Node.js + PostgreSQL

Architecture:

```text
Node.js Backend
       |
       |
Backend Service
       |
       |
PostgreSQL Service
       |
       |
PostgreSQL Database
```

Features:

- Node.js Deployment
- PostgreSQL StatefulSet ya suitable database workload
- Persistent Storage
- ConfigMaps
- Secrets
- Internal Networking

## Project 3: MERN Stack on Kubernetes

Architecture:

```text
MERN Application
      |
      |-- React Frontend
      |
      |-- Node.js Backend
      |
      |-- MongoDB
      |
      |-- Services
      |
      |-- Ingress
```

## Project 4: Next.js + Hono + PostgreSQL

Application mein ye services deploy karein:

- Next.js Frontend
- Hono Backend
- PostgreSQL
- Redis
- Ingress
- ConfigMaps
- Secrets
- Persistent Volumes

## Project 5: Monitoring System

Integrate karein:

- Prometheus
- Grafana
- Node Exporter
- Kubernetes Metrics

## Project 6: Automated Deployment

GitHub Actions ki madad se CI/CD pipeline banayein jo:

1. GitHub se code fetch kare.
2. Tests execute kare.
3. Docker Image build kare.
4. Image Registry mein push kare.
5. Kubernetes mein application deploy kare.

---

# 62. Official Resources

Kubernetes seekhne ke liye official documentation:

- Kubernetes Website: https://kubernetes.io/
- Kubernetes Documentation: https://kubernetes.io/docs/
- Kubernetes Concepts: https://kubernetes.io/docs/concepts/
- Kubernetes Tutorials: https://kubernetes.io/docs/tutorials/
- kubectl Reference: https://kubernetes.io/docs/reference/kubectl/
- Kubernetes API Reference: https://kubernetes.io/docs/reference/kubernetes-api/
- Kubernetes Networking: https://kubernetes.io/docs/concepts/services-networking/
- Kubernetes Storage: https://kubernetes.io/docs/concepts/storage/
- Kubernetes Security: https://kubernetes.io/docs/concepts/security/
- Helm Documentation: https://helm.sh/docs/

---

# Conclusion

Kubernetes modern software development aur DevOps ka aik important platform hai.

Ye containerized applications ko deploy, manage, scale aur monitor karne ke liye powerful tools provide karta hai.

Full-Stack Development mein Kubernetes ka knowledge microservices, distributed applications aur cloud infrastructure ke saath kaam karne mein madad karta hai.

Kubernetes seekhne ke liye sab se pehle Pods, Deployments, Services, ConfigMaps aur Secrets samjhein. Iske baad Networking, Storage, Helm, Autoscaling, Monitoring aur Production Deployment par focus karein.

Docker, Linux, Kubernetes, CI/CD aur Cloud Infrastructure ko combine karke aap modern DevOps aur Cloud Engineering ki strong foundation develop kar sakte hain.