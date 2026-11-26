# NetworkPolicy : isoler PostgreSQL

Par défaut dans Kubernetes, tous les pods peuvent se parler entre eux. Ici on
restreint l'accès à PostgreSQL : seuls les pods de l'API (`app=kpi-api`)
peuvent le joindre, sur le port 5432. Calico, le CNI du cluster, applique la règle.

Toutes les commandes se tapent sur le control-plane.

## 1. État initial : n'importe quel pod joint PostgreSQL

Un pod de test, sans lien avec l'API, interroge la base :

```bash
kubectl run test-client --rm -it --restart=Never --image=postgres:16-alpine -- pg_isready -h postgres-service -t 3
```

Résultat attendu (le premier lancement peut prendre 20 à 30 s, le temps de
télécharger l'image) :

```
postgres-service:5432 - accepting connections
```

## 2. Appliquer la politique

```bash
kubectl apply -f manifests/networkpolicy-postgres.yaml
kubectl get networkpolicy
```

## 3. Refaire le même test : l'accès est bloqué

```bash
kubectl run test-client --rm -it --restart=Never --image=postgres:16-alpine -- pg_isready -h postgres-service -t 3
```

Résultat attendu :

```
postgres-service:5432 - no response
```

Le pod de test n'a pas le label `app=kpi-api`, la politique le bloque.

## 4. Vérifier que l'API fonctionne toujours

```bash
curl http://localhost:30080/kpi
```

L'API répond normalement : ses pods portent le label autorisé.

## 5. Retour arrière (si besoin)

```bash
kubectl delete -f manifests/networkpolicy-postgres.yaml
```

## Ce que ça démontre

- La différence entre un cluster ouvert par défaut et un cluster segmenté.
- Le fonctionnement des labels et des sélecteurs, au coeur de Kubernetes.
- Un test avant/après qui prouve que la règle est réellement appliquée.
