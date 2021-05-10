# Besoins techniques
L'entreprise WoodyToys voudrait avoir accès à une adresse mail pour chacun de ses employés(nom.prenom@woodytoys.be), une pour la secrétaire(contact@woodytoys.be) et une redirigée vers les commerciaux(b2b@woodytoys.be). Cette adresse mail sera accessible à l'intérieur comme à l'extérieur du réseau de l'entreprise.
Il faut donc :

a faire

* un server SMTP
* POP/IMAP
* configurer le SOA externe pour l'envoi de mail
# Identification et comparaison des solutions possibles
## Possibilité pour le serveur SMTP
* Postfix
* Exim
* OpenSMTPD
* Qmail
* Sendmail

## Possibilité pour le POP/IMAP
* Courier Mail Server
* Cyrus
* Dovecot

## Comparatif pour le serveur SMTP
## Comparatif pour le POP/IMAP
# Choix, descriptif précis et justification de la solution
## Choix pour le SMTP
Postfix
## Choix pour le POP/IMAP 
Cyrus

# Éléments de configuration


src = https://fr.wikipedia.org/wiki/Serveur_de_messagerie_%C3%A9lectronique
