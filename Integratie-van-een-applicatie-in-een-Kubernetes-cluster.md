# Integratie van een applicatie in een Kubernetes cluster

Deze pagina beschrijft de workflow van de integratie van een software applicatie in een Kubernetes cluster op het Azure Cloud platform. In de laatste rubriek kan men eveneens vinden hoe een applicatie online gepubliceerd kan worden.

### Prerequisites

* Een Docker image van een bepaalde applicatie is reeds beschikbaar (zie [stap 1 : creatie Kubernetes cluster en Docker image](https://github.com/lab9k/Orga/wiki/Creatie-van-een-Kubernetes-cluster-en-Docker-images)).
* Docker container kan reeds lokaal uitgerold en gedraaid worden.
* Toegang tot de Lab9K DockerHub account.

## Workflow

![cloudinfrastructure](https://user-images.githubusercontent.com/36444318/41771581-e5eb96ea-7615-11e8-8031-5f4eb83a8b92.png)

### Stap 1: Image migreren naar DockerHub

* Log in op [DockerHub](https://hub.docker.com/) met de Lab9K credentials.
* Creëer een repository op Docker Hub. De setup spreekt voor zichzelf.
* Push de image naar de repository:
```yaml
docker push <hub-user>/<repo-name>:<tag>
```

(`<tag>` is optioneel)

Bijvoorbeeld: 
```
docker push lab9k/hello-world
```

* De image is nu geüpload naar de betreffende repository 'hello world'.

Klik [hier](https://docs.docker.com/docker-hub/repos/#pushing-a-repository-image-to-docker-hub) voor meer informatie.

### Stap 2: Connectie maken met de Kubernetes cluster

### Stap 3: Kubernetes deployment file genereren

### Stap 4: Uitvoeren van deployment file

### Stap 5: Aanmaken van een service file 

## Publiceren van een applicatie



