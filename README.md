# 🚀 Multi-Environment Kubernetes Deployments with Helm

A production-oriented Helm implementation demonstrating how a single chart can be used to deploy applications across multiple environments (Development, Staging, and Production) while maintaining configuration isolation and reducing manifest duplication.

---

## 📖 Overview

Managing separate Kubernetes manifests for each environment often leads to:

- Configuration drift
- YAML duplication
- Increased maintenance overhead
- Difficult release management

This project addresses these challenges by using:

- A single reusable Helm chart
- Environment-specific values files
- Template-driven Kubernetes manifests

The result is a scalable deployment strategy commonly adopted in enterprise Kubernetes environments.

---

## 🏗️ Architecture

```text


                        Developer
                             │
                             ▼
                     helm install/upgrade
                             │
                             ▼

                    ┌─────────────────┐
                    │   Helm Chart    │
                    │    app1-chart   │
                    └────────┬────────┘
                             │
       ┌─────────────────────┼─────────────────────┐
       │                     │                     │
       ▼                     ▼                     ▼

 values-dev.yaml    values-stage.yaml    values-prod.yaml

       │                     │                     │
       ▼                     ▼                     ▼

 Kubernetes         Kubernetes          Kubernetes
 Development          Staging           Production

       │                     │                     │
       ▼                     ▼                     ▼

 Deployment         Deployment          Deployment
 Service            Service             Service
```

---

## 📂 Repository Structure

```text
.
└── app1-chart
    ├── Chart.yaml
    ├── templates
    │   ├── deployment.yaml
    │   └── service.yaml
    │
    ├── values-dev.yaml
    ├── values-stage.yaml
    └── values-prod.yaml
```

---

## ⚙️ Helm Chart Design

### Templates

The chart contains reusable Kubernetes templates:

- Deployment
- Service

### Environment Configuration

Environment-specific configurations are maintained separately:

| Environment | Values File |
|------------|-------------|
| Development | values-dev.yaml |
| Staging | values-stage.yaml |
| Production | values-prod.yaml |

This allows application templates to remain unchanged while configuration differs per environment.

---

## 🚀 Deploy Application

### Deploy to Staging

```bash 
helm install app1-stage \
./app1-chart \
-f ./app1-chart/values-stage.yaml \
--namespace=stage
```

---

## 🔍 Validate Rendered Manifests

Before deployment, validate generated manifests:

```bash
helm template app1-stage \
./app1-chart \
-f ./app1-chart/values-stage.yaml
```

---

## 🧪 Dry Run Deployment

Validate installation without creating resources:

```bash
helm install app1-stage \
./app1-chart \
-f ./app1-chart/values-stage.yaml \
--namespace=stage \
--dry-run
```

---

## ✅ Verify Resources

```bash
kubectl get pods -n stage

kubectl get deployments -n stage

kubectl get svc -n stage
```

---

## 🔄 Upgrade Release

Deploy configuration or application updates:

```bash
helm upgrade app1-stage \
./app1-chart \
-f ./app1-chart/values-stage.yaml \
--namespace=stage
```

---

## ⏪ Rollback Release

View release history:

```bash
helm history app1-stage \
--namespace=stage
```

Rollback to a previous revision:

```bash
helm rollback app1-stage <REVISION_NUMBER> \
--namespace=stage
```

---

## 🎯 Key Design Principles

### Reusability

A single Helm chart serves multiple environments.

### Configuration Isolation

Environment-specific settings are managed externally using values files.

### Maintainability

Changes are implemented once in templates and automatically reused across environments.

### Scalability

The same pattern can support:

- QA
- UAT
- Pre-Production
- Production
- Multi-Region Deployments

---

## 💼 Production Benefits

- Reduced YAML duplication
- Consistent deployments
- Easier maintenance
- Simplified release management
- Lower risk of configuration drift
- GitOps-friendly deployment model

---

## 🌍 Real-World Use Cases

This deployment pattern is widely adopted in:

- Kubernetes Platform Engineering
- GitOps Workflows
- ArgoCD Deployments
- CI/CD Pipelines
- Enterprise Kubernetes Platforms

---

## 🔮 Future Enhancements

- Helm Secrets
- ArgoCD Integration
- GitHub Actions CI/CD
- Horizontal Pod Autoscaler (HPA)
- Prometheus Monitoring
- Grafana Dashboards
- Ingress Controller Integration

---

## 📚 Learning Outcomes

Through this project, I gained hands-on experience with:

- Helm Templating
- Values Management
- Multi-Environment Deployments
- Release Lifecycle Management
- Upgrade & Rollback Strategies
- Kubernetes Deployment Best Practices

---

## 🎤 Interview Takeaway

> The primary objective of this project was to establish a reusable deployment pattern where Kubernetes manifests remain template-driven and environment-specific configurations are externalized through values files. This minimizes configuration drift, improves maintainability, and aligns with GitOps and enterprise deployment practices.
