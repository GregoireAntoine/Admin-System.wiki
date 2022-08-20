## Besoins techniques

Le client a besoin d'un site web accessible au public afin de présenter ses produits. Le client désire aussi avoir un site réservé à ces revendeurs. Pour le premier site accessible au public et donc sur un serveur web, il devra être en accès libre pour tous à l'adresse www.woodytoys.be. Ce site est un site vitrine pour la société et donc ne dois pas être dynamique, il sera donc construit en HTML pour le contenu et CSS pour la forme. 

Le second site réservé au revendeurs lui doit être dynamique étant donnée qu'il va permettre de faire de la vente et donc doit se basé sur une base de donnée ayant l'ensemble des produits vendu par la société, il sera donc construit en PHP pour récupéré les données de la base de données avec une base de donnée MySQL. Ce site ne devra être accessible que par les revendeurs à l'adresse b2B.woodytoys.be sur un serveur web. 

## Identification et comparaison des solutions possibles
### Descriptif des solutions possibles
A. Apache : Gratuit et open source

B. Nginx : gratuit dans sa version limité en fonctionnalité ensuite devient payant pour avoir l'entièreté des fonctionnalités 

C. AWS : 30 jours gratuit ensuite payant

D. Microsoft IIS : 10.50€/mois

### Comparatif 
|Technologie|Sécurité|Prix|Autre|
|----|----|-------|------|
|Apache |Elevé : Apache a une bonne réputation en matière de sécurité et possède une communauté de développeurs très sensibilisés aux problèmes de sécurité. |Gratuit|Flexible, lége, personnalisable, très utilisé.|
|Nginx |Elevé : code de base en C et propose beaucoup de doc pour apporté de la sécurité supplémentaire |Version d'essai gratuit ensuite payant| Joue le rôle de Reverse-Proxy, pas spécialement très flexible, aussi très répandue|
|AWS |Elevé : une référence quant à la RGPD |30 jours gratuit ensuite payant| Dispose de beaucoup de fonctionnalité capacité de stockage indécente si l'on y met le prix, très flexible.|
|Microsoft IIS| Moyenne : architecture repose sur windows et donc subit les mêmes failles.|10.50€/mois|Présence de .NET, Accessibilité 24-7,Import Données, gros support technique en ligne |

### Choix, descriptif précis et justification de la solution
Suite à l'analyse, J'ai retenu apache et Nginx pour la simple et bonne raison qu'il peuvent resté gratuit. Mais j'ai décidé d'utiliser Nginx et non Apache pour plusieurs raisons que je vais lister ci dessous : 
* large communauté, ce qui est pratique pour poser des questions et résoudre certains problèmes 
* Offre un énorme avantage de vitesse par rapport au serveur HTTP Apache lors de la livraison de contenu web statique.
* Approche axée sur les événements  : Cela consiste à traiter plusieurs requêtes dans un seul thread.
* Surpasse Apache dans la gestion du contenu statique.
* Au même niveau que apache dans les contenus dynamiques

### Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre :

 Installer les disques durs dans les slots prévus.
 Connecter le NAS au réseau local et le démarrer. Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation.
 Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers


## Bibliographie

[Lien 1](https://www.acunetix.com/blog/web-security-zone/hardening-nginx/)

[Lien 2](https://aws.amazon.com/fr/compliance/testimonials/)

[Lien 3](https://aws.amazon.com/fr/what-is-aws/?trk=57d9e77e-6368-43f2-ba98-3a99c1c559e8&sc_channel=ps&sc_campaign=acquisition&sc_medium=ACQ-P|PS-GO|Brand|Desktop|SU|Core-Main|Core|BENELUX|EN|Text|PH&s_kwcid=AL!4422!3!508642239742!p!!g!!aws&ef_id=Cj0KCQjwl92XBhC7ARIsAHLl9alnLqU59Lgsfq2shdK_JzGkjggtlbkhuOfL3HVi9Eu3FF5em7tJjyIaAkk7EALw_wcB:G:s&s_kwcid=AL!4422!3!508642239742!p!!g!!aws)

[Lien 4](https://httpd.apache.org/)

[Lien 5](https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/hh831608(v=ws.11))

[Lien 6](https://www.comparatif-logiciels.fr/logiciel/microsoft-iis/)
