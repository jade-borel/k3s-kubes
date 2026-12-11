# Job 01 – Préparation des machines virtuelles et installation de K3s

## 1. Objectif

Pour commencer le projet, on doit préparer notre environnement de travail. L'objectif de ce premier Job est de créer les machines virtuelles Debian et d'installer K3s sur chacune d'elles.

On travaille avec VMware Workstation et des machines Debian sans interface graphique afin de disposer d'un environnement léger.

## 2. Travail réalisé

On a commencé par créer trois machines virtuelles Debian :

- `kubes-01`
- `kubes-02`
- `kubes-03`

Sur chaque machine, on a effectué les premières opérations de préparation : mise à jour des paquets, vérification du nom de la machine et installation de quelques outils utiles.

On a ensuite installé K3s individuellement sur les trois machines. À cette étape, chaque machine possède sa propre installation K3s : elles ne forment pas encore un cluster commun.

## 3. Commandes utiles

Mise à jour du système :

```bash
apt update && apt upgrade -y
```

Vérification du nom de la machine :

```bash
hostnamectl
```

Installation des outils nécessaires :

```bash
apt install -y curl avahi-daemon
```

Installation de K3s :

```bash
curl -sfL https://get.k3s.io | sh -
```

Vérification du service K3s :

```bash
systemctl status k3s
```

Vérification de la version :

```bash
k3s --version
```

Vérification des nœuds :

```bash
kubectl get nodes
```

## 4. Vérifications et résultats

Après l'installation, on a vérifié que le service K3s était bien démarré sur chaque machine.

La commande `k3s --version` permet également de confirmer que K3s est installé.

Enfin, on a utilisé `kubectl get nodes` pour vérifier que chaque installation fonctionnait indépendamment.

À ce stade, les machines sont prêtes pour la suite du projet, mais elles ne sont pas encore regroupées dans un même cluster.

## 5. Bilan

Ce premier Job nous a permis de préparer notre environnement et de découvrir les premières étapes de l'installation de K3s.

Les machines virtuelles sont opérationnelles et disposent chacune de leur installation K3s. On peut maintenant passer au déploiement des premières applications avant de mettre en place le cluster.
