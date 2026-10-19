
# 🐳 Pt4 — Instal·lació del servidor web Nginx

## 📖 1. Introducció

En aquesta pràctica he instal·lat i executat un servidor web Nginx utilitzant Docker Compose a la màquina virtual Ubuntu Server preparada a la pràctica anterior.

Nginx és un servidor web que permet servir pàgines web mitjançant els protocols HTTP i HTTPS. Amb Docker, puc executar-lo dins d'un contenidor sense haver d'instal·lar-lo directament al sistema operatiu.

## 📁 2. Creació del directori de treball

Primer, he creat el directori on guardaré els fitxers de configuració del servidor web:

```bash
sudo mkdir -p /opt/nginx-server
```

Després, he accedit al directori:

```bash
cd /opt/nginx-server
```

A continuació, he creat la carpeta `html`, on es guardaran els fitxers de la pàgina web:

```bash
mkdir -p html
```

## ⚙️ 3. Creació del fitxer docker-compose.yml

Dins del directori `/opt/nginx-server`, he creat el fitxer `docker-compose.yml` amb la configuració del servei Nginx.

El contingut del fitxer és el següent:

```yaml
services:
  web:
    image: nginx:latest
    container_name: nginx-web
    ports:
      - "80:80"
      - "443:443"
    restart: always
    volumes:
      - ./html:/usr/share/nginx/html
```

### 🔍 Explicació de la configuració

- **`services:`** defineix els serveis que s'executaran amb Docker Compose.
- **`web:`** és el nom assignat al servei Nginx.
- **`image: nginx:latest`** indica que s'utilitzarà la imatge de Nginx disponible a Docker Hub amb l'etiqueta `latest`.
- **`container_name: nginx-web`** assigna un nom fix al contenidor.
- **`ports:`** publica els ports del contenidor a la màquina host:
  - `80:80`: permet accedir al servidor mitjançant HTTP.
  - `443:443`: publica el port destinat a HTTPS.
- **`restart: always`** configura el reinici automàtic del contenidor quan Docker l'hagi d'iniciar de nou.
- **`volumes:`** connecta la carpeta local `html` amb la carpeta `/usr/share/nginx/html` del contenidor, on Nginx serveix els fitxers web.

D'aquesta manera, els fitxers de la pàgina web es conserven a la màquina host i no depenen del cicle de vida del contenidor.

## 🔐 4. Configuració dels permisos

Per poder gestionar els fitxers de la carpeta `html` amb el meu usuari, he configurat els permisos del directori:

```bash
sudo chown -R didac:didac /opt/nginx-server/html
```

Aquesta comanda assigna recursivament la propietat de la carpeta i dels fitxers que contingui a l'usuari `didac` i al seu grup.

## 🚀 5. Arrencada del servidor web

Un cop creat el fitxer de configuració, he executat la comanda següent des del directori `/opt/nginx-server`:

```bash
sudo docker compose up -d
```

Aquesta comanda descarrega la imatge de Nginx si encara no està disponible, crea el contenidor i l'executa en segon pla.

## ✅ 6. Comprovació del funcionament

Per comprovar que el contenidor s'havia iniciat correctament, he executat:

```bash
sudo docker ps
```

A la llista de contenidors he comprovat que `nginx-web` apareixia en execució.

També he pogut accedir al servidor web des del navegador mitjançant la IP de la màquina virtual:

```text
http://192.168.229.131
```

La carpeta local `html` està vinculada al directori de contingut web de Nginx, de manera que els fitxers que s'hi guardin es poden servir des del contenidor.

## 🎯 7. Resultat final

La instal·lació de Nginx amb Docker Compose ha permès executar un servidor web dins d'un contenidor a la màquina virtual Ubuntu Server.

He configurat els ports d'accés, el reinici automàtic i el volum per als fitxers web. Aquest entorn també m'ha servit posteriorment per continuar treballant amb Docker i instal·lar Portainer a la pràctica següent.
