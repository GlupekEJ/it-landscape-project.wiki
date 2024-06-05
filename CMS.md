CMS
Content management system. Niet technische mensen kunnen hierdoor de site onderhouden. Waarom cms? Minder bugs, de wereld is testpubliek. gemakkelijk/vlug op te zetten. gebruiker kan zelf aanpassingen doen

SEO
Search engine optimisation metadata en omschrijvingen xml sitemap gemakkelijk inhoud toe te voegen.

XML sitemap structuur zodat browser weet waar hij moet zijn.

Set up drupal with msql database using docker
yt 
[Drupal installatie met Docker](https://www.youtube.com/watch?v=33K78rUWX0o&t=116s&ab_channel=D4Drupal)

docker run --name some-mysql -e MYSQL_ROOT_PASSWORD=my-secret-pw -d mysql:latest

docker run -d --name drupalcontainer -p 8080:80 --link test-mysql -e MYSQL_USERNAME=root -e MYSQL_PASSWORD=my-secret_pw drupal:latest

bij de setup de sql container als host zetten

CMS types
WCMS CCMS ECM DAM DMS