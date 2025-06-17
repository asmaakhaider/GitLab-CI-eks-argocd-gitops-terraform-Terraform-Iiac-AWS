## Introduction
Dans ce projet, nous avons déployé plusieurs microservices de eShopOnContainers en utilisant GitLab CI/CD sur un cluster EKS. Les images Docker des microservices sont buildées et poussées automatiquement dans le GitLab Container Registry .
Ensuite, des manifestes Kubernetes (deployment.yaml, service.yaml, ingress.yaml) ont été utilisés pour déployer les microservices sur le cluster. L’accès aux microservices Frontend est géré via un Ingress 

![alt text](gitlab.png)


 ## Création d'un .gitlab-ci.yml à la racine du projet
les trois composants sont considérés comme quatre pipelines distincts. Les points principaux (login, build-push, trivy, update-deployment) sont des étapes , et chaque point sous ces stages correspond à des tâches.
```bash
stages:
  - login
  - build-push
  - Trivy
  - Update-deployment 
  ```
  ### login
  Authentification au GitLab Container Registry pour permettre le push des images Docker.
  ### build-push
  Construction des images Docker à partir de chaque Dockerfile de microservice, puis push vers le registre GitLab.
  ### update-deployment
  Mise à jour automatique des manifests (YAML) sur le dépôt GitOps. Cela permet à ArgoCD de synchroniser automatiquement le déploiement sur le cluster EKS.

## Variables GitLab CI/CD
Pour connecter GitLab CI/CD aux différents services nécessaires pour déployer notre application sur AWS EKS et interagir avec GitLab Registry, nous devons définir plusieurs variables d'environnement. Ces variables sont essentielles pour garantir que les pipelines CI/CD disposent des informations nécessaires pour authentifier et interagir avec AWS, Kubernetes, et GitLab Container Registry.
### Variables GitLab Container Registry
```bash
CI_REGISTRY_PASSWORD : Mot de passe pour se connecter au GitLab Container Registry.

CI_REGISTRY_USER :  Nom d'utilisateur pour se connecter au GitLab Container Registry.

REGISTRY_USER_NAME : Nom d'utilisateur supplémentaire, selon la configuration spécifique du registre.

```
## Accès via GitLab Personal Access Tokens

## Token docker-k8s
Authentifier les jobs GitLab CI/CD pour le push des images Docker dans le GitLab Container Registry.
### scopes activés :
- read_api 
- read_repository 
- write_repository 
- read_registry 

## Token argocd_token
Permettre à GitLab CI/CD de pousser les fichiers manifests YAML vers le dépôt GitOps suivi par ArgoCD.
### Scopes activés :

- read_repository

- write_repository