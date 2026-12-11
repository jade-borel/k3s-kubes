# Job 09 – Installation et utilisation de Helm

## 1. Objectif du Job

L'objectif de ce Job est de découvrir Helm et de l'utiliser pour gérer des applications dans notre cluster Kubernetes.

Helm est un gestionnaire de packages pour Kubernetes. Il permet d'installer des applications à partir de charts, de personnaliser leur configuration et de gérer leur cycle de vie.

On va utiliser le chart Podinfo pour tester les différentes fonctionnalités de Helm.

## 2. Installation de Helm

On commence par télécharger le script officiel d'installation de Helm :

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
```

On lui donne ensuite les droits d'exécution :

```bash
chmod 700 get_helm.sh
```

Puis on lance l'installation :

```bash
sudo ./get_helm.sh
```

On vérifie que Helm est bien installé :

```bash
helm version
```

La version installée dans notre environnement est `v4.3.3`.

## 3. Configuration de l'accès au cluster

Pour que Helm puisse communiquer avec notre cluster K3s, on indique le chemin du fichier de configuration Kubernetes :

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
```

On peut ensuite vérifier la communication avec le cluster :

```bash
helm list -A
```

Cette commande permet d'afficher les applications gérées par Helm dans les différents namespaces.

On retrouve notamment des composants installés par K3s dans le namespace `kube-system`, comme Traefik.

## 4. Ajout d'un dépôt Helm

Helm utilise des dépôts pour rechercher les charts disponibles.

On ajoute le dépôt officiel de Podinfo :

```bash
helm repo add podinfo https://stefanprodan.github.io/podinfo
```

On actualise ensuite les informations du dépôt :

```bash
helm repo update
```

Cette étape permet de récupérer la liste des charts et leurs dernières informations disponibles.

## 5. Recherche d'un chart

On recherche le chart Podinfo :

```bash
helm search repo podinfo
```

Le résultat nous permet d'identifier le chart :

| Élément | Valeur |
|---|---|
| Dépôt | `podinfo` |
| Chart | `podinfo/podinfo` |
| Version | `7.0.0` |
| Version de l'application | `7.0.0` |

Le chart contient les ressources Kubernetes nécessaires au déploiement de l'application.

## 6. Installation de Podinfo

On installe Podinfo dans un namespace dédié nommé `helm-test` :

```bash
helm install web podinfo/podinfo \
  --namespace helm-test \
  --create-namespace
```

Helm confirme alors l'installation avec les informations suivantes :

```text
STATUS: deployed
REVISION: 1
```

On vérifie que les Pods ont bien été créés :

```bash
kubectl get pods -n helm-test
```

### Test de l'application

Pour accéder à l'application, on utilise un port-forward :

```bash
kubectl -n helm-test port-forward deploy/web-podinfo 8080:9898
```

Dans un deuxième terminal, on lance :

```bash
curl http://127.0.0.1:8080
```

Ce test permet de vérifier que l'application Podinfo répond correctement.

## 7. Personnalisation avec values.yaml

Helm permet de personnaliser une application sans modifier directement les fichiers du chart.

Pour cela, on crée un fichier `values.yaml` contenant les paramètres souhaités :

```yaml
replicaCount: 2

logLevel: info

ui:
  color: "#17694f"
  message: "Bienvenue sur notre application Helm !"
```

Ce fichier permet notamment :
- De définir deux réplicas de l'application.
- De modifier le niveau de journalisation.
- De personnaliser la couleur de l'interface.
- De modifier le message affiché.

Pour consulter les paramètres disponibles dans le chart, on utilise :

```bash
helm show values podinfo/podinfo
```

## 8. Mise à jour avec helm upgrade

On applique notre configuration personnalisée avec la commande :

```bash
helm upgrade web podinfo/podinfo \
  -f values.yaml \
  -n helm-test
```

Helm confirme la mise à jour :

```text
STATUS: deployed
REVISION: 2
```

On vérifie ensuite les Pods :

```bash
kubectl get pods -n helm-test
```

On constate que deux réplicas sont désormais présents et opérationnels.

## 9. Gestion des versions et retour arrière

Helm conserve un historique des modifications apportées à une application.

On peut consulter cet historique avec :

```bash
helm history web -n helm-test
```

On retrouve notamment :
- Révision 1 : installation initiale.
- Révision 2 : mise à jour avec notre fichier `values.yaml`.

Pour revenir à la première configuration, on utilise :

```bash
helm rollback web 1 -n helm-test
```

Helm effectue alors un retour à la configuration de la première révision.

On vérifie de nouveau l'historique :

```bash
helm history web -n helm-test
```

Une troisième révision apparaît : elle correspond au retour arrière.

On vérifie également les Pods :

```bash
kubectl get pods -n helm-test
```

On retrouve alors la configuration initiale avec un seul réplica.

## 10. Désinstallation de l'application

Pour terminer, on désinstalle proprement l'application avec :

```bash
helm uninstall web -n helm-test
```

On vérifie que la release n'est plus présente :

```bash
helm list -n helm-test
```

L'application Podinfo a bien été retirée de Helm.

## 11. Bilan du Job

Ce Job nous a permis de découvrir Helm et de comprendre comment simplifier le déploiement et la gestion des applications Kubernetes.

On a réalisé toutes les étapes du cycle de vie d'une application :
- Installation de Helm et configuration de son accès au cluster.
- Ajout d'un dépôt et recherche d'un chart.
- Installation de Podinfo.
- Personnalisation avec un fichier `values.yaml`.
- Mise à jour avec `helm upgrade`.
- Retour à une version précédente avec `helm rollback`.
- Désinstallation avec `helm uninstall`.

On dispose maintenant d'un outil qui facilite la gestion des applications dans notre cluster K3s et permet de reproduire plus facilement des déploiements configurés.
