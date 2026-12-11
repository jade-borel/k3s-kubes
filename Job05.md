# Job 05 – Mise en place du stockage persistant

## 1. Objectif du Job

L'objectif de ce Job est de mettre en place un stockage persistant pour les applications du cluster K3s.

Par défaut, les données enregistrées directement dans un conteneur peuvent être perdues lorsque celui-ci est supprimé ou recréé. Pour éviter cela, Kubernetes permet d'utiliser des volumes persistants.

On s'est particulièrement intéressés à MariaDB, car une base de données doit conserver ses informations même si son Pod redémarre ou est remplacé.

## 2. Principe du stockage persistant

Kubernetes utilise notamment deux ressources :

- **PersistentVolume (PV)** : représente un espace de stockage disponible dans le cluster.
- **PersistentVolumeClaim (PVC)** : représente une demande de stockage formulée par une application.

Dans notre environnement K3s, on utilise la StorageClass `local-path`. Elle permet de créer automatiquement un volume sur le disque local d'un nœud.

## 3. Configuration du stockage MariaDB

Pour MariaDB, un PVC nommé `mariadb-data` a été configuré.

Les caractéristiques relevées dans notre configuration sont les suivantes :

| Paramètre | Valeur |
|---|---|
| Nom du PVC | `mariadb-data` |
| Capacité | 2 Gio |
| StorageClass | `local-path` |
| Mode d'accès | `ReadWriteOnce` (RWO) |
| Point de montage | `/var/lib/mysql` |

Le volume est monté dans le conteneur à l'emplacement `/var/lib/mysql`, qui correspond au répertoire utilisé par MariaDB pour stocker les fichiers de sa base de données.

## 4. Vérification du stockage

On peut vérifier les ressources de stockage avec les commandes suivantes :

```bash
kubectl get pvc
```

Pour afficher également les volumes persistants :

```bash
kubectl get pv
```

On peut obtenir davantage de détails sur le PVC avec :

```bash
kubectl describe pvc mariadb-data
```

Le PVC permet ainsi de dissocier les données du cycle de vie du Pod MariaDB.

## 5. Test de persistance des données

Pour vérifier que le stockage fonctionne, on a réalisé un test de persistance :

1. On écrit une donnée de test dans la base MariaDB.
2. On supprime le Pod MariaDB.
3. Kubernetes recrée automatiquement un nouveau Pod.
4. On se reconnecte à la base pour vérifier que la donnée est toujours présente.

Le résultat confirme que les données ne dépendent pas directement du Pod : elles sont conservées sur le volume persistant.

## 6. Cas de Nginx

Nginx est également présent dans le projet, mais son fonctionnement est différent de celui de MariaDB.

Le serveur web sert principalement des fichiers et ne stocke pas de données métier devant être conservées après la suppression d'un Pod. Sa page d'accueil personnalisée sera ensuite gérée séparément à l'aide d'une ConfigMap dans le Job 06.

On distingue donc le stockage des données persistantes de la configuration de l'application.

## 7. Limites du stockage local

La StorageClass `local-path` présente une limite importante : le volume est lié au nœud sur lequel il a été créé.

Le mode `ReadWriteOnce` signifie que le volume peut être monté en lecture et en écriture par un seul nœud à la fois.

Ainsi, si le nœud qui héberge le stockage devient indisponible, le Pod MariaDB ne peut pas simplement utiliser ce même volume depuis un autre nœud.

Cette limite sera abordée plus tard dans le projet avec la mise en place de Longhorn, qui apporte un stockage distribué.

## 8. Bilan du Job

Ce Job nous a permis de comprendre l'importance du stockage persistant dans Kubernetes et de mettre en place un PVC pour MariaDB.

On a également constaté la différence entre le cycle de vie d'un Pod et celui des données qu'il utilise.

Enfin, on a identifié les limites du stockage local `local-path`, ce qui nous a permis de comprendre l'intérêt d'une solution de stockage distribuée pour la suite du projet.
