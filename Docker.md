# De basis van Docker
## 1. Inleiding tot Docker
### Wat is Docker?

Docker is een platform waar ontwikkelaars applicaties mee kunnen verpakken, verspreiden en uitvoeren in containers.

Een container bevat alles wat een applicatie nodig heeft om te kunnen draaien: de code, de runtime, systeemtools en bibliotheken.

Hierdoor werkt software exact hetzelfde op elke computer, server of in de cloud.


***


### Waarom gebruiken we Docker?

Tijdens de softwareontwikkeling lopen ontwikkelaars vaak tegen hetzelfde probleem aan; namelijk dar een applicatie wel werkt op de lokale computer, maar crasht zodra het op een andere server of computer wordt geplaatst.

Docker lost dit op door middel van containerisatie.

We gebruiken Docker voor drie hoofdredenen:
1. **Gegarandeerde consistentie:** Een Docker-container verpakt de applicatie samen met alle benodigde softwareversies, bibliotheken en instellingen. Hierdoor gedraagt de applicatie zich op elke computer exact hetzelfde.
2. **Volledige isolatie:** applicaties draaien in hun eigen afgesloten bubbel. Hierdoor kan je verschillende projecten met conflicterende softwareversies probleemloos naast elkaar draaien, zonder dat je eigen computer hiermee vervuild of vertraagd.
3. **Snelheid en efficiëntie:** In tegenstelling van zware Virtuele Machines delen Docker-containers de kern van het gastbesturingssysteel. Dit zorgt ervoor dat containers binnen één seconde opstarten en minimaal gebruikmaken van het werkgeheugen (RAM) en de CPU.


***


### Historische context ###

**Het probleem voor Docker**

"Bij mij werkte het wel", dat is een zin die elke ontwikkelaar op zen minst wel eens één keer heeft gehoord.

Een app werkte perfect op je eigen laptop, maar crasht op de server door andere versies van bibliotheken, OS of configuraties. Virtuele machine loste dit op, maar waren traag en zwaar.

**Docker's doorbraak**

Docker werd in maart 2013 geïntroduceerd, door de Frans-Amerikaanse Solomon Hykes, op PyCon als een intern project van dotCloud. En werd al snel populair vanwege de mogelijkheid om softwareimplementatie te vereenvoudigen door middel van containerisatie.

In plaats van een zware **Virtual Machine (VM)**, introduceerde hij Docker containers. Deze delen de kern van de server, waardoor ze binnen een seconde opstarten?


***


### Huidige toepassingen ###

Docker is vandaag de globale standaard voor software-infrastructuur:
* **Microservices:** Grote applicaties worden opgeknipt in honderden kleine containers die onafhankelijk van elkaar kunnen draaien en updaten. 
* **Consistent testen (CI/CD):** Code wordt automatische getest in een container, omdat die container overal identiek is, werkt de software op de live-server gegarandeerd hetzelfde als tijdens de test.
* **AI en machine learning:** Complexe AI-modellen en hun databasekoppelingen worden verpakt in Docker om ze snel te kunnen schalen in de cloud.
* **Lokale ontwikkeling:** Ontwikkelaar kunnen met één klik een complete database- en serveromgeving op hun laptop starten zonder iets lokaal te hoeven installeren.


***


## 2. Installatie-instructies Docker desktop


***

### Stap 1: De installer downloaden

<img src="https://github.com/user-attachments/assets/34610b24-df5b-41de-8b3c-d9bb5a4b83f4" align="left" width="400" style="margin-right: 20px;">

### Stap 1: De installer downloaden
Ga naar de officiële website van Docker via [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop).

<br clear="left" />



### Stap 2: De installatie uitvoeren

<img src="https://github.com/user-attachments/assets/5c454250-617c-41b4-8a29-27e37e1cedfe" align="left" width="400" style="margin-right: 20px;">

Open het gedownloade .exe-bestand. Volg de meldingen op het scherm.
De installatie zal de benodigde bestanden uitpakken. Zodra de installatie succesvol is afgerond, zie je het scherm **"Installation succeeded"**.

<br clear="left" />


### Stap 3: Service agreement accepteren

<img src="https://github.com/user-attachments/assets/d2edfd58-e4aa-4e54-9519-9b7cb748a1f2" align="left" width="400" style="margin-right: 20px;">


Start Docker desktop zelf op via de snelkoppeling op je bureablad. Bij de allereerste opstart krijg je een service agreement te zien.
Klik op Accept om akkoord te gaan met de voorwaarde.

<br clear="left" />



### Stap 4: Docker dashboard

<img src="https://github.com/user-attachments/assets/f8f52e9e-b55e-4199-bf09-f78870e0831b" align="left" width="400" style="margin-right: 20px;">

Zodra Docker desktop is opgestart, kom je terecht op het hoofdmenu. Dit is de centrale plek waar je jouw containers en images kan beheren.

* **Statuscontrole:** Linksonderaan op de statusbalk zie je "Engine running" staan. Dit betekend dat de Docker-engine actief is en klaar is om commando's te ontvangen.

* **Interface elementen:** In het linker zijmenu zie je opties zoals 'Containers', 'Images' en 'Volumes'.

<br clear="left" />


***


## 3. Essentiële Docker commando's


***

### Beheer van images


| Commando | Uitleg | Belangrijke opties |
| :--- | :---: | ---: |
| docker pull | Downloadt een image van docker hub naar je lokale  machine. | :tag |
| docker images | Toont een lijst van alle gedownloade images op je pc. | -a (Toont alle images) |
| docker rmi | Verwijdert een image die je niet meer nodig hebt. | -f (Forceer verwijderen) |


***

### Beheer van containers


| Commando's | Uitleg | Belangrijke opties |
| :--- | :---: | ---: |
| docker run | Maakt een nieuwe container aan. | -d (achtergrond), -p (poorten), --name (geef naam) |
| docker ps | toont alle draaiende containers. | -a (Toont ook gestopte containers) |
| docker stop | Zet een draaiende container uit. | N/A |
| docker start | Start een eerder gestopte container opnieuw op.| N/A |
| docker rm | Verwijdert een container (moet gestopt zijn). | -f (Verwijder draaiende container) |


***

### Inspectie en debugging


| Commando's | Uitleg | Belangrijke opties |
| :--- | :---: | ---: |
| docker logs | Bekijk de output van een container. | -f (Volgt logs live) |
| docekr exec | Voer een commando uit in een draaiende container. | -it (Interactief, nodig voor shell) |


***


### Voorbeelden (adhv eigen terminal)

In deze sectie toon ik de essentiële Docker-commando's die gebruikt worden voor het beheren van images en containers. Alle commando's zijn uitgevoerd in de Windows PowerShell.

1. Downloaden en bekijken van images

<img src="https://github.com/user-attachments/assets/e9f42647-0df8-4873-9a6d-e49981698a02" align="right" width="500" style="margin-left: 20px;">

* **docker pull [image]:** Downloadt een image van Docker Hub naar de lokale machine.
* **docker images:** Geeft een lijst weer van alle images die momenteel lokaal zijn opgeslagen.

<br clear="right" />


2. Containers opstarten en beheren


<img src="https://github.com/user-attachments/assets/a861b9ba-6dc6-43e8-82e0-cb8855a55be4" align="right" width="500" style="margin-left: 20px;">

* **docker run:** Maakt een nieuwe container aan op basis van een image en start deze direct op.
    * **-d:** Draait de container in de achtergrond.
    * **-p 8080:80:** Koppelt de poorten.
    * **--name:** Geeft de container een naam.
* **docker ps:** Toont een overzicht van alle actieve containers.

<br clear="right" />


3. Opruimen van resources

<img src="https://github.com/user-attachments/assets/04b0c33d-1abc-4b74-8e3f-35891dcc5965" align="right" width="500" style="margin-left: 20px;">
 
* **docker stop [naam]:** Beëindigt het proces van een draaiende container.
* **docker rm [naam]:** Verwijdert de container definitief van het systeem.
* **docker ps -a:** Toont alle containers, inclusief de containers die getsopt zijn. Dit is handig om te controleren of de opruiming succesvol is.

<br clear="right" />


***


## 4. Dockerfile 
### Wat is een Dockerfile?

Een **Dockerfile** is een tekstbestand zonder extensie dat een reeks opeenvolgende commando's bevat. Docker leest dit bestand en voert de stappen automatisch uit om een eigen, aangepaste **Docker image** te maken.

Een groot voordeel hieraan is dat je de volledige omgeving kunt vastleggen in code. Hierdoor weet je zeker dat de applicatie bij iedereen op exact dezelfde manier wordt opgebouwd.

### Voorbeeld van een Dockerfile

Hieronder staat een voorbeeld van een Dockerfile die in een Nginx-webserver is opgezet:

| Commando | Uitleg | 
| :--- | :---: | 
| from nginx:alpine | Gebruik een bestaand basis-image. | 
| workdir /usr/share/nginx/html | Stel de werkmap in binnen de container. | 
| copy index.html | Kopieer lokale bestanden naar de container. | 
| expose 80 | Geef aan op welke poortde container luistert. | 
| CMD ["nginx", "-g", "daemon off;"] | Start de webserver op. | 


## 5. Docker Compose
### Wat is Docker Compose?

Docker Compose is een tool die wordt gebruikt voor het definiëren en uitvoeren van applicaties die uit meerdere containers bestaan. In plaats van elke container handmatig met docker run op te starten, beschrijf je de hele infrastructuur in één YAML-bestand: docker-compose.yml.

### Waarom wordt het gebruikt?

* **Beheersbaarheid:** Het start complexe multi-container omgevingen op met slechts één commando, wat handmatig werk in de terminal voorkomt.
* **Consistentie:** Het garandeert dat elke ontwikkelaar met exact dezelfde netwerkinstellingen, volumes en containerversies werkt.
* **Isolatie:** Het creëert automatisch een afgeschermd netwerk waarin containers veilig met elkaar kunnen communiceren zonder extra configuratie.

[⬆️ Terug naar boven](##de-basis-van-docker)







