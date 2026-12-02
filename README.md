**K3d Kubernetes Monitoring Lab — Prometheus & Grafana**


Overview
This lab runs a Kubernetes cluster with K3d inside GitHub Codespaces and deploys the monitoring stack using Helm. The `kube-prometheus-stack` chart provides Prometheus, Grafana, kube-state-metrics, and related monitoring components.
The lab demonstrates how to:
Create and verify a K3d Kubernetes cluster.
Install Prometheus and Grafana with Helm.
Enable `kube-state-metrics` so Kubernetes object-state metrics are available to Prometheus.
Scale a Kubernetes Deployment and observe replica metrics.
Open the Grafana web UI from GitHub Codespaces.
Architecture
```text
GitHub Codespaces
       |
       +-- Docker
             |
             +-- K3d (K3s Kubernetes cluster)
                    |
                    +-- monitoring namespace
                    |      +-- Prometheus
                    |      +-- Grafana
                    |      +-- kube-state-metrics
                    |      +-- Prometheus Operator / exporters
                    |
                    +-- Application Deployment
                           +-- Pods (scaled for the exercise)
```
Prerequisites
Make sure the Codespace has Docker available and install:
`kubectl`
`k3d`
`helm`
Check the tools:
```bash
docker version
kubectl version --client
k3d version
helm version
```
1. Install K3d and create the cluster
```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash

k3d cluster create sre-lab --servers 1 --agents 1
```
Verify the cluster and Kubernetes nodes:
```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```
> If the cluster already exists, use `k3d cluster list` before creating it again.
2. Add the Helm repository
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```
3. Create the monitoring namespace
```bash
kubectl create namespace monitoring
```
If it already exists, continue without recreating it.
4. Configure Prometheus and kube-state-metrics
The file `prometheus-values.yaml` enables kube-state-metrics and configures the Prometheus scrape interval.
Important setting:
```yaml
kubeStateMetrics:
  enabled: true
```
kube-state-metrics watches Kubernetes API objects and exposes their state as Prometheus metrics. Examples include Deployment desired replicas and available replicas.
5. Configure Grafana
The file `grafana-values.yaml` enables Grafana, configures its service, and disables persistent storage for this disposable lab environment.
> The example admin password is a placeholder. Change it before using this configuration anywhere shared or production-like.
6. Install Prometheus and Grafana with Helm
Both values files are applied to the same `kube-prometheus-stack` release:
```bash
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --values prometheus-values.yaml \
  --values grafana-values.yaml \
  --wait \
  --timeout 10m
```
Check the release and monitoring pods:
```bash
helm list -n monitoring
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```
Wait until the monitoring pods are in the `Running` state (some Jobs may show `Completed`).
7. Verify kube-state-metrics in Prometheus
Port-forward Prometheus:
```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```
Open port 9090 in the Codespaces Ports tab and visit the forwarded URL.
Run these PromQL queries:
```promql
kube_deployment_spec_replicas
```
```promql
kube_deployment_status_replicas_available
```
The first metric reports the desired replica count configured for a Deployment. The second reports how many replicas are currently available.
8. Scale an application Deployment
Replace `<deployment-name>` and `<namespace>` with the actual Deployment and namespace in your lab.
```bash
kubectl get deployments -A
kubectl scale deployment <deployment-name> -n <namespace> --replicas=5
kubectl get deployment <deployment-name> -n <namespace> -w
kubectl get pods -n <namespace> -o wide
```
After the Deployment is scaled and its Pods become ready, check the PromQL queries again. The desired and available replica metrics should reflect the Deployment state. The supplied screenshots show the metric value changing from 1 to 5, and the available replica metric displaying 5.
9. Open Grafana in GitHub Codespaces
In a separate terminal, run:
```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```
Open port 3000 in the Codespaces Ports tab and select Open in Browser.
Retrieve the Grafana admin password from the Kubernetes Secret:
```bash
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode
echo
```
Login:
Username: `admin`
Password: output from the command above
Prometheus is normally configured as a data source automatically by the `kube-prometheus-stack` chart.
Screenshots
Prometheus raw metric result
The screenshot shows the raw `kube_deployment_spec_replicas` result.
![Prometheus raw metric result](./screenshots/prometheus-raw-metric.png)
Replica metrics after scaling
The graph shows the replica metric increasing from 1 to 5. The lower raw result shows `kube_deployment_status_replicas_available` with a value of 5.
![Grafana / replica metrics](./screenshots/grafana-replica-metrics.png)
Useful troubleshooting commands
```bash
# Check current Kubernetes context
kubectl config current-context

# Check all Pods
kubectl get pods -A

# Check monitoring namespace events
kubectl get events -n monitoring --sort-by=.lastTimestamp

# Check Helm release
helm status monitoring -n monitoring

# Check Prometheus and Grafana Services
kubectl get svc -n monitoring

# Check Deployment replica status
kubectl get deployments -A
```
If `kubectl` reports that the connection to `localhost:8080` was refused, verify that the K3d cluster is running and that the current kubeconfig context points to the K3d cluster:
```bash
k3d cluster list
kubectl config get-contexts
kubectl config use-context k3d-sre-lab
kubectl cluster-info
```
Cleanup
Delete the monitoring release and the K3d cluster when the lab is no longer needed:
```bash
helm uninstall monitoring -n monitoring
k3d cluster delete sre-lab
```
Reference
This lab was prepared with reference to the structure and learning approach of:
ashuvee/sre-lab-2 — README
The commands and configuration in this document are written for the K3d + `kube-prometheus-stack` workflow described above. Review them against the actual cluster and values used in your Codespace before rerunning.
