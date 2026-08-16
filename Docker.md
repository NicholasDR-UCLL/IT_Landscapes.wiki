# Docker
Een platform waarmee je containers op een simpele manier kan rennen van je computer, images kunt gebruiken om containers aan te maken, en dockerfiles gebruiken om nieuwe images mee te maken. Het zorgt ervoor dat je programma's in de exact zelfde omgeving kan rennen, zelfs op andere computers met een verschillend OS.

## Definities
### Dockerfile
Een dockerfile is een lijst van instructies om een image op te bouwen. Het bevat bijvoorbeeld welke filesysteem je image gebruikt, operaties om documenten te kopiëren naar het image, welk programma je er in zal rennen, dependencies die het zal nodig hebben en welke poorten je container zal openen naar je computer.
### Image
Een image is een soort van blauwdruk die je gebruikt om een container aan te maken. Het bevat de omgeving en filesysteem volledig, maar geen kernel of virtuele hardware. Mogelijk heb je al in de dockerfile documenten en je applicatie gekopieerd naar de image, samen met dependencies die ze nodig hebben. Je kunt zoveel containers als je wilt aanmaken van de image. _Je kan een image niet aanpassen nadat het aangemaakt is._
### Container
Een geïsoleerde omgeving om het programma te rennen. Je kunt nog steeds gebruik maken van de omgeving erin, zonder zorgen dat het andere containers of de image zelf zou aanraken. Heeft alleen de filesystem zelf, alle containers maken gebruik van dezelfde gedeelde kernel. Hiermee verschillen ze van Virtual Machines, die elk hun eigen OS en kernel bevatten, waarmee het moeilijk is om meerdere VM's tegelijk te kunnen rennen.

***
# Installatie van Docker Desktop
Op [Docker.com](https://docker.com/) kies je de juiste versie van de installatieprogramma.

<img width="409" height="358" alt="een lijst van kiesbare installatieversies" src="https://github.com/user-attachments/assets/ddad5252-42f2-4b6e-9af5-36bdeb07c566" />

Kies een versie om te installeren, AMD64 werkt voor zowel Intel als AMD CPU's.

<img width="529" height="344" alt="Image" src="https://github.com/user-attachments/assets/49254d50-1fdb-4db2-9cc7-e3b4fc7da0fb" />

Een desktop shortcut is optioneel, druk Ok en je zal op deze scherm voor een moment wachten.

<img width="529" height="344" alt="Image" src="https://github.com/user-attachments/assets/d5f1e9c8-ad2a-4e19-b9cd-70f288aef1f0" />

<img width="529" alt="Image" src="https://github.com/user-attachments/assets/99273f28-4936-4854-a7f1-3252168c06dd" />

Eens het installatie klaar is aanvaard je de termen.

<img width="550" alt="Image" src="https://github.com/user-attachments/assets/4785bcdd-ad8d-4b52-830f-1d5fb4d4cd9a" />

<img width="550" alt="Image" src="https://github.com/user-attachments/assets/c55f2e1a-43fd-4bfb-bbe7-95662a9eca92" />

Een account aanmaken is volledig optioneel.

***
# Basiscommando's
## Docker run
Een commando om een container te maken en rennen door gebruik van een image.

Docker heeft zelf een tutorial pagina, die je start door een docker commando uit te voeren in je terminal:

`docker run -d -p 80:80 docker/getting-started`

`docker` Is de standaardcommando die je gebruikt voor alle operaties die te doen hebben met docker.

`run` Maakt een container aan en start het op, je moet ook een image doorgeven.

`-d` Detached mode flag. De applicatie werkt in de achtergrond. Je kunt dus nog steeds commando's in de terminal sturen.

`-p 80:80` Port flag. Zorgt ervoor dat de programma in de container bereikbaar is door de poort in localhost. Poort 80 binnen de container is bereikbaar op poort 80 van je computer.

Je kan flags van één karakter lang combineren, dus `-dp` werkt ook.

`docker/getting-started` De image die je wilt aanmaken en rennen. Als je de image niet al hebt gedownload, zal docker proberen de image proberen op te zoeken.

Alles samen, we maken een container aan van image `docker/getting-started`, starten het op in de achtergrond, en kunnen het bekijken door [de localhost](http://localhost/tutorial/) op poort 80 (dus http://localhost:80)

<img width="731" height="47" alt="Image" src="https://github.com/user-attachments/assets/f80d554d-6b08-47a1-abd0-13a33ae3aa47" />

## Docker build
Een commando om een image aan te maken met een Dockerfile.

`docker build -t getting-started .`

`build` Maakt een image aan, je moet ook een Dockerfile doorgeven.

`-t` De tag flag. Je kan een tag geven aan de image, oftewel de naam die je gebruikt om je container te bouwen met een `docker run` commando.

`getting-started` Naam van de image, hoort bij de `-t` flag.

De `.` geeft weer dat je Dockerfile bestaat in je huidige directory waarin je werkt.

<img width="330" height="445" alt="Image" src="https://github.com/user-attachments/assets/10f483a4-123b-4ba2-906d-7e9ac0ab3b8b" />

<img alt="Image" src="https://github.com/user-attachments/assets/d928835a-ba8d-4cb6-9ad2-b3a38059c769" />

<img width="718" height="38" alt="Image" src="https://github.com/user-attachments/assets/b4167695-0304-4733-a666-f44385c3e8f6" />

## Container stoppen/verwijderen
`docker ps`/`docker container ls` Eerst gebruiken om de werkende containers te lijsten. Hier vind je het container ID.

`docker stop <container ID>` De container wordt stopgezet, en niet verwijderd.
(Vervang <container ID> met je gekozen container's ID van de vorige commando)

`docker rm <container ID>` De container wordt verwijderd. 
Normaal gezien kun je alleen een container verwijderen als het niet actief is, maar met `docker rm -f <container ID>` kun je met de force (-f) flag het in één commando uitvoeren.

## Image uploaden en delen
Om een image bruikbaar te maken met andere Docker gebruikers over de internet, kun je je image uploaden naar Docker Hub. Je moet een account en een publieke repository hebben om een image te uploaden. 

Je zal ook moeten inloggen op Docker Desktop. Je kunt het door de desktop applicatie of door `docker login -u <your username>` (vervang <your username> met je gebruikersnaam op Docker Hub)

`docker image ls`/`docker images` Weergeeft een lijst van al de images die je hebt en kunt uploaden.

`docker tag <image name> <your username>/<image name>` Je selecteert je container, en voegt je eigen gebruikersnaam ervoor toe. Dit zet een tag op je image, dat het mogelijk maakt om het te uploaden naar Docker Hub

`docker push <image name>` Dit uploadt je image naar Docker Hub, het naam van de image zou iets zoals `docker push qberbear/getting-started` kunnen uitzien nu dat het een tag heeft.

<img width="405" height="183" alt="Image" src="https://github.com/user-attachments/assets/a58573e0-3a6d-4c94-9937-09b6e8e98853" />

Als je `docker run qberbear/getting-started` nu zou gebruiken, zal je computer het waarschijnlijk nog niet beschikbaar. Docker zal dan automatisch zoeken naar de image door Docker Hub.

## Docker exec
Je kunt door Docker desktop een terminal openen van binnen de container, maar je kan het ook nog steeds door je eigen computer's terminal.

`docker exec <je commando>` Je gebruikt commando's van binnen de filesystem van je container, simpel.

## Docker volume
Om data te behouden tussen containers die je aanmaakt, die alle data die niet van de image komt vergeten op verwijdering, kun je een volume aanmaken en verbinden met een container op aanmaak ervan.

`docker volume create todo-db` Maakt een volume aan. Dit blijft ongeacht of er een container aan verbonden is of niet. De `todo-db` is de naam van de volume.

`docker run -dp 3000:3000 -v todo-db:/etc/todos getting-started` De vroegere `docker run` commando, maar heeft nu een volume flag (-v), waarbij de `todo-db` linkt met de `/etc/todos` folder van de container's filesysteem. 

<img width="645" height="38" alt="Docker_Desktop_26_05_31_1780260968_cj83agmfLv" src="https://github.com/user-attachments/assets/5f6ecb07-f6a8-48b0-86da-cdede88300f2" />

Enige veranderingen binnen de gelinkte folder in de container worden opgeslagen naar de volume, en andere containers ook verbonden aan de volume zullen de verandering kopiëren.

# Wat is een Dockerfile
Een dockerfile is een lijst van instructies die je doorgeeft aan docker om je image aan te maken. Elke stap in de dockerfile maakt een laag aan voor je image, dus is een image eigenlijk een combinatie van alle aanpassingen en veranderingen aan de filesysteem erbinnen. Daarna kan je je image gebruiken om containers te maken, dus door een dockerfile hoef je niet manueel elke image zelf aan te maken als er enige aanpassingen moeten gebeuren.

De dockerfile van de voorbeeld app bestaat waar we vroeger in de wiki `docker build` gebruikten, en heeft er binnen dit:

```
FROM node:24
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
```

`FROM node:24` Begint van een populaire image van NodeJS, als je het niet al had gedownload op je computer zal het zo doen voor de commando's worden uitgevoerd.

`WORKDIR /app` Verandert de werkende directory naar /app binnen de image voor enige nakomende commando's.

`COPY . .` Kopieert alle documenten van de werkende directory waar je de `docker build` uitvoert naar het werkende directory van de image.

`RUN yarn install --production` Installeert de nodige dependencies voor node.js.

`CMD ["node", "src/index.js"]` Zet de commando basis commando om te gebruiken elke keer we een container starten van de image die van dit dockerfile zal komen. Het start de pagina op door de node commando, waardoor je container altijd start met je pagina al beschikbaar.

# Docker compose

Docker compose is een tool om meerdere containers en volumes te definiëren in een bundel, waarmee je een volledige app van meerdere functies kunt opbouwen met de `docker compose up` commando (`-d` toevoegen om het in de achtergrond te laten werken is ook mogelijk hier). Je gebruikt deze commando binnen de directory waarin je de document kunt vinden.

## Voorbeeld

### De docker-compose.yaml document

Als je de docker tutorial hebt gevolgd, heb je dit als je docker-compose.yaml document:

```
services:
  app:
    image: node:18-alpine
    command: sh -c "yarn install && yarn run dev"
    ports: 
      - 3000:3000
    working_dir: /app
    volumes:
      - ./:/app
    environment:
      MYSQL_HOST: mysql
      MYSQL_USER: root
      MYSQL_PASSWORD: secret
      MYSQL_DB: todos
      
  mysql:
    image: mysql:8.0
    volumes:
      - todo-mysql-data:/var/lib/mysql
    environment: 
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: todos

volumes:
  todo-mysql-data:
```
Je app is gemaakt uit `services` waarmee je je containers definieert en `volumes` waarin je je data opslaat en kunt delen tussen apps.

Binnen je `services` zijn de twee containers, de `app` zelf, en de `mysql` programma als het back-end.

### De app (frontend)

Binnen de `app` staan commando's die gekopieerd waren van een commando om manueel de app op te starten:

```
docker run -dp 3000:3000 
  -w /app -v "$(pwd):/app" 
  --network todo-app 
  -e MYSQL_HOST=mysql 
  -e MYSQL_USER=root 
  -e MYSQL_PASSWORD=secret 
  -e MYSQL_DB=todos 
  node:18-alpine 
  sh -c "yarn install && yarn run dev"
```

`docker run -dp 3000:3000` --> `ports: - 3000:3000` - Container opstarten en verbinden met de localhost op poort 3000.

`-w /app` --> `working_dir: /app` - Zet de container in de /app directory.

`-v "$(pwd):/app"` --> `volumes: - ./:/app` - Geeft toegang aan de container naar de volume die als databank werkt voor het app.

`--network todo-app` --> niet nodig - Alle containers binnen een compose worden automatisch in een gedeelde netwerk gezet. De commando in de terminal maakt een netwerk genoemd `todo-app` aan als het nog niet bestaat, als je een andere container opstart en hetzelfde commando geeft delen ze deze netwerk.

```
-e MYSQL_HOST=mysql 
-e MYSQL_USER=root 
-e MYSQL_PASSWORD=secret 
-e MYSQL_DB=todos
```


-->


```
environment:
      MYSQL_HOST: mysql
      MYSQL_USER: root
      MYSQL_PASSWORD: secret
      MYSQL_DB: todos
```

We geven de container de nodige informatie om in te loggen aan de `mysql` container:

`MYSQL_HOST: mysql` De naam van de container van het MySQL server

`MYSQL_USER: root MYSQL_PASSWORD: secret` Gebruikersnaam en paswoord om in te loggen

`MYSQL_DB: todos` Welk databank te gebruiken

Om van een terminal-commando om te zetten naar de docker-compose document hoef je alleen maar de `-e` flag commando's in een `environment` te zetten.

`node:18-alpine` --> `image: node:18-alpine` - Image om te gebruiken voor de frontend container

`sh -c "yarn install && yarn run dev"` --> `command: sh -c "yarn install && yarn run dev"` - Opent een `sh`ell, rent `yarn install` om alle nodige dependencies te installeren (gespecificeerd in de package.json), en rent `yarn run dev` daarna om nodemon te starten (die de pagina opstart in node) (ook een commando gespecificeerd in de package.json)

### MySQL (backend)

De `mysql` container had ook commando's gekopieerd:

```
docker run -d 
    --network todo-app --network-alias mysql 
    -v todo-mysql-data:/var/lib/mysql 
    -e MYSQL_ROOT_PASSWORD=secret 
    -e MYSQL_DATABASE=todos 
    mysql:8.0
```

-->

```
mysql:
    image: mysql:8.0
    volumes:
      - todo-mysql-data:/var/lib/mysql
    environment: 
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: todos
```

`docker run -d` --> niet nodig - Alle containers in de services worden opgestart in de achtergrond, de vorige container had alleen een poort open zodat we het konden gebruiken op localhost

`--network todo-app` --> niet nodig - Zie dezelfde commando in de frontend app container

`--network-alias mysql` --> niet nodig - Dit werd alleen gebruikt zodat het makkelijker was voor de frontend om met de backend te verbinden door de IP op te zoeken door de alias

`-v todo-mysql-data:/var/lib/mysql` --> `volumes: - todo-mysql-data:/var/lib/mysql` - Verbinding aan de volume databank buiten de container, enige verandering aan de data binnen de container wordt automatisch gereflecteerd bij de volume. Dit werkt in beide richtingen, gezien meerdere containers aanpassingen aan één volume kunnen doen.

```
-e MYSQL_ROOT_PASSWORD=secret 
-e MYSQL_DATABASE=todos
```

-->

```
environment: 
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: todos
```

Variabelen om de databank te initialiseren, zoals paswoord om in te loggen als root gebruiker en welke databank we aanmaken in de container

`mysql:8.0` --> `image: mysql:8.0` - Image om te gebruiken voor de backend container

### volume (externe data(bank) voor containers)

manueel aanmaken of aanmaken door container --> `volumes: todo-mysql-data:` 