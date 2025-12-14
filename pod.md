# ☸️ Kubernetes Pods (Beginner → Expert)

Below is a very simple, beginner-friendly Kubernetes Pod YAML, followed by how to think while writing it and the easiest way to create one in real life.

---

## ✅ 1. Simplest Pod YAML (Beginner Level)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

👉 This is the minimum practical Pod YAML you’ll see in interviews and labs.

---

## 🧠 2. How to THINK while writing a Pod YAML (Golden Rule)

Always think in this exact order 👇

**Step 1: What am I creating?**

```yaml
kind: Pod
```

➡️ You are creating a Pod

---

**Step 2: Kubernetes version compatibility**

```yaml
apiVersion: v1
```

➡️ Pods always use v1

---

**Step 3: Identity (Name & Labels)**

```yaml
metadata:
  name: nginx-pod
  labels:
    app: nginx
```

➡️ name → unique Pod name
➡️ labels → used later by Services, monitoring, selectors

---

**Step 4: What runs inside the Pod?**

```yaml
spec:
  containers:
```

➡️ A Pod must have at least one container

---

**Step 5: Container details**

```yaml
- name: nginx
  image: nginx:latest
```

➡️ name → logical container name
➡️ image → Docker image from registry

---

**Step 6: Expose container port (optional but common)**

```yaml
ports:
  - containerPort: 80
```

➡️ Needed if app listens on a port

---

## 🧩 3. What to KEEP IN MIND while writing Pod YAML (Interview + Real-World)

**✅ Mandatory fields (must remember)**

| Field | Why |
| :--- | :--- |
| `apiVersion` | Kubernetes API compatibility |
| `kind` | Resource type |
| `metadata.name` | Pod identity |
| `spec.containers.name` | Container identifier |
| `spec.containers.image` | What to run |


---

**⚠️ Common mistakes to avoid**

❌ Wrong indentation
❌ Forgetting containers is a list (-)
❌ Using wrong apiVersion
❌ Misspelling keys (containerPort, not containerport)

---

## 🛠️ 4. EASIEST WAY to Write a Pod YAML (Real DevOps Trick)

**✅ Method 1: Generate YAML automatically (BEST WAY)**

```bash
kubectl run nginx-pod --image=nginx --dry-run=client -o yaml
```

➡️ Kubernetes generates perfect YAML
➡️ You just edit it ✨

---

**✅ Method 2: Memorize this POD TEMPLATE (99% cases)**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: <pod-name>
spec:
  containers:
    - name: <container-name>
      image: <image-name>
```

🧠 If you remember this, you can write any Pod YAML

---

## 🧪 5. How to Apply and Test

```bash
kubectl apply -f pod.yml
kubectl get pods
kubectl describe pod nginx-pod
```


---

## 🎯 6. Interview One-Line Explanation

> “A Pod YAML defines a Pod resource using apiVersion, kind, metadata, and spec, where spec contains container details like image and ports.”

---

Great 👍
I’ll continue step-by-step, starting from simple → real-world, exactly how DevOps engineers learn and how interviewers expect.

---

## 1️⃣ Pod with CPU & Memory (MOST IMPORTANT in interviews)

**Why needed?**
*   Prevents one Pod from consuming all node resources
*   Required in production clusters
*   Used by Kubernetes Scheduler

**Simple Pod YAML with Resources**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-resources
spec:
  containers:
    - name: nginx
      image: nginx:latest
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```

**Remember this rule 🧠**
*   requests → minimum guaranteed
*   limits → maximum allowed

📌 100m = 0.1 CPU core

---

## 2️⃣ Pod with Environment Variables (REAL-WORLD USE)

**Why needed?**
*   App configuration
*   Database URLs
*   Feature flags

**Pod YAML with env variables**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-env
spec:
  containers:
    - name: app
      image: nginx
      env:
        - name: APP_ENV
          value: "production"
        - name: APP_VERSION
          value: "1.0"
```


---

## 3️⃣ Pod with ConfigMap (BEST PRACTICE)

**Why?**
*   Avoid hardcoding values
*   Config change without image rebuild

**Step 1: ConfigMap**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  LOG_LEVEL: info
```

**Step 2: Pod using ConfigMap**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-config-pod
spec:
  containers:
    - name: app
      image: nginx
      envFrom:
        - configMapRef:
            name: app-config
```


---

## 4️⃣ Pod with Volume (VERY COMMON QUESTION)

**Why needed?**
*   Persist data
*   Share data between containers

**Pod with EmptyDir volume**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-pod
spec:
  volumes:
    - name: app-volume
      emptyDir: {}
  containers:
    - name: app
      image: nginx
      volumeMounts:
        - name: app-volume
          mountPath: /usr/share/nginx/html
```

📌 emptyDir exists only while Pod is running

---

## 5️⃣ Multi-Container Pod (SIDE CAR PATTERN)

**Why?**
*   Logging
*   Monitoring
*   Proxy

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-pod
spec:
  containers:
    - name: app
      image: nginx
    - name: logger
      image: busybox
      command: ["sh", "-c", "while true; do echo logging; sleep 10; done"]
```


---

## 6️⃣ Convert Pod → Deployment (PRODUCTION WAY)

⚠️ Pods are NOT used directly in production

**Why Deployment?**
*   Auto-healing
*   Scaling
*   Rolling updates

**Simple Deployment YAML**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
```


---

## 7️⃣ EASIEST WAY to Write YAML (DevOps Shortcut)

**Generate and edit**

```bash
kubectl run test --image=nginx --dry-run=client -o yaml > pod.yml
```

💡 Never write from scratch in real projects

---

## 8️⃣ Interview Cheat Sheet (MEMORIZE THIS)

**Pod YAML structure**

```yaml
apiVersion
kind
metadata
spec
  containers
```

**Common interview traps ❌**
*   Forget - before container
*   Wrong indentation
*   Missing labels in Deployment
*   Confusing Pod vs Deployment

---

## 9️⃣ Interview Rapid Q&A

**Q: Can a Pod have multiple containers?**
✅ Yes

**Q: Can Pods restart automatically?**
❌ No (Deployment does)

**Q: Who schedules Pods?**
✅ Kubernetes Scheduler

**Q: Should Pods be used in production?**
❌ No, use Deployments

---

Perfect 👍
Let’s go full real-world Kubernetes flow, exactly how it works in production and interviews.

---

# 🚀 1️⃣ Pod → Service → Ingress (END-TO-END FLOW)

🧠 **Think like this:**

Pod runs app → Service exposes app inside cluster → Ingress exposes app to outside world

---

## ✅ STEP 1: Pod (Application)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80
```


---

## ✅ STEP 2: Service (Internal Access)

**Why Service?**
*   Pod IPs change
*   Service gives stable IP + DNS

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

📌 Selector must match Pod labels

---

## ✅ STEP 3: Ingress (External Access)

**Why Ingress?**
*   Expose app using URL
*   One LoadBalancer for many services

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
spec:
  rules:
    - host: nginx.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nginx-service
                port:
                  number: 80
```

⚠️ Requires Ingress Controller (Nginx, ALB, etc.)

---

## 🧪 Test Commands

```bash
kubectl apply -f pod.yml
kubectl apply -f service.yml
kubectl apply -f ingress.yml

kubectl get pods
kubectl get svc
kubectl get ingress
```


---

# 🩺 2️⃣ Liveness & Readiness Probes (VERY IMPORTANT)

🧠 **Why?**
*   Kubernetes needs to know:
*   Is app alive?
*   Is app ready to receive traffic?

---

**Pod with Probes**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe-pod
spec:
  containers:
    - name: nginx
      image: nginx
      ports:
        - containerPort: 80
      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 5
      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
```

**Difference (Interview Gold ⭐)**

| Probe | Purpose |
| :--- | :--- |
| Liveness | Restart container if dead |
| Readiness | Remove Pod from Service if not ready |


---

# 🧲 3️⃣ Pod Scheduling (nodeSelector)

**Why?**
*   Run Pod on specific nodes
*   GPU, memory-heavy nodes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-pod
spec:
  nodeSelector:
    disktype: ssd
  containers:
    - name: nginx
      image: nginx
```

📌 Node must have label:

```bash
kubectl label node worker-1 disktype=ssd
```


---

# 🔐 4️⃣ Secrets (SECURITY BEST PRACTICE)

**Create Secret**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  DB_USER: YWRtaW4=
  DB_PASS: cGFzc3dvcmQ=
```

(base64 encoded)

---

**Pod Using Secret**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
spec:
  containers:
    - name: app
      image: nginx
      envFrom:
        - secretRef:
            name: db-secret
```


---

# 🔁 5️⃣ Deployment Strategy (Rolling Update)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deploy
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
```


---

# ⚠️ 6️⃣ Common Interview Traps (MUST REMEMBER)

❌ Pod used in production
❌ Service selector mismatch
❌ Missing probes
❌ No resource limits
❌ No Deployment controller

---

# 🧠 7️⃣ One-Line Interview Explanations

*   **Pod:** Smallest deployable unit
*   **Service:** Stable networking for Pods
*   **Ingress:** HTTP routing from outside
*   **Deployment:** Self-healing controller
*   **Probe:** Health check mechanism

---

# 🧪 8️⃣ Production Command Flow

```bash
kubectl apply -f .
kubectl rollout status deployment nginx-deploy
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- bash
```


---

Excellent choice 👍
Below are 50 Kubernetes Interview Questions & Answers, production-oriented, with traps, short answers, and real-world context.

---

# 🔥 Kubernetes Interview Questions (50 Q&A)

---

## 🟢 POD & BASICS (1–10)

**1. What is a Pod?**

**Answer:**
A Pod is the smallest deployable unit in Kubernetes that can run one or more containers sharing the same network and storage.

---

**2. Can a Pod have multiple containers?**

**Answer:**
Yes. Multi-container Pods are used for sidecar patterns like logging or proxy.

---

**3. Can Pods heal themselves?**

**Trap Question ❗**
**Answer:**
No. Pods do not self-heal. Controllers like Deployment do.

---

**4. What happens if a Pod dies?**

**Answer:**
*   Standalone Pod → deleted
*   Pod in Deployment → recreated automatically

---

**5. What is the difference between Pod and Container?**

**Answer:**
*   Container runs application
*   Pod wraps container(s) + networking + storage

---

**6. What is Pod IP?**

**Answer:**
Each Pod gets a unique cluster-internal IP, which changes when recreated.

---

**7. Can two Pods have the same IP?**

**Answer:**
No, each Pod IP is unique within the cluster.

---

**8. Why are Pods not recommended in production?**

**Answer:**
Because they lack auto-healing, scaling, and rolling updates.

---

**9. What is containerPort?**

**Answer:**
It documents which port the container listens on.
(It does not expose the service.)

---

**10. What is a static Pod?**

**Answer:**
Pods managed directly by kubelet, not the API server.

---

## 🟡 DEPLOYMENTS & CONTROLLERS (11–20)

**11. What is a Deployment?**

**Answer:**
A controller that manages Pods with replicas, rolling updates, and rollback.

---

**12. Difference between Pod and Deployment?**

| Pod | Deployment |
| :--- | :--- |
| Single instance | Manages multiple Pods |
| No healing | Self-healing |
| No rollout | Rolling updates |


---

**13. What is ReplicaSet?**

**Answer:**
Ensures the desired number of Pods are always running.

---

**14. Can we create ReplicaSet directly?**

**Answer:**
Yes, but Deployment is preferred.

---

**15. What happens when you update Deployment image?**

**Answer:**
Kubernetes performs a rolling update.

---

**16. What is maxUnavailable?**

**Answer:**
Maximum Pods allowed to be unavailable during update.

---

**17. What is maxSurge?**

**Answer:**
Extra Pods allowed during rolling update.

---

**18. How to rollback Deployment?**

```bash
kubectl rollout undo deployment <name>
```


---

**19. How to check rollout status?**

```bash
kubectl rollout status deployment <name>
```


---

**20. What is StatefulSet?**

**Answer:**
Used for stateful apps requiring stable identity and storage.

---

## 🔵 SERVICE & NETWORKING (21–30)

**21. Why do we need Service?**

**Answer:**
Pod IPs change. Service provides stable IP + DNS.

---

**22. Types of Services?**
*   ClusterIP (default)
*   NodePort
*   LoadBalancer
*   Headless

---

**23. Difference between ClusterIP and NodePort?**

**Answer:**
*   ClusterIP → internal access
*   NodePort → external via node IP

---

**24. What is LoadBalancer Service?**

**Answer:**
Creates cloud load balancer (AWS ALB/ELB).

---

**25. What is Headless Service?**

**Answer:**
Service without cluster IP, used for StatefulSets.

---

**26. What is Ingress?**

**Answer:**
HTTP/HTTPS routing to services using host/path rules.

---

**27. Is Ingress a LoadBalancer?**

**Trap ❗**
**Answer:**
No. Ingress requires a controller to work.

---

**28. What is kube-proxy?**

**Answer:**
Handles service networking and load balancing.

---

**29. What is DNS used for in Kubernetes?**

**Answer:**
Service discovery (service.namespace.svc.cluster.local)

---

**30. Can Service select Pods across namespaces?**

**Answer:**
No. Services are namespace-scoped.

---

## 🟣 CONFIG, SECURITY & STORAGE (31–40)

**31. What is ConfigMap?**

**Answer:**
Stores non-sensitive configuration data.

---

**32. What is Secret?**

**Answer:**
Stores sensitive data (passwords, tokens).

---

**33. Difference between ConfigMap & Secret?**

**Answer:**
Secrets are base64 encoded and access-controlled.

---

**34. What is Volume?**

**Answer:**
Provides persistent or shared storage for Pods.

---

**35. What is emptyDir?**

**Answer:**
Temporary storage for Pod lifetime.

---

**36. What is PersistentVolume (PV)?**

**Answer:**
Cluster-level storage resource.

---

**37. What is PersistentVolumeClaim (PVC)?**

**Answer:**
Request for storage by a Pod.

---

**38. What is SecurityContext?**

**Answer:**
Defines privileges and access control.

---

**39. What is RBAC?**

**Answer:**
Role-Based Access Control for Kubernetes APIs.

---

**40. What is ServiceAccount?**

**Answer:**
Identity for Pods to access Kubernetes API.

---

## 🔴 MONITORING, TROUBLESHOOTING & PROD (41–50)

**41. What is Liveness Probe?**

**Answer:**
Restarts container if app is unhealthy.

---

**42. What is Readiness Probe?**

**Answer:**
Removes Pod from Service if not ready.

---

**43. Difference between Liveness & Readiness?**

| Liveness | Readiness |
| :--- | :--- |
| Restarts Pod | Stops traffic |


---

**44. What is Resource Request?**

**Answer:**
Minimum guaranteed resources.

---

**45. What is Resource Limit?**

**Answer:**
Maximum allowed resources.

---

**46. What happens if Pod exceeds memory limit?**

**Answer:**
Pod is OOMKilled.

---

**47. How do you debug a Pod?**

```bash
kubectl describe pod <pod>
kubectl logs <pod>
kubectl exec -it <pod> -- bash
```


---

**48. What is CrashLoopBackOff?**

**Answer:**
Pod keeps crashing and restarting.

---

**49. What is Horizontal Pod Autoscaler (HPA)?**

**Answer:**
Scales Pods based on CPU/memory/metrics.

---

**50. How to check cluster health?**

```bash
kubectl get nodes
kubectl get pods -A
kubectl get events
```


---

# 🚨 Kubernetes Troubleshooting Scenarios (15 Real Cases)

---

## 🔴 SCENARIO 1: Pod stuck in CrashLoopBackOff

**🔍 Symptoms**

```bash
kubectl get pods
```

Pod status: `CrashLoopBackOff`

**🧠 Root Causes**
*   App crash
*   Wrong command/args
*   Missing config or secret
*   App exiting immediately

**🛠️ Troubleshooting Steps**

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
```

**✅ Fix**
*   Fix app bug
*   Correct CMD or ENTRYPOINT
*   Add missing ConfigMap/Secret

---

## 🔴 SCENARIO 2: Pod stuck in Pending

**🔍 Symptoms**

```bash
kubectl get pod <pod>
```

Status: `Pending`

**🧠 Root Causes**
*   No available nodes
*   Insufficient CPU/Memory
*   NodeSelector mismatch
*   PVC not bound

**🛠️ Troubleshooting**

```bash
kubectl describe pod <pod>
kubectl get nodes
kubectl get pvc
```

**✅ Fix**
*   Add nodes
*   Reduce resource requests
*   Fix nodeSelector labels
*   Create storage

---

## 🔴 SCENARIO 3: Pod in ImagePullBackOff

**🔍 Root Causes**
*   Wrong image name
*   Private registry auth issue
*   Image tag not found

**🛠️ Troubleshooting**

```bash
kubectl describe pod <pod>
```

**✅ Fix**
*   Correct image name
*   Add imagePullSecrets
*   Check registry access

---

## 🔴 SCENARIO 4: Service not reachable

**🔍 Root Causes**
*   Selector mismatch
*   Pod not listening on port
*   Wrong targetPort

**🛠️ Troubleshooting**

```bash
kubectl get svc
kubectl describe svc <svc>
kubectl get pods --show-labels
```

**✅ Fix**
*   Match labels
*   Correct ports
*   Check containerPort

---

## 🔴 SCENARIO 5: Ingress not working

**🔍 Root Causes**
*   No ingress controller
*   Wrong host/path
*   Service name mismatch

**🛠️ Troubleshooting**

```bash
kubectl get ingress
kubectl describe ingress
kubectl get pods -n ingress-nginx
```

**✅ Fix**
*   Install ingress controller
*   Fix DNS
*   Correct service reference

---

## 🔴 SCENARIO 6: Pod restarts frequently

**🔍 Root Causes**
*   Liveness probe too aggressive
*   Memory limit exceeded

**🛠️ Troubleshooting**

```bash
kubectl describe pod <pod>
```

**✅ Fix**
*   Increase initialDelaySeconds
*   Adjust limits

---

## 🔴 SCENARIO 7: App accessible inside Pod but not via Service

**🧠 Root Causes**
*   Service selector mismatch
*   Wrong port mapping

**🛠️ Troubleshooting**

```bash
kubectl exec -it <pod> -- curl localhost:80
kubectl describe svc <svc>
```


---

## 🔴 SCENARIO 8: PVC stuck in Pending

**🔍 Root Causes**
*   No storage class
*   Provisioner missing

**🛠️ Troubleshooting**

```bash
kubectl get pvc
kubectl get sc
```


---

## 🔴 SCENARIO 9: Node in NotReady

**🔍 Root Causes**
*   Kubelet stopped
*   Disk pressure
*   Network issue

**🛠️ Troubleshooting**

```bash
kubectl describe node <node>
```


---

## 🔴 SCENARIO 10: Deployment not updating

**🔍 Root Causes**
*   ImagePull errors
*   Readiness probe failing

**🛠️ Troubleshooting**

```bash
kubectl rollout status deployment <name>
kubectl describe deployment <name>
```


---

## 🔴 SCENARIO 11: High CPU usage

**🛠️ Troubleshooting**

```bash
kubectl top pod
kubectl top node
```

**✅ Fix**
*   Add HPA
*   Increase resources

---

## 🔴 SCENARIO 12: ConfigMap changes not reflected

**🧠 Root Cause**

Pods don’t auto-reload config

**✅ Fix**

```bash
kubectl rollout restart deployment <name>
```


---

## 🔴 SCENARIO 13: Secret not available in Pod

**🧠 Root Cause**
*   Secret missing
*   Wrong name or namespace

**🛠️ Troubleshooting**

```bash
kubectl get secrets
kubectl describe pod <pod>
```


---

## 🔴 SCENARIO 14: Pod OOMKilled

**🔍 Root Cause**

Memory limit too low

**🛠️ Troubleshooting**

```bash
kubectl describe pod <pod>
```


---

## 🔴 SCENARIO 15: HPA not scaling

**🔍 Root Causes**
*   Metrics server missing
*   CPU requests not set

**🛠️ Troubleshooting**

```bash
kubectl get hpa
kubectl top pod
```


---

## 🧠 PRODUCTION TROUBLESHOOTING FLOW (MEMORIZE)

```bash
kubectl get pods
kubectl describe pod
kubectl logs
kubectl exec
kubectl get svc/ingress
kubectl get events
```
