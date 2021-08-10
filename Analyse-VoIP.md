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


# Besoins Techniques

* Configurer un serveur VoIP auquel on peut accéder depuis internet,          
* Configurer le service DNS pour qu'il redirige les appels extérieur entrant,             
* Configurer le service DNS pour qu'il répartisse correctement les appels en fonction du destinataire,            
* Allouer un espace de stockage pour les boîtes vocales d'employés,           
* Etablir un plan d'adressage qui correspond aux besoins de l'entreprise.           

# Solutions Possibles

Pour se faire un faut alors configurer un serveur qui puisse gérer les communication par VoIP. Il existe alors plusieurs solution logiciel pour se faire :  
- Asterisk    
- Elastix     
- Sipxcom    
- FreePBX
- 3CX   
- RingCentral Office

Que nous allons comparer ci-dessous.


# Comparatif
# Choix 
# Plan d'adressage
# Sources