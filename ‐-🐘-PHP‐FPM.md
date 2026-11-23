# Instal·lació i configuració de PHP-FPM amb Docker

## Objectiu

En aquesta pràctica he instal·lat i configurat un servidor PHP-FPM amb Docker, de manera que Nginx pugui processar les peticions PHP mitjançant FastCGI. També he configurat la comunicació entre els contenidors i he preparat l'estructura de directoris necessària per separar el frontend del backend.

## 1. Creació de l'estructura de directoris

Primer, he accedit al directori `/opt` del servidor Ubuntu i he creat l'estructura de carpetes necessària per al servidor PHP.

```bash
sudo mkdir -p /opt/php/src/includes
```

He creat la següent estructura de directoris:

```text
/opt/php
├── docker-compose.yml
├── Dockerfile
├── .env
└── src
    └── includes
```

La carpeta `src` conté el codi PHP del backend, mentre que `includes` està destinada a guardar fitxers PHP reutilitzables.

## 2. Configuració de les variables d'entorn

He creat el fitxer `.env` per definir les dades de connexió amb la base de dades MySQL.

```bash
sudo nano /opt/php/.env
```

Dins del fitxer he configurat les següents variables:

```env
DB_HOST=mysql-container
DB_NAME=my_database
DB_USER=usuario_app
DB_PASS=cambia_esta_contraseña
```

Aquestes variables permeten que el backend PHP utilitzi les dades de connexió sense haver-les d'escriure directament al codi.

## 3. Creació del Dockerfile

A continuació, he creat el fitxer `Dockerfile`, que serveix per construir la imatge del contenidor PHP amb les extensions necessàries.

```bash
sudo nano /opt/php/Dockerfile
```

El seu contingut és:

```dockerfile
FROM php:8.3-fpm

RUN docker-php-ext-install pdo pdo_mysql mysqli
```

He utilitzat la imatge `php:8.3-fpm`, que incorpora PHP-FPM, i he instal·lat les extensions `PDO`, `pdo_mysql` i `mysqli`, necessàries per treballar amb bases de dades MySQL.

## 4. Configuració de Docker Compose

He creat el fitxer `docker-compose.yml` per definir el servei PHP-FPM.

```bash
sudo nano /opt/php/docker-compose.yml
```

La configuració utilitzada és:

```yaml
services:
  php:
    build:
      context: .
    container_name: php-fpm
    restart: always
    env_file:
      - .env
    volumes:
      - ./src:/var/www/backend
```

Aquesta configuració permet construir el contenidor a partir del Dockerfile, assignar-li el nom `php-fpm`, carregar les variables d'entorn del fitxer `.env` i compartir la carpeta del backend amb el contenidor.

## 5. Construcció i inici del contenidor PHP

Per construir la imatge i iniciar el contenidor, he executat:

```bash
cd /opt/php
sudo docker compose up -d --build
```

Docker ha construït la imatge de PHP amb les extensions necessàries i ha iniciat el contenidor `php-fpm`.

Per comprovar que el contenidor estava funcionant, he utilitzat:

```bash
sudo docker ps
```

## 6. Configuració de la xarxa Docker

Perquè PHP-FPM es pugui comunicar amb Nginx i MySQL, he comprovat la xarxa Docker existent:

```bash
sudo docker network ls
```

També he inspeccionat la xarxa `xarxa-mysql`:

```bash
sudo docker network inspect xarxa-mysql
```

He comprovat que els contenidors `nginx-web`, `phpmyadmin` i `mysql-container` ja estaven connectats a aquesta xarxa.

## 7. Configuració de Nginx

Per permetre que Nginx accedeixi als fitxers del backend PHP, he modificat el seu fitxer `docker-compose.yml`.

```bash
sudo nano /opt/nginx-server/docker-compose.yml
```

He afegit el volum que comparteix els fitxers PHP amb Nginx:

```yaml
- ../php/src:/var/www/backend:ro
```

També he afegit la xarxa `xarxa-mysql` a la configuració:

```yaml
networks:
  - xarxa-mysql

networks:
  xarxa-mysql:
    external: true
```

D'aquesta manera, Nginx i PHP-FPM comparteixen la mateixa xarxa Docker i poden comunicar-se entre ells.

## 8. Configuració de Nginx per executar PHP

He modificat el fitxer de configuració `default.conf` de Nginx:

```bash
sudo nano /opt/nginx-server/default.conf
```

He configurat Nginx perquè serveixi els fitxers HTML i redirigeixi les peticions PHP cap al contenidor PHP-FPM mitjançant FastCGI.

La configuració inclou:

- La definició del servidor que escolta al port 80.
- El directori arrel del frontend.
- La configuració per servir els fitxers estàtics.
- La ruta `/api/` per accedir al backend.
- La configuració `fastcgi_pass php-fpm:9000` per enviar les peticions PHP al contenidor PHP-FPM.

## 9. Reinici dels contenidors

Finalment, he reiniciat el servei Nginx perquè carregués els nous canvis de configuració.

```bash
cd /opt/nginx-server
sudo docker compose up -d
```

Durant el procés he detectat que Nginx no podia trobar el contenidor `php-fpm`. He solucionat el problema afegint Nginx a la xarxa `xarxa-mysql` i tornant a iniciar el contenidor.

## Resultat final

Una vegada finalitzada la configuració, he comprovat amb `docker ps` que tots els contenidors estaven funcionant correctament.

Els contenidors que formen part de l'entorn són:

- **nginx-web:** servidor web encarregat de servir el frontend i gestionar les peticions.
- **php-fpm:** servidor PHP encarregat de processar el codi PHP.
- **mysql-container:** servidor de base de dades MySQL.
- **phpmyadmin:** interfície web per administrar la base de dades.
- **portainer:** eina per gestionar els contenidors Docker.

Amb aquesta pràctica he configurat un entorn Docker en què Nginx es pot comunicar amb PHP-FPM per processar les peticions PHP, mantenint separats el frontend, el backend i la base de dades.
