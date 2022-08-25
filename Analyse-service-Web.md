## Besoins techniques

Le client a besoin d'un site web accessible au public afin de présenter ses produits. Le client désire aussi avoir un site réservé à ses revendeurs. Pour le premier site accessible au public et donc sur un serveur web, il devra être en accès libre pour tous à l'adresse www.woodytoys.be. Ce site est un site vitrine pour la société et ne doit donc pas être dynamique. Il sera donc construit en HTML pour le contenu et CSS pour la forme. 

Le second site réservé aux revendeurs, lui, doit être dynamique étant donné qu'il va permettre de faire de la vente et doit donc se baser sur une base de données ayant l'ensemble des produits vendus par la société. Il sera donc construit en PHP pour récupérer les données de la base de données avec une base de données MySQL. Ce site ne devra être accessible que par les revendeurs à l'adresse b2B.woodytoys.be sur un serveur web. 

## Identification et comparaison des solutions possibles
### Descriptif des solutions possibles
A. Apache : 
* Gratuit 
* open source
* Facile d'utilisation
* Performances assez lentes pour du contenu statique
* Performances assez rapides pour du contenu dynamique
* Excellente documentation
* Gratuit
* Flexible
* Très utilisé

B. Nginx : 
* gratuit dans sa version limitée en fonctionnalités ensuite devient payant pour avoir l'entièreté des fonctionnalités 
* 2.5x plus rapide que Apache pour du contenu statique
* Performances assez rapides pour du contenu dynamique
* Documentation moyenne mais qui s'améliore.
* Dur à utiliser avec son architecture plus développée.
* Gratuit
* Pas spécialement très flexible
* Très répandue

C. Microsoft IIS : 
* Sécurité moyenne ,architecture repose sur windows et donc subit les mêmes failles.
* Prix : 10.50€/mois
* Présence de .NET
* Accessibilité 24-7 à de l'aide 
* Gros support technique en ligne

### Schéma Comparatif 
Taux d'utilisation de Nginx et Apache
![](https://github.com/GregoireAntoine/Admin-System/blob/main/image%20wiki/apachevsnginx.png)

Popularité séparée par les tailles des sites les utilisant. 
![](https://github.com/GregoireAntoine/Admin-System/blob/main/image%20wiki/apachevsnginx%202.jpg)

### Choix, descriptif précis et justification de la solution
Suite à l'analyse, j'ai retenu Apache et Nginx pour la simple et bonne raison qu'ils peuvent rester gratuits. J'ai cependant décidé d'utiliser Nginx et non Apache pour plusieurs raisons que je vais lister ci dessous : 
* Large communauté, ce qui est pratique pour poser des questions et résoudre certains problèmes 
* Offre un énorme avantage de vitesse par rapport au serveur HTTP Apache lors de la livraison de contenu web statique.
* Approche axée sur les événements  : Cela consiste à traiter plusieurs requêtes dans un seul thread.
* Surpasse Apache dans la gestion du contenu statique.
* Au même niveau que Apache dans les contenus dynamiques

### Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre :
 * Installer Nginx sur le vps
* Installer Mysql
* Installer PHP
* Configurer un utilisateur pour la base de données
* Mettre en place la base de données, la table et la remplir
* Mettre en place les pages des sites web dans le vps
* Mettre en place un fichier site.conf et le mettre à jour avec les serveurs.

## Bibliographie

[Lien 1](https://www.acunetix.com/blog/web-security-zone/hardening-nginx/)

[Lien 2](https://aws.amazon.com/fr/compliance/testimonials/)

[Lien 3](https://aws.amazon.com/fr/what-is-aws/?trk=57d9e77e-6368-43f2-ba98-3a99c1c559e8&sc_channel=ps&sc_campaign=acquisition&sc_medium=ACQ-P|PS-GO|Brand|Desktop|SU|Core-Main|Core|BENELUX|EN|Text|PH&s_kwcid=AL!4422!3!508642239742!p!!g!!aws&ef_id=Cj0KCQjwl92XBhC7ARIsAHLl9alnLqU59Lgsfq2shdK_JzGkjggtlbkhuOfL3HVi9Eu3FF5em7tJjyIaAkk7EALw_wcB:G:s&s_kwcid=AL!4422!3!508642239742!p!!g!!aws)

[Lien 4](https://httpd.apache.org/)

[Lien 5](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831608(v=ws.11))

[Lien 6](https://www.comparatif-logiciels.fr/logiciel/microsoft-iis/)

[Lien 7](https://kinsta.com/fr/blog/nginx-vs-apache/)

[Lien 8](https://www.google.com/search?q=apache+vs+nginx&rlz=1C1CHBF_frBE815BE815&sxsrf=ALiCzsawSPVWEhiVYQW4L8D0aNpGlmNCQg:1661382956237&source=lnms&tbm=isch&sa=X&ved=2ahUKEwisy8TnzeD5AhUig_0HHZSIDocQ_AUoAXoECAIQAw&biw=1920&bih=969&dpr=1#imgrc=xROMgRVqa7Q2TM)

[Lien 9](https://www.google.com/search?q=apache+vs+nginx&rlz=1C1CHBF_frBE815BE815&sxsrf=ALiCzsawSPVWEhiVYQW4L8D0aNpGlmNCQg:1661382956237&source=lnms&tbm=isch&sa=X&ved=2ahUKEwisy8TnzeD5AhUig_0HHZSIDocQ_AUoAXoECAIQAw&biw=1920&bih=969&dpr=1#imgrc=7nYjCBKZGhrE_M)