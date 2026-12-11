# Job 08 – Mise en place des règles RBAC

## 1. Objectif du Job

L'objectif de ce Job est de mettre en place un contrôle des accès au cluster Kubernetes.

RBAC signifie *Role-Based Access Control*. Ce mécanisme permet de définir précisément les actions qu'un utilisateur ou un compte peut effectuer sur les ressources du cluster.

On applique ici le principe du moindre privilège : chaque compte doit disposer uniquement des autorisations nécessaires à son utilisation.

## 2. Principe de fonctionnement de RBAC

RBAC repose principalement sur trois ressources :

- **ServiceAccount** : représente une identité utilisée par une application ou un compte technique.
- **Role** : définit les permissions autorisées dans un namespace.
- **RoleBinding** : associe un Role à un ServiceAccount pour lui attribuer les permissions correspondantes.

Dans notre cas, on souhaite créer un compte qui peut uniquement consulter les Pods du namespace `web`.

## 3. Création du ServiceAccount

On commence par créer un compte de service nommé `app-sa` dans le namespace `web` :

```bash
kubectl create serviceaccount app-sa -n web
```

Ce compte représente l'identité à laquelle on va attribuer des droits.

## 4. Création du Role

On crée ensuite un Role nommé `pod-reader`.

Ce rôle autorise trois actions sur les Pods :

- `get` : consulter un Pod.
- `list` : afficher la liste des Pods.
- `watch` : suivre les changements d'état des Pods.

La commande utilisée est :

```bash
kubectl create role pod-reader \
  --verb=get,list,watch \
  --resource=pods \
  -n web
```

Le rôle est limité au namespace `web`. Il ne donne donc pas automatiquement accès aux ressources des autres namespaces.

## 5. Association avec RoleBinding

Pour attribuer les permissions du Role au compte `app-sa`, on crée un RoleBinding nommé `read-pods` :

```bash
kubectl create rolebinding read-pods \
  --role=pod-reader \
  --serviceaccount=web:app-sa \
  -n web
```

Le compte dispose maintenant des autorisations définies dans le Role `pod-reader`.

## 6. Vérification des permissions

Pour vérifier les droits du compte, on utilise la commande `kubectl auth can-i`.

On teste d'abord s'il peut lister les Pods dans le namespace `web` :

```bash
kubectl auth can-i list pods \
  -n web \
  --as=system:serviceaccount:web:app-sa
```

Résultat attendu :

```text
yes
```

On vérifie ensuite qu'il ne peut pas supprimer les Pods :

```bash
kubectl auth can-i delete pods \
  -n web \
  --as=system:serviceaccount:web:app-sa
```

Résultat attendu :

```text
no
```

Enfin, on vérifie qu'il ne peut pas consulter les Pods d'un autre namespace :

```bash
kubectl auth can-i list pods \
  -n default \
  --as=system:serviceaccount:web:app-sa
```

Résultat attendu :

```text
no
```

Ces vérifications montrent que les permissions sont bien limitées aux actions et au namespace prévus.

## 7. Bilan du Job

Ce Job nous a permis de mettre en place un contrôle d'accès avec RBAC.

On a créé un ServiceAccount, défini ses permissions avec un Role, puis associé les deux grâce à un RoleBinding.

Les tests réalisés avec `kubectl auth can-i` confirment que le compte peut consulter les Pods du namespace `web`, mais qu'il ne peut ni les supprimer ni accéder aux Pods d'un autre namespace.

On applique ainsi le principe du moindre privilège, ce qui permet de renforcer la sécurité de notre cluster K3s.
