# Creatie van CI/CD pipeline via VisualStudio Team Services

### Info

-   Auteur: [Pieter-Jan Philips](https://github.com/dhrpieterjan)
-   Publicatie datum: 06/07/2018

## Inleiding

Deze wiki pagina geeft een gedetailleerd stramien bij het opzetten van een **Continuous Integration / Continuous Deployment** workflow op de Lab9K Kubernetes cluster. De Kubernetes cluster wordt gehost op de [Azure Cloud Services](https://portal.azure.com/#@fraipontsgmail.onmicrosoft.com/dashboard/private/798b8c65-0d25-4594-87d5-db45247ae010) van Lab9K. Hoe deze Kubernetes cluster aangemakt is kan je bekijken in de wiki pagina \"[Creatie van een Kubernetes cluster en Docker images](https://github.com/lab9k/Orga/wiki/Creatie-van-een-Kubernetes-cluster-en-Docker-images)\" . De toegang tot dit portaal is noodzakelijk voor de succesvolle uitvoering van deze workflow. Zorg dus dat je de juiste credentials bezit alvorens aan de slag te gaan. Meer info kan je verkrijgen bij de Lab9K CEO [Hans Fraiponts](https://github.com/HansF) en bij Datacanter engineer [Pieter-Jan Philips](https://github.com/dhrpieterjan).

## prerequisites

-   Werkende applicatie met versie controle via GitHub
    -   Repo op Lab9K GitHub account.
    -   Repo met master en development branch.
-   Docker geinstallerd op uw pc
-   Toegang tot het Lab9K Azure portaal.
-   Toegang tot de Lab9K Visual Studio Team Services.

## Workflow index

- [Creatie van CI/CD pipeline via VisualStudio Team Services](#creatie-van-cicd-pipeline-via-visualstudio-team-services)
        - [Info](#info)
    - [Inleiding](#inleiding)
    - [prerequisites](#prerequisites)
    - [Workflow index](#workflow-index)
    - [Workflow](#workflow)
        - [Aanmaken van een docker image](#aanmaken-van-een-docker-image)
            - [Dockerfile template](#dockerfile-template)
            - [Dockerfile fields](#dockerfile-fields)

## Workflow

### Aanmaken van een docker image

> In deze stap gaan we de applicatie omvormen tot een docker image. Het volgende voorbeeld zal gegeven worden voor een node.js/Express applicatie.

Maak een nieuw bestand aan genaamd **Dockerfile** in de root folder van het project.
De in houd van dit bestand ziet er als volgt uit: (voorbeeld voor een NodeJs applicatie)

#### Dockerfile template

```yaml
FROM node:8.9-alpine
ENV NODE_ENV development
WORKDIR /usr/src/app
COPY ["package.json", "package-lock.json*", "npm-shrinkwrap.json*", "./"]
RUN npm install --development --silent
COPY . .
EXPOSE 3000
CMD npm start
```

#### Dockerfile fields

> Enkel de belangrijke fields worden overlopen. De andere mogen onaangetast blijven.

```
FROM node:8.9-alpine
```

toevoegen van dockerfile + uitleg
toevoegen van deployment en service file + uitleg

Lokaal connectie maken met de k8s kluster
hoe bekijken van de logs

Aanmaken CI + uitleg
Aanmaken CD + uitleg

runnen van de servicefile
