CMS
Content management system. Niet technische mensen kunnen hierdoor de site onderhouden. Waarom cms? Minder bugs, de wereld is testpubliek. gemakkelijk/vlug op te zetten. gebruiker kan zelf aanpassingen doen

SEO
Search engine optimisation metadata en omschrijvingen xml sitemap gemakkelijk inhoud toe te voegen.

XML sitemap structuur zodat browser weet waar hij moet zijn.

## Waarom Drupal
Ik heb Drupal gekozen omdat ik al ervaring heb met Wordpress en zo een nieuw CMS kan leren kennen.

Set up drupal with msql database using docker
yt 
[Drupal installatie met Docker](https://www.youtube.com/watch?v=33K78rUWX0o&t=116s&ab_channel=D4Drupal)

De eerste stap is het opzetten van de mysql database .

Hiervoor gaan we in de [Dockerhub](https://hub.docker.com/) opzoek naar mysql en selecteren we de tag latest

![Schermafbeelding 2024-06-05 155840](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/2eeab5a0-0a98-4f65-82fd-0699f8aa40d5)
![Schermafbeelding 2024-06-05 155927](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/5348510d-becb-46af-810a-bdbfe1debb33)


command
docker run -d --name some-mysql -e MYSQL_ROOT_PASSWORD=my-secret-pw -d mysql:latest
![Schermafbeelding 2024-06-05 161011](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/40687eb8-87a9-4934-82f7-9d468ffbc22e)


Als je nog geen image hebt voor mysql dan gaat deze binnen(pull) gepakt worden
De container wordt opgestart en nu kunnen we drupal gaan opstarten.
Op de dockerhub gaan we drupal zoeken en selecteren.
![Schermafbeelding 2024-06-05 160635](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/f961d18b-25c3-4f8a-9985-9f9f8b0abea0)
Hier selecteren we de link [Github Drupal]( "Supported tags and respective Dockerfile links" at https://github.com/docker-library/docs/tree/master/drupal/README.md⁠)
![Schermafbeelding 2024-06-05 161131](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/c293a0d6-8124-4b6d-a4ab-b4f79bfc9acc)


We gaan bij Supported tags and respective Dockerfile links de link die we nodig hebben kunnen vinden.
-We komen uit op de Github Docker library
![Schermopname (81)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/e8458455-4098-4119-812d-cdae313ae3ba)


Hier gaan we met ctrl+f zoeken naar latest
![Schermopname (82)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/d405c0c6-83d3-4e3f-9537-10d660140f7a)
We voeren de command uit 
![Schermafbeelding 2024-06-05 162556](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/8951ab4f-216e-4b02-b272-5e36401f5fc4)


docker run -d --name drupalcontainer -p 8080:80 --link test-mysql -e MYSQL_USERNAME=root -e MYSQL_PASSWORD=my-secret_pw drupal:latest

De 2containers zijn nu aan het runnen
![Schermafbeelding 2024-06-05 162616](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/5fee1f4e-0193-4a3a-b152-83678eb5ae66)

In docker desktop kunnen we ze ook zien en door op de poort van de drupal container te clicken kan je naar de setup van de site gaan
![Schermafbeelding 2024-06-05 162825](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/f58899f1-9a6e-44db-98ee-dfd44b25d4f7)

![Schermafbeelding 2024-06-05 162907](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/e58554e0-7eca-4706-b79a-b0903ba285ef)
Kies de gewenste taal
![Schermafbeelding 2024-06-05 162907](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/815211b2-01f5-4766-8bfe-fa4241b3d1dc)
Selecteer de gewenste profiel setup
![Schermafbeelding 2024-06-05 163006](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/de83fbc2-aad4-4bfd-95c6-8b1429969925)
Doe de database configuratie
![Schermafbeelding 2024-06-05 163332](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/374da175-0837-4c41-922e-6141ee4a53cc)

bij de advanced options de sql container als host zetten
![Schermafbeelding 2024-06-05 163447](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/b2e9b2e7-7b49-4751-8f47-441d001f9b0b)

Nu start de installatie van de site
![Schermafbeelding 2024-06-05 163514](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/f6c25cce-a873-4f08-ad4e-fddbe38ca497)

Doe de configuratie van de site. Je kan als mail een dummy mail gebruiken
![Schermafbeelding 2024-06-05 163951](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/41378db5-a247-4561-bfcb-59143e7177d9)
![Schermafbeelding 2024-06-05 164039](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/60cc7a4f-5ee7-4804-bcf2-e73cd5b12cf4)
![Schermafbeelding 2024-06-05 164123](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/64a2649a-1e22-400b-a06c-5d2bf0068078)

Site is klaar om bewerkt te worden
![Schermopname (84)](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/ec93db92-2ff9-4739-958b-7ef277617dba)

![Schermafbeelding 2024-06-05 164859](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/092e5a6c-0d57-4d66-8bf2-8393290200f3)

![Schermafbeelding 2024-06-05 164914](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/9361703b-21d5-40f5-8052-9ef3643420ea)

Bij structure ga je naar content types
![Schermafbeelding 2024-06-06 101649](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/649692a6-4e80-40da-9555-d3ba4393a840)

Hier kan je een type toevoegen met naar CV

![Schermafbeelding 2024-06-06 101909](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/ad244b0c-37c1-4418-8ce6-c78a14fa5f0c)


![Schermafbeelding 2024-06-06 101928](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/6511fe13-e4c7-4afd-9820-7e2cb3be87be)


![Schermafbeelding 2024-06-06 101947](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/fc90308d-8c19-457f-a239-0b18e298d2fb)


Dan kun je beginnen met de content te schrijven
![Schermafbeelding 2024-06-06 103554](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/bff91c9e-69ae-4d56-9ca5-83502d8998b1)

Nu kan je nog verder werken en toevoegen wat je nog nodig hebt

![Schermafbeelding 2024-06-06 105048](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/b7ff2922-f079-420c-bf58-0b645f252d23)

![Schermafbeelding 2024-06-06 105106](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/9df679d7-60f5-412e-99f7-632afb2452cd)

![Schermafbeelding 2024-06-06 105802](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/062cbef5-060c-4464-9a5a-089f7cc020a5)


Je kan je cv ook uploaden 

![Schermafbeelding 2024-06-06 105613](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/451673c0-8fe2-427d-9fa6-88c4fb68da1e)

![Schermafbeelding 2024-06-06 105353](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/219ef5a0-7997-4cd6-907d-6de1f79590eb)
![Schermafbeelding 2024-06-06 105433](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/b8a84652-11ca-42d0-910c-e1f191f61b15)
![Schermafbeelding 2024-06-06 105802](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/062cbef5-060c-4464-9a5a-089f7cc020a5)

Of een foto
![Schermafbeelding 2024-06-06 110401](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/6b56509b-7184-41c3-a10c-534bc8dcd3f4)



![image](https://github.com/GlupekEJ/it-landscape-project/assets/160125820/3db8ae30-51ea-4079-b18b-d52396558bae)









CMS types
WCMS CCMS ECM DAM DMS