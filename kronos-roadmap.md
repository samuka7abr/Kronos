# Kronos — GitOps Platform Roadmap

> Plataforma de deploy declarativa: qualquer serviço que cumpra o contrato entra no trilho.
> O Git é a única fonte de verdade. Nada é feito manualmente no cluster.
> (Exceção única e consciente: o `kubectl apply` do app-of-apps raiz.)

---

## Decisões de arquitetura

Decisões tomadas em sessão de design (2026-07-19), com o porquê de cada uma:

| Camada | Decisão | Por quê |
|---|---|---|
| Cluster | **kubeadm** em 3 VMs (1 control-plane + 2 workers) | k8s de verdade de ponta a ponta: etcd real, bootstrap manual, CNI escolhido conscientemente |
| Provisioning | **Vagrant + libvirt** | `vagrant destroy && vagrant up` recria o lab em minutos; Terraform fica pra fase AWS |
| Guest OS | **Rocky Linux 9** | Família RHEL (realidade de produção), SELinux/firewalld como aprendizado real |
| CNI | **Calico** | NetworkPolicy funcionando de verdade (Flannel ignora silenciosamente) |
| Metrics | **metrics-server** instalado à mão | K3s embutia; sem ele o HPA fica `<unknown>` pra sempre |
| Storage | **local-path-provisioner** como default | Sem StorageClass, PVC fica Pending e o Prometheus perde histórico a cada restart |
| Exposição | port-forward primeiro → **MetalLB + ingress-nginx** (Fase 7) | Pipeline funcionando antes de adicionar camadas de rede |
| Registry | **GHCR** | `GITHUB_TOKEN` nativo no Actions, sem secret de longa duração, sem rate limit de pull |
| ArgoCD | **App-of-apps** → ApplicationSet no futuro | Um único apply manual na vida do cluster; templating só quando houver N serviços |
| Promoção | dev automático; **staging/prod via PR** | O merge é o deploy — diff revisável, gate humano, GitOps puro |
| Repos | Kronos = plataforma; **um repo por serviço** | Escala pra microserviços sem retrabalho |

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────────────┐
│                 Repo do serviço (ex: kronos-ref-api)            │
│        código + Dockerfile + CI que chama o workflow            │
│                  reusável da plataforma                         │
└────────────────────────┬────────────────────────────────────────┘
                         │ git push → GitHub Actions
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│              Kronos CI (reusable workflow)                      │
│   lint → test → build → push ghcr.io → bump tag em apps/…/dev  │
└────────────────────────┬────────────────────────────────────────┘
                         │ commit no repo Kronos
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                      ArgoCD (app-of-apps)                       │
│      root app observa argocd/apps/ → sincroniza tudo            │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│           Cluster kubeadm — 3 VMs Rocky 9 (libvirt)             │
│                                                                 │
│   kronos-cp (192.168.56.10)   ── control plane + etcd           │
│   kronos-w1 (192.168.56.11)   ── worker                         │
│   kronos-w2 (192.168.56.12)   ── worker                         │
│                                                                 │
│   Calico │ metrics-server │ local-path │ MetalLB │ ingress      │
│   namespaces: dev / staging / prod (NetworkPolicies)            │
└────────────────────────┬────────────────────────────────────────┘
                         │ métricas (ServiceMonitor)
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│         Prometheus + Grafana + Alertmanager (monitoring)        │
│     métricas de cluster + métricas da APP → alertas reais       │
└─────────────────────────────────────────────────────────────────┘
```

---

## Layout de repositórios

**Este repo (`Kronos`)** é a plataforma:

```
Kronos/
├── Vagrantfile                      # as 3 VMs do cluster
├── bootstrap/
│   ├── common.sh                    # prep de node (todos)
│   ├── control-plane.sh             # kubeadm init + addons
│   └── worker.sh                    # kubeadm join
├── charts/
│   └── kronos-service/              # chart genérico — serve pra QUALQUER serviço
├── apps/
│   └── ref-api/
│       ├── dev/values.yaml
│       ├── staging/values.yaml
│       └── prod/values.yaml
├── argocd/
│   ├── root.yaml                    # o único kubectl apply manual da vida
│   └── apps/
│       ├── ref-api-dev.yaml
│       ├── ref-api-staging.yaml
│       └── ref-api-prod.yaml
├── .github/workflows/
│   ├── service-ci.yml               # reusable workflow (o "trilho" de CI)
│   └── promote.yml                  # abre PR de promoção (Fase 8)
└── docs/
    └── CONTRACT.md                  # contrato de onboarding
```

**Cada serviço** (a API de referência agora, microserviços depois) vive no próprio
repo com código, Dockerfile e um CI de ~10 linhas que chama o `service-ci.yml`.

**Onboardar um serviço novo = cumprir o contrato + 1 PR no Kronos**
(pasta `apps/<serviço>/` + 3 Applications em `argocd/apps/`).

---

## Contrato de onboarding

O que um serviço precisa pra entrar no trilho do Kronos:

| Requisito | Por quê |
|---|---|
| `Dockerfile` multi-stage, usuário non-root, porta via env `PORT` | Imagem pequena, segura e parametrizável pelo chart |
| `GET /healthz` respondendo 200 | Liveness probe — k8s reinicia o pod se falhar |
| `GET /readyz` respondendo 200 quando pronto pra tráfego | Readiness probe — rolling update sem derrubar request |
| `GET /metrics` em formato Prometheus | Observabilidade de app, não só de cluster |
| Graceful shutdown em SIGTERM | Sem isso, todo deploy mata conexões em andamento |
| Stateless — estado em serviço externo | Pods são gado, não pet; HPA escala sem drama |
| Logs em stdout/stderr | `kubectl logs` e futuros agregadores funcionam |
| Requests/limits declarados nos values | Sem requests, o HPA não tem base de cálculo |

Em troca, a plataforma entrega: build+push+deploy automático em dev, promoção
por PR, HPA, isolamento de rede, métricas e dashboards — sem o serviço escrever
uma linha de YAML de Kubernetes.

---

## Fase 0 — VMs com Vagrant + libvirt

**Objetivo:** 3 VMs Rocky 9 sobem com um comando.

### 0.1 Preparar o host Fedora

```bash
sudo dnf install -y @virtualization vagrant vagrant-libvirt
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt $USER   # relogar depois
```

### 0.2 Vagrantfile

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "rockylinux/9"

  nodes = {
    "cp" => { ip: "192.168.56.10", cpus: 2, mem: 4096 },
    "w1" => { ip: "192.168.56.11", cpus: 4, mem: 6144 },
    "w2" => { ip: "192.168.56.12", cpus: 4, mem: 6144 },
  }

  nodes.each do |name, spec|
    config.vm.define "kronos-#{name}" do |node|
      node.vm.hostname = "kronos-#{name}"
      node.vm.network :private_network, ip: spec[:ip]
      node.vm.provider :libvirt do |lv|
        lv.cpus   = spec[:cpus]
        lv.memory = spec[:mem]
      end
      node.vm.provision "shell", path: "bootstrap/common.sh"
    end
  end
end
```

~16GB de RAM total — folga nos 30GB do host.

```bash
vagrant up --provider=libvirt
vagrant ssh kronos-cp
```

**Checkpoint:** as 3 VMs sobem, cada uma responde ping no seu IP `192.168.56.x`.

---

## Fase 1 — Cluster com kubeadm

**Objetivo:** cluster de 3 nodes `Ready`, com CNI, metrics e storage funcionando.

> ⚠️ **A pegadinha clássica do Vagrant + kubeadm:** toda VM Vagrant tem uma
> eth0 NAT com o MESMO IP (10.0.2.15). Se você não fixar
> `--apiserver-advertise-address` no init e `--node-ip` no kubelet apontando
> pra rede privada (192.168.56.x), o cluster sobe quebrado de formas criativas.

### 1.1 Prep de todos os nodes (`bootstrap/common.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

# Swap off (kubelet exige)
swapoff -a
sed -i '/swap/d' /etc/fstab

# Módulos de kernel e sysctl pra rede de containers
cat <<EOF >/etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
modprobe overlay && modprobe br_netfilter

cat <<EOF >/etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system

# SELinux permissive (recomendação oficial do kubeadm)
# Exercício futuro: voltar pra enforcing e caçar os denials
setenforce 0
sed -i 's/^SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config

# containerd (repo do Docker CE)
dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
dnf install -y containerd.io
containerd config default >/etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl enable --now containerd

# kubeadm/kubelet/kubectl — pinne a minor; confira a última em kubernetes.io/releases
cat <<EOF >/etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.35/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.35/rpm/repodata/repomd.xml.key
EOF
dnf install -y kubelet kubeadm kubectl --disableexcludes=kubernetes

# kubelet anunciando o IP da rede privada (a pegadinha do Vagrant)
NODE_IP=$(ip -4 addr show eth1 | awk '/inet /{print $2}' | cut -d/ -f1)
echo "KUBELET_EXTRA_ARGS=--node-ip=${NODE_IP}" >/etc/sysconfig/kubelet
systemctl enable kubelet

# firewalld: portas do k8s + confiar nas redes de pod/service
firewall-cmd --permanent --add-port={6443,2379-2380,10250,10257,10259}/tcp
firewall-cmd --permanent --add-port=30000-32767/tcp   # NodePort range
firewall-cmd --permanent --add-port=4789/udp          # Calico VXLAN
firewall-cmd --permanent --zone=trusted --add-source=10.244.0.0/16  # pods
firewall-cmd --permanent --zone=trusted --add-source=10.96.0.0/12   # services
firewall-cmd --reload
```

> Se travar em problema de rede misterioso, o fallback honesto de lab é
> `systemctl disable --now firewalld`, destravar o pipeline e voltar depois
> pra fazer direito.

### 1.2 Control plane (`kronos-cp`)

```bash
sudo kubeadm init \
  --apiserver-advertise-address=192.168.56.10 \
  --pod-network-cidr=10.244.0.0/16
```

> ⚠️ **Não use o CIDR default do Calico (192.168.0.0/16)** — colide com a rede
> das VMs (192.168.56.0/24). Por isso o pod CIDR aqui é `10.244.0.0/16`.

```bash
mkdir -p ~/.kube
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
```

### 1.3 Workers (`kronos-w1`, `kronos-w2`)

```bash
# No cp, gerar o comando de join:
kubeadm token create --print-join-command
# Rodar a saída (com sudo) em cada worker
```

### 1.4 CNI — Calico

```bash
# Confira a última release em github.com/projectcalico/calico/releases
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.30.0/manifests/tigera-operator.yaml
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.30.0/manifests/custom-resources.yaml
# EDITAR: trocar cidr 192.168.0.0/16 → 10.244.0.0/16
kubectl create -f custom-resources.yaml
```

### 1.5 metrics-server (o HPA depende disso)

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# Certs de kubelet do kubeadm não têm SAN de IP:
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

### 1.6 StorageClass — local-path-provisioner

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
kubectl patch storageclass local-path \
  -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

### 1.7 kubeconfig no host Fedora

```bash
vagrant ssh kronos-cp -c "sudo cat /etc/kubernetes/admin.conf" > ~/.kube/kronos.yaml
chmod 600 ~/.kube/kronos.yaml
export KUBECONFIG=~/.kube/kronos.yaml
```

**Checkpoint:**
- `kubectl get nodes` → 3 nodes `Ready`
- `kubectl top nodes` → métricas aparecem (metrics-server vivo)
- `kubectl get storageclass` → `local-path (default)`

---

## Fase 2 — ArgoCD com app-of-apps

**Objetivo:** ArgoCD gerenciando a si mesmo o máximo possível — um único apply manual.

### 2.1 Instalar

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server --timeout=300s
```

### 2.2 Acessar

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

`https://localhost:8080` — `admin` + senha acima. (Ingress bonito vem na Fase 7.)

### 2.3 Root app — o único apply manual da vida do cluster

```yaml
# argocd/root.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: kronos-root
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/samuka7abr/Kronos
    targetRevision: HEAD
    path: argocd/apps
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

```bash
kubectl apply -f argocd/root.yaml   # ← este. Nunca mais outro.
```

A partir daqui, criar/remover Application = commit em `argocd/apps/`.

> Se o repo Kronos for privado, o ArgoCD precisa de credencial
> (deploy key ou `argocd repo add`). Repo público = zero config.

### 2.4 Application filha (exemplo: ref-api em dev)

```yaml
# argocd/apps/ref-api-dev.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ref-api-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/samuka7abr/Kronos
    targetRevision: HEAD
    path: charts/kronos-service
    helm:
      releaseName: ref-api
      valueFiles:
        - ../../apps/ref-api/dev/values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true   # nem namespace se cria na mão
```

**Checkpoint:** dashboard mostra `kronos-root` verde e as filhas que existirem em
`argocd/apps/` — tudo criado só com git commit.

---

## Fase 3 — Chart genérico + API de referência

**Objetivo:** o chart `kronos-service` deploya qualquer serviço que cumpra o
contrato; a API de referência prova isso.

### 3.1 API de referência (`kronos-ref-api`, repo próprio)

Implementação-exemplo do contrato, na linguagem que você for mais rápido:

| Endpoint | Papel |
|---|---|
| `GET /healthz` | liveness — sempre 200 |
| `GET /readyz` | readiness — 200 quando pronto |
| `GET /metrics` | Prometheus (client oficial da linguagem) |
| `GET /work?ms=200` | queima CPU por N ms — **sem isso o teste de HPA não demonstra nada** |
| `GET /` | rota de "negócio" qualquer |

+ Dockerfile multi-stage non-root, SIGTERM tratado, porta via env `PORT`.

### 3.2 values do chart (espelho técnico do contrato)

```yaml
# charts/kronos-service/values.yaml
replicaCount: 1

image:
  repository: ghcr.io/samuka7abr/kronos-ref-api   # sempre minúsculo (regra do ghcr)
  tag: ""            # SEMPRE sha do commit. NUNCA "latest":
                     # latest muda no registry sem gerar diff → ArgoCD nunca redeploya
  pullPolicy: IfNotPresent

service:
  port: 80
  targetPort: 3000

probes:
  liveness: /healthz
  readiness: /readyz

hpa:
  enabled: true
  minReplicas: 1
  maxReplicas: 5
  targetCPUUtilizationPercentage: 70

resources:            # obrigatório pelo contrato — o HPA calcula % sobre requests
  requests: { cpu: 100m, memory: 128Mi }
  limits:   { cpu: 500m, memory: 256Mi }

metrics:
  enabled: false      # ⚠️ ligar só na Fase 6 — o CRD ServiceMonitor
  path: /metrics      # só existe depois do kube-prometheus-stack

networkPolicy:
  enabled: true
  allowFromNamespaces:   # exceções ao isolamento (ver Fase 4)
    - monitoring
    - ingress-nginx

ingress:
  enabled: false      # liga na Fase 7
  host: ""
```

### 3.3 Deployment — o trecho que aplica o contrato

```yaml
# charts/kronos-service/templates/deployment.yaml (fragmento relevante)
containers:
  - name: {{ .Release.Name }}
    image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
    env:
      - name: PORT
        value: {{ .Values.service.targetPort | quote }}
    ports:
      - containerPort: {{ .Values.service.targetPort }}
    livenessProbe:
      httpGet: { path: {{ .Values.probes.liveness }}, port: {{ .Values.service.targetPort }} }
    readinessProbe:
      httpGet: { path: {{ .Values.probes.readiness }}, port: {{ .Values.service.targetPort }} }
    securityContext:
      runAsNonRoot: true
      allowPrivilegeEscalation: false
    resources:
      {{- toYaml .Values.resources | nindent 6 }}
```

### 3.4 HPA

```yaml
# charts/kronos-service/templates/hpa.yaml
{{- if .Values.hpa.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ .Release.Name }}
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

### 3.5 Override por ambiente

```yaml
# apps/ref-api/prod/values.yaml
replicaCount: 3
hpa: { minReplicas: 3, maxReplicas: 10 }
resources:
  requests: { cpu: 200m, memory: 256Mi }
  limits:   { cpu: "1",  memory: 512Mi }
```

**Checkpoint:**
- `helm template charts/kronos-service -f apps/ref-api/dev/values.yaml` renderiza limpo
- ArgoCD sincroniza `ref-api-dev` e o pod fica `Running` com probes passando
- `kubectl top pods -n dev` mostra consumo (metrics-server + requests funcionando)

---

## Fase 4 — Network Policies

**Objetivo:** isolamento real entre namespaces — dev não fala com prod — **sem
quebrar o scraping do Prometheus nem o Ingress futuro**.

> ⚠️ **O bug clássico:** política de "só aceito tráfego do meu namespace" bloqueia
> o Prometheus (que vive em `monitoring`) de scrapear seus pods. Os targets caem
> pra DOWN e você caça esse fantasma por horas. Daí o `allowFromNamespaces`.

```yaml
# charts/kronos-service/templates/networkpolicy.yaml
{{- if .Values.networkPolicy.enabled }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .Release.Name }}-isolate
  namespace: {{ .Release.Namespace }}
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress:
    # 1. mesmo namespace
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: {{ .Release.Namespace }}
    # 2. exceções da plataforma (monitoring scrapeia, ingress roteia)
    {{- range .Values.networkPolicy.allowFromNamespaces }}
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: {{ . }}
    {{- end }}
  egress:
    # mesmo namespace
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: {{ .Release.Namespace }}
    # DNS (kube-dns vive em kube-system)
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - { port: 53, protocol: UDP }
        - { port: 53, protocol: TCP }
{{- end }}
```

### Testar o isolamento (o teste que prova, não o que finge)

```bash
# Cross-namespace deve FALHAR:
kubectl run test -n dev --rm -it --image=busybox --restart=Never -- \
  wget -qO- --timeout=3 http://ref-api.prod.svc.cluster.local
# wget: download timed out  ← Calico bloqueando de verdade

# Mesmo namespace deve FUNCIONAR:
kubectl run test -n dev --rm -it --image=busybox --restart=Never -- \
  wget -qO- --timeout=3 http://ref-api.dev.svc.cluster.local
```

**Checkpoint:** os dois testes acima com os resultados esperados — e, depois da
Fase 6, os targets do Prometheus continuam UP (a exceção funcionou).

---

## Fase 5 — CI reusável (GitHub Actions + GHCR)

**Objetivo:** o "trilho" de CI da plataforma — cada serviço o chama com ~10 linhas.

### 5.1 O reusable workflow (vive no Kronos)

```yaml
# .github/workflows/service-ci.yml
name: Kronos Service CI

on:
  workflow_call:
    inputs:
      service:
        required: true
        type: string
    secrets:
      KRONOS_TOKEN:          # fine-grained PAT, escopo: contents:write SÓ no Kronos
        required: true

jobs:
  build-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4

      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}   # nativo — zero secret extra pra push

      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}

  bump-dev:
    needs: build-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          repository: samuka7abr/Kronos
          token: ${{ secrets.KRONOS_TOKEN }}

      - name: Bump tag em dev
        run: |
          yq -i '.image.tag = "${{ github.sha }}"' "apps/${{ inputs.service }}/dev/values.yaml"
          git config user.name  "kronos-ci"
          git config user.email "ci@kronos.local"
          git add "apps/${{ inputs.service }}/dev/values.yaml"
          git commit -m "ci(${{ inputs.service }}): deploy ${GITHUB_SHA::7} em dev"
          # retry com rebase: dois serviços podem bumpar ao mesmo tempo
          for i in 1 2 3; do
            git push && break
            git pull --rebase && sleep 2
          done
```

> Por que `yq` e não `sed`: o `sed 's/tag: .*/…/'` casaria qualquer linha `tag:`
> do arquivo (inclusive dentro de outro bloco). `yq` edita o campo certo, sempre.

### 5.2 O caller (vive no repo do serviço)

```yaml
# kronos-ref-api/.github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # lint + test do serviço aqui (específico da linguagem)

  deploy:
    needs: test
    uses: samuka7abr/Kronos/.github/workflows/service-ci.yml@main
    with:
      service: ref-api
    secrets:
      KRONOS_TOKEN: ${{ secrets.KRONOS_TOKEN }}
```

### 5.3 Pontas soltas do GHCR

- Nome de imagem **sempre minúsculo** (`ghcr.io/samuka7abr/kronos-ref-api`) —
  o registry rejeita maiúscula, e `Kronos` tem maiúscula.
- O primeiro push cria o package como **privado** → Settings do package →
  visibility **public**, senão o cluster precisa de `imagePullSecret`.
- `KRONOS_TOKEN`: fine-grained PAT com `contents: write` **apenas** no repo
  Kronos, salvo como secret no repo de cada serviço.

**Checkpoint:** push na main do `kronos-ref-api` → imagem no GHCR → commit
automático no Kronos → ArgoCD sincroniza → pod novo em dev rodando o sha.
**Pipeline GitOps completo, sem tocar no cluster.**

---

## Fase 6 — Observabilidade (Prometheus + Grafana + Alertmanager)

**Objetivo:** métricas de cluster E de aplicação, com alerta que aponta o pod
culpado — não a média do cluster.

### 6.1 Instalar o kube-prometheus-stack

```yaml
# monitoring-values.yaml
grafana:
  adminPassword: kronos123
  persistence:
    enabled: true          # sem isso, dashboards somem a cada restart
    size: 2Gi

prometheus:
  prometheusSpec:
    retention: 7d
    # ⚠️ Sem estas duas flags, o stack IGNORA ServiceMonitors/PrometheusRules
    # que não tenham o label release=monitoring — gotcha clássico:
    serviceMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: local-path
          accessModes: [ReadWriteOnce]
          resources:
            requests:
              storage: 10Gi
```

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace -f monitoring-values.yaml
```

### 6.2 Ligar as métricas da app

Agora o CRD `ServiceMonitor` existe → `metrics.enabled: true` nos values da
ref-api (via PR, claro). Template no chart:

```yaml
# charts/kronos-service/templates/servicemonitor.yaml
{{- if .Values.metrics.enabled }}
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: {{ .Release.Name }}
  namespace: {{ .Release.Namespace }}
spec:
  selector:
    matchLabels:
      app.kubernetes.io/instance: {{ .Release.Name }}
  endpoints:
    - port: http
      path: {{ .Values.metrics.path }}
      interval: 30s
{{- end }}
```

### 6.3 Grafana

```bash
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

| Dashboard | ID |
|---|---|
| Kubernetes Cluster Overview | 7249 |
| Node Exporter Full | 1860 |
| ArgoCD | 14584 |

> O dashboard do ArgoCD (14584) só popula se você criar ServiceMonitors pros
> serviços de métrica dele (`argocd-metrics:8082`, `argocd-server-metrics:8083`,
> `argocd-repo-server:8084`). Commit em `argocd/apps/`, óbvio.

### 6.4 Alerta que aponta o culpado

```yaml
# Alerta por POD relativo ao PRÓPRIO limit — média de cluster dilui pod doente
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: kronos-app-alerts
  namespace: monitoring
spec:
  groups:
    - name: kronos.apps
      rules:
        - alert: PodCPUHigh
          expr: |
            sum(rate(container_cpu_usage_seconds_total{namespace=~"dev|staging|prod", container!=""}[5m])) by (namespace, pod)
              /
            sum(kube_pod_container_resource_limits{resource="cpu", namespace=~"dev|staging|prod"}) by (namespace, pod)
              > 0.8
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Pod {{ $labels.pod }} ({{ $labels.namespace }}) acima de 80% do limit de CPU"

```

### 6.5 Provar o HPA (agora tudo se conecta)

```bash
kubectl run load -n dev --image=busybox --restart=Never -- \
  /bin/sh -c "while true; do wget -qO- http://ref-api/work?ms=200; done"

kubectl get hpa -n dev -w   # réplicas subindo, alerta disparando, Grafana mostrando
kubectl delete pod load -n dev
```

**Checkpoint:** targets da ref-api UP no Prometheus (a NetworkPolicy da Fase 4
deixou passar), dashboard com métricas da APP, HPA escalando sob carga com
alerta disparado.

---

## Fase 7 — MetalLB + ingress-nginx

**Objetivo:** aposentar o port-forward — IPs e hostnames de verdade.

### 7.1 MetalLB

```bash
helm repo add metallb https://metallb.github.io/metallb
helm install metallb metallb/metallb -n metallb-system --create-namespace
```

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: kronos-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.168.56.200-192.168.56.240   # faixa livre na rede das VMs
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: kronos-l2
  namespace: metallb-system
spec:
  ipAddressPools: [kronos-pool]
```

### 7.2 ingress-nginx

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  -n ingress-nginx --create-namespace
kubectl get svc -n ingress-nginx   # EXTERNAL-IP vem do MetalLB — não fica mais Pending
```

### 7.3 Hostnames locais

```bash
# /etc/hosts do host Fedora (IP = EXTERNAL-IP do ingress)
192.168.56.200  argocd.kronos.local grafana.kronos.local ref-api.dev.kronos.local
```

- `ingress.enabled: true` + host nos values de cada serviço (template de Ingress no chart);
- ArgoCD atrás de Ingress exige `server.insecure: "true"` no configmap
  `argocd-cmd-params-cm` (ele quer terminar TLS sozinho) + restart do server;
- A NetworkPolicy já permite `ingress-nginx` desde a Fase 4 — nada quebra.

**Checkpoint:** `https://argocd.kronos.local`, `http://grafana.kronos.local` e
`http://ref-api.dev.kronos.local/healthz` abrindo sem port-forward nenhum.

---

## Fase 8 — Promoção dev → staging → prod

**Objetivo:** promover é abrir PR. O merge É o deploy.

### 8.1 Manual (o ritual que ensina)

```bash
git checkout -b promote/ref-api-staging
DEV_TAG=$(yq '.image.tag' apps/ref-api/dev/values.yaml)
yq -i ".image.tag = \"$DEV_TAG\"" apps/ref-api/staging/values.yaml
git add -A && git commit -m "promote(ref-api): $DEV_TAG → staging"
gh pr create --title "Promote ref-api → staging" \
  --body "Promove a tag validada em dev pra staging."
```

O diff do PR mostra exatamente o que muda. Merge → ArgoCD sincroniza staging.
Mesmo ritual pra prod (partindo da tag de staging).

### 8.2 Automatizado (o botão)

```yaml
# .github/workflows/promote.yml — dispara manual, abre o PR sozinho
name: Promote
on:
  workflow_dispatch:
    inputs:
      service: { required: true, type: string }
      to:      { required: true, type: choice, options: [staging, prod] }

jobs:
  promote:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
      - name: Copiar tag do ambiente anterior e abrir PR
        run: |
          FROM=$([ "${{ inputs.to }}" = "prod" ] && echo staging || echo dev)
          TAG=$(yq '.image.tag' "apps/${{ inputs.service }}/$FROM/values.yaml")
          yq -i ".image.tag = \"$TAG\"" "apps/${{ inputs.service }}/${{ inputs.to }}/values.yaml"
          git config user.name "kronos-ci" && git config user.email "ci@kronos.local"
          BRANCH="promote/${{ inputs.service }}-${{ inputs.to }}-${TAG:0:7}"
          git checkout -b "$BRANCH"
          git add -A && git commit -m "promote(${{ inputs.service }}): ${TAG:0:7} → ${{ inputs.to }}"
          git push -u origin "$BRANCH"
          gh pr create --fill
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

A aprovação humana continua sendo o gate — o robô só prepara o PR.

**Checkpoint:** versão rodando em prod cuja história completa (build → dev →
staging → prod) é legível no `git log` do Kronos.

---

## Fase 9 — Evolução

Camadas naturais depois da plataforma rodando, em ordem de proveito:

- **ApplicationSet** — quando o 2º microserviço chegar: generator de diretórios
  (`apps/*/`) gera as Applications sozinho; adicionar serviço = criar pasta.
- **Sealed Secrets (ou SOPS + age)** — secrets criptografados no Git; resolve
  "onde guardo credencial no GitOps" antes do primeiro serviço com banco.
- **kubeadm upgrade** — atualizar o cluster de verdade (cp primeiro, workers
  drenados um a um). Exercício que o K3s nunca te daria.
- **Backup de etcd** — `etcdctl snapshot save` + restore num cluster recriado.
  Administração de cluster real.
- **SELinux enforcing** — voltar do permissive e caçar os denials com ausearch.
- **Trocar Calico por Cilium** — recriar o cluster com outro CNI + Hubble.
  Teste definitivo de que seu bootstrap é reprodutível.
- **Istio / service mesh** — canary, traffic split 90/10, mTLS entre serviços.
- **Terraform → AWS EKS** — a plataforma inteira portada pra nuvem; os charts,
  o CI e o contrato não mudam. É o teste final de que o Kronos é portável.

---

## Referência rápida

```bash
# Estado geral
kubectl get all -A
kubectl top nodes && kubectl top pods -A

# ArgoCD
argocd app list
argocd app sync ref-api-dev

# Logs e HPA
kubectl logs -f deploy/ref-api -n dev
kubectl get hpa -A

# Cluster de VMs
vagrant status
vagrant destroy -f && vagrant up   # reset total do lab

# Carga pra testar HPA
kubectl run load -n dev --image=busybox --restart=Never -- \
  /bin/sh -c "while true; do wget -qO- http://ref-api/work?ms=200; done"
```

---

*Kronos — porque o tempo de deploy é inimigo do desenvolvimento.*
