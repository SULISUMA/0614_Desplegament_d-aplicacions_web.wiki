# 🛠️ Pt5 — Instal·lació de Portainer

## 📖 1. Introducció

En aquesta pràctica he instal·lat **Portainer**, una eina amb interfície web que permet gestionar de manera visual els contenidors, les imatges, els volums i les xarxes de Docker.

La instal·lació s'ha realitzat a la màquina virtual Ubuntu Server utilitzada en les pràctiques anteriors, mitjançant Docker Compose.

## 📁 2. Creació del directori de treball

Primer, he creat el directori on es guardarà el fitxer de configuració de Portainer:

```bash
sudo mkdir -p /opt/portainer
```

A continuació, he accedit al directori:

```bash
cd /opt/portainer
```

## ⚙️ 3. Creació del fitxer `docker-compose.yml`

Dins del directori `/opt/portainer`, he creat el fitxer `docker-compose.yml` amb la configuració següent:

```yaml
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: always
    ports:
      - "9443:9443"
      - "8000:8000"
      - "9000:9000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
    driver: local
```

## 🚀 4. Instal·lació i arrencada de Portainer

Un cop creat el fitxer de configuració, he executat la comanda següent per crear i iniciar el contenidor en segon pla:

```bash
sudo docker compose up -d
```

Per comprovar que el contenidor s'ha iniciat correctament, he utilitzat:

```bash
sudo docker ps
```

## 🌐 5. Accés a la interfície web

Per accedir a Portainer, he obert el navegador i he introduït l'adreça següent:

```text
https://192.168.229.131:9443
```

En el primer accés, Portainer demana completar la configuració inicial. Per obtenir el token de configuració, he executat aquesta comanda al terminal:

```bash
sudo docker logs portainer 2>&1 | grep setup_token
```

Un cop obtingut el token, he continuat amb la configuració inicial des del navegador.

## ✅ 6. Comprovació del funcionament

Després de completar la configuració, he accedit a l'entorn local de Docker des de la interfície web de Portainer.

He comprovat que es podien visualitzar els contenidors existents, inclosos el servidor web **Nginx** de la pràctica anterior i el mateix contenidor de Portainer.

## 🎯 7. Resultat final

La instal·lació s'ha completat correctament. Portainer permet gestionar visualment els recursos de Docker des del navegador, facilitant l'administració dels contenidors sense haver d'utilitzar exclusivament el terminal.

<img width="1920" height="1020" alt="Captura de pantalla 2026-10-19 160623" src="https://github.com/user-attachments/assets/f5e7acb6-78c5-49d6-90e5-325195fd6afc" />
