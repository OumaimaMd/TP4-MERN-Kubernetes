# TP4 – Déploiement d'une application MERN avec Kubernetes

## 1. Présentation du projet

Ce projet consiste à déployer une application **MERN (MongoDB, Express.js, React.js, Node.js)** à l'aide de Docker et Kubernetes.

L'application est composée de trois services :
- **Frontend :** React.js
- **Backend :** Node.js et Express.js
- **Base de données :** MongoDB

Les composants sont conteneurisés avec Docker, puis déployés et orchestrés avec Kubernetes afin d'assurer leur communication et leur disponibilité.

## 2. Technologies utilisées

| Technologie | Utilisation |
|---|---|
| React.js | Développement du frontend |
| Node.js | Environnement backend |
| Express.js | Création de l'API REST |
| MongoDB | Base de données NoSQL |
| Docker | Conteneurisation |
| Docker Hub | Hébergement des images Docker |
| Kubernetes | Orchestration des conteneurs |
| YAML | Configuration des ressources Kubernetes |

## 3. Architecture du projet

L'application repose sur trois composants principaux :

- **Client :** interface utilisateur React.
- **Server :** API REST développée avec Node.js et Express.
- **MongoDB :** stockage des données de l'application.

Kubernetes gère ces composants à travers des Deployments et des Services.

### Communication entre les composants

1. L'utilisateur accède à l'application React.
2. Le client envoie des requêtes HTTP au serveur Express.
3. Le serveur communique avec MongoDB.
4. MongoDB retourne les données au serveur.
5. Le serveur transmet les résultats au client.

## 4. Structure du projet

```text
mern-app/
│
├── client/
│   ├── Dockerfile
│   └── ...
│
├── server/
│   ├── Dockerfile
│   └── ...
│
├── configmap.yaml
├── mongodb.yaml
├── server-deployment.yaml
├── server-service.yaml
├── client-deployment.yaml
├── client-service.yaml
│
├── docker-compose.yml
├── README.md
└── .gitignore
```

## 5. Images Docker

Les images Docker utilisées pour le déploiement sont hébergées sur Docker Hub.

| Composant | Image |
|---|---|
| Client | `oumaimamdaini/mern-app-client:v2` |
| Server | `oumaimamdaini/mern-app-server:v1` |
| MongoDB | `mongo:latest` |

Les images du frontend et du backend sont construites à partir de leurs Dockerfiles respectifs.

## 6. Configuration Kubernetes

Le déploiement utilise les fichiers YAML suivants :

| Fichier | Description |
|---|---|
| `configmap.yaml` | Centralisation de la configuration de l'application |
| `mongodb.yaml` | Déploiement de MongoDB et création de son Service |
| `server-deployment.yaml` | Déploiement du backend |
| `server-service.yaml` | Exposition du backend |
| `client-deployment.yaml` | Déploiement du frontend |
| `client-service.yaml` | Exposition du frontend |

### Deployments

Les Deployments permettent de gérer les Pods et de définir le nombre de réplicas souhaité.

- MongoDB : 1 réplica
- Backend : 5 réplicas
- Frontend : 3 réplicas

### Services

Les Services permettent la communication entre les composants et l'accès à l'application.

| Service | Type | Port |
|---|---|---|
| MongoDB | ClusterIP | 27017 |
| Backend | NodePort | 30001 |
| Frontend | NodePort | 30002 |

## 7. Déploiement de l'application

### Prérequis

Avant de commencer, installer et configurer :

- Docker Desktop
- Kubernetes activé dans Docker Desktop
- kubectl
- Git

Vérifier que Kubernetes fonctionne :

```bash
kubectl get nodes
```

### Étape 1 : Déployer ConfigMap

```bash
kubectl apply -f configmap.yaml
```

### Étape 2 : Déployer MongoDB

```bash
kubectl apply -f mongodb.yaml
```

### Étape 3 : Déployer le backend

```bash
kubectl apply -f server-deployment.yaml
kubectl apply -f server-service.yaml
```

### Étape 4 : Déployer le frontend

```bash
kubectl apply -f client-deployment.yaml
kubectl apply -f client-service.yaml
```

## 8. Vérification du déploiement

Vérifier les Pods :

```bash
kubectl get pods
```

Vérifier les Deployments :

```bash
kubectl get deployments
```

Vérifier les Services :

```bash
kubectl get services
```

Consulter les logs du backend :

```bash
kubectl logs deployment/server
```

## 9. Accès à l'application

Sur Docker Desktop, le port-forwarding permet d'accéder aux Services depuis la machine locale.

### Accéder au backend

```bash
kubectl port-forward service/server-service 30001:5000
```

URL :

http://localhost:30001

### Accéder au frontend

Dans un autre terminal :

```bash
kubectl port-forward service/client-service 30002:3000
```

URL :

http://localhost:30002

## 10. Mise à l'échelle des réplicas

Kubernetes permet d'augmenter ou de diminuer le nombre de réplicas d'un Deployment.

Exemple : augmenter le nombre de réplicas du backend à 5.

```bash
kubectl scale deployment/server --replicas=5
```

Vérifier le résultat :

```bash
kubectl get deployments
```

## 11. Mise à jour de l'image Docker

Une nouvelle version du frontend peut être déployée avec :

```bash
kubectl set image deployment/client client=oumaimamdaini/mern-app-client:v2
```

Suivre le déploiement :

```bash
kubectl rollout status deployment/client
```

Cette opération permet de mettre à jour l'application sans recréer manuellement toutes les ressources Kubernetes.

## 12. Nettoyage des ressources

Pour supprimer les ressources créées :

```bash
kubectl delete -f client-service.yaml
kubectl delete -f client-deployment.yaml
kubectl delete -f server-service.yaml
kubectl delete -f server-deployment.yaml
kubectl delete -f mongodb.yaml
kubectl delete -f configmap.yaml
```

## 13. Conclusion

Ce projet a permis de mettre en pratique la conteneurisation d'une application MERN avec Docker et son déploiement avec Kubernetes.

Les principales fonctionnalités expérimentées sont :

- La création et l'utilisation d'images Docker.
- Le déploiement des composants avec Kubernetes.
- La gestion des Pods et des Deployments.
- L'exposition des services avec NodePort.
- La communication entre React, Express et MongoDB.
- La mise à l'échelle des réplicas.
- La mise à jour d'une application avec une nouvelle image Docker.

**Repository GitHub :** https://github.com/OumaimaMd/TP4-MERN-Kubernetes