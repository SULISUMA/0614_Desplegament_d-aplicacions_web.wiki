<h2>Introducció i Màquina virtual</h2>

<p>En aquesta pràctica he preparat un entorn per poder treballar amb un servidor web. Per fer-ho, he utilitzat una màquina virtual en VMware amb Ubuntu Server 24.04.4 LTS on l'hi he instal·lat Docker, que es l'eina que he utilitzat per executar el servidor web Nginx.</p>

<p>Durant la instal·lació he configurat la màquina amb l’usuari "didac" i el nom de la màquina "ubuntuserver". Un cop instal·lat el sistema, he comprovat que la màquina virtual disposava de connexió a Internet i que funcionava correctament.</p>

<h2>Configuració de xarxa</h2>

<p>L'hi he posat a la màquina la IP "192.168.229.131" a través de la interfície de xarxa ens33. Aquesta IP es la que he utilitzat al servidor des de l’ordinador principal.</p>

<p>A mes, tambe he comprovat que la connexió a Internet sigui estable i activa mitjançant un ping a Google.</p>

<h2>Actualització del sistema</h2>

<p>Abans d’instal·lar Docker, he actualitzat els paquets del sistema per assegurar-me que Ubuntu estava al dia.</p>
<p>He utilitzat les següents ordres:</p>

```bash
sudo apt update
sudo apt upgrade -y
```

<p>Després de l’actualització, he reiniciat la màquina perquè s’apliquessin els canvis.</p>

<h2>Instal·lació de Docker</h2>

<p>Després he instal·lat Docker utilitzant el repositori oficial de Docker, on he instal·lat les eines necessàries i he configurat la clau i el repositori oficial. Finalment, he instal·lat Docker Engine i els complements necessaris, inclòs Docker Compose, amb:</p>

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

<h2>Comprovació de Docker</h2>

<p>Per comprovar que la instal·lació s’havia realitzat correctament, he consultat la versió de Docker:</p>

```bash
sudo docker --version
```

<p>També he executat el contenidor de prova hello-world com a meme:</p>

```bash
sudo docker run hello-world
```

<p>El resultat m'ha confirmat que Docker estava ben instal·lat i que funcionava correctament.</p>

<h2>Connexió mitjançant SSH</h2>

<p>Per facilitar el treball amb la màquina virtual, he utilitzat SSH des del meu ordinador principal. D’aquesta manera he pogut connectar-me al servidor Ubuntu mitjançant:</p>

```bash
ssh [didac@192.168.229.131](mailto:didac@192.168.229.131)
```

<p>Això m’ha permès administrar la màquina virtual directament des de PowerShell, ja que desde aqui estic més a gust i m'agrada més.</p>

<h2>Conclusió</h2>

<p>Amb aquesta pràctica he creat un entorn per l'assignatura de desplegament d'aplicacions webs. He instal·lat i configurat Ubuntu Server en una màquina virtual i he instal·lat Docker i Docker Compose, comprovant que funcionaven correctament. Aquest entorn és el que he utilitzat posteriorment en la pt4 per instal·lar i executar el servidor web amb Nginx.</p>