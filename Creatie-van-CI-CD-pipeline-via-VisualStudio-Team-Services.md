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
-   Toegang tot het Lab9K Azure portaal.
-   Toegang tot de Lab9K Visual Studio Team Services.

## Workflow index

- [Creatie van CI/CD pipeline via VisualStudio Team Services](#creatie-van-cicd-pipeline-via-visualstudio-team-services)
        - [Info](#info)
    - [Inleiding](#inleiding)
    - [prerequisites](#prerequisites)
    - [Workflow index](#workflow-index)
    - [Workflow](#workflow)
        - [Maken van een docker image](#maken-van-een-docker-image)

## Workflow

### Maken van een docker image

> In deze stap gaan we de applicatie omvormen tot een docker image.

toevoegen van dockerfile + uitleg
toevoegen van deployment en service file + uitleg

Lokaal connectie maken met de k8s kluster
hoe bekijken van de logs

Aanmaken CI + uitleg
Aanmaken CD + uitleg

runnen van de servicefile
