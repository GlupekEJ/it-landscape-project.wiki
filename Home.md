# Welcome to the it-landscape-project wiki!
##  Wat is docker
Docker is een computerprogramma waarmee je heel vlug applicaties kunt bouwen, testen en deployen.
Het is makkelijk schaalbaar en heel betrouwbaar.
 Docker wordt gebruikt om softwarepakketten uit te voeren die 'containers' worden genoemd.
Met Docker gaan je applicaties overal op de zelfde manier runnen, waardoor het niet uitmaakt op welk systeem je het gaat runnen , het is system agnostic.

## Geschiedenis
De initiële open-source release van Docker was in Maart 2013, door Solomon Hykes.


## Docker image
Een Docker image is een uitvoerbaar pakket software dat alle broncode, dependencies en tools bevat die nodig zijn om een applicatie te draaien. Images zijn alleen-lezen templates die instructies geven voor het maken van een container.

Je kunt Docker images beter begrijpen door ze te zien als blauwdrukken. Ze bevatten snapshots van wat een container zal bevatten als hij draait.

In een image zijn er meerdere gestapelde lagen. Als je bijvoorbeeld een webserver image wilt bouwen, kun je eerst [Ubuntu Linux](https://kinsta.com/knowledgebase/check-ubuntu-version/) opnemen. Vervolgens kun je er een laag Apache en [PHP codering](https://kinsta.com/nl/blog/php-testtools/) overheen leggen.

Bij het maken van een Docker image kun je het beste de meest variabele lagen hoger in de stack plaatsen. Als je dan een verandering moet aanbrengen, hoef je niet de hele image opnieuw te bouwen.

## Docker container


Hier zijn enkele voordelen van het gebruik van Docker containers:



## Docker Compose
Met Docker Compose kun je multi-container applicaties runnen, waardoor het een heel handige manier is om sites op te zetten, door een command in te geven maak en start je al de services in je configuration file. 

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



