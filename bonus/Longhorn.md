# Bonus – Mise en place du stockage distribué avec Longhorn

## 1. Présentation

Dans le cadre de notre projet K3s, nous avons souhaité aller plus loin que le stockage persistant classique utilisé au départ.

Le stockage `local-path`, utilisé initialement pour MariaDB, présente une limite : les données sont liées au stockage local d'un nœud. Cela peut compliquer le déplacement d'une application vers une autre machine en cas de panne.

Pour répondre à cette limite, nous avons mis en place **Longhorn**, une solution de stockage distribué pour Kubernetes.

Longhorn permet de stocker les données sous forme de volumes persistants et de les répliquer sur plusieurs machines du cluster.

## 2. Préparation des nœuds

Avant l'installation de Longhorn, nous avons activé le service `open-iscsi` sur les nœuds du cluster.

Ce composant est nécessaire au fonctionnement du stockage Longhorn, notamment pour connecter les volumes aux machines qui hébergent les Pods.

Cette préparation permet aux différents nœuds de pouvoir utiliser les volumes gérés par Longhorn.

## 3. Installation avec Helm

Nous avons utilisé Helm pour installer Longhorn directement dans notre cluster K3s.

Helm permet de déployer une application Kubernetes à partir d'un chart, sans devoir créer manuellement toutes les ressources nécessaires.

Une fois l'installation effectuée, Longhorn ajoute notamment une nouvelle classe de stockage appelée :

```text
longhorn
```

On retrouve ainsi deux possibilités dans notre environnement :

- `local-path` : stockage local fourni par défaut avec K3s.
- `longhorn` : stockage distribué géré par Longhorn.

## 4. Fonctionnement du stockage distribué

Contrairement au stockage local, Longhorn permet de répartir les données sur plusieurs nœuds.

Les volumes sont gérés par Longhorn et peuvent être répliqués afin de mieux résister à la perte d'un nœud.

Longhorn permet également d'utiliser le mode d'accès `ReadWriteMany` (RWX). Ce mode autorise plusieurs Pods, éventuellement placés sur des machines différentes, à accéder au même volume.

C'est une fonctionnalité intéressante pour les applications qui doivent partager des données entre plusieurs instances.

## 5. Apport pour notre projet

La mise en place de Longhorn permet de dépasser certaines limites du stockage `local-path`.

| Stockage local | Longhorn |
|---|---|
| Données liées au stockage local d'un nœud | Stockage distribué entre plusieurs nœuds |
| Dépendance au nœud qui héberge les données | Possibilité de répliquer les volumes |
| Mode d'accès limité selon la classe utilisée | Prise en charge du mode RWX |
| Solution simple pour commencer | Solution plus adaptée à un cluster multi-nœuds |

Longhorn constitue donc une évolution importante de notre infrastructure. Il apporte une couche de stockage adaptée à un environnement Kubernetes réparti sur plusieurs machines.

## 6. Bilan

Cette étape nous a permis de découvrir une solution de stockage distribué et de mieux comprendre l'importance du stockage dans une architecture hautement disponible.

On a notamment retenu qu'avoir plusieurs réplicas d'une application ne suffit pas à garantir sa disponibilité si les données restent dépendantes d'un seul nœud.

Longhorn apporte une réponse à cette problématique en permettant de répliquer les volumes entre les machines du cluster.

Il faut toutefois garder à l'esprit que le stockage distribué dépend lui aussi de la disponibilité et de la stabilité des nœuds qui composent le cluster.
