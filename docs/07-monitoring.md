# Monitoring : Prometheus et Grafana avec Helm

On déploie `kube-prometheus-stack`, qui installe Prometheus, Grafana, Alertmanager,
les exporters de nœuds et des dashboards préconfigurés sur le cluster.

Toutes les commandes se tapent sur le control-plane.

## 1. Installer Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

## 2. Ajouter le dépôt et créer le namespace

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
```

## 3. Installer la stack

Grafana et Prometheus sont exposés par NodePort (32000 et 32001). Ces ports
font partie de la plage 30000-32767 que le security group ouvre à ton IP.

```bash
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.service.type=NodePort \
  --set grafana.service.nodePort=32000 \
  --set prometheus.service.type=NodePort \
  --set prometheus.service.nodePort=32001
```

## 4. Vérifier

```bash
kubectl get pods -n monitoring
```

Tous les pods doivent passer en `Running`. Juste après l'installation, le pod
Grafana peut afficher `2/3` pendant quelques secondes.

## 5. Se connecter à Grafana

Récupérer le mot de passe de l'utilisateur `admin` :

```bash
kubectl get secrets kube-prometheus-stack-grafana -n monitoring -o jsonpath="{.data.admin-password}" | base64 -d ; echo
```

Puis ouvrir `http://<IP_PUBLIQUE_D_UN_NOEUD>:32000` dans le navigateur.

Dans Dashboards, ouvrir `Kubernetes / Compute Resources / Cluster` pour voir
l'utilisation CPU et mémoire du cluster.

## Limite

Prometheus supervise le cluster (nœuds, pods, composants Kubernetes). L'API
de l'application n'expose pas de métriques personnalisées.
