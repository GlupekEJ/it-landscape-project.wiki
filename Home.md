Welcome to the it-landscape-project wiki!
Docker is een computerprogramma om het bestandssysteem van de computer te virtualiseren. Docker wordt gebruikt om softwarepakketten uit te voeren die 'containers' worden genoemd.

Docker image
Een Docker image is een uitvoerbaar pakket software dat alle broncode, dependencies en tools bevat die nodig zijn om een applicatie te draaien. Images zijn alleen-lezen templates die instructies geven voor het maken van een container.

Je kunt Docker images beter begrijpen door ze te zien als blauwdrukken. Ze bevatten snapshots van wat een container zal bevatten als hij draait.

In een image zijn er meerdere gestapelde lagen. Als je bijvoorbeeld een webserver image wilt bouwen, kun je eerst [Ubuntu Linux](https://kinsta.com/knowledgebase/check-ubuntu-version/) opnemen. Vervolgens kun je er een laag Apache en [PHP codering](https://kinsta.com/nl/blog/php-testtools/) overheen leggen.

Bij het maken van een Docker image kun je het beste de meest variabele lagen hoger in de stack plaatsen. Als je dan een verandering moet aanbrengen, hoef je niet de hele image opnieuw te bouwen.

Docker container
Zoals we eerder bespraken, zijn containers vitale onderdelen van Docker. Eenvoudig gezegd is een Docker container een geïsoleerde ruimte voor een applicatie om te draaien zonder de rest van het systeem te beïnvloeden. Deze eenheid van software verpakt alle code en dependencies, zodat die gemakkelijk van de ene applicatie naar de andere kan worden overgezet.

Hier zijn enkele voordelen van het gebruik van Docker containers:

Standaard: Hoewel containers al tientallen jaren bestaan, heeft Docker de industriestandaard voor het gebruik ervan gecreëerd. Docker containers zijn ongelooflijk draagbaar en gemakkelijk te gebruiken.
Lichtgewicht: Omdat containers de kernel van het OS delen, heb je niet voor elke applicatie een ander OS nodig. Daardoor kan je app efficiënter draaien en server- en licentiekosten verlagen.
Veilig: In tegenstelling tot VM’s isoleren containers applicaties, waardoor ze [veiliger](https://kinsta.com/nl/blog/website-beveiligingscheck/) zijn. Met Docker hebben je containers standaard isolatiemogelijkheden.
Uiteindelijk bieden Docker containers meer voordelen dan VM’s. Hoewel ze resources op een vergelijkbare manier isoleren en toewijzen, zijn containers meestal draagbaarder, efficiënter en veiliger.

Docker Compose
[Docker Compose](https://docs.docker.com/compose/) is een tool dat is ontworpen om meerdere containers als een enkele dienst te draaien. Als je applicatie zowel [NGINX](https://kinsta.com/nl/kennisbank/wat-is-nginx/) als [MySQL](https://kinsta.com/nl/kennisbank/wat-is-mysql/) nodig heeft, kun je met Docker Compose één bestand maken dat beide containers start. Hierdoor hoef je niet elke container afzonderlijk te starten.

Hier zijn de drie basisstappen bij het gebruik van Docker Compose:

Maak een Dockerfile om de omgeving van de applicatie te definiëren, zodat die gereproduceerd kan worden.
Definieer elk van de diensten van je applicatie in een docker-compose.yml bestand zodat ze in een geïsoleerde omgeving kunnen draaien.
Gebruik het Docker Compose commando om je applicatie te starten en te draaien.
In wezen zorgt Docker Compose ervoor dat meerdere containers geïsoleerd kunnen draaien. Ze kunnen echter met elkaar communiceren als dat nodig is.

Compose kan je bijvoorbeeld helpen om de dienstafhankelijkheden van je applicatie, zoals databases, caches of [web service API’s](https://kinsta.com/nl/blog/performance-api/), aan te maken en te configureren.

Dockerfile
Een Dockerfile is een tekstdocument met instructies voor het bouwen van Docker images. Door dit bestand te lezen zal Docker automatisch nieuwe images bouwen.

Het commando docker build maakt een image van een Dockerfile en een context. Deze context is een verzameling bestanden die in een opgegeven pad of [URL](https://kinsta.com/nl/kennisbank/wat-is-een-url/) ligt.

Voer eerst het volgende commando in:

docker build
Dit stuurt de hele context naar de Docker daemon. Om naar een Dockerfile in je bestandssysteem te wijzen, gebruik je dit commando:

docker build -f /path/to/a/Dockerfile
Als de build succesvol is, kun je een repository en tag opgeven waar je de nieuwe image wilt opslaan:

docker build -t shykes/myapp
Dan zal de Docker daemon een validatie van het Dockerbestand uitvoeren. Als er een probleem is met de syntaxis, zal het een fout teruggeven.

Docker commands list:

from Docker cheat sheet


Docker ps = lijst van active containers
Docker ps -a = lijst van alle containers 
## image 
Docker image list = list all images
Build an Image from a Dockerfile
docker build -t <image_name>
Build an Image from a Dockerfile without the cache
docker build -t <image_name> . –no-cache
List local images
docker images
Delete an Image
docker rmi <image_name>
Remove all unused images
docker image prune

General 

Start the docker daemon
docker -d
Get help with Docker. Can also use –help on all subcommands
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



# CMS
Content management system.
Niet technische mensen kunnen hierdoor de site onderhouden.
Waarom cms?
minder bugs.
wereld is testpubliek.
gemakkelijk/vlug op te zetten.
gebruiker kan zelf aanpassingen doen


## SEO
search engine optimisation
metadata en omschrijvingen
xml sitemap 
gemakkelijk inhoud toe te voegen 


XML sitemap
structuur zodat browser weet waar hij moet zijn.

# Set up drupal with msql database using docker
docker run --name some-mysql -e MYSQL_ROOT_PASSWORD=my-secret-pw -d mysql:latest

docker run -d --name drupalcontainer -p 8080:80 --link test-mysql -e MYSQL_USERNAME=root -e MYSQL_PASSWORD=my-secret_pw drupal:latest

bij de setup de sql container als host zetten



## CMS types
WCMS
CCMS
ECM
DAM
DMS





         



