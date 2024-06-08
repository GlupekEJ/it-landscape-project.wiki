# Welcome to the it-landscape-project wiki!
##  Wat is docker
Docker is een computerprogramma waarmee je heel vlug applicaties kunt bouwen, testen en deployen.
Het is makkelijk schaalbaar, snel en heel betrouwbaar.
 Docker wordt gebruikt om softwarepakketten uit te voeren die 'containers' worden genoemd.
Met Docker gaan je applicaties overal op de zelfde manier runnen, waardoor het niet uitmaakt op welk systeem je het gaat runnen , het is system agnostic.
In tegenstelling tot Virtual Machines gaat het geen hardware virtualiseren, maar gaan de containers het besturingssysteem virtualiseren.

Applicaties die op de Docker engine draaien, gebruiken het zelfde host operatie systeem kernel en gebruiken dynamic resource allocation.

Docker draait een deamon process waardoor we OS level virtualizatie hebben, iedereen kan dit gebruiken door docker desktop te installeren, hierdoor kan je software maken zonder dat je grote veranderingen moet doen aan je eigen (lokale) systeem.

## Geschiedenis
De initiële open-source release van Docker was in Maart 2013, door Solomon Hykes.
Sinds de release van Docker 1.0 in 2014 heeft Docker het gebruik van containers(bestaan al sinds 1979) gestandaardiseerd voor individuele ontwikkelaars en bedrijven. Docker heeft meer dan 13 miljoen gebruikers, waaronder grote bedrijven als Netflix, Target, AT&T en Adobe.
![Grafiek Docker gebruik(bron datadog) ](https://imgix.datadoghq.com/img/docker-2018-1-final.png?ch=Width,DPR,Save-Data&fm=png&auto=format&fit=max)

Deze data is laatst geupdate in Juni 2018, maar toont wel aan dat het steeds meer wordt gebruikt.

## Docker Desktop installatie
Ga naar [Docker Desktop](https://www.docker.com/products/docker-desktop ) en kies je Operating System
![Schermafbeelding 2024-06-08 203135](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/70611c76-d6e8-496c-96ee-10c3bba68483)

Druk op de knop Download for Windows(of andere geselecteerde OS) en kies bij de pop-up keep.
![Screenshot (2434)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/276e25bc-1b85-4634-b964-322d206d3656)
![Screenshot (2435)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/ceff5d41-37cd-4eab-9431-dde406f36002)

Als de download gedaan is kies je open file
![Screenshot (2436)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/e426822a-7189-4522-80e3-6c6eae27f3fd)

Bevestig door op run te clicken
![Screenshot (2437)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/fa3db426-e5c0-4455-8e93-aa168b000957)

De installatie gaat nu beginnen

![Screenshot (2438)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/e0d8be59-2f19-4050-bd87-0f792414d9f3)

Als je Docker desktop al op je systeem hebt staan krijg je de vraag of je uw oude versie wilt laten vervangen door de nieuwe versie. Kies hier ja.

![Screenshot (2439)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/cbbd7e87-018d-45bb-a560-4085be0ec920)
![Screenshot (2440)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/d33f641a-2a68-48dd-9f4e-0f353e5bf702)

Als de installatie gedaan is druk je op close(sluiten) and restart(opnieuw opstarten) om windows opnieuw op te starten.

![Screenshot (2441)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/57f13ac1-e419-4063-b00c-3f3ecb84053d)

Docker desktop opstarten

Nu moet je op aanvaarden clicken. 
![Screenshot (2442)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/7ecfc910-a036-40ff-aaeb-ed94145521a9)

 Nu zijn we aan de laatste stap van de set up, we kiezen hier voor de aanbevolen configuratie.

![Screenshot (2443)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/3cbddc92-7efe-44d3-81b4-fe13a78fc1c1)


Nu gaat de docker engine opstarten en kan je met docker beginnen werken
![Screenshot (2444)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/6645d680-6139-4ef7-8521-13e709d3dedb)

![Screenshot (2445)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/d541fafe-bc2d-4028-8833-8d9480ee6272)

Je kan nu bij de instellingen (tandwiel icoon) je voorkeuren zoals dark mode gaan kiezen
![Screenshot (2446)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/3d038761-f606-4bdd-a97e-7723f7584790)

Natuurlijk kiezen we voor een dark mode
![Screenshot (2447)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/416b189b-6d38-4e1a-a364-bc6e9f8d0442)


## Dockerfile
Het is de blauwdruk van de blauwdruk. Het vertelt hoe de omgeving waarin je app draait geconfigureerd moet worden.
Je kunt een dockerfile gebruiken om een image aan te maken.

### Voorbeeld Dockerfile
![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/a81631d8-0761-4a07-8284-25b05a61ee5c)


## Docker image
Een Docker image is een uitvoerbaar pakket software dat alle broncode, dependencies en tools bevat die nodig zijn om een applicatie te draaien. Images zijn read-only templates die instructies geven voor het maken van een container.

Je kunt Docker images beter begrijpen door ze te zien als blauwdrukken. Ze bevatten snapshots van wat een container zal bevatten als hij draait.

Een image bevat meerdere opgestapelde lagen(layers). Voor het opzetten van een webserver kan je bijvoorbeeld, eerst [Ubuntu Linux](https://kinsta.com/knowledgebase/check-ubuntu-version/) opnemen. Om er dan nog een laag Apache en [PHP codering](https://kinsta.com/nl/blog/php-testtools/) over te leggen.

Als je een Docker image maakt kun je  best de lagen waar meer aan verandert kan worden hoger in de stack plaatsen. Zo moet je bij een verandering niet de hele image opnieuw te bouwen

## Docker container
Een container is een geïsoleerd pakket dat je code gaat runnen en dat in theorie oneindig schaalbaar is in de cloud.
Ze zijn **stateless** dus wanneer je ze stopt gaat alle data verloren, waardoor ze heel draagbaar zijn, ze kunnen op alle grote Cloud platformen draaien zonder vendor Lock-in.
Een container is eigenlijk een micro computer met zijn eigen:
* OS
* CPU
* Memory
* Network
Die allemaal geïsoleerd draaien waardoor ze veiliger, lichtgewicht en snel zijn

Ter herhaling enkele voordelen van het gebruik van Docker containers:

* Docker containers zijn ongelooflijk draagbaar en gemakkelijk te gebruiken
* Je app kan efficiënter draaien met minder server- en licentiekosten. Dit omdat ze de kernel van het OS delen, en dus niet voor elke applicatie een ander OS nodig hebt
* Ze zijn veel veiliger dan VM's omdat ze applicaties isoleren

## Docker Compose
Met Docker Compose kun je multi-container applicaties runnen, waardoor het een heel handige manier is om sites op te zetten, door een command in te geven maak en start je al de services in je configuration file. 

Voorbeeld docker-compose.yml

![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/cc2e3c42-ac9f-4fed-a13a-2fb359dab1ea)

Je kan dit ook uitvoeren zonder bij MongoDB de versie te zetten, ik moet dit doen omdat hogere versies niet werken op mijn systeem.

Voer eerst het volgende commando in:

docker build
Dit stuurt de hele context naar de Docker daemon. Om naar een Dockerfile in je bestandssysteem te wijzen, gebruik je dit commando:

docker build -f /path/to/a/Dockerfile
Als de build succesvol is, kun je een repository en tag opgeven waar je de nieuwe image wilt opslaan:

docker build -t shykes/myapp
Dan zal de Docker daemon een validatie van het Dockerbestand uitvoeren. Als er een probleem is met de syntaxis, zal het een fout teruggeven.

Docker commands list:

van Docker cheat sheet


Docker ps = lijst van active containers
Docker ps -a = lijst van alle containers 
## image 
Docker image list = lijst van alle images
Bouw een Image van een Dockerfile
docker build -t <image_name>
Build an Image from a Dockerfile without the cache
docker build -t <image_name> . –no-cache
List local images
docker images
Delete een Image
docker rmi <image_name>
Delete al de ongebruikte images
docker image prune

General 

Start  docker daemon
docker -d
Voor hulp bij docker en al de sub commando's
docker --help
Display system-wide information
docker inf

Containers

Create and run a container from an image, with a custom name:
docker run --name <container_name> <image_name>
Run a container with and publish a container’s port(s) to the host.
docker run -p <host_port>:<container_port> <image_name>
Run a container in the background
docker run -d <image_name>
Start or stop an existing container:
docker start|stop <container_name> (or <container-id>)
Remove a stopped container:
docker rm <container_name>
Open a shell inside a running container:
docker exec -it <container_name> sh
Fetch and follow the logs of a container:
docker logs -f <container_name>
To inspect a running container:
docker inspect <container_name> (or <container_id>)
To list currently running containers:
docker ps
List all docker containers (running and stopped):
docker ps --all
View resource usage stats
docker container stats



Stappen
Ga naar een github repo .
Open vs code bij clone a github repository geef je de link in 
gebruik of maak de Dockerfile(geen extention) in de folder waar je package.json is 
doe een terminal in die folder open 
command  docker build -t image naam
         docker run -dp <host_port>:<container_port> <image_name>

         docker start|stop <container_name> (or <container-id>)
         docker rm <container_name>

Push image

     docker push docker/naam
rename 
   docker tag naam YOUR-USER-NAME/naam

push again 
   docker push YOUR-USER-NAME/naam

https://www.youtube.com/watch?v=rIrNIzy6U_g&t=20s&ab_channel=Fireship



