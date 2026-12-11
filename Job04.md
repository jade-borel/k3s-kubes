# Job 04 – Mise en place de la haute disponibilité (HA)

## 1. Objectif

L'objectif de ce Job est de renforcer la disponibilité de nos applications dans le cluster K3s.

Pour cela, on va supprimer les anciens déploiements et les recréer en utilisant plusieurs réplicas. Ainsi, si un Pod ou un Worker devient indisponible, Kubernetes peut maintenir les applications en fonctionnement en utilisant les autres nœuds disponibles.

Dans cette étape, on se concentre sur les deux serveurs web : Nginx et Apache.

## 2. Travail réalisé

On a commencé par reprendre les fichiers YAML des déploiements Nginx et Apache afin d'activer la haute disponibilité.

On a configuré deux réplicas pour chaque application :

- Nginx : 2 réplicas.
- Apache : 2 réplicas.

Le paramètre `replicas` permet de demander à Kubernetes de maintenir le nombre d'instances souhaité.

On a ensuite appliqué les fichiers YAML pour déployer les nouvelles configurations dans le cluster.

Cette configuration permet de répartir les Pods sur les différents Workers disponibles, selon les décisions du scheduler Kubernetes.

## 3. Commandes utiles

Déploiement de Nginx et Apache :

```bash
kubectl apply -f nginx.yaml
kubectl apply -f apache.yaml
```

Vérification des déploiements :

```bash
kubectl get deployments
```

Observation des Pods et de leur répartition sur les machines :

```bash
kubectl get pods -o wide
```

Suivi en temps réel de l'état des Pods :

```bash
kubectl get pods -o wide -w
```

Vérification de l'état des nœuds :

```bash
kubectl get nodes
```

Pour tester la haute disponibilité, on a arrêté volontairement un Worker depuis sa machine :

```bash
sudo poweroff
```

On a ensuite observé l'état du cluster depuis le Master.

## 4. Vérifications et résultats

On a d'abord vérifié que les deux applications disposaient bien de leurs deux réplicas.

On a ensuite arrêté volontairement un Worker pour simuler une panne de machine.

Kubernetes a détecté l'indisponibilité du nœud. Les Pods concernés ont alors été recréés sur les autres Workers disponibles afin de maintenir le nombre de réplicas demandé.

Ce test nous a permis de constater que les applications pouvaient continuer à fonctionner malgré l'arrêt d'un Worker.

## 5. Bilan

Ce Job nous a permis de mettre en pratique la haute disponibilité avec Kubernetes grâce aux réplicas.

Le test de panne a montré l'intérêt de cette fonctionnalité : le cluster peut réagir à l'indisponibilité d'un Worker et recréer les Pods sur les machines restantes.

On dispose ainsi d'une meilleure résilience pour nos applications web. Cette étape constitue une première mise en pratique de la continuité de service dans notre cluster K3s.
