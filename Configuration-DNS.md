
# Etat de fonctionnement

Toutes les fonctionnalités ont été configurées (cfr [Eléments de configurations](https://github.com/AlexisLapraille/projet_admin_II/wiki/Analyse-DNS#el%C3%A9ments-de-configuration)).
## Les commandes utilisé pour faire fonctionner et démarrer le service
vous trouverez toutes les commandes dans ce fichier [ReadMe](https://github.com/AlexisLapraille/projet_admin_II/blob/main/Louis/BIND9/README.md)

### Voici les fonctionnalités qui fonctionnent :
#### 1. Création d'un DockerFile
- Donner la version d'Ubuntu
- Installer Bind9 et les outils DNS
- Copier des fichiers de configuration dans le répertoire
- Ouvrir le port 53 en UDP/TCP
- Lancer le service

![image](https://user-images.githubusercontent.com/64017390/117952397-6d0a2a80-b315-11eb-9c04-f09765581d2d.png)

#### 2. Installer Bind9
- `RUN apt-get install -y bind9`
- `RUN apt-get install -y dnsutils`
- `RUN apt-get install -y bind9utils`
- `RUN apt-get install -y bind9-doc`


#### 3. Création du fichier db.m1-4.ephec-ti.be
- Ajout du NS --> ns      IN     A        135.125.101.243
- Ajout du serveur web --> www     IN     A        135.125.101.243
- Ajout du serveur mail --> mail   IN     A         135.125.101.243

#### 4. Modification du fichier named.conf.local
- Ajout de la zone "m1-4.ephec-ti.be"

![image](https://user-images.githubusercontent.com/64017390/117950372-67134a00-b313-11eb-829f-eb3d411b04f5.png)

 
# Fichiers de configuration
### Organisation des fichiers
- `named.conf.log` : Fichier contenant les paramètres des logs. Tous les fichiers se trouvent dans le "/etc/bind/"
- `named.conf` : C'est le fichier principal contenant tous les fichiers de configuration secondaire.
- `db.m1-4.ephec-ti.be` : Ficher contenant les RR de la zone `m1-4.ephec-ti.be`.
- `named.conf.default-zones` : Fichier contenant la configuration des zones par défaut.
- `named.conf.options` : Fichier contenant les options de Bind.
- `named.conf.local` : Fichier contenant l'enregistrement de la zone `m1-4.ephec-ti.be`.

#### Fichiers de zones
Le fichier de zone se trouve dans le répertoire "/etc/bind/zones/" pour rassembler tous les fichiers de zones dans un seul et même répertoire.
Ce fichier permettra au serveur DNS de traduire un nom d'hôte qui se trouve dans sa zone en adresse IP.

### network

![image](https://github.com/AlexisLapraille/projet_admin_II/blob/main/images/dmz.PNG)


Statue : finalisé
