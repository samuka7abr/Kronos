# Kronos — GitOps Platform Roadmap

> Pipeline declarativo, deploy automatizado, observabilidade completa.  
> O Git é a única fonte de verdade. Nada é feito manualmente no cluster.

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────────────┐
│                        Developer                                │
│                     git push → GitHub                           │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    GitHub Actions (CI)                          │
│   lint → test → docker build → push image → update Helm values │
└────────────────────────┬────────────────────────────────────────┘
                         │ atualiza values.yaml no repo
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                      ArgoCD (GitOps)                            │
│         Observa o repo → detecta diff → sincroniza             │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Kubernetes Cluster (K3s)                      │
│                                                                 │
│   namespace: dev         namespace: staging   namespace: prod   │
│   ┌──────────────┐       ┌──────────────┐    ┌──────────────┐  │
│   │  app-pod     │       │  app-pod     │    │  app-pod     │  │
│   │  HPA         │       │  HPA         │    │  HPA         │  │
│   └──────────────┘       └──────────────┘    └──────────────┘  │
│                                                                 │
│   Network Policies entre namespaces                             │
└────────────────────────┬────────────────────────────────────────┘
                         │ métricas
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│              Observabilidade (Prometheus + Grafana)             │
│   coleta métricas → dashboards → alertas automáticos           │
└─────────────────────────────────────────────────────────────────┘
```

**Stack completa:**

| Camada | Ferramenta |
|---|---|
| Cluster local | K3s |
| GitOps | ArgoCD |
| Empacotamento | Helm |
| CI Pipeline | GitHub Actions |
| Registry | Docker Hub / ECR |
| Métricas | Prometheus |
| Dashboards | Grafana |
| Autoscaling | HPA (nativo k8s) |
| Isolamento | Network Policies |

---

## Fase 1 — Cluster local com K3s

**Objetivo:** ter um cluster Kubernetes rodando na sua máquina.

### 1.1 Instalar K3s no Fedora

```bash
curl -sfL https://get.k3s.io | sh -

# Verificar se subiu
sudo kubectl get nodes
```

### 1.2 Configurar kubeconfig

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
export KUBECONFIG=~/.kube/config
```

### 1.3 Instalar Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

### 1.4 Criar os namespaces

```bash
kubectl create namespace dev
kubectl create namespace staging
kubectl create namespace prod
kubectl create namespace argocd
kubectl create namespace monitoring
```

**Checkpoint:** `kubectl get namespaces` mostra todos os 5 namespaces.

---

## Fase 2 — ArgoCD (o coração do GitOps)

**Objetivo:** ArgoCD rodando e apontando pro seu repositório.

### 2.1 Instalar ArgoCD

```bash
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Aguardar pods subirem
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=120s
```

### 2.2 Acessar o dashboard

```bash
# Expor localmente
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Pegar senha inicial
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

Acessa `https://localhost:8080` — usuário `admin`, senha do comando acima.

### 2.3 Estrutura do repositório GitOps

Crie um repo `kronos-gitops` com essa estrutura:

```
kronos-gitops/
├── apps/
│   ├── dev/
│   │   └── values.yaml
│   ├── staging/
│   │   └── values.yaml
│   └── prod/
│       └── values.yaml
├── charts/
│   └── kronos-app/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           ├── service.yaml
│           ├── hpa.yaml
│           └── networkpolicy.yaml
└── argocd/
    ├── app-dev.yaml
    ├── app-staging.yaml
    └── app-prod.yaml
```

### 2.4 Application do ArgoCD (exemplo para dev)

```yaml
# argocd/app-dev.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: kronos-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/seu-user/kronos-gitops
    targetRevision: HEAD
    path: charts/kronos-app
    helm:
      valueFiles:
        - ../../apps/dev/values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

```bash
kubectl apply -f argocd/app-dev.yaml
```

**Checkpoint:** ArgoCD dashboard mostra a app `kronos-dev` sincronizada.

---

## Fase 3 — Helm Chart da aplicação

**Objetivo:** empacotar o deploy da app de forma reutilizável por ambiente.

### 3.1 Chart.yaml

```yaml
apiVersion: v2
name: kronos-app
description: Kronos GitOps Platform App
version: 0.1.0
appVersion: "1.0.0"
```

### 3.2 values.yaml base

```yaml
replicaCount: 1

image:
  repository: seu-user/kronos-app
  tag: "latest"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 3000

hpa:
  enabled: true
  minReplicas: 1
  maxReplicas: 5
  targetCPUUtilizationPercentage: 70

resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

### 3.3 apps/prod/values.yaml (override por ambiente)

```yaml
replicaCount: 3

hpa:
  minReplicas: 3
  maxReplicas: 10

resources:
  requests:
    cpu: "200m"
    memory: "256Mi"
  limits:
    cpu: "1000m"
    memory: "512Mi"
```

### 3.4 HPA template

```yaml
# templates/hpa.yaml
{{- if .Values.hpa.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ .Release.Name }}-hpa
  namespace: {{ .Release.Namespace }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ .Release.Name }}
  minReplicas: {{ .Values.hpa.minReplicas }}
  maxReplicas: {{ .Values.hpa.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.hpa.targetCPUUtilizationPercentage }}
{{- end }}
```

**Checkpoint:** `helm template ./charts/kronos-app` renderiza os manifests sem erro.

---

## Fase 4 — Network Policies

**Objetivo:** isolamento real entre namespaces. Dev não acessa prod.

```yaml
# templates/networkpolicy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: kronos-isolate
  namespace: {{ .Release.Namespace }}
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: {{ .Release.Namespace }}
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: {{ .Release.Namespace }}
    - ports:
        - port: 53   # DNS
          protocol: UDP
```

```bash
# Testar o isolamento
kubectl run test --image=busybox -n dev -- sleep 3600
kubectl exec -it test -n dev -- wget -qO- http://kronos-app.prod:3000
# Deve falhar — NetworkPolicy bloqueando
```

---

## Fase 5 — GitHub Actions (CI)

**Objetivo:** automatizar build e atualização do tag da imagem no repositório GitOps.

```yaml
# .github/workflows/ci.yml
name: Kronos CI

on:
  push:
    branches: [main]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Login Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build e Push
        uses: docker/build-push-action@v4
        with:
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/kronos-app:${{ github.sha }}
            ${{ secrets.DOCKER_USERNAME }}/kronos-app:latest

  update-gitops:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - name: Checkout GitOps repo
        uses: actions/checkout@v3
        with:
          repository: seu-user/kronos-gitops
          token: ${{ secrets.GITOPS_TOKEN }}

      - name: Atualizar tag da imagem
        run: |
          sed -i 's/tag: .*/tag: "${{ github.sha }}"/' apps/dev/values.yaml
          git config user.email "ci@kronos.dev"
          git config user.name "Kronos CI"
          git add apps/dev/values.yaml
          git commit -m "ci: deploy ${{ github.sha }} → dev"
          git push
```

**Checkpoint:** push no main → Action roda → ArgoCD detecta mudança no values.yaml → deploy automático em dev.

---

## Fase 6 — Observabilidade com Prometheus + Grafana

**Objetivo:** ver o que está acontecendo no cluster em tempo real.

### 6.1 Instalar via Helm

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword=kronos123
```

### 6.2 Acessar Grafana

```bash
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

Acessa `http://localhost:3000` — usuário `admin`, senha `kronos123`.

### 6.3 Dashboards úteis para importar

| Dashboard | ID |
|---|---|
| Kubernetes Cluster Overview | 7249 |
| Node Exporter Full | 1860 |
| ArgoCD | 14584 |

No Grafana: **Dashboards → Import → inserir o ID**.

### 6.4 Criar alerta de CPU

```yaml
# No Grafana, via UI ou YAML:
# Dispara quando CPU média > 80% por mais de 5 minutos
expr: avg(rate(container_cpu_usage_seconds_total[5m])) > 0.8
for: 5m
labels:
  severity: warning
annotations:
  summary: "CPU alta no cluster Kronos"
```

**Checkpoint:** dashboard mostrando pods, CPU, memória e status do ArgoCD ao vivo.

---

## Fase 7 — Evolução (depois que tudo estiver rodando)

Estas são as próximas camadas naturais do projeto:

**Terraform para IaC**
Provisionar tudo na AWS (EKS, VPC, security groups) via código em vez de console. Conecta direto com a trilha de AWS Solutions Architect.

**Promotion pipeline**
Automatizar a promoção dev → staging → prod via PR automático no repositório GitOps. ArgoCD aprova o sync após revisão.

**Istio como service mesh**
Canary deploys, traffic splitting (90% v1 / 10% v2), mTLS entre serviços. É aqui que você começa a tangenciar o lado Security.

**Sealed Secrets**
Secrets criptografados no repositório Git com segurança. Resolve o problema de "onde guardo credenciais no GitOps".

---

## Comandos de referência rápida

```bash
# Ver status do cluster
kubectl get all --all-namespaces

# Forçar sync no ArgoCD
argocd app sync kronos-dev

# Ver logs de um pod
kubectl logs -f deployment/kronos-app -n dev

# Verificar HPA
kubectl get hpa -n prod

# Simular carga pra testar autoscaling
kubectl run load --image=busybox -n dev -- \
  /bin/sh -c "while true; do wget -q -O- http://kronos-app:3000; done"
```

---

*Kronos — porque o tempo de deploy é inimigo do desenvolvimento.*
