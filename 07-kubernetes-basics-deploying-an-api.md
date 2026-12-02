# Kubernetes Basics: Deploying a Python API

Once an app is containerized, Kubernetes runs it reliably at scale — restarting failed containers, rolling out updates, and scaling on demand.

## Core concepts in one table

| Object | What it does |
|--------|--------------|
| **Pod** | Smallest unit – one or more containers |
| **Deployment** | Keeps N replicas running, handles rolling updates |
| **Service** | Stable network address for a set of pods |
| **Ingress** | Routes external HTTP traffic to services |
| **ConfigMap / Secret** | Configuration and sensitive values |
| **HPA** | Scales pods based on CPU/memory |

## Deployment

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: monitoring-api
spec:
  replicas: 3
  selector:
    matchLabels: { app: monitoring-api }
  template:
    metadata:
      labels: { app: monitoring-api }
    spec:
      containers:
        - name: api
          image: myregistry/monitoring-api:1.4.2
          ports: [{ containerPort: 8000 }]
          envFrom:
            - configMapRef: { name: api-config }
            - secretRef: { name: api-secrets }
          resources:
            requests: { cpu: "250m", memory: "256Mi" }
            limits: { cpu: "500m", memory: "512Mi" }
          readinessProbe:
            httpGet: { path: /health, port: 8000 }
            initialDelaySeconds: 5
          livenessProbe:
            httpGet: { path: /health, port: 8000 }
            initialDelaySeconds: 15
~~~

## Service

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: monitoring-api
spec:
  selector: { app: monitoring-api }
  ports:
    - port: 80
      targetPort: 8000
~~~

## Autoscaling

~~~yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: monitoring-api
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: monitoring-api }
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
~~~

## Everyday kubectl commands

~~~bash
kubectl apply -f k8s/
kubectl get pods
kubectl logs -f deploy/monitoring-api
kubectl rollout status deploy/monitoring-api
kubectl rollout undo deploy/monitoring-api   # quick rollback
~~~

## Lessons learned

- **Always set readiness probes** – traffic only reaches pods that are ready
- **Set resource requests and limits** – prevents one service starving others
- **Keep secrets in Secrets** (or an external secret manager), never in images
- **Use immutable image tags** – avoid "latest" in production

---
*Part of my [Backend Engineering Notes](./README.md) series.*
