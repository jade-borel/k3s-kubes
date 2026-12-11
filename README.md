# Déploiement d'un cluster Kubernetes K3s

## Présentation du projet

Dans le cadre de notre formation, nous avons réalisé un projet autour de Kubernetes avec **K3s**, une distribution légère de Kubernetes.

L'objectif était de mettre en place un cluster composé de plusieurs machines virtuelles Debian, puis d'y déployer et d'administrer différentes applications.

Tout au long du projet, on a découvert les principales fonctionnalités de Kubernetes : déploiement d'applications, gestion des ressources, stockage persistant, configuration, sécurité et haute disponibilité.

## Environnement technique

- **Hyperviseur :** VMware Workstation
- **Système d'exploitation :** Debian GNU/Linux 13
- **Orchestrateur :** Kubernetes avec K3s
- **Conteneurs :** Docker / containerd
- **Gestionnaire de paquets :** Helm
- **Langage de configuration :** YAML

## Architecture du cluster

Le cluster est composé de quatre machines virtuelles :

| Machine | Rôle | Adresse IP |
|---|---|---|
| kubes-01 | Master / Control Plane | 192.168.100.10 |
| kubes-02 | Worker | 192.168.100.20 |
| kubes-03 | Worker | 192.168.100.30 |
| kubes-04 | Worker | 192.168.100.40 |

## Organisation du dépôt

```text
k3s-kubes/
├── README.md
├── documentation/   # Documentation des différents jobs
├── manifests/       # Fichiers YAML Kubernetes
├── helm/            # Configuration des déploiements Helm
├── scripts/         # Scripts utilisés pendant le projet
└── bonus/           # Travaux complémentaires
```

## Contenu du projet

La documentation est organisée par étapes, en suivant les différents jobs du projet :

- Job 01 à Job 09 : installation, configuration, déploiement et administration du cluster.
- Comparatif : différences entre Kubernetes, Docker et Docker Swarm.
- Bonus : approfondissements réalisés en complément des travaux demandés.

## Objectifs

- Installer et configurer un cluster K3s.
- Déployer plusieurs applications conteneurisées.
- Comprendre le fonctionnement des Deployments, Services et Pods.
- Mettre en place la haute disponibilité lorsque cela est possible.
- Gérer la configuration et le stockage des applications.
- Découvrir les mécanismes de sécurité de Kubernetes.
- Utiliser Helm pour déployer et gérer des applications.

## Auteurs

Projet réalisé en équipe dans le cadre de notre formation à La Plateforme.

