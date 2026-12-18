# Online Bookstore — Deployment & Monitoring (Set A)

## 1. Docker Compose (fast local demo)
From the repository root:

```bash
docker compose up --build -d
docker compose ps
```

Open:
- Frontend: http://localhost:8080
- Backend health: http://localhost:3000/health
- Backend metrics: http://localhost:3000/metrics
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3001 (admin / admin123)

Test API:
```bash
curl http://localhost:3000/api/books
curl -X POST http://localhost:3000/api/orders -H "Content-Type: application/json" -d '{"bookIds":[1]}'
```

Stop:
```bash
docker compose down
```
Keep database data:
```bash
docker compose down
```
To remove Compose database data, only if intentionally resetting the demo:
```bash
docker compose down -v
```

## 2. Build images
```bash
docker build -t YOUR_DOCKERHUB_USERNAME/bookstore-backend:latest ./backend
docker build -t YOUR_DOCKERHUB_USERNAME/bookstore-frontend:latest ./frontend
docker login
docker push YOUR_DOCKERHUB_USERNAME/bookstore-backend:latest
docker push YOUR_DOCKERHUB_USERNAME/bookstore-frontend:latest
```
Before Kubernetes deployment, replace `bookstore-backend:latest` and `bookstore-frontend:latest` in `k8s/05-backend.yaml` and `k8s/06-frontend.yaml` with your pushed image names.

## 3. Kubernetes (Minikube example)
Build images directly into Minikube's Docker daemon (avoids registry push for local exam demo):
```bash
minikube start
minikube image build -t bookstore-backend:latest ./backend
minikube image build -t bookstore-frontend:latest ./frontend
kubectl apply -f k8s/
kubectl get pods,svc,pvc -n bookstore
kubectl rollout status deployment/postgres -n bookstore
kubectl rollout status deployment/backend -n bookstore
kubectl rollout status deployment/frontend -n bookstore
```

Access frontend:
```bash
kubectl port-forward svc/frontend 8080:80 -n bookstore
```
Open http://localhost:8080

Check:
```bash
kubectl get all -n bookstore
kubectl get pvc -n bookstore
kubectl logs deployment/backend -n bookstore
kubectl port-forward svc/backend 3000:3000 -n bookstore
```
Then open `/health`, `/api/books`, `/metrics` on localhost:3000.

If using Ingress, enable the Minikube ingress addon and add `bookstore.local` to the Windows hosts file with the Minikube IP. For a quick exam demo, NodePort/port-forward is simpler.

## 4. Prometheus in Kubernetes
The provided `prometheus/prometheus.yml` is configured for Docker Compose (`backend:3000`). For Kubernetes, use the following scrape config (save as `k8s/prometheus-configmap.yaml` or replace the target in `prometheus/prometheus.yml`):
```yaml
scrape_configs:
  - job_name: bookstore-backend
    metrics_path: /metrics
    static_configs:
      - targets: ["backend.bookstore.svc.cluster.local:3000"]
```
For a production Kubernetes Prometheus deployment, create a Prometheus Deployment and Service mounting this ConfigMap. For a quick demonstration, run Prometheus locally and port-forward the backend service, then set target to `host.docker.internal:3000` where supported.

## 5. PromQL queries for the paper
```promql
sum(rate(http_requests_total[5m]))
sum by (status_code) (http_requests_total)
sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
```

HTTP 5xx percentage (for Grafana alert):
```promql
(
  sum(rate(http_requests_total{status_code=~"5.."}[5m]))
  /
  clamp_min(sum(rate(http_requests_total[5m])), 0.001)
) * 100
```
Alert condition: above 5 for 2 minutes. Add a minimum traffic guard if desired:
```promql
(
  sum(rate(http_requests_total{status_code=~"5.."}[5m]))
  /
  clamp_min(sum(rate(http_requests_total[5m])), 0.001)
) * 100
and
sum(rate(http_requests_total[5m])) > 0.1
```

## 6. Important notes
- `docker compose down` preserves named volumes; `docker compose down -v` deletes them.
- The backend creates the `books` table and inserts two demo rows automatically at startup.
- Demo orders are accepted by the API and returned as demo responses; this starter does not persist orders in PostgreSQL.
- The Kubernetes Secret uses a placeholder password. Change it before a real deployment.
- Grafana Compose login is admin / admin123; change for non-demo use.
