# De basis van MongoDB
## 1. Inleiding tot MongoDB
### Wat is MongoDB?

MongoDB is een NoSQL database die data opslaat in flexibele, JSON-achtige documenten (BSON). In tegenstelling tot relationele databases gebruikt MongoDB geen tabellen, maar collecties en documenten. 

### Voordelen van MongoDB

* **Felxibele datastructuur:**  MongoDB werkt zonder een vast schema, waardoor je documenten eenvoudig kunt aanpassen of uitbreiden zonder dat je de volledige database moet herstructureren.
* **Hoge prestatie:** De database is geoptimaliseerd voor snelle lees- en schrijfacties, wat ervoor zorgt dat grote hoeveelheden data efficiënt verwerkt kunnen worden.
* **Goede integratie met andere technologieën:** Omdat MongoDB werkt met JSON-achtige data, sluit het goed aan bij programmeertalen zoals JavaScript en frameworks zoals Node.js.
* **Sterke ondersteuning en tools:** Er is veel documentatie beschikbaar en er bestaan handige tools zoals Mongo Express die het beheren van de database eenvoudiger maken.

### Praktische toepassingen van MongoDB

* **Webapplictaies:** MongoDB wordt vaak gebruikt voor het opslaan van gebruikersgegevens, berichten en andere dynamische content in moderne webapplicaties.
* **Real-time applicaties:** Door de snelle verwerking van data is MongoDB geschikt voor toepassingen zoals chatapps, live dashboards en online games.
* **Mobiele applicaties:** MongoDB wordt gebruikt als backend om data op te slaan en te synchroniseren tussen verschillende apparaten.
* **Content management systemen:** MongoDB wordt gebruikt voor websites zoals blogs en nieuwssites, omdat het flexibel omgaat met verschillende soorten content.

***

## 2. Installatie (met Docker)

Voor de installatie van MongoDB is er gebruikgemaakt van Docker. Hiermee kunnen we zowel de database als de beheersoftware in één keer configureren en opstarten.

1.  Eerst is er een projectmap aangemaakt genaamd **MongoDB project.**
2.  In deze map is het configuratiebestand **docker-compose.yml** aangemaakt met de volgende inhoud:

```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: mijn-mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=wachtwoord123

  mongo-express:
    image: mongo-express:latest
    container_name: mijn-beheersoftware
    ports:
      - "8081:8081"
    environment:
      - ME_CONFIG_MONGODB_ADMINUSERNAME=admin
      - ME_CONFIG_MONGODB_ADMINPASSWORD=wachtwoord123
      - ME_CONFIG_MONGODB_SERVER=mongodb

volumes:
  mongo-data:
```


3. Vervolgens is de terminal geopend in de juiste projectmap binnen Visual Studio Code.
4. Met het commando: **docker compose up -d**, zijn de containers gebouwd en op de achtergrond gestart.


<img width="1509" height="407" alt="image" src="https://github.com/user-attachments/assets/9b669189-a870-44fa-8299-8bae18693591" />


Dit commando toont welke containers momenteel actief zijn, welke poorten ze gebruiken en hoe lang ze al draaien.

***

### Essentiële commando's

Voor het controleren en beheren van de actieve database-omgeving worden de volgende commando's gebruikt:


| Commando | Uitleg | 
| :--- | :---: | 
| docker ps | Dit commando geeft een actueel overzicht van alle draaiende containers, inclusief de status en de gekoppelde poorten. | 
| docker logs [naam] | Hiermee kunnen de opstart- en foutlogboeken van de database direct worden ingezien voor controle of probleemoplossing. | 
| docker compose stop | Dit commando sluit de containers op een nette manier af zonder de data te beschadigen of te verwijderen. | 

***

### Beheersoftware (Mongo-Express)

<img src="https://github.com/user-attachments/assets/2630a0cb-3f8f-4f26-840a-72f475384754" align="left" width="500" style="margin-right: 20px;">

Om de database visueel te kunnen beheren in plaats van uitsluitend via de terminal, is **Mongo-Express** als extra service geïnstalleerd. Dit biedt een grafische gebruikersinterface (GUI) in de browser.

  1. De interface is bereikbaar door in de browser te navigeren naar 'http://localhost:8081'.

  2. Na het invoeren van de geldige inloggegevens (gebruikersnaam: 'admin', wachtwoord: 'pass') wordt het dashboard geladen.

  3. Via dit dashboard kunnen databases, collecties en documenten eenvoudig worden bekeken, aangemaakt of aangepast.

<br clear="left" />


***

### Back-up en herstel

Binnen databasebeheer is het regelmatig veiligstellen van gegevens een vereiste. In deze testomgeving kan dit op twee manieren worden gerealiseerd:
1. **Grafisch:** Via de interface van Mongo-Express kunnen specifieke documenten of volledige collecties handmatig worden geëxporteerd naar JSON- of CSV-bestanden.
2. **Geautomatiseerd:** Voor productieomgevingen geniet automatisering via de CLI de voorkeur. Met het commando docker exec kan de mongodump-tool rechtstreeks in de draaiende container worden aangesproken. Dit genereert een binaire back-up (BSON) van de database zonder dat de service hiervoor offline hoeft te worden gehaald.



***

### Schaalbaarheid

Wanneer de applicatie groeit en het aantal lees- en schrijfacties toeneemt, moet de database-infrastructuur kunnen meeschalen:

| Soort schaalbaarheid | Uitleg | 
| :--- | :---: | 
| Verticale schaalbaarheid | Binnen Docker kunnen de hardware-resources (zoals de maximale hoeveelheid CPU en RAM) van de MongoDB-container eenvoudig worden opgehaald via de containerinstellingen in Docker Desktop of de Compose-file. | 
| Horizontale schaalbaarheid | MongoDB biedt native ondersteuning voor het opknopen van data over meerdere servers en replica sets. Dankzij Docker Compose kan deze architectuur snel worden gesimuleerd of uitgebreid door extra nodes aan het netwerk toe te voegen. | 

***


### Data-persistentie

Containers zijn van nature tijdelijk. Dit betekent dat alle gegevens die binnen een container worden aangemaakt, permanent verloren gaan zodra de container wordt verwijderd.

Om data-persistentie te garanderen, is er in de docker-compose.yml configuratie een gehost Docker Volume gedefinieerd:

```yaml
volumes:
  - mongo-data:/data/db
```

**Technische werking:**
Met deze declaratie wordt de interne directory waarin MongoDB de data opslaat (/data/db), rechtstreeks gekoppeld aan een geïsoleerde opslaglocatie op het bestandssysteem van de host-machine (mongo-data).

* Wanneer de containers volledig worden ontmanteld middels het commando docker compose down, blijft de map mongo-data op de harde schijf intact.

* Bij een opvolgende initialisatie via docker compose up -d herkent Docker het bestaande volume en start MongoDB op met behoud van alle eerder aangemaakte databases, collecties en documenten.


[⬆️ Terug naar boven](#de-basis-van-mogodb)






