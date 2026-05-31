## 1. Inleiding tot WordPress

### Wat is WordPress?

WordPress is een open-source **Content Management Systeem (CMS)** waarmee je websites en blogs kunt maken en beheren zonder diepgaande programmeerkennis.

Een CMS zorgt ervoor dat je de inhoud van een website kunt beheren via een visuele interface, zonder dat je de onderliggende code hoeft te kennen of aan te passen.

Ik heb gekozen voor WordPress omdat:
1. Het het **meest gebruikte CMS ter wereld** is — meer dan 43% van alle websites draait op WordPress.
2. Er een enorme community is met uitgebreide documentatie en tutorials.
3. Het eenvoudig op te starten is via Docker.
4. Er duizenden gratis thema's en plugins beschikbaar zijn.


***


### Belangrijkste concepten

| Concept | Uitleg |
| :--- | :--- |
| **Gutenberg editor** | De ingebouwde blokgebaseerde editor. Je bouwt pagina's op uit blokken: tekst, afbeelding, knop, enz. |
| **Programmeertaal** | WordPress is geschreven in **PHP** en maakt gebruik van een **MySQL**-database. |
| **Thema's** | Bepalen de volledige visuele opmaak van je website. |
| **Plugins** | Uitbreidingen die extra functionaliteit toevoegen, zoals een contactformulier of SEO-optimalisatie. |
| **Posts vs. Pages** | Posts zijn blogberichten (chronologisch gesorteerd). Pages zijn statische pagina's zoals "Over mij" of een CV. |


***


### Populaire websites die WordPress gebruiken

* **[TechCrunch](https://techcrunch.com)** — een van de grootste technologienieuws-websites ter wereld.
* **[The Walt Disney Company](https://thewaltdisneycompany.com)** — de corporate website van Disney.
* **[Sony Music](https://www.sonymusic.com)** — de website van het internationale platenlabel.
* **[The New Yorker](https://www.newyorker.com)** — het bekende Amerikaanse culturele magazine.


***


## 2. Opstart-instructies via Docker


***


### Stap 1: Projectmap aanmaken

Open je terminal (macOS/Linux) of PowerShell (Windows) en maak een nieuwe map aan voor je WordPress-project:

```bash
mkdir mijn-wordpress-site
cd mijn-wordpress-site
```


***


### Stap 2: `docker-compose.yml` aanmaken

Maak in de projectmap een bestand aan met de naam `docker-compose.yml` en plak de volgende inhoud erin:

```yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppassword
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppassword
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp_data:/var/www/html
    depends_on:
      - db

volumes:
  db_data:
  wp_data:
```

Dit bestand beschrijft twee containers: één voor de **MySQL-database** en één voor **WordPress** zelf.


***


### Stap 3: Containers opstarten

Voer het volgende commando uit in de map waar je `docker-compose.yml` staat:

```bash
docker compose up -d
```

De `-d` vlag zorgt ervoor dat Docker op de achtergrond draait. Docker downloadt automatisch de benodigde images en start beide containers op.


***
<img src="https://github.com/user-attachments/assets/b6d75413-27c7-4017-a587-765c71d8144e" align="left" width="300" style="margin-right: 20px;">

### Stap 4: WordPress installeren via de browser


Je ziet nu de WordPress installatiepagina. Kies je taal, geef je site een naam, en maak een beheerdersaccount aan met een gebruikersnaam en wachtwoord.

<br clear="left" />

***


<img src="https://github.com/user-attachments/assets/0bb48ed6-775a-4675-bc34-6c395b14ffb1" align="left" width="300" style="margin-right: 20px;">

### Stap 5: Inloggen op het dashboard

Ga naar [http://localhost:8080/wp-admin](http://localhost:8080/wp-admin) en log in met de gegevens die je in stap 4 hebt aangemaakt.

Je bevindt je nu in het **WordPress dashboard** — de centrale plek waar je je website beheert.

<br clear="left" />



***


### Stap 6: Containers stoppen

```bash
docker compose down
```

Je data blijft bewaard in de Docker volumes. Start opnieuw op met `docker compose up -d`.


***


### Hulpbronnen bij problemen

* [Officiële WordPress documentatie](https://wordpress.org/documentation/)
* [WordPress op Docker Hub](https://hub.docker.com/_/wordpress)
* [WordPress Support Forum](https://wordpress.org/support/forums/)
* [Docker Compose documentatie](https://docs.docker.com/compose/)


***


## 3. Mijn CV pagina


***


### Stap 1: Nieuwe pagina aanmaken

<img src="https://github.com/user-attachments/assets/87925821-63e0-49c3-96a0-887adab193a8" align="left" width="300" style="margin-right: 20px;">

Klik in het linkermenu op **Pagina's → Nieuwe pagina toevoegen**.

Geef de pagina de titel: `Mijn digitale CV`.

<br clear="left" />



***


### Stap 2: Thema instellen


Ga naar **Weergave → Thema's** en kies een minimalistisch thema dat goed werkt voor een CV-pagina.

Een eenvoudig, rustig thema zorgt ervoor dat de inhoud centraal staat.



***


### Stap 3: Inhoud invoeren via de Gutenberg editor

<img src="https://github.com/user-attachments/assets/767272ab-de01-4862-a4a3-2b1be2e0437e" align="left" width="400" style="margin-right: 20px;">

Gebruik de blokken-editor om de inhoud van je CV op te bouwen:

* Voeg **Koptekst-blokken** toe voor elke sectie (bijv. "Mijn gegevens", "Mijn studies").
* Gebruik **Alinea-blokken** voor tekstinhoud.
* Gebruik **Lijstblokken** voor opsommingen zoals werkervaring en hobbies.
* Pas de opmaak aan via het blokopties-paneel aan de rechterkant.

<br clear="left" />


***


### Stap 4: Secties van de CV pagina

De pagina bevat de volgende secties:

| Sectie | Inhoud |
| :--- | :--- |
| **Mijn gegevens** | Naam, geboortedatum, leeftijd, geslacht, geboorteplaats, nationaliteit |
| **Mijn studies** | Middelbaar onderwijs en Hogeschool UCLL |
| **Mijn werkervaring** | TCR, Domino's, De Plek brasserie |
| **Mijn hobbies** | Rolhockey, gamen, lezen |
| **Mijn huisdieren** | Woepert, Molly & Bowie, Thomas, Waldo |
| **Mijn familie** | Korte beschrijving van elk gezinslid |
| **Talenkennis** | Nederlands (moedertaal), Engels (C), Frans (A1) |



***


### Mijn volledige CV

<table>
  <tr>
    <td width="50%"><img src="https://github.com/user-attachments/assets/4a748b52-ddb5-4715-b034-adc7fc1a2c12" alt="CV 1"></td>
    <td width="50%"><img src="https://github.com/user-attachments/assets/b1a426c4-9b0d-48a3-9d48-1f70bbcca6f4" alt="CV 2"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/887c766f-bb42-480c-af6c-c3474b42f1b3" alt="CV 3"></td>
    <td><img src="https://github.com/user-attachments/assets/189e7b56-6f30-41ab-8c97-6e23374f455d" alt="CV 4"></td>
  </tr>
</table>

[⬆️ Terug naar boven](#1-inleiding-tot-wordpress)









