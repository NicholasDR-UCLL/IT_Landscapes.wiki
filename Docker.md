# Docker
Een platform waarmee je containers op een simpele manier kan rennen van je computer, images kunt gebruiken om containers aan te maken, en dockerfiles gebruiken om nieuwe images mee te maken. Het zorgt ervoor dat je programma's in de exact zelfde omgeving kan rennen, zelfs op andere computers met een verschillend OS.

## Dockerfile
Een dockerfile is een lijst van instructies om een image op te bouwen. Het bevat bijvoorbeeld welke filesysteem je image gebruikt, operaties om documenten te kopiëren naar het image, welk programma je er in zal rennen, dependencies die het zal nodig hebben en welke poorten je container zal openen naar je computer.
## Image
Een image is een soort van blauwdruk die je gebruikt om een container aan te maken. Het bevat de omgeving en filesysteem volledig, maar geen kernel of virtuele hardware. Mogelijk heb je al in de dockerfile documenten en je applicatie gekopieerd naar de image, samen met dependencies die ze nodig hebben. Je kunt zoveel containers als je wilt aanmaken van de image. _Je kan een image niet aanpassen nadat het aangemaakt is._
## Container
Een geïsoleerde omgeving om het programma te rennen. Je kunt nog steeds gebruik maken van de omgeving erin, zonder zorgen dat het andere containers of de image zelf zou aanraken. Heeft alleen de filesystem zelf, alle containers maken gebruik van dezelfde gedeelde kernel. Hiermee verschillen ze van Virtual Machines, die elk hun eigen OS en kernel bevatten, waarmee het moeilijk is om meerdere VM's tegelijk te kunnen rennen.

***
# Installatie van Docker Desktop
Op [Docker.com](https://docker.com/) kies je de juiste versie van de installatieprogramma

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
Docker heeft zelf een tutorial pagina, die je start door een docker commando uit te voeren in je terminal:
## Docker run
`docker run -d -p 80:80 docker/getting-started`

`docker` Is de standaardcommando die je gebruikt voor alle operaties die te doen hebben met docker

`run` Maakt een container aan en start het op, je moet een image geven om te rennen

`-d` Detached mode, oftewel de applicatie rent in de achtergrond. Je kunt dus nog steeds commando's in de terminal sturen.

`-p 80:80` Zorgt ervoor dat de programma in de container bereikbaar is door de poort in localhost. Poort 80 binnen de container is bereikbaar op poort 80 van je computer.
Je kan commando's van één karakter lang combineren, dus `-dp` werkt ook.

`docker/getting-started` De image die je wilt aanmaken en rennen. Als je de image niet al hebt gedownload, zal docker proberen de image proberen op te zoeken.

Alles samen, we maken een container aan van image `docker/getting-started`, starten het op in de achtergrond, en kunnen het bekijken door [de localhost](http://localhost/tutorial/) op poort 80 (dus http://localhost:80)

## Docker build