# Besoins techniques

Au niveau des employés, il est intéressant que vous proposiez un plan
d’adressage IP, mais il ne vous est pas demandé de gérer la configuration IP
des postes fixes et du réseau Wifi. Vous pourrez utiliser des IPs fixes pour implémenter l’adressage. Il faut cependant vous assurer que les postes puissent
bénéficier d’un accès aux services internes et externes (résolution DNS, services web). Il vous est demandé de ne pas vous reposer sur les services de
résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. Un contrôle du traffic Web généré par les employés est souhaitable.
Il peut en outre être intéressant de réfléchir à la gestion des identités des
employés pour l’utilisation des services internes.

# Identification et comparaison des solutions possibles

2.1 Connectivité, DNS et web interne
Réfléchissez aux spécificités des services accessibles en interne. En quoi
diffèrent-ils des services accessibles en externe ? Comment montrer que les
configurations sont fonctionnelles, sur base des choix de simulation des postes
employés ?
2.2 DNS externe
Vous avez donc à concevoir et mettre en place le sous-domaine de wtX-Y
du domaine ephec-ti.be, géré par votre professeur. Il est de votre responsabilité d’envoyer les informations ad-hoc au gestionnaire du Name Serveur du
domaine parent, afin que les requêtes puissent aboutir sur votre infrastructure.

## Descriptif des solutions possibles

## Comparatif (non finalisé)

## Choix, descriptif précis et justification de la solution

## Eléments de configuration

Prenez le temps de bien lire l’énoncé, essayez de reformuler le cahier des
charges pour la première mission avec vos propres mots, et dessinez un premier schéma réseau de l’entreprise. Une fois que vous vous êtes mis d’accord
sur cette infrastructure, réfléchissez à comment l’implémenter à l’aide des
VPS dont vous disposez. Cette phase vous permettra de produire votre première version de deux schémas réseaux indispensables à votre réalisation : Le
schéma de l’entreprise et le schéma du prototype. Il s’agit de documents de
travail essentiels que vous devrez garder à jour et avoir avec vous à chaque
séance !
