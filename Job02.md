# Job 02 – Déploiement des premières applications

## 1. Objectif

Après avoir installé K3s sur nos machines, l'objectif de ce deuxième Job est de découvrir le déploiement d'applications dans Kubernetes.

On doit mettre en place trois services différents : Nginx, Apache et MariaDB. Cela nous permet de manipuler les ressources Kubernetes et de vérifier que nos applications fonctionnent correctement.

## 2. Travail réalisé

On a préparé un fichier YAML pour chaque application :

- **Nginx** : serveur web utilisant l'image `nginx:1.27`.
- **Apache** : serveur web utilisant l'image `httpd:2.4`.
- **MariaDB** : serveur de base de données utilisant l'image `mariadb:11`.

Les fichiers YAML décrivent les déploiements à créer dans Kubernetes. On les utilise ensuite avec `kubectl apply` pour demander à Kubernetes de créer les ressources correspondantes.

Cette première étape est réalisée avant la mise en place du cluster commun. Elle permet de prendre en main les déploiements et les Pods.

## 3. Commandes utiles

Déployer les applications à partir de leurs fichiers YAML :

```bash
kubectl apply -f nginx.yaml
kubectl apply -f apache.yaml
kubectl apply -f mariadb.yaml
```

Afficher les déploiements :

```bash
kubectl get deployments
```

Afficher les Pods :

```bash
kubectl get pods
```

Vérifier les ressources plus en détail :

```bash
kubectl describe deployment nginx
kubectl describe deployment apache
kubectl describe deployment mariadb
```

## 4. Vérifications et résultats

On a vérifié la création des déploiements et le démarrage des Pods avec les commandes `kubectl get deployments` et `kubectl get pods`.

On a également effectué des tests HTTP pour vérifier l'accès aux serveurs web depuis le réseau :

Test de Nginx :

```bash
curl -I http://192.168.100.40:30121
```

Test d'Apache :

```bash
curl -I http://192.168.100.40:32108
```

Les deux tests ont retourné une réponse `HTTP/1.1 200 OK`, ce qui confirme que les serveurs web répondaient correctement.

Pour MariaDB, on a vérifié le déploiement et le fonctionnement du Pod. Contrairement aux deux serveurs web, ce service se vérifie au niveau de la base de données et non avec une requête HTTP.

## 5. Bilan

Ce Job nous a permis de découvrir comment déployer différentes applications avec Kubernetes à l'aide de fichiers YAML.

On a également appris à contrôler l'état des déploiements et des Pods, ainsi qu'à tester l'accessibilité de nos services web.

Ces premières manipulations nous donnent une base pour la suite : regrouper les machines dans un cluster K3s et gérer les applications depuis un environnement commun.
