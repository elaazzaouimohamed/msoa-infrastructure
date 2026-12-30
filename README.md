# Infrastructure MSOA

Ce dépôt contient le Docker Compose, ses fichiers de démarrage et les manifestes Kubernetes du projet d'origine.

    docker compose -f infra/compose.yaml up -d
    docker compose -f infra/compose.yaml ps

Le frontend répond sur http://localhost:15173. Le fichier integration/realm.json est utilisé au démarrage de Keycloak. Pour le profil de test facultatif, utiliser les scripts du [projet d'origine](https://github.com/elaazzaouimohamed/Project-of-microservice/tree/main/msoa-spring-mvc).

Les bases et manifests Kubernetes sont dans infra/k8s. L'overlay mTLS est dans infra/k8s-mtls. Suivre les prérequis Kubernetes décrits dans le projet d'origine.
