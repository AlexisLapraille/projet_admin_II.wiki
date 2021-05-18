# Besoins techniques
Notre client WoodyToys voudrait avoir accès à une adresse mail pour chacun de ses employés(nom.prenom@woodytoys.be), ainsi qu'un accès pour la secrétaire(contact@woodytoys.be) et d'un autre accès vers les commerciaux(b2b@woodytoys.be) (accessible de puis l'intérieur et l'extérieur du réseau).

Les employés de WoodyToys doivent pouvoir accéder à leur mail et envoyer des mail depuis leur mail application. Ils doivent aussi pouvoir joindre le serveur DNS de l'entreprise en externe quand ils sont hors réseau.

besoin :
* un server SMTP
* POP/IMAP
* configurer le SOA externe pour l'envoi de mail

# Identification et comparaison des solutions possibles
## Possibilité pour le serveur SMTP
* Postfix
> est un serveur de messagerie électronique et un logiciel libre développé par Wietse Venema et plusieurs contributeurs. Il se charge de la livraison de courriers électroniques (courriels) et a été conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée que l'historique Sendmail.
* Exim
> est un serveur de messagerie électronique (ou Mail Transfer Agent en anglais) utilisé sur de nombreux systèmes de type UNIX.
* Qmail
> qmail est un serveur de messagerie électronique (Mail Transport Agent) pour Linux et autres dérivés d'Unix, créé par le cryptologue Daniel J. Bernstein. Il permet de mettre en place un service SMTP (Simple Mail Transfert Protocol) permettant l'envoi de courriels.
* Sendmail
> Sendmail est un serveur de messagerie électronique dont le code source est ouvert. Il se charge de la livraison et de l'envoi de courriers électroniques (courriels).
## Possibilité pour le POP/IMAP
* Courier Mail Server
> The Courier Mail Server is a mail transfer agent (MTA) server that provides SMTP, IMAP, POP3, SMAP, webmail, and mailing list services with individual components. It is best known for its IMAP server component.
* Cyrus
> Cyrus IMAP is an email, contacts and calendar server. Cyrus is free and open source.
* Dovecot
> Dovecot est un serveur IMAP et POP3 pour les systèmes d'exploitation Unix et dérivés, conçu avec comme premier but la sécurité. Dovecot est distribué en double licence MIT et LGPL-2.1-only.

## Comparatif pour le serveur SMTP

| Postfix | Exim | Sendmail | Qmail|
|:-:|:-:|:-:|:-:|
| Documentation complète  | Documentation sous forme de pdf | Documentation légère et not friendly  | Documentation légère et not friendly |
| rapide  |  flexibles et robustes | très lent et complexe et maintenance compliqué | efficace |
| Gratuit + Open source |  Gratuit + Open source | Gratuit + Open source | pas Open source |
| sécurisé  | mauvaise sécurité | mauvaise sécurité | sécurisé |
| TOP 4 use  | Top 4 use | Top 4 use | Top 4 use |
## Comparatif pour le POP/IMAP
| Cyrus | Courier Mail Server | Dovecot |
|:-:|:-:|:-:|
| Documentation complète  | Documentation normal | Documentation normale |
| Gratuit + Open source |  Gratuit + Open source  | Gratuit + Open source |
| rapide et efficace | / | moderne |
| sécurisé | / | très sécurisé |


http://irp.nain-t.net/doku.php/200messagerie:030postfix3:start
# Choix, descriptif précis et justification de la solution
## Choix pour le SMTP
Pour ce qui concerne le serveur SMTP nous utiliserons Postfix car ce service est le plus répandu. De plus, la documentation en français nous sera d'une grande utilité surtout qu'il est connu pour être admin friendly. Le fait que le service soit géré par Google nous montre également un certains sérieux dans ce service et il nous assure une certaine qualité. Il est plus lourd que ses concurrents mais la différence n'est pas suffisament grande pour être un réel obstacle. De plus, PostFix est compatible avec le MDA choisi ci dessous.
## Choix pour le POP/IMAP 
Pour ce qui concerne le serveur POP/IMAP nous utiliserons Dovecot car cette un serveur de messagerie open source IMAP et POP3 pour les systèmes de type Linux / UNIX, qui possèdent une grande sécurité (raison recueille de vulnérabilité disponible). Dovecot peut etre utilié dans les petites et grandes installations, ce qui nous arrange bien. Il est rapide, simple à configurer, ne nécessite aucune administration particulière, en plus d'être moderne et de posséder un documentation correct.
# Éléments de configuration

source :
https://fr.wikipedia.org/wiki/Serveur_de_messagerie_%C3%A9lectronique
https://fr.wikipedia.org/wiki/Postfix
https://fr.wikipedia.org/wiki/Exim
https://fr.wikipedia.org/wiki/OpenSMTPD
https://fr.wikipedia.org/wiki/Qmail#:~:text=qmail%20est%20un%20serveur%20de,permettant%20l'envoi%20de%20courriels.
https://fr.wikipedia.org/wiki/Sendmail#:~:text=Sendmail%20est%20un%20serveur%20de,le%20code%20source%20est%20ouvert.
https://en.wikipedia.org/wiki/Courier_Mail_Server
https://www.cyrusimap.org/
https://fr.wikipedia.org/wiki/Dovecot
http://irp.nain-t.net/doku.php/200messagerie:030postfix3:start