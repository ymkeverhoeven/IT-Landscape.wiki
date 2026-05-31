# De basis van CI/CD
## 1. Inleiding tot CI/CD
### Wat is CI/CD?

CI/CD staat voor Continuous Integration en Continuous Deployment. Het is een essentieel onderdeel van moderne softwareontwikkeling waarbij het proces van het bouwen, testen en uitrollen van applicaties volledig wordt geautomatiseerd.

### Voordelen van CI/CD

* **Efficiëntie:** Ontwikkelaars hoeven niet handmatig Docker images te bouwen en te uploaden. Zodra code wordt gepusht, neemt de pipeline het werk over.
* **Consistentie:** Omdat de build op een standaard server (runner) gebeurt, is de output altijd hetzelfde en worden fouten door lokale instellingen voorkomen.
* **Kwaliteitsbewaking:** Het proces zorgt ervoor dat alleen werkende code in de uiteindelijke Docker image terechtkomt.

