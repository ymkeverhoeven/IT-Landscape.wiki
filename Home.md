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


  








