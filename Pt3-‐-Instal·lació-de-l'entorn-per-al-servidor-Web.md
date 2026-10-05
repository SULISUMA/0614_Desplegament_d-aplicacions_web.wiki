Pt3 – Instal·lació de l’entorn per al servidor Web
Introducció
En aquesta pràctica he preparat l’entorn necessari per poder treballar amb un servidor web. Per fer-ho, he utilitzat una màquina virtual amb Ubuntu Server 24.04.4 LTS i posteriorment hi he instal·lat Docker, que serà l’eina que utilitzaré per executar el servidor web Nginx.

<h1>Màquina virtual i instal·lació d’Ubuntu Server</h1>
Primer he creat una màquina virtual amb VMware Workstation i hi he instal·lat Ubuntu Server 24.04.4 LTS. Durant la instal·lació he configurat l’usuari didac i el nom de la màquina ubuntuserver.
Un cop instal·lat el sistema, he comprovat que la màquina virtual disposava de connexió a Internet i que funcionava correctament.
Configuració de xarxa
La màquina virtual ha obtingut la IP 192.168.229.131 a través de la interfície de xarxa ens33. Aquesta IP m’ha permès accedir posteriorment al servidor des de l’ordinador principal.
També he comprovat la connexió a Internet mitjançant un ping a Google, obtenint resposta correctament.
Actualització del sistema
Abans d’instal·lar Docker, he actualitzat els paquets del sistema per assegurar-me que Ubuntu estava al dia. He utilitzat les següents ordres:
sudo apt update
sudo apt upgrade -y

Després de l’actualització, he reiniciat la màquina virtual perquè s’apliquessin correctament els canvis.
Instal·lació de Docker
A continuació he instal·lat Docker utilitzant el repositori oficial de Docker. Primer he instal·lat les eines necessàries i he configurat la clau i el repositori oficial.
Finalment, he instal·lat Docker Engine i els complements necessaris, inclòs Docker Compose, amb:
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

Comprovació de Docker
Per comprovar que la instal·lació s’havia realitzat correctament, he consultat la versió de Docker:
sudo docker --version

També he executat el contenidor de prova hello-world:
sudo docker run hello-world

El resultat ha confirmat que Docker estava instal·lat i funcionava correctament.
Connexió mitjançant SSH
Per facilitar el treball amb la màquina virtual, he utilitzat SSH des del meu ordinador principal. D’aquesta manera he pogut connectar-me al servidor Ubuntu mitjançant:
ssh didac@192.168.229.131

Això m’ha permès administrar la màquina virtual directament des de PowerShell.

Conclusió
Amb aquesta pràctica he preparat l’entorn necessari per al desplegament del servidor web. He instal·lat i configurat Ubuntu Server en una màquina virtual i he instal·lat Docker i Docker Compose, comprovant que funcionaven correctament. Aquest entorn és el que he utilitzat posteriorment per instal·lar i executar el servidor web Nginx.