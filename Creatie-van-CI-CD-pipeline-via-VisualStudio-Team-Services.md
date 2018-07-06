# Creatie van CI/CD pipeline via VisualStudio Team Services

### Info

-   Auteur: [Pieter-Jan Philips](https://github.com/dhrpieterjan)
-   Publicatie datum: 06/07/2018

## Inleiding

Deze wiki pagina geeft een gedetailleerd stramien bij het opzetten van een **Continuous Integration / Continuous Deployment** workflow op de Lab9K Kubernetes cluster. De Kubernetes cluster wordt gehost op de [Azure Cloud Services](https://portal.azure.com/#@fraipontsgmail.onmicrosoft.com/dashboard/private/798b8c65-0d25-4594-87d5-db45247ae010) van Lab9K. Hoe deze Kubernetes cluster aangemakt is kan je bekijken in de wiki pagina \"[Creatie van een Kubernetes cluster en Docker images](https://github.com/lab9k/Orga/wiki/Creatie-van-een-Kubernetes-cluster-en-Docker-images)\" . De toegang tot dit portaal is noodzakelijk voor de succesvolle uitvoering van deze workflow. Zorg dus dat je de juiste credentials bezit alvorens aan de slag te gaan. Meer info kan je verkrijgen bij de Lab9K CEO [Hans Fraiponts](https://github.com/HansF) en bij Datacenter engineer [Pieter-Jan Philips](https://github.com/dhrpieterjan).

## prerequisites

-   Werkende applicatie met versie controle via GitHub
    -   Repo op Lab9K GitHub account.
    -   Repo met master, development en release branch.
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
            - [Bouwen van de Docker image en Container](#bouwen-van-de-docker-image-en-container)
        - [Connectie maken met de Lab9K Azure Kubernetes Server](#connectie-maken-met-de-lab9k-azure-kubernetes-server)
            - [Verkrijgen van de credentials](#verkrijgen-van-de-credentials)
            - [Installatie van AZCLI en Kubectl](#installatie-van-azcli-en-kubectl)
        - [De Continuous Integration pipeline.](#de-continuous-integration-pipeline)
            - [Verkrijgen van de credentials](#verkrijgen-van-de-credentials-1)
            - [Aanmaken van de Continuous Integration pipeline](#aanmaken-van-de-continuous-integration-pipeline)
                - [Build fase](#build-fase)
                - [Push fase](#push-fase)
                - [Build variabelen](#build-variabelen)
                - [Triggers](#triggers)
                - [Finaliseren](#finaliseren)
        - [De Continuous Deployment pipeline.](#de-continuous-deployment-pipeline)

## Workflow

### Aanmaken van een docker image

> In deze stap gaan we de applicatie omvormen tot een docker image. Het volgende voorbeeld zal gegeven worden voor een node.js/Express applicatie.

Maak een nieuw bestand aan genaamd **Dockerfile** aan in de root folder van het project.
De inhoud van dit bestand ziet er als volgt uit: (voorbeeld voor een NodeJs applicatie)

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

> Enkel de fields die mogen worden aangepast worden bekeken. De andere moeten onaangetast blijven.

-   Nodejs versie: bekijk [NodeJS versies](https://hub.docker.com/_/node/) op Dockerhub en neem de versie die je terugvind op uw locaal systeem via het commando `node --version`.

```yaml
FROM node:8.9-alpine
```

-   Nodejs environment variabele: indien de applicatie in testfase zit mag je hier development laten staan. Indien men wenst over te gaan naar production maakt men hier **_production_** van.

```yaml
ENV NODE_ENV development
```

-   Nodejs poort: deze poort is gespecifierd in de `bin/www` file. Indien het project opstart op een andere poort moet je deze variabele aanpassen.

```yaml
EXPOSE 3000
```

#### Bouwen van de Docker image en Container

Nu men de Dockerfile heeft toegevoegd aan het project kan men de dockerimage opbouwen. Zorg ervoor dat docker is geinstalleerd op het systeem en dat de docker deamon opgestart is.

Om de Dockerimage te bouwen opent men de terminal en voert men volgend commando uit:
Vervang hier de projectnaam door de naam van het project zonder spatie!

```sh
docker build -t localTestImage/<projectnaam> .
```

Na het succesvol uitvoeren hiervan heeft en een image van de applicatie. Om deze container nu lokaal op te starten voert men dit uit: (lees eers de uitleg bij de variabelen)

```sh
docker run --rm -p 80:3000 localTestImage/<projectnaam>
```

-   De `--rm` zal er voor zorgen dat de container na het stoppen van dit commando zal verwijderd worden. Met andere woorden moet de terminal blijven openstaan tijdens het runnen van de container.
-   De `-p 80:3000` zal er voor zorgen dat er een link is op de localhost:80 die alles doorstuurd naar de container op poort 3000 (Dit is de poort die men gespecifierd heeft in de Dockerfile)

Na het uitvoeren van bevenstaand commando kan men de logs van de container bekijken in de terminal en surfen naar localhost:80 om de werking van de applicatie te bekijken.

> Enkel na het correct werken van de docker image en Container kan men verder gaan met het opbouwen van de CI/CD workflow.

### Connectie maken met de Lab9K Azure Kubernetes Server

#### Verkrijgen van de credentials

De credentials kan je verkrijgen bij Hans.
Log hiermee in op het Azure Developer portaal en ga naar de Kubernetes resource.

#### Installatie van AZCLI en Kubectl

-   Om lokaal connectie te maken met de kubernetes cluster heeft men nood aan de Azure CLI tool:
    Installatie hiervan vind je terug op [deze link](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest).

-   Na de installatie hiervan gaan we kubectl installeren en connectie maken met de K8S cluster.
    Volgend commando zal kubectl installeren:

```sh
az aks install-cli
```

-   Volgend commando zal de nodige credentials ophalen en in de kubeclt configfile `~/.kube/config` zetten:

```sh
az aks get-credentials --resource-group lab9k-kubernetes-resource-group --name lab9k-kubernetes-cluster
```

-   Na het installeren van deze softwaren en creds kan men aan de hand van volgend commando het cluster dashboard bekijken:
    Meer info over de kubernetes Dashboard vind men [hier](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/).

```sh
az aks browse --resource-group lab9k-kubernetes-resource-group --name lab9k-kubernetes-cluster
```

> Na deze stap moet je aan de hand van het commando `kubectl cluster-info` de info over de cluster kunnen bekijken.

### De Continuous Integration pipeline.

#### Verkrijgen van de credentials

De CI/CD workflow wordt aangemaakt op het [Lab9K Visualstudio Team services portaal](https://lab9k.visualstudio.com).
De credentials zijn dezelfde als die van het Azure portaal.

Om van start te gaan navigeer je naar het project met de naam `CI-CD` en ga dan door naar het **build and release** tabblad. En vervolgens naar builds.

![nav](img/nav.png)

#### Aanmaken van de Continuous Integration pipeline

De Continuous Integration pipeline bestaat uit 2 delen, in het eerste deel gaat men de build fase aanmeken en testen, en in het 2de deel gaan we de build oploaden naar de Lab9K DockerHub.

Om deze 2 fases aan te maken starten we met een nieuwe build.

1.  Klink hiervoor op de **+ NEW** knop rechts bovenaan.
2.  Bij "Select a source" kies je voor **GitHub**
    1.  Bij "Repository" klik je op de 3 puntjes rechts en klik vervolgens op "load all repositories". Selecteer vervolgens de juiste repo.
    2.  bij "Default branch for manual and scheduled builds" selecteer je de branch waar je de build voor wil aanmaken.
3.  Klik op continue.
4.  Bij "Select a template" zoek je in de balk naar **Docker Container Template**
5.  Klik **apply**

In volgende figuur ziet men onder fase 1 de 2 fases.

![build](img/buildoverview.png)

Verander hier de naam naar `<project naam> - Container build and push to Docker hub`, en zorg dat de Agent-queue op `Hosted Linux Preview` staat.

##### Build fase

Onder de build fase, zorg ervoor dat de waaren overeenkomen met die in de afbeelding:

![build](img/build.png)

##### Push fase

Onder de push fase, zorg ervoor dat de waaren overeenkomen met die in de afbeelding:

![build](img/push.png)

##### Build variabelen

Indien je applicatie extra variabelen nodig heeft om te kunnen builden kan je deze hier aanvullen.

![vars](img/vars.png)

##### Triggers

Om tenslotte de Continuous Integration automatisch te laten gebeuren moet je onder het tabblad **Triggers** de CI aan zetten.

![trigger](img/triggers.png)

##### Finaliseren

Om de build fase te testen druk je ten slotte 2 maal op **"Save and Queue"**.

> Na deze eerste build fase moet met controleren of de image correct is opgeload naar [dockerhub](https://hub.docker.com/u/lab9k/), bekijk hier of de repository correct is aangemaakt en of **Last pushed** waarde op een aantal seconden geleden staat. Indien dit alles in orde is kan je door gaan naar de Continuous Deployment fase.

### De Continuous Deployment pipeline.

Aanmaken CI + uitleg
Aanmaken CD + uitleg

toevoegen van deployment en service file + uitleg
runnen van de servicefile
