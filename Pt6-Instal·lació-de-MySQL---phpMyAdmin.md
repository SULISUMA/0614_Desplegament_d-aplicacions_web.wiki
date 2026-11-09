# 🐬 Pt6 — Instal·lació de MySQL + phpMyAdmin

## 📖 1. Introducció

En aquesta pràctica he instal·lat MySQL i phpMyAdmin mitjançant Docker Compose.

L'objectiu és desplegar un servidor de bases de dades MySQL, crear una base de dades i administrar-la mitjançant phpMyAdmin, una eina amb interfície web.

A més, he creat una xarxa Docker personalitzada des de Portainer per connectar els contenidors de NGINX, MySQL i phpMyAdmin i permetre la comunicació entre ells.

## 📁 2. Creació del directori de treball

Primer, he creat un directori per guardar els fitxers de configuració de la pràctica:

```
mkdir ~/practica-mysql
```

A continuació, he accedit al directori:

```
cd ~/practica-mysql
```

## ⚙️ 3. Creació del fitxer `docker-compose.yml`

Dins del directori creat anteriorment, he creat el fitxer `docker-compose.yml`:

```
nano docker-compose.yml
```

Hi he afegit la configuració següent:

```
services:
  mysql:
    image: mysql:latest
    container_name: mysql-container
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: [CONTRASENYA]
      MYSQL_DATABASE: my_database
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

En aquesta configuració s'estableix la contrasenya de l'usuari root, es crea automàticament la base de dades `my_database` i es configura un volum persistent per conservar les dades de MySQL.

## 🚀 4. Instal·lació i arrencada de MySQL

Un cop creat el fitxer de configuració, he executat la comanda següent per crear i iniciar el contenidor en segon pla:

```
sudo docker compose up -d
```

Per comprovar que el contenidor s'ha iniciat correctament, he utilitzat:

```
sudo docker ps
```

He comprovat que el contenidor `mysql-container` estava funcionant i que el port 3306 estava publicat.

## 🌐 5. Creació d'una xarxa Docker amb Portainer

Després d'instal·lar MySQL, he accedit a Portainer des del navegador mitjançant:

```
https://192.168.229.131:9443
```

Un cop dins de l'entorn local (`local`), he accedit a l'apartat Networks i he seleccionat Add network per crear una xarxa personalitzada.

He configurat els paràmetres següents:

- Name: xarxa-mysql
- Driver: bridge
- Scope: local

Finalment, he creat la xarxa.

## 🔗 6. Connexió dels contenidors a la xarxa

Per connectar els contenidors a la xarxa creada des de Portainer, he utilitzat la comanda `docker network connect`.

Primer, he connectat el contenidor MySQL:

```
sudo docker network connect xarxa-mysql mysql-container
```

A continuació, he connectat el contenidor NGINX de la pràctica anterior:

```
sudo docker network connect xarxa-mysql nginx-web
```

D'aquesta manera, tots dos contenidors comparteixen la mateixa xarxa Docker.

## 🖥️ 7. Instal·lació de phpMyAdmin

Per instal·lar phpMyAdmin, he creat un segon fitxer Docker Compose independent:

```
nano docker-compose-phpmyadmin.yml
```

Hi he afegit la configuració següent:

```
services:
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin
    restart: always
    environment:
      PMA_HOST: mysql-container
      PMA_PORT: 3306
    ports:
      - "8080:80"
```

En aquesta configuració, `PMA_HOST` indica el nom del contenidor MySQL al qual s'ha de connectar phpMyAdmin, mentre que `PMA_PORT` especifica el port de connexió.

Un cop creat el fitxer, he executat la comanda següent per desplegar el contenidor:

```
sudo docker compose -f docker-compose-phpmyadmin.yml up -d
```

Per comprovar que s'ha iniciat correctament:

```
sudo docker ps
```

## 🔗 8. Connexió de phpMyAdmin a la xarxa

Un cop instal·lat phpMyAdmin, l'he connectat a la mateixa xarxa Docker que MySQL i NGINX:

```
sudo docker network connect xarxa-mysql phpmyadmin
```

Per comprovar que els tres contenidors estaven connectats correctament, he executat:

```
sudo docker network inspect xarxa-mysql
```

He comprovat que apareixien els tres contenidors dins de la xarxa `xarxa-mysql`.

## 🌍 9. Accés a la interfície web de phpMyAdmin

Per accedir a phpMyAdmin, he obert el navegador i he introduït l'adreça següent:

```
http://192.168.229.131:8080
```

Un cop carregada la interfície, he accedit al servidor MySQL utilitzant les dades següents:

- Servidor: mysql-container
- Usuari: root
- Contrasenya: la configurada al Docker Compose.

Després d'iniciar sessió, he comprovat que phpMyAdmin es connectava correctament amb MySQL i que apareixia la base de dades `my_database`, creada durant la instal·lació.

## ✅ 10. Comprovació del funcionament

Per verificar que tots els serveis funcionaven correctament, he executat:

```
sudo docker ps
```

He comprovat que els quatre contenidors estaven en funcionament:

- `mysql-container`
- `phpmyadmin`
- `nginx-web`
- `portainer`

També he verificat la configuració de la xarxa amb:

```
sudo docker network inspect xarxa-mysql
```

Els contenidors connectats a la xarxa tenien les adreces IP següents:

- mysql-container: 172.21.0.2
- nginx-web: 172.21.0.3
- phpmyadmin: 172.21.0.4

## 🎯 11. Resultat final

La instal·lació s'ha completat correctament. MySQL i phpMyAdmin funcionen correctament i comparteixen una xarxa Docker personalitzada amb el contenidor NGINX.

A més, s'ha comprovat l'accés a phpMyAdmin des del navegador i la connexió amb el servidor MySQL, permetent visualitzar i administrar la base de dades `my_database`.

Amb aquesta pràctica he après a desplegar serveis amb Docker Compose, gestionar xarxes Docker des de Portainer i connectar diferents contenidors mitjançant ordres Docker.