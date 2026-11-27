# K8s Cluster Lab : cluster Kubernetes from scratch sur AWS

Je voulais comprendre Kubernetes en profondeur avant de passer le CKA, donc plutôt que de partir sur un cluster managé (EKS), j'ai tout monté à la main avec `kubeadm` sur 3 instances AWS : control-plane, workers, réseau, tout.

Ça part de mon stage chez TELE2 où j'avais déjà touché à l'automatisation et au cloud privé, en beaucoup plus basique. Ici je voulais aller plus loin : un vrai cluster fonctionnel, une application dessus, et autour la CI, le monitoring et la sécurité réseau.

## État du projet

Ce README décrit ce qui a réellement été fait et testé, ce qui n'est pas commencé, et les limites connues. Chaque ligne "fait" renvoie à un guide ou à une capture d'écran.

### Fait et testé

| Élément | Détail | Preuve |
|---|---|---|
| Infrastructure AWS | Terraform : VPC, subnet public, security group, 3 instances EC2 `t3.small` | `terraform/` |
| Cluster Kubernetes | `kubeadm` v1.30 : 1 control-plane, 2 workers, CNI Calico, les 3 nœuds `Ready` | `docs/02-init-cluster.md`, `screenshots/cluster-ready.png` |
| Application | API FastAPI + PostgreSQL : 2 réplicas, probes, ConfigMaps, Secrets, accès par NodePort | `docs/03-deploy-app.md`, `manifests/` |
| CI GitHub Actions | Validation Terraform (`fmt`, `validate`) et des manifests (`kubeconform`), build et push automatique de l'image Docker | `.github/workflows/` |
| Monitoring | Prometheus et Grafana via Helm (`kube-prometheus-stack`), dashboards du cluster | `docs/07-monitoring.md`, `screenshots/grafana-dashboard.png` |
| RBAC | ServiceAccount en lecture seule (pods, services, configmaps), permissions vérifiées avec `kubectl auth can-i` | `docs/04-rbac-troubleshooting.md`, `screenshots/rbac-can-i.png` |
| Troubleshooting | Panne `ErrImagePull` provoquée, diagnostiquée avec `kubectl describe`, corrigée par rollback | `docs/04-rbac-troubleshooting.md`, `screenshots/troubleshooting-events.png` |
| NetworkPolicy | Seuls les pods de l'API peuvent joindre PostgreSQL, test avant/après | `docs/05-networkpolicy.md`, `screenshots/networkpolicy-avant-apres.png` |
| Ingress | NGINX Ingress Controller installé avec Helm, route vers l'API | `docs/06-ingress.md`, `screenshots/ingress.png` |

### Pas commencé

- Playbooks Ansible pour la préparation des nœuds (aujourd'hui faite par `scripts/node-setup.sh`)
- Documentation MkDocs publiée sur GitHub Pages
- Mise à jour de version du cluster (`kubeadm upgrade`)

### Limites connues

- Le déploiement sur le cluster est manuel (`kubectl apply`) : la CI valide et construit l'image, elle ne déploie pas.
- Les manifests référencent l'image `v1`, poussée à la main. La CI publie les tags `latest` et le hash du commit.
- PostgreSQL utilise un volume `emptyDir` : les données sont perdues si le pod est recréé. Pas de PersistentVolume.
- Les Secrets sont en base64 simple, sans chiffrement ni coffre-fort.
- Un seul control-plane (pas de haute disponibilité), pas de TLS sur l'Ingress.
- L'API n'expose pas de métriques personnalisées : Prometheus supervise le cluster, pas l'application.
- Cluster de lab : il est détruit entre les sessions de travail.

## Architecture

```
                    ┌─────────────────────┐
                    │   Internet Gateway    │
                    └──────────┬───────────┘
                               │
                    ┌──────────┴───────────┐
                    │   Subnet public (VPC)  │
                    │                        │
     ┌──────────────┼────────────────────────┼──────────────┐
     │              │                        │              │
┌────▼─────┐   ┌────▼─────┐            ┌─────▼────┐
│  control-  │   │ worker-1  │            │ worker-2  │
│  plane     │◄─►│           │◄──────────►│           │
│ (t3.small) │   │(t3.small) │            │(t3.small) │
└────────────┘   └───────────┘            └───────────┘
     Cluster Kubernetes monté avec kubeadm
```

Chemin d'une requête : Ingress NGINX (NodePort 30081) vers `kpi-api-service`, puis l'un des 2 pods de l'API, puis `postgres-service`, accessible uniquement depuis l'API grâce à la NetworkPolicy.

## Stack technique

| Catégorie | Technologie | Statut |
|---|---|---|
| Cloud | AWS (EC2, VPC) | Fait |
| IaC | Terraform | Fait |
| Orchestration | Kubernetes (kubeadm) | Fait |
| CNI | Calico | Fait |
| Conteneurs | Docker | Fait |
| Base de données | PostgreSQL | Fait |
| CI | GitHub Actions | Fait |
| Ingress | NGINX Ingress Controller (Helm) | Fait |
| Monitoring | Prometheus + Grafana (Helm) | Fait |
| Sécurité | RBAC, NetworkPolicy | Fait |
| Configuration | Ansible | Pas commencé |
| Documentation | MkDocs + GitHub Pages | Pas commencé |

## Structure du repo

```
├── terraform/         # Provisioning des 3 EC2, du VPC et du security group
├── scripts/           # Préparation des nœuds pour kubeadm
├── app/               # API FastAPI + Dockerfile
├── manifests/         # Manifests Kubernetes : application, RBAC, NetworkPolicy, Ingress
├── docs/              # Guides pas à pas, dans l'ordre de réalisation
├── screenshots/       # Captures d'écran des tests
└── .github/workflows/ # CI GitHub Actions
```

## Utilisation

### 1. Provisionner les 3 machines

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
# Renseigner key_pair_name (une Key Pair EC2 existante) et my_ip_cidr (ton IP publique en /32)

terraform init
terraform plan
terraform apply
```

L'accès SSH et l'API Kubernetes ne sont autorisés que depuis `my_ip_cidr`. Si ton IP change, mets le fichier à jour et relance `terraform apply`.

### 2. Monter le cluster, déployer, superviser, sécuriser

Les guides suivent l'ordre de réalisation :

1. `docs/02-init-cluster.md` : `kubeadm init`, Calico, jonction des workers
2. `docs/03-deploy-app.md` : image Docker et manifests de l'application
3. `docs/04-rbac-troubleshooting.md` : RBAC et exercice de panne
4. `docs/05-networkpolicy.md` : isolation de PostgreSQL
5. `docs/06-ingress.md` : Ingress NGINX
6. `docs/07-monitoring.md` : Prometheus et Grafana

### 3. Détruire l'infrastructure

Toujours détruire l'infrastructure après une session de travail pour ne pas consommer de crédits inutilement :

```bash
cd terraform
terraform destroy
```

## Captures

**Cluster, 3 nœuds Ready**

![Cluster](screenshots/cluster-ready.png)

**Dashboard Grafana**

![Grafana](screenshots/grafana-dashboard.png)

**RBAC : permissions du ServiceAccount en lecture seule**

![RBAC](screenshots/rbac-can-i.png)

**Troubleshooting : diagnostic de l'ErrImagePull et rollback**

![Troubleshooting](screenshots/troubleshooting-events.png)

**NetworkPolicy : accès à PostgreSQL avant et après**

![NetworkPolicy](screenshots/networkpolicy-avant-apres.png)

**Ingress NGINX**

![Ingress](screenshots/ingress.png)

## Auteur

Aly Kaba, Ingénieur DevOps / Cloud & Réseaux
[LinkedIn](https://www.linkedin.com/in/aly-kaba-/) · kaba4380@gmail.com
