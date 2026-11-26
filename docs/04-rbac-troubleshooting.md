# RBAC et Troubleshooting — Guide Jour 7

## Partie 1 — RBAC : accès en lecture seule

### Déployer le ServiceAccount restreint

```bash
kubectl apply -f manifests/rbac-readonly.yaml
```

### Vérifier ce que le ServiceAccount peut / ne peut pas faire

Kubernetes fournit une commande très pratique pour tester des permissions
sans avoir à réellement se connecter avec cette identité :

```bash
# Ce qui doit être AUTORISÉ (lecture)
kubectl auth can-i get pods --as=system:serviceaccount:default:readonly-sa
kubectl auth can-i list services --as=system:serviceaccount:default:readonly-sa

# Ce qui doit être REFUSÉ (écriture/suppression)
kubectl auth can-i delete pods --as=system:serviceaccount:default:readonly-sa
kubectl auth can-i create deployments --as=system:serviceaccount:default:readonly-sa
```

Résultat attendu : `yes` pour les deux premières commandes, `no` pour les deux dernières.

### Pourquoi c'est important

En entreprise, ce type de restriction évite qu'un outil tiers (dashboard de
monitoring, CI/CD externe, développeur en lecture seule) puisse
accidentellement ou intentionnellement modifier des ressources du cluster.
C'est un des piliers de la sécurité Kubernetes.

---

## Partie 2 — Troubleshooting documenté : image Docker introuvable

Ce scénario simule une erreur très courante en production : un déploiement
qui référence une image Docker avec un tag incorrect ou inexistant.

### 1. Provoquer l'erreur (volontairement, pour la démonstration)

```bash
kubectl set image deployment/kpi-api-deployment kpi-api=alykaba/kpi-api:v99-inexistant
```

### 2. Constater le symptôme

```bash
kubectl get pods
```

Résultat observé :
```
NAME                                   READY   STATUS         RESTARTS   AGE
kpi-api-deployment-xxxxxxxxx-yyyyy     0/1     ErrImagePull   0          10s
```
(ou `ImagePullBackOff` après quelques tentatives)

### 3. Diagnostiquer avec `describe`

```bash
kubectl describe pod <nom-du-pod-en-erreur>
```

Dans la section `Events` en bas, on trouve la cause exacte :
```
Failed to pull image "alykaba/kpi-api:v99-inexistant": ... manifest unknown
```

### 4. Confirmer avec les logs (si applicable)

```bash
kubectl logs <nom-du-pod-en-erreur>
```
(Ici, pas de logs applicatifs possibles puisque le conteneur n'a jamais démarré —
c'est en soi une information utile : un `ErrImagePull` bloque avant même le
démarrage du processus.)

### 5. Corriger : revenir à la version fonctionnelle

```bash
kubectl set image deployment/kpi-api-deployment kpi-api=alykaba/kpi-api:v1
```

### 6. Vérifier la guérison

```bash
kubectl rollout status deployment/kpi-api-deployment
kubectl get pods
```

Tous les pods doivent repasser à `Running`.

### Ce que cette méthode démontre (compétence CKA "Troubleshooting")

1. Observer les symptômes (`kubectl get pods`)
2. Creuser la cause avec `describe` (les Events sont souvent la clé)
3. Vérifier les logs applicatifs quand c'est pertinent
4. Corriger la cause racine (pas juste redémarrer au hasard)
5. Valider que le correctif a bien résolu le problème

### Bonus : voir l'historique du déploiement

```bash
kubectl rollout history deployment/kpi-api-deployment
```

Kubernetes garde une trace de chaque changement de version, ce qui permet
aussi un rollback direct si besoin :
```bash
kubectl rollout undo deployment/kpi-api-deployment
```
