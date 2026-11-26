# Ingress NGINX

Un Ingress est un point d'entrée HTTP qui route les requêtes vers les services
du cluster selon des règles. Il a besoin d'un contrôleur : ici NGINX Ingress,
installé avec Helm et exposé sur le NodePort 30081.

Toutes les commandes se tapent sur le control-plane.

## 1. Installer le contrôleur

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.service.type=NodePort \
  --set controller.service.nodePorts.http=30081 \
  --set controller.service.nodePorts.https=30444

kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

Le pod `ingress-nginx-controller` doit être `Running`, et le service exposer `80:30081/TCP`.

## 2. Créer la règle de routage

```bash
kubectl apply -f manifests/ingress-kpi-api.yaml
kubectl get ingress
kubectl describe ingress kpi-api-ingress
```

La ligne `Backends` du `describe` doit lister les adresses IP des pods de l'API.

## 3. Tester

Depuis le control-plane :

```bash
curl http://localhost:30081/health
curl http://localhost:30081/kpi
```

Depuis ta machine, avec l'IP publique d'un nœud :

```bash
curl http://<IP_PUBLIQUE_D_UN_NOEUD>:30081/health
```

Le NodePort historique de l'API (30080) fonctionne toujours en parallèle.

## Ce que ça démontre

- La différence entre un Service (accès interne ou NodePort) et un Ingress (routage HTTP par règles).
- Le rôle du contrôleur Ingress, qui est un composant à part à installer.
- Un déploiement avec Helm et des paramètres personnalisés.
