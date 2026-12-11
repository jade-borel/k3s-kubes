# Job 06 – Mise en place d'une ConfigMap

## 1. Objectif du Job

L'objectif de ce Job est d'utiliser une ConfigMap Kubernetes pour gérer la configuration d'une application.

Une ConfigMap permet de stocker des paramètres ou des fichiers de configuration séparément de l'image du conteneur. Cela permet de modifier certains éléments de l'application sans avoir à reconstruire son image.

Dans notre cas, on l'utilise pour personnaliser la page d'accueil du serveur web Nginx.

## 2. Création de la ConfigMap

On a créé une ConfigMap nommée `nginx-index`, dans le namespace `web`.

Elle contient le fichier HTML qui sera affiché par Nginx :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-index
  namespace: web
data:
  index.html: "<h1>Bonjour K3s</h1>"
```

On enregistre cette configuration dans un fichier `configmap.yaml`.

On applique ensuite le fichier au cluster :

```bash
kubectl apply -f configmap.yaml
```

La ConfigMap est alors créée dans le namespace `web`.

## 3. Montage de la ConfigMap dans Nginx

Une fois la ConfigMap créée, on doit la rendre accessible au conteneur Nginx.

Pour cela, on modifie le Deployment Nginx afin de monter la ConfigMap dans le répertoire utilisé par le serveur web pour publier ses pages :

```text
/usr/share/nginx/html
```

Le fichier `index.html` contenu dans la ConfigMap devient ainsi la page d'accueil servie par Nginx.

Cette méthode permet de séparer le contenu de la page web de l'image du serveur.

## 4. Vérification dans le conteneur

On vérifie que le fichier est bien présent dans le conteneur Nginx avec la commande :

```bash
kubectl exec -n web deployment/nginx -- cat /usr/share/nginx/html/index.html
```

Le résultat obtenu est :

```html
<h1>Bonjour K3s</h1>
```

Cela confirme que le fichier provenant de la ConfigMap est bien accessible depuis le conteneur.

## 5. Test depuis le réseau

On réalise ensuite un test HTTP pour vérifier que Nginx affiche bien notre page personnalisée.

Depuis une machine du réseau, on exécute :

```bash
curl http://192.168.100.10:30080
```

Le résultat obtenu est :

```html
<h1>Bonjour K3s</h1>
```

Le test est concluant : Nginx sert bien le contenu défini dans notre ConfigMap.

## 6. Bilan du Job

Ce Job nous a permis de découvrir l'utilisation des ConfigMaps dans Kubernetes.

On a pu externaliser le contenu de la page d'accueil de Nginx et le rendre accessible au conteneur grâce à un montage de volume.

On dispose ainsi d'une configuration plus souple : le contenu de la page peut être modifié indépendamment de l'image Docker utilisée par Nginx.
