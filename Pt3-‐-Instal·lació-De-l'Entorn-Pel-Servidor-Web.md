
# 🖥️ Pt3 — Instal·lació de l'entorn per al servidor web

## 📖 1. Introducció i màquina virtual

En aquesta pràctica he preparat un entorn per treballar amb un servidor web. Per fer-ho, he utilitzat una màquina virtual a VMware amb **Ubuntu Server 24.04.4 LTS**, on he instal·lat Docker per executar contenidors, com el servidor web Nginx.

Durant la instal·lació he configurat l'usuari `didac` i el nom de la màquina `ubuntuserver`. Un cop instal·lat el sistema, he comprovat que la màquina virtual disposava de connexió a Internet.

## 🌐 2. Configuració de xarxa

He configurat la màquina virtual amb l'adreça IP `192.168.229.131` a través de la interfície de xarxa `ens33`. Aquesta adreça m'ha permès accedir al servidor des de l'ordinador principal.

També he comprovat que la connexió a Internet funcionés correctament mitjançant una prova de connectivitat amb `ping`.

## 🔄 3. Actualització del sistema

Abans d'instal·lar Docker, he actualitzat els paquets del sistema per assegurar-me que Ubuntu estigués al dia.

He executat les ordres següents:

```bash
sudo apt update
sudo apt upgrade -y
```

Després de l'actualització, he reiniciat la màquina virtual perquè s'apliquessin els canvis necessaris.

## 🐳 4. Instal·lació de Docker

He instal·lat Docker Engine mitjançant el repositori oficial de Docker, configurant prèviament la clau i el repositori corresponents.

Finalment, he instal·lat Docker i els complements necessaris, inclòs el connector de Docker Compose:

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

## ✅ 5. Comprovació de Docker

Per comprovar que la instal·lació s'havia realitzat correctament, he consultat la versió de Docker:

```bash
sudo docker --version
```

També he executat el contenidor de prova `hello-world`:

```bash
sudo docker run hello-world
```

El missatge de confirmació que mostra aquest contenidor m'ha permès comprovar que Docker estava instal·lat i funcionava correctament.

## 🔐 6. Connexió mitjançant SSH

Per facilitar l'administració de la màquina virtual, m'he connectat al servidor Ubuntu des del PowerShell de Windows mitjançant SSH.

He utilitzat la comanda següent:

```bash
ssh didac@192.168.229.131
```

Aquesta connexió m'ha permès executar les comandes directament des de l'ordinador principal, sense haver de treballar contínuament des de la consola de la màquina virtual.

## 🎯 7. Resultat final

Amb aquesta pràctica he preparat l'entorn necessari per a l'assignatura de desplegament d'aplicacions web. He configurat Ubuntu Server en una màquina virtual, he instal·lat Docker i Docker Compose i n'he comprovat el funcionament.

Aquest entorn m'ha servit posteriorment per instal·lar i executar el servidor web Nginx a la pràctica següent.
