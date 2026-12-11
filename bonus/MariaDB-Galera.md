# MariaDB Galera – Mise en place d'une base de données hautement disponible

## 1. Présentation

Dans le cadre de la partie bonus du projet, nous avons mis en place MariaDB Galera afin d'améliorer la disponibilité de la base de données.

Lors des premiers Jobs, MariaDB utilisait un stockage persistant local avec `local-path`. Cette solution permettait de conserver les données, mais restait limitée à un seul nœud.

Pour aller plus loin, nous avons choisi Galera, qui permet de faire fonctionner plusieurs instances MariaDB ensemble grâce à une réplication synchrone.

L'objectif était de disposer de trois nœuds de base de données synchronisés, capables de continuer à fonctionner même si l'un d'entre eux devenait indisponible.

## 2. Architecture retenue

Nous avons utilisé les technologies suivantes :

- **K3s :** orchestration des conteneurs sur le cluster.
- **Helm :** déploiement et gestion de l'application.
- **MariaDB Galera :** réplication synchrone entre plusieurs instances MariaDB.
- **Longhorn :** stockage distribué utilisé pour les volumes persistants.

Le cluster Galera a été déployé avec trois réplicas.

Chaque nœud dispose de sa propre instance de base de données. Galera assure la synchronisation des données entre les membres du cluster.

## 3. Déploiement avec Helm

Nous avons utilisé Helm pour déployer MariaDB Galera dans le cluster K3s.

Helm permet de regrouper la configuration et les ressources nécessaires au déploiement dans un chart.

Le déploiement a été configuré pour utiliser trois instances MariaDB et le stockage Longhorn.

Cette organisation permet de séparer les responsabilités :

- Galera gère la cohérence et la réplication des bases de données.
- Longhorn assure le stockage persistant des données.
- Kubernetes gère les Pods et leur fonctionnement sur les différents nœuds.

## 4. Vérification du cluster Galera

Après le déploiement, nous avons vérifié que les trois instances étaient bien intégrées au même cluster.

Pour cela, nous avons utilisé la variable d'état Galera :

```sql
SHOW STATUS LIKE 'wsrep_cluster_size';
```

Le résultat obtenu était :

```text
wsrep_cluster_size = 3
```

Cette valeur confirme que les trois nœuds participaient au cluster Galera.

## 5. Test de réplication des données

Nous avons ensuite vérifié que les données étaient bien synchronisées entre les différentes instances.

Le principe du test était simple :

1. Écrire une donnée sur un nœud MariaDB.
2. Interroger un autre nœud du cluster.
3. Vérifier que la donnée écrite était également présente.

Le résultat a confirmé que la réplication synchrone fonctionnait correctement.

Cela signifie que les différentes instances disposaient des mêmes données et travaillaient ensemble au sein du cluster.

## 6. Test de résistance à une panne

Pour vérifier la haute disponibilité, nous avons également testé la perte d'un des nœuds Galera.

Après la perte d'un nœud, nous avons contrôlé à nouveau la taille du cluster avec :

```sql
SHOW STATUS LIKE 'wsrep_cluster_size';
```

Le résultat obtenu était :

```text
wsrep_cluster_size = 2
```

Le cluster continuait donc à fonctionner avec deux nœuds.

Les données restaient accessibles et le service pouvait continuer à fonctionner malgré l'indisponibilité d'une instance.

Ce test permet de vérifier que la base de données ne dépend pas d'un seul nœud pour assurer son fonctionnement.

## 7. Résultats obtenus

Les différents tests ont permis de valider les points suivants :

| Vérification | Résultat |
|---|---|
| Déploiement de trois instances | Réussi |
| Taille initiale du cluster | 3 nœuds |
| Réplication des données | Fonctionnelle |
| Perte d'un nœud | Test réussi |
| Taille du cluster après la panne | 2 nœuds |
| Accès aux données après la panne | Maintenu |

## 8. Bilan

La mise en place de MariaDB Galera nous a permis d'aller plus loin que la simple multiplication des réplicas d'un Deployment Kubernetes.

En effet, pour une application web comme Nginx ou Apache, plusieurs réplicas permettent de maintenir plusieurs instances disponibles.

Pour une base de données, cette approche ne suffit pas : il faut également garantir la cohérence des données entre les différentes instances.

C'est le rôle de Galera, qui assure la réplication synchrone entre les nœuds.

Associé à Longhorn pour le stockage distribué, ce dispositif renforce la résilience de notre infrastructure et améliore la continuité de service de la base de données.
