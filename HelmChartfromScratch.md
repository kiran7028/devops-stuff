# 🚢 Helm Chart from Scratch (Beginner → Production)

Below is a Helm Chart from scratch, explained step-by-step, exactly how it’s done in real production and asked in DevOps interviews.

---

## 🧠 1️⃣ What is Helm? (1-Line Interview Answer)

Helm is a package manager for Kubernetes that uses templates + values files to deploy applications consistently across environments.

---

## 📁 2️⃣ Helm Chart Directory Structure (MUST MEMORIZE)

```text
my-app/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
└── .helmignore
```

📌 Every Helm chart follows this structure

---

## 📦 3️⃣ Create Helm Chart (FASTEST WAY)

```bash
helm create my-app
```

➡️ Helm auto-generates boilerplate
➡️ We simplify it below 👇

---

## 🧾 4️⃣ Chart.yaml (Chart Metadata)

```yaml
apiVersion: v2
name: my-app
description: Simple Helm chart for web application
type: application
version: 0.1.0
appVersion: "1.0"
```

🧠 Think: Chart version ≠ App version

---

## ⚙️ 5️⃣ values.yaml (Configuration)

```yaml
replicaCount: 3

image:
  repository: nginx
  tag: latest
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: true
  host: myapp.example.com
```

📌 Only change values.yaml per environment

---

## 🚀 6️⃣ Deployment Template (templates/deployment.yaml)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: {{ .Release.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80
```

🧠 {{ }} → Helm template syntax

---

## 🔌 7️⃣ Service Template (templates/service.yaml)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ .Release.Name }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: 80
```


---

## 🌐 8️⃣ Ingress Template (templates/ingress.yaml)

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ .Release.Name }}
spec:
  rules:
    - host: {{ .Values.ingress.host }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ .Release.Name }}
                port:
                  number: 80
{{- end }}
```

📌 Conditional rendering using if

---

## 🧪 9️⃣ Helm Commands (VERY IMPORTANT)

**Install**

```bash
helm install myapp ./my-app
```

**Upgrade**

```bash
helm upgrade myapp ./my-app
```

**Rollback**

```bash
helm rollback myapp 1
```

**Uninstall**

```bash
helm uninstall myapp
```


---

## 🔍 🔟 Debug Helm Templates

```bash
helm template myapp ./my-app
helm lint ./my-app
```


---

## 🧠 1️⃣1️⃣ Helm Best Practices (INTERVIEW GOLD)

✔ Use values.yaml
✔ One chart → many environments
✔ Use --set for quick override
✔ Avoid hardcoding values
✔ Use Helm for versioned releases

---

## 🎯 1️⃣2️⃣ Production Example (Different Environments)

**values-dev.yaml**

```yaml
replicaCount: 1
```

**values-prod.yaml**

```yaml
replicaCount: 5
```

```bash
helm install myapp ./my-app -f values-prod.yaml
```


---

## ⚠️ 1️⃣3️⃣ Common Interview Traps

❌ Hardcoding values in templates
❌ Not using .Release.Name
❌ Editing templates per env
❌ Not linting chart

---

## 🎤 1️⃣4️⃣ Interview Q&A

**Q: Why Helm over kubectl apply?**
A: Versioning, rollback, templating.

**Q: What is Helm release?**
A: A deployed instance of a chart.

**Q: Can Helm rollback?**
A: Yes, using revision history.

---

## 🔥 Final One-Line Interview Answer

> “Helm allows us to deploy Kubernetes applications using reusable templates and environment-specific values with easy rollback and versioning.”

---

## 🚀 What NEXT?

Reply with number 👇
5️⃣ Complete CI/CD Project (GitHub → ECR → EKS)
6️⃣ Helm Advanced (helpers, loops, secrets)
7️⃣ Kubernetes + Helm Interview Mock

Just tell me 🔥