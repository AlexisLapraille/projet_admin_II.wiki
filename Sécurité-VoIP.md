# Analyse de la sécurité
## Risques et Vulnérabilités 

Beaucoup des risques et des vulnérabilités liés au VoIP sont des attaques souvent non spécifiques à la téléphonie IP parce que ces attaques peuvent s'adresser à tous les outils informatiques.

- `Téléphone rendu inopérant` : Cette attaque consiste pour un hacker à initier un appel entrant vers le terminal mobile cible, et ce en utilisant un numéro SIP (Session Initiation Protocol) de 1043 caractères. Un tel numéro SIP va occuper tout l’écran de la victime et celle-ci ne pourra pas prendre l’appel ou bien le refuser. Pire, si les appels sont répétés, cela peut bloquer le téléphone quelques minutes, un délai suffisamment important pour qu’un attaquant puisse en toute tranquillité corrompre un compte de messagerie par exemple.

- `Attaques DoS`, Déni de service : Cette attaque a pour but de surcharger le système d'appels. Les hackers mettent en place un processus automatique, qui va appeler sans cesse le système, et raccrocher. La ligne devient trop occupée pour accepter d’autres appels. 

- `Les écoutes non autorisées` : Cette attaque est basée sur le fait qu'un fraudeur va rejoindre un appel non crypté pendant sa transmission, pour pouvoir récupérer des informations. Ce type d’attaque est souvent utilisée pour le vol d’identité : sans cryptage des appels, toutes les informations sensibles sont susceptibles d’être dévoilées, notamment lors des appels du support client (noms, dates de naissance, ...).

- `Les appels spams` : Ce sont des attaques qui effectuent des appels automatiques et lancent un enregistrement lorsque le service concerné décroche.

- `` :

## Contre-mesures possibles
1. Le SBC ou Session Border Controller, permet d’acheminer et de contrôler les communications selon des règles établies en amont. Il gère le trafic, afin qu’il ne soit jamais sur-sollicité. 
2. Crypter les données et les voix des appels VoIP :

    - `TLS` (Transport Layer Security), cela permet de sécuriser le trafic entrant et sortant entre les personnes appelées.

    - `SRTP` (Secure Real-Time Transport Protocol), cela permet de crypter les paquets de données transmis pendant l’appel pour que les fraudeurs ne puissent pas les décrypter.

    - `VPN` (Virtual Private Network), cela permet de fournir un tunnel sécurisé et crypté, qui permet d’envoyer et recevoir de la donnée en toute sécurité.

3. Faire des listes de numéros autorisés ou non. 
4. Le Test de Turing permet aussi d'identifier les appels de personnes réelles et les appels logiciels qui génèrent des spams.


## Contre-mesures mise en place et justifications    
à venir


## Configuration des contre-mesures mises en places
à venir


# Sécurisation du service

## Protection des fichiers des sites web
à venir


## Accessibilité base de données
à venir


## Permission d'accès du serveur web à la base de données
à venir


## Sécurisation des formulaires du site
à venir

###### Les [sources](https://github.com/AlexisLapraille/projet_admin_II/wiki/Bibliographie#s%C3%A9curit%C3%A9-1) pour cette page.