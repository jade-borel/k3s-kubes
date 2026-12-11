# Job 03 – Mise en place du cluster K3s

## 1. Objectif

Après avoir installé K3s individuellement sur nos machines et déployé les premières applications, l'objectif est maintenant de regrouper les machines dans un cluster Kubernetes commun.

On va mettre en place une architecture composée d'un nœud maître (Master) et de trois nœuds agents (Workers). Le but est de pouvoir administrer l'ensemble du cluster depuis une seule machine.

## 2. Travail réalisé

On a organisé notre environnement autour de quatre machines virtuelles Debian :

| Machine | Rôle | Adresse IP |
|---|---|---|
| kubes-01 | Master | 192.168.100.10 |
| kubes-02 | Worker | 192.168.100.20 |
| kubes-03 | Worker | 192.168.100.30 |
| kubes-04 | Worker | 192.168.100.40 |

On a conservé `kubes-01` comme nœud maître du cluster.

Sur les trois autres machines, on a supprimé les installations K3s indépendantes lorsqu'elles étaient présentes, puis on les a rejointes au cluster en tant qu'agents.

Pour cela, on a utilisé l'adresse IP du serveur maître et le token d'authentification du cluster. Le token permet aux machines autorisées de rejoindre le cluster.

On a également rencontré un problème de configuration réseau sur `kubes-04` : K3s utilisait initialement la mauvaise interface réseau. On a corrigé ce problème en indiquant explicitement l'adresse IP du réseau du cluster et l'interface à utiliser pour Flannel.

## 3. Commandes utiles

Sur le Master, récupération du token du cluster :

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

Sur chaque Worker, installation de K3s en mode agent :

```bash
curl -sfL https://get.k3s.io | \
K3S_URL="https://192.168.100.10:6443" \
K3S_TOKEN="TOKEN_DU_CLUSTER" \
sh -
```

Le token réel doit être récupéré directement sur le Master et ne doit pas être publié dans le dépôt GitHub.

Sur `kubes-04`, configuration réseau utilisée :

```yaml
node-ip: 192.168.100.40
flannel-iface: ens36
```

Vérification des nœuds depuis le Master :

```bash
kubectl get nodes -o wide
```

Vérification des Pods :

```bash
kubectl get pods -A
```

## 4. Vérifications et résultats

Une fois les trois agents intégrés, on a vérifié l'état du cluster depuis `kubes-01`.

La commande `kubectl get nodes -o wide` permet de contrôler que les quatre machines sont bien présentes dans le cluster, avec leurs rôles et leurs adresses IP.

On a également utilisé `kubectl get pods -A` pour contrôler les composants Kubernetes présents dans les différents espaces de noms.

Après la correction réseau sur `kubes-04`, cette machine a pu rejoindre le cluster correctement en tant que Worker.

## 5. Bilan

Ce Job nous a permis de passer de plusieurs installations K3s indépendantes à un véritable cluster Kubernetes.

On dispose maintenant d'un Master et de trois Workers administrés depuis le même point de contrôle. Cette architecture constitue la base pour la suite du projet, notamment la gestion centralisée des applications et la mise en place de la haute disponibilité.
