# Déploiement d'un cluster Kubernetes K3s

## Présentation du projet

Dans le cadre de notre formation, nous avons réalisé un projet autour de Kubernetes avec K3s, une distribution légère de Kubernetes.

L'objectif était de mettre en place un cluster composé de plusieurs machines virtuelles Debian, puis d'y déployer et d'administrer différentes applications.

Tout au long du projet, on a découvert les principales fonctionnalités de Kubernetes : déploiement d'applications, gestion des ressources, stockage persistant, configuration, sécurité et haute disponibilité.

## Environnement technique

- **Hyperviseur :** VMware Workstation
- **Système d'exploitation :** Debian GNU/Linux 13
- **Orchestrateur :** Kubernetes avec K3s
- **Runtime des conteneurs :** containerd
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
├── Job01.md
├── Job02.md
├── Job03.md
├── Job04.md
├── Job05.md
├── Job06.md
├── Job07.md
├── Job08.md
├── Job09.md
├── manifests/
└── bonus/
    ├── README.md
    └── Comparatif_Docker_Swarm_K3s.pdf
```

## Documentation des Jobs

La réalisation du projet est présentée étape par étape :

1. [Job 01 – Préparation des machines virtuelles et installation de K3s](Job01.md)
2. [Job 02 – Déploiement des premières applications](Job02.md)
3. [Job 03 – Mise en place du cluster K3s](Job03.md)
4. [Job 04 – Mise en place de la haute disponibilité](Job04.md)
5. [Job 05 – Mise en place du stockage persistant](Job05.md)
6. [Job 06 – Mise en place d'une ConfigMap](Job06.md)
7. [Job 07 – Gestion des données sensibles avec les Secrets](Job07.md)
8. [Job 08 – Gestion des accès avec RBAC](Job08.md)
9. [Job 09 – Installation et utilisation de Helm](Job09.md)

## Pour aller plus loin

En complément des Jobs, nous avons réalisé un document comparatif pour mieux comprendre les différences entre Docker, Docker Swarm et Kubernetes avec K3s.

Le document est disponible dans le dossier [`bonus/`](bonus/README.md).

## Objectifs du projet

- Installer et configurer un cluster K3s.
- Déployer plusieurs applications conteneurisées.
- Comprendre le fonctionnement des Pods, Deployments et Services.
- Mettre en place la haute disponibilité des applications.
- Gérer le stockage persistant.
- Externaliser la configuration avec les ConfigMaps.
- Protéger les données sensibles avec les Secrets.
- Gérer les autorisations avec RBAC.
- Utiliser Helm pour déployer et gérer des applications.

## Auteurs

Projet réalisé en équipe dans le cadre de notre formation à La Plateforme.
