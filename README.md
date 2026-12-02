# **K3d Kubernetes Monitoring Lab — Prometheus & Grafana**

---

## **1. Overview**

This lab demonstrates how to create a Kubernetes cluster using **K3d** inside **GitHub Codespaces** and deploy a complete monitoring stack using **Helm**.

The `kube-prometheus-stack` Helm chart provides Prometheus, Grafana, kube-state-metrics, and other monitoring components.

### **Objectives**

- Create and verify a K3d Kubernetes cluster.
- Install Prometheus and Grafana using Helm.
- Enable `kube-state-metrics` to collect Kubernetes object-state metrics.
- Scale Kubernetes Deployment replicas.
- Monitor replica metrics using Prometheus.
- Access the Grafana dashboard through GitHub Codespaces.

---

## **2. Architecture**

```text
GitHub Codespaces
       |
       +-- Docker
             |
             +-- K3d (K3s Kubernetes Cluster)
                    |
                    +-- Monitoring Namespace
                    |      |
                    |      +-- Prometheus
                    |      +-- Grafana
                    |      +-- kube-state-metrics
                    |      +-- Prometheus Operator / Exporters
                    |
                    +-- Application Deployment
                           |
                           +-- Kubernetes Pods
                                  |
                                  +-- Scaled Replicas
```

---

## **3. Prerequisites**

Ensure that Docker is available in GitHub Codespaces.

### **Required Tools**

- `kubectl`
- `k3d`
- `helm`
- Docker

### **Verify Installation**

```bash
docker version
kubectl version --client
k3d version
helm version
```

---

## **4. Install K3d and Create the Cluster**

Install K3d:

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

Create the Kubernetes cluster:

```bash
k3d cluster create sre-lab --servers 1 --agents 0
```

### **Verify Cluster Status**

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

> **Note:** If the cluster already exists, check it using `k3d cluster list` before creating another cluster.

---

## **5. Add the Prometheus Helm Repository**

Add the Prometheus Community Helm repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update
```

---

## **6. Create the Monitoring Namespace**

Create a dedicated namespace for monitoring components:

```bash
kubectl create namespace monitoring
```

Verify:

```bash
kubectl get namespaces
```

> **Note:** If the namespace already exists, continue without recreating it.

---

## **7. Configure Prometheus and kube-state-metrics**

Create the `prometheus-values.yaml` file.

This configuration enables kube-state-metrics and configures the Prometheus scrape interval.

### **Important Configuration**

```yaml
kubeStateMetrics:
  enabled: true
```

### **What is kube-state-metrics?**

kube-state-metrics collects information about Kubernetes objects and exposes their current state as Prometheus metrics.

It helps monitor:

- Deployment replicas
- Available replicas
- Pod status
- Node status
- Kubernetes resource conditions

---

## **8. Configure Grafana**

Create the `grafana-values.yaml` file.

This configuration enables Grafana, configures its service, and disables persistent storage for this temporary lab environment.

> **Security Note:** The example admin password is a placeholder. Change it before using this configuration in a shared or production environment.

---

## **9. Install Prometheus and Grafana Using Helm**

Install the `kube-prometheus-stack` Helm chart using both values files:

```bash
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --values prometheus-values.yaml \
  --values grafana-values.yaml \
  --wait \
  --timeout 10m
```

### **Verify Helm Release**

```bash
helm list -n monitoring
```

### **Verify Monitoring Pods**

```bash
kubectl get pods -n monitoring
```

### **Verify Services**

```bash
kubectl get svc -n monitoring
```

Wait until the monitoring Pods reach the `Running` state. Some Jobs may show `Completed`.

---

## **10. Verify kube-state-metrics in Prometheus**

Access Prometheus using port forwarding:

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

Open port **9090** from the GitHub Codespaces Ports tab.

### **Execute PromQL Queries**

**Query 1: Desired Deployment Replicas**

```promql
kube_deployment_spec_replicas
```

This metric displays the desired number of replicas configured in a Kubernetes Deployment.

**Query 2: Available Deployment Replicas**

```promql
kube_deployment_status_replicas_available
```

This metric displays the number of replicas currently available.

---

## **11. Scale the Application Deployment**

First, identify the available Deployments:

```bash
kubectl get deployments -A
```

Scale the required Deployment to five replicas:

```bash
kubectl scale deployment <deployment-name> -n <namespace> --replicas=5
```

Monitor the Deployment:

```bash
kubectl get deployment <deployment-name> -n <namespace> -w
```

Verify the Pods:

```bash
kubectl get pods -n <namespace> -o wide
```

After scaling, execute the PromQL queries again.

The desired and available replica metrics should reflect the updated Deployment state.

---

## **12. Open Grafana in GitHub Codespaces**

Access Grafana using port forwarding:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

Open port **3000** from the Codespaces Ports tab and select **Open in Browser**.

### **Retrieve Grafana Admin Password**

```bash
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode

echo
```

### **Grafana Login Details**

| Field | Value |
|---|---|
| Username | `admin` |
| Password | Output from the above command |
| Port | `3000` |

Prometheus is normally configured as a Grafana data source automatically by the `kube-prometheus-stack` chart.

---

## **13. Screenshots and Results**

### **13.1 Prometheus Raw Metric Result**

The following screenshot shows the raw result of the `kube_deployment_spec_replicas` PromQL query.

![Prometheus Raw Metric Result](./screenshots/prometheus-raw-metric.png)

### **13.2 Replica Metrics After Scaling**

The graph demonstrates the replica metric increasing from **1 to 5**.

The raw result below the graph shows `kube_deployment_status_replicas_available` returning a value of **5**.

![Grafana Replica Metrics](./screenshots/grafana-replica-metrics.png)

---

## **14. Useful Troubleshooting Commands**

### **Check Current Kubernetes Context**

```bash
kubectl config current-context
```

### **Check All Kubernetes Pods**

```bash
kubectl get pods -A
```

### **Check Monitoring Namespace Events**

```bash
kubectl get events -n monitoring --sort-by=.lastTimestamp
```

### **Check Helm Release Status**

```bash
helm status monitoring -n monitoring
```

### **Check Prometheus and Grafana Services**

```bash
kubectl get svc -n monitoring
```

### **Check Deployment Replica Status**

```bash
kubectl get deployments -A
```

### **Troubleshoot Kubernetes Connection Issues**

If `kubectl` reports that the connection to `localhost:8080` was refused, verify that the K3d cluster is running and that the correct Kubernetes context is selected.

```bash
k3d cluster list

kubectl config get-contexts

kubectl config use-context k3d-sre-lab

kubectl cluster-info
```

---

## **15. Cleanup**

Delete the Helm release when the monitoring setup is no longer required:

```bash
helm uninstall monitoring -n monitoring
```

Delete the K3d cluster:

```bash
k3d cluster delete sre-lab
```

---

## **16. Reference**

This lab was prepared with reference to the following repository:

- [ashuvee/sre-lab-2 — README](https://github.com/ashuvee/sre-lab-2/blob/main/README.md)

The commands and configurations documented here are based on the K3d and `kube-prometheus-stack` workflow described in this lab.

---

## **17. Conclusion**

Successfully created a Kubernetes cluster using K3d in GitHub Codespaces and deployed Prometheus and Grafana using Helm.

Enabled kube-state-metrics to collect Kubernetes object-state metrics, scaled the application Deployment, and verified replica changes through Prometheus queries and Grafana visualizations.

This exercise provided practical experience with Kubernetes cluster management, Helm deployments, monitoring configuration, PromQL queries, and Grafana dashboards.
