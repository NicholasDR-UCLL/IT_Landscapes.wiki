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
![Een screenshot van de docker website, met een lijst van verschillende versies om te kunnen installeren]( /img/downloadoptions.png)
<img src="/img/downloadoptions.png" width="400" alt="Een screenshot van de docker website, met een lijst van verschillende versies om te kunnen installeren">