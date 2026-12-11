# Travaux complémentaires – Projet K3s

## Présentation

En complément des neuf Jobs principaux, nous avons réalisé des travaux supplémentaires afin d'approfondir la haute disponibilité et le stockage dans notre cluster K3s.

Ces travaux nous ont permis d'aller plus loin que les fonctionnalités de base de Kubernetes, notamment pour le stockage distribué et la gestion d'une base de données en cluster.

## 1. Longhorn – Stockage distribué

[Consulter la documentation Longhorn](Longhorn.md)

Longhorn permet de répartir et de répliquer les données sur plusieurs machines du cluster.

Il apporte une solution complémentaire au stockage local `local-path`, en permettant notamment de partager des volumes entre plusieurs Pods.

## 2. MariaDB Galera – Base de données en cluster

[Consulter la documentation MariaDB Galera](MariaDB-Galera.md)

MariaDB Galera permet de faire fonctionner plusieurs instances de base de données synchronisées.

Nous avons déployé trois nœuds et vérifié :
- La présence des trois nœuds dans le cluster (`wsrep_cluster_size = 3`).
- La réplication des données entre les instances.
- Le maintien du fonctionnement après la perte d'un nœud (`wsrep_cluster_size = 2`).

## 3. Comparatif des solutions de conteneurisation

[Consulter le comparatif Docker, Docker Swarm et Kubernetes avec K3s](Comparatif_Docker_Swarm_K3s.pdf)

Ce document présente les différences entre les solutions étudiées, leurs fonctionnalités et leurs usages.

## Conclusion

Ces travaux complémentaires nous ont permis de mieux comprendre les limites du stockage local et les enjeux de la haute disponibilité d'une base de données.

L'association de K3s, Longhorn et MariaDB Galera renforce la résilience de notre infrastructure et complète les notions abordées dans les neuf Jobs principaux.
