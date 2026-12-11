# Job 07 – Gestion des données sensibles avec les Secrets

## 1. Objectif du Job

L'objectif de ce Job est de protéger les informations sensibles utilisées par nos applications Kubernetes.

Dans notre cas, MariaDB a besoin d'un mot de passe pour son fonctionnement. Il ne faut pas écrire directement ce mot de passe dans le fichier YAML du Deployment, car ce fichier peut être consulté ou partagé.

Pour éviter cela, on utilise un objet Kubernetes appelé **Secret**.

## 2. Principe d'un Secret Kubernetes

Un Secret permet de stocker des informations sensibles séparément de la configuration de l'application.

Le Deployment ne contient alors plus directement le mot de passe. Il fait référence au Secret pour récupérer la valeur nécessaire au démarrage du conteneur.

Cette méthode permet notamment d'éviter d'exposer le mot de passe dans les fichiers de configuration du projet.

## 3. Création du Secret MariaDB

On crée un Secret nommé `mariadb-pass`, contenant une clé appelée `root-password`.

La commande utilisée est :

```bash
kubectl create secret generic mariadb-pass \
  --from-literal=root-password='VOTRE_MOT_DE_PASSE'
```

On remplace `VOTRE_MOT_DE_PASSE` par le mot de passe choisi, sans publier sa valeur dans le dépôt GitHub.

Le Secret est alors enregistré directement dans le cluster Kubernetes.

## 4. Utilisation du Secret dans MariaDB

Une fois le Secret créé, on modifie le manifeste de MariaDB pour récupérer le mot de passe depuis celui-ci.

Au lieu d'utiliser une valeur écrite directement dans le YAML, on utilise `valueFrom` et `secretKeyRef` :

```yaml
env:
  - name: MARIADB_ROOT_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mariadb-pass
        key: root-password
```

On indique ainsi à Kubernetes :
- Le nom de la variable d'environnement attendue par MariaDB : `MARIADB_ROOT_PASSWORD`.
- Le nom du Secret à utiliser : `mariadb-pass`.
- La clé contenant le mot de passe : `root-password`.

Le conteneur récupère automatiquement cette valeur au démarrage.

## 5. Vérification du Secret

On peut vérifier que le Secret existe avec :

```bash
kubectl get secrets
```

Pour afficher ses informations :

```bash
kubectl describe secret mariadb-pass
```

On peut également consulter sa représentation YAML :

```bash
kubectl get secret mariadb-pass -o yaml
```

Les valeurs apparaissent encodées en Base64. Il est important de comprendre que Base64 est un encodage et non un chiffrement : cela ne suffit donc pas à protéger réellement le mot de passe si quelqu'un peut accéder au Secret.

## 6. Comparaison avec une configuration en clair

On distingue deux méthodes :

**Mauvaise pratique :**
```yaml
env:
  - name: MARIADB_ROOT_PASSWORD
    value: "mot_de_passe"
```

Le mot de passe est directement visible dans le fichier YAML.

**Bonne pratique :**
```yaml
env:
  - name: MARIADB_ROOT_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mariadb-pass
        key: root-password
```

Le manifeste ne contient plus le mot de passe. Il contient uniquement une référence vers le Secret Kubernetes.

Il faut toutefois contrôler les droits d'accès aux Secrets et éviter de publier leurs valeurs dans Git.

## 7. Bilan du Job

Ce Job nous a permis de découvrir les Secrets Kubernetes et leur utilisation pour protéger les informations sensibles.

On a séparé le mot de passe MariaDB de son fichier de déploiement grâce à `secretKeyRef`.

On améliore ainsi la sécurité et la gestion de notre application, tout en gardant à l'esprit qu'un Secret Kubernetes est encodé en Base64 par défaut et qu'il faut donc également protéger son accès.
