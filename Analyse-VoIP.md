# Besoins de l'entreprises

1. L’entreprise doit être accessible en VoIP depuis Internet, afin que des
clients puissent la contacter. L’adresse de contact est contact@woodytoys.be.
Les appels doivent aboutir sur le poste de la secrétaire.

2. Les employés de l’entreprise doivent pouvoir communiquer entre eux,
à l’intérieur de l’entreprise, mais également depuis l’extérieur dans le
cas des commerciaux qui sont souvent en déplacement. Les communications identifiées sont les suivantes :   
- Les ouvriers : Ils disposent d’un poste de téléphonie IP dans leur
atelier et dans le hangar pour joindre les autres départements
internes.     
- La secrétaire : Elle dispose d’un PC sur lequel se trouve un softphone, lui permettant de contacter n’importe qui.        
- Le service comptable : Réparti dans deux bureaux, il dispose d’un
numéro unique permettant de joindre le premier comptable disponible, ainsi que d’un numéro spécifique par bureau. Les comptables peuvent joindre l’extérieur et tout le monde en interne à
l’exception du directeur.         
- Les commerciaux : Réunis dans un même bureau, ils peuvent
joindre l’extérieur et tout le monde en interne à l’exception du
directeur. Ils disposent de smartphones avec lesquels ils peuvent
téléphoner en déplacement.          
- La direction : Un numéro qui peut joindre tous les autres postes
internes ainsi que l’extérieur. Ce numéro ne peut pas être joint
directement, les appels devant transiter préalablement par la secrétaire.          

3. Les employés doivent pouvoir disposer d’une boîte vocale.
L’entreprise est en outre engagée dans le rachat d’une entreprise concurrente. Il vous est donc demandé d’étudier dès maintenant la fusion des deux
réseaux téléphoniques.
Cela signifie que :
- Les deux plans d’adressage doivent être fusionnés en minimisant les
changements nécessaires
- Les deux serveurs de téléphonie doivent être configurés pour que les
deux sites puissent se contacter en utilisant le nouveau plan d’adressage interne.
Enfin, de manière secondaire, il vous est demandé d’explorer des fonctionnalités supplémentaires, comme par exemple la visio-conférence ou l’utilisation de téléphones ou de passerelles SIP vers la téléphonie classique.

----

# Besoins Techniques

* Configurer un serveur VoIP auquel on peut accéder depuis internet,          
* Configurer le service DNS pour qu'il redirige les appels extérieur entrant,             
* Configurer le service DNS pour qu'il répartisse correctement les appels en fonction du destinataire,            
* Allouer un espace de stockage pour les boîtes vocales d'employés,           
* Etablir un plan d'adressage qui correspond aux besoins de l'entreprise.           
----

# Solutions Possibles

Pour se faire un faut alors configurer un serveur qui puisse gérer les communication par VoIP. Il existe alors plusieurs solution logiciel pour se faire :  
- Asterisk    
- Elastix     
- Sipxcom    
- RingCentral Office

Que nous allons comparer ci-dessous.


# Comparatif
| \                         | Asterisk                                                                                        | Elastix/3cx                                                            | sipXcom                                                                                                       | RingCentral                                                                                 |
|---------------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Prix                      | GRATUIT                                                                                         | Première année gratuite ~1€/mois/utilisateur (standard-pro-enterprise) | Essai gratuit, prix augmente selon  nombre d'utilisateur                                                      | de 11€ à 34€/mois/utilisateur  en fonction de la charge nécessaire                          |
| Messages Vocaux           | ok                                                                                              | ok                                                                     | ok                                                                                                            | ok                                                                                          |
| Documentation             | complète                                                                                        | limitée                                                                | complète                                                                                                      | complète                                                                                    |
| Popularité                | 2m de dl/année 1m de serveurs dans le monde 86K membres de la commu 170 pays avec installations | peu connu mais en croissance                                           | pas très connu et généralement  très mal notée niveau qualité d'expérience utilisateur et  performance global | Généralement utilisé par de grosses  entreprises. Très bonne qualité mais relativement cher |
| Utilsation sur smartphone | ok                                                                                              | ok                                                                     | x                                                                                                             | ok                                                                                          |
| Interface graphique       | ok                                                                                              | ok                                                                     | ok                                                                                                            | ok                                                                                          |
| Support client            | chat mondial avec plein d'utilisateur d'asterisk pour s'échanger des informations et des Forums | Aide limitée                                                           | Aide limitée                                                                                                  | 24/7                                                                                        |

![](https://github.com/AlexisLapraille/projet_admin_II/blob/main/images/asterisk%20vs%20elastix.PNG)
![](https://github.com/AlexisLapraille/projet_admin_II/blob/main/images/asterisk%20vs%20ringcentral.PNG)
![](https://github.com/AlexisLapraille/projet_admin_II/blob/main/images/asterisk%20vs%20sipXcom.PNG)
# Choix 

Le cout que représente l'utilisation d'un service VoIP est une des majeures caractéristiques
prisent en compte au vue de la taille de l'entreprise Woodytoys. Asterisk étant gratuit et simple
d'utilisation, elle représente la solution idéale niveau rapport qualité/prix. Le fait qu'en plus de
ça documentation est complète et répandue, ça nous conforte dans l'idée que c'est la bonne solution.
Asterisk étant fiable et reconnu comme performant il nous semble évident que c'est le bon choix.


# Plan d'adressage

| Département        | Numéro | Informations                                                                                |
|--------------------|--------|---------------------------------------------------------------------------------------------|
| Secrétariat        | 100    | dispo depuis l'extérieur et peut appeler vers l'extérieur                                   |
| Direction          | 200    | appels filtrés par la secrétaire et peut appeler vers l'extérieur                           |
| Compta 1           | 300    | dispo depuis l'extérieur, peut appeler vers l'extérieur et ne peut pas appeler la direction |
| Compta 2           | 301    | dispo depuis l'extérieur, peut appeler vers l'extérieur et ne peut pas appeler la direction |
| Compta 1 et 2      | 302    | dispo depuis l'extérieur, peut appeler vers l'extérieur et ne peut pas appeler la direction |
| Hangar (ouvriers)  | 400    | peuvent seulement joindre intra entreprise                                                  |
| Atelier (ouvriers) | 500    | peuvent seulement joindre intra entreprise                                                  |
| Voicemail          | 600    | x                                                                                           |
| Commerciaux        | 700    | dispo depuis l'extérieur, peut appeler vers l'extérieur et ne peut pas appeler la direction |

# Sources
https://www.asterisk.org/          
https://www.asterisk.org/community/documentation/          
https://www.elastix.org/         
https://www.saashub.com/compare-asterisk-vs-sipxcom          
https://www.saashub.com/compare-asterisk-vs-elastix     
https://www.saashub.com/compare-ringcentral-vs-asterisk         
https://fr.altapps.net/soft/elastix                                 
https://www.3cx.com/ordering/pricing/         
https://www.comparatif-logiciels.fr/logiciel/sipxcom/         
http://sipxcom.org/         
http://wiki.ezuce.com/display/sipXcom/sipXcom+18.04        
https://www.ringcentral.fr/         
https://www.ringcentral.fr/office/plansandpricing.html#office         