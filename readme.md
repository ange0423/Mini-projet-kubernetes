# Mini-projet Kubernetes : déploiement WordPress avec manifests YAML

## Objectif du projet

Ce mini-projet consiste à déployer **WordPress avec MySQL sur Kubernetes**, en utilisant uniquement des **manifests YAML**, **sans Helm**.

Le sujet demande de :

- créer un **Deployment MySQL** avec **un seul replica**
- créer un **Service de type ClusterIP** pour exposer MySQL aux autres pods
- créer un **Deployment WordPress** avec les variables d’environnement nécessaires pour se connecter à MySQL
- stocker les données WordPress sur un volume monté depuis **`/data` du nœud**
- créer un **Service de type NodePort** pour exposer le frontend WordPress
- pousser les manifests sur GitHub à la fin du travail 
---

## Architecture du projet

L’architecture utilisée dans ce projet est la suivante :

```text
Navigateur
    ↓
Service NodePort WordPress
    ↓
Pod WordPress
    ↓
Service ClusterIP MySQL
    ↓
Pod MySQL
```

Le service MySQL est en **ClusterIP**, ce qui signifie qu’il est accessible uniquement à l’intérieur du cluster.  
Le service WordPress est en **NodePort**, ce qui permet d’accéder au site depuis l’extérieur via l’adresse IP du nœud et un port dédié. [Kubernetes](https://kubernetes.io/docs/concepts/services-networking/service/)

---

## Arborescence du projet

```text
wordpress-k8s/
├── mysql-deployment.yaml
├── mysql-service.yaml
├── wordpress-deployment.yaml
├── wordpress-service.yaml
└── README.md
```

---

## Description des fichiers

### `mysql-deployment.yaml`

Ce fichier crée le **Deployment MySQL** avec :

- **1 replica**
- l’image `mysql:5.7`
- les variables d’environnement nécessaires à l’initialisation de la base :
  - `MYSQL_ROOT_PASSWORD`
  - `MYSQL_DATABASE`
  - `MYSQL_USER`
  - `MYSQL_PASSWORD` [Docker Hub MySQL](https://hub.docker.com/_/mysql)

---

### `mysql-service.yaml`

Ce fichier crée un **Service Kubernetes de type ClusterIP** nommé `mysql`.

Il permet à WordPress de joindre MySQL via :

```text
mysql:3306
```

Un service `ClusterIP` est le type par défaut dans Kubernetes. Il expose l’application uniquement à l’intérieur du cluster, ce qui est adapté pour une base de données. [Kubernetes](https://kubernetes.io/docs/concepts/services-networking/service/)

---

### `wordpress-deployment.yaml`

Ce fichier crée le **Deployment WordPress** avec :

- l’image `wordpress:latest`
- les variables d’environnement de connexion à MySQL :
  - `WORDPRESS_DB_HOST`
  - `WORDPRESS_DB_NAME`
  - `WORDPRESS_DB_USER`
  - `WORDPRESS_DB_PASSWORD`
- un montage de volume sur **`/var/www/html`**
- un volume de type `hostPath` pointant vers **`/data`** sur le nœud

L’image officielle WordPress utilise bien les variables `WORDPRESS_DB_HOST`, `WORDPRESS_DB_USER`, `WORDPRESS_DB_PASSWORD` et `WORDPRESS_DB_NAME` pour la connexion à la base de données.  
Le chemin standard des fichiers WordPress dans le conteneur est **`/var/www/html`**. [Docker Hub WordPress](https://hub.docker.com/_/wordpress)

Le type de volume `hostPath` permet de monter un fichier ou un répertoire du système du nœud directement dans un Pod. C’est pratique pour un mini-projet ou un lab, même si ce n’est pas la solution recommandée pour de la production. [Kubernetes Documentation](https://kubernetes.io/docs/concepts/storage/volumes/)

---

### `wordpress-service.yaml`

Ce fichier crée un **Service NodePort** nommé `wordpress`.

Il expose WordPress sur le port :

```text
30080
```

Un `NodePort` permet d’accéder à l’application depuis l’extérieur du cluster en utilisant :

```text
http://IP_DU_NODE:30080
```

Kubernetes attribue les `NodePort` dans une plage par défaut située entre `30000` et `32767`. [Kubernetes](https://kubernetes.io/docs/concepts/services-networking/service/)

---

## Pré-requis

Avant d’exécuter ce projet, il faut disposer de :

- un cluster Kubernetes fonctionnel
- `kubectl` installé
- un accès à un environnement Kubernetes :
  - Minikube
  - Kind
  - kubeadm
  - ou autre cluster de test

Tu peux vérifier ton cluster avec :

```bash
kubectl get nodes
```

---

## Contenu des manifests

### 1. `mysql-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:5.7
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: rootpass
        - name: MYSQL_DATABASE
          value: wordpress
        - name: MYSQL_USER
          value: wpuser
        - name: MYSQL_PASSWORD
          value: wppass
        ports:
        - containerPort: 3306
```

---

### 2. `mysql-service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  type: ClusterIP
  selector:
    app: mysql
  ports:
  - port: 3306
    targetPort: 3306
```

---

### 3. `wordpress-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wordpress
spec:
  replicas: 1
  selector:
    matchLabels:
      app: wordpress
  template:
    metadata:
      labels:
        app: wordpress
    spec:
      containers:
      - name: wordpress
        image: wordpress:latest
        env:
        - name: WORDPRESS_DB_HOST
          value: mysql:3306
        - name: WORDPRESS_DB_NAME
          value: wordpress
        - name: WORDPRESS_DB_USER
          value: wpuser
        - name: WORDPRESS_DB_PASSWORD
          value: wppass
        ports:
        - containerPort: 80
        volumeMounts:
        - name: wordpress-storage
          mountPath: /var/www/html
      volumes:
      - name: wordpress-storage
        hostPath:
          path: /data
          type: DirectoryOrCreate
```

---

### 4. `wordpress-service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: wordpress
spec:
  type: NodePort
  selector:
    app: wordpress
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

---

## Étapes de déploiement

### Étape 1 — créer le dossier du projet

```bash
mkdir wordpress-k8s
cd wordpress-k8s
```

Créer ensuite les fichiers :

- `mysql-deployment.yaml`
- `mysql-service.yaml`
- `wordpress-deployment.yaml`
- `wordpress-service.yaml`

---

### Étape 2 — déployer MySQL

```bash
kubectl apply -f mysql-deployment.yaml
kubectl apply -f mysql-service.yaml
```

---

### Étape 3 — déployer WordPress

```bash
kubectl apply -f wordpress-deployment.yaml
kubectl apply -f wordpress-service.yaml
```

---

## Vérifications à faire

### Vérifier les pods

```bash
kubectl get pods
```

Tu dois voir :

- un pod MySQL en `Running`
- un pod WordPress en `Running`

---

### Vérifier les services

```bash
kubectl get svc
```

Tu dois voir :

- `mysql` en `ClusterIP`
- `wordpress` en `NodePort`

---

### Vérifier les deployments

```bash
kubectl get deployments
```

Tu dois voir :

- `mysql` avec `1/1`
- `wordpress` avec `1/1`

---

### Vérifier les détails d’un pod

```bash
kubectl describe pod <nom-du-pod>
```

Cette commande permet de vérifier :

- les variables d’environnement
- l’image utilisée
- les volumes montés
- les éventuelles erreurs de démarrage

---

### Vérifier les logs

#### Logs MySQL

```bash
kubectl logs deployment/mysql
```

#### Logs WordPress

```bash
kubectl logs deployment/wordpress
```

Les logs sont utiles si WordPress ne démarre pas ou si la connexion à MySQL échoue.

---

## Test d’accès à WordPress

### Avec Minikube

Si tu utilises Minikube, tu peux lancer :

```bash
minikube service wordpress
```

---

### Avec un autre cluster

Récupère l’adresse IP du nœud :

```bash
kubectl get nodes -o wide
```

Puis ouvre :

```text
http://NODE-IP:30080
```

Exemple :

```text
http://192.168.1.20:30080
```

---

## Explication des choix techniques

### Pourquoi `ClusterIP` pour MySQL ?

MySQL ne doit pas être accessible publiquement.  
Il doit seulement être accessible par WordPress à l’intérieur du cluster.  
C’est exactement le rôle d’un service `ClusterIP`. [Kubernetes](https://kubernetes.io/docs/concepts/services-networking/service/)

---

### Pourquoi `NodePort` pour WordPress ?

WordPress doit être accessible depuis un navigateur.  
Le type `NodePort` permet d’exposer l’application sur l’IP du nœud et sur un port externe fixe. [Kubernetes](https://kubernetes.io/docs/concepts/services-networking/service/)

---

### Pourquoi `hostPath` pour le stockage ?

Le sujet demande explicitement un volume monté dans **`/data` du nœud**.  
Dans ton cas, tu as donc utilisé un volume `hostPath` :

```yaml
hostPath:
  path: /data
  type: DirectoryOrCreate
```

Cela permet à Kubernetes de monter le dossier `/data` du nœud dans le conteneur WordPress via :

```yaml
mountPath: /var/www/html
```

Ainsi, les fichiers WordPress sont stockés sur le nœud, tout en restant accessibles depuis le conteneur. [Kubernetes Documentation](https://kubernetes.io/docs/concepts/storage/volumes/) [Docker Hub WordPress](https://hub.docker.com/_/wordpress)

---

## Commandes utiles de debug

### Voir tous les objets

```bash
kubectl get all
```

### Décrire un deployment

```bash
kubectl describe deployment mysql
kubectl describe deployment wordpress
```

### Entrer dans un pod

```bash
kubectl exec -it <nom-du-pod> -- bash
```

Si `bash` ne fonctionne pas, essayer :

```bash
kubectl exec -it <nom-du-pod> -- sh
```

---

## Mise en ligne sur GitHub

Une fois le projet terminé :

```bash
git init
git add .
git commit -m "Deploy wordpress with kubernetes manifests"
git branch -M main
git remote add origin TON_REPO
git push -u origin main
```

---

## Limites de cette version

Cette version fonctionne bien pour un **mini-projet pédagogique**, mais elle peut être améliorée.

Par exemple :

- les mots de passe sont écrits en clair dans les manifests
- il n’y a pas de `Secret`
- il n’y a pas de `Namespace`
- il n’y a pas de `PersistentVolume` / `PersistentVolumeClaim`
- il n’y a pas de `readinessProbe` ou `livenessProbe`

Pour un projet d’apprentissage, cette version reste totalement cohérente avec une approche simple et compréhensible.

---

## Améliorations possibles

Si tu veux aller plus loin, tu peux ajouter :

- un `Namespace`
- des `Secrets` pour les mots de passe
- un `PersistentVolume` et un `PersistentVolumeClaim`
- des probes de santé
- des `resources requests/limits`

---

## Résultat attendu

À la fin, tu dois avoir :

- un pod MySQL
- un service MySQL `ClusterIP`
- un pod WordPress
- un service WordPress `NodePort`
- un accès à WordPress depuis le navigateur
- les manifests versionnés sur GitHub 

---

## Conclusion

Ce mini-projet permet de comprendre les bases de Kubernetes en manipulant directement les manifests YAML :

- `Deployment`
- `Service`
- `ClusterIP`
- `NodePort`
- `hostPath`

