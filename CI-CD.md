# De basis van CI/CD
## 1. Inleiding tot CI/CD
### Wat is CI/CD en waarom gebruiken we het?

CI/CD staat voor Continuous Integration en Continuous Deployment. Het is een essentieel onderdeel van moderne softwareontwikkeling waarbij het proces van het bouwen, testen en uitrollen van applicaties volledig wordt geautomatiseerd.

### De voordelen van CI/CD:

* **Automatisering:** Handmatige stappen voor het bouwen van images vallen weg.
* **Foutreductie:** De "robot" voert elke build op exact dezelfde wijze uit, wat menselijke fouten voorkomt.


***

<img src="https://github.com/user-attachments/assets/eb8dbf2e-7c4d-4fe9-92d6-2b9aeea9f4bb" align="left" width="600" style="margin-right: 20px;">

### Implementatie van de pipeline

Er is een workflow-bestand aangemaakt (docker-publish.yml) dat automatisch start zodra er nieuwe code naar de main branch wordt gepusht. De pipeline voert de volgende stappen uit:

1. Checkout: De code wordt opgehaald uit de repository.
2. Login: Er wordt veilig ingelogd op de GitHub Container Registry.
3. Build & Push: De Docker image wordt gebouwd en opgeslagen onder GitHub Packages.

<br clear="left" />


***



<img src="https://github.com/user-attachments/assets/85537df6-289f-42b7-a021-6cf6a7dffedb" align="right" width="500" style="margin-left: 20px;">

Na een succesvolle run is de image beschikbaar onder de 'Packages' sectie van de repository. Deze image kan nu overal worden binnengehaald voor gebruik.

<br clear="right" />



***
[Terug naar boven](#de-basis-van-ci/cd)









