# 🐘 Instal·lació i configuració de PHP-FPM amb Docker

## 🎯 Objectiu

L'objectiu d'aquesta pràctica ha estat instal·lar i configurar PHP-FPM mitjançant Docker, integrar-lo amb el servidor web Nginx i preparar l'entorn per poder connectar aplicacions PHP amb una base de dades MySQL.

## 📁 Creació de l'estructura de directoris

Primer, he creat l'estructura de directoris necessària per allotjar els fitxers de PHP:

```bash
sudo mkdir -p /opt/php/src/includes
```

## 📝 Creació del Dockerfile

He creat el fitxer `Dockerfile` dins del directori `/opt/php` per configurar el contenidor PHP-FPM.

```dockerfile
FROM php:8.3-fpm

RUN docker-php-ext-install pdo pdo_mysql mysqli
```

He utilitzat la imatge oficial de PHP 8.3 amb FPM i he instal·lat les extensions necessàries per treballar amb bases de dades MySQL.

## ⚙️ Configuració de Docker Compose

He creat el fitxer `docker-compose.yml` per definir el servei PHP-FPM:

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
    networks:
      - xarxa-mysql

networks:
  xarxa-mysql:
    external: true
```

He configurat el contenidor perquè utilitzi les variables d'entorn del fitxer `.env`, comparteixi els fitxers PHP mitjançant un volum i estigui connectat a la xarxa Docker `xarxa-mysql`.

## 🔐 Configuració de les variables d'entorn

He creat el fitxer `.env` per definir les dades de connexió a la base de dades:

```env
DB_HOST=mysql-container
DB_NAME=my_database
DB_USER=usuario_app
DB_PASS=cambia_esta_contraseña
```

Aquestes variables permeten configurar la connexió amb MySQL sense haver d'escriure directament les credencials dins del codi PHP.

## 🔌 Connexió amb MySQL

He creat el fitxer `bootstrap.php` dins de `src/includes` per establir la connexió amb la base de dades mitjançant PDO:

```php
<?php

$host = getenv('DB_HOST');
$dbname = getenv('DB_NAME');
$user = getenv('DB_USER');
$pass = getenv('DB_PASS');

try {
    $pdo = new PDO(
        "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
        $user,
        $pass
    );

    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

} catch (PDOException $e) {
    die("Error de connexió: " . $e->getMessage());
}
```

He configurat la connexió perquè utilitzi les variables d'entorn i perquè els errors de PDO es gestionin mitjançant excepcions.

## 🚀 Construcció i inici del contenidor

Una vegada configurats tots els fitxers, he construït i iniciat el contenidor PHP-FPM amb:

```bash
cd /opt/php
sudo docker compose up -d --build
```

## 🌐 Integració amb Nginx

He modificat el fitxer `docker-compose.yml` de Nginx per afegir un volum que permeti accedir als fitxers del backend PHP:

```yaml
- ../php/src:/var/www/backend:ro
```

També he configurat el servei Nginx perquè estigui connectat a la xarxa Docker `xarxa-mysql`, permetent la comunicació amb el contenidor PHP-FPM.

## 🔧 Configuració de Nginx

He modificat el fitxer `default.conf` per configurar les peticions a l'API i les peticions PHP:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        alias /var/www/backend/;
        try_files $uri =404;
    }

    location ~ ^/api/(.*\.php)$ {
        fastcgi_pass php-fpm:9000;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME /var/www/backend/$1;
    }
}
```

He configurat Nginx perquè les peticions PHP es dirigeixin al servei PHP-FPM a través del port `9000`.

## 🔄 Reinici dels contenidors

Finalment, he reiniciat el servei Nginx perquè apliqués els canvis de configuració:

```bash
cd /opt/nginx-server
sudo docker compose up -d
```

## ✅ Resultat final

He instal·lat i configurat PHP-FPM amb Docker, he preparat les variables d'entorn per a la connexió amb MySQL i he integrat el servei amb Nginx.

Els contenidors PHP-FPM i Nginx estan en funcionament i connectats a la mateixa xarxa Docker, deixant l'entorn preparat per executar aplicacions PHP.
