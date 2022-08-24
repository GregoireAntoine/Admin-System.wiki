## Besoins techniques

L'entreprise souhaite que ces clients et revendeurs puissent avoir accès à leurs site web. Le site vitrine devra être accessible depuis l'exterieur tout comme le site pour les revendeurs. Les employés de woodytoys, doivent avoir un accès depuis l'extérieur à leur e-mail. Il faut donc mettre un place un Name Server ayant autorité sur la zone de domaine qui m'a été attribué : `domaineprojetadmin.ovh`. Il faut donc un serveur accessible depuis l'internet et un logiciel DNS.

## Identification et comparaison des solutions possibles
### Descriptif des solutions possibles
A. Bind 9 : Est un logiciel de serveur de noms polyvalent. Il a évolué pour devenir un système DNS très flexible et complet. 
Fonctionnalité : 
* Vues multiples
* Signatures de transaction
* Extensions de sécurité DNS (DNSSEC)
* Prend en charge la version 6 du protocole Internet
* Fonction de limitation du taux de réponse
* Beaucoup de documentation et tuto en ligne
* Gratuit
B. Dnsmasq
* Prise en charge complète d'IPv6.
* Léger et a un faible encombrement ( adapté aux routeurs et pare-feu à ressources limitées )
* Peut mettre en cache les types d'enregistrements courants
* La validation DNSSEC peut être effectuée sur les réponses DNS des serveurs de noms en amont
* Documentation sur Github mais assez mal faite
* Demo gratuite mais ensuite payant
C. Power DNS
*  logiciel gratuit
* Opensource
* Peut répondre à la fois aux petits et aux grands besoins
* Prend en charge IPv4 et IPv6, UDP/TCP
* Performances de résolution de domaine très élevées
* Documentation assez bien fournie mais moins d'aide en ligne que Bind9

***
Comparaison du taux de réussite par rapport au nombre de requêtes
![](https://github.com/GregoireAntoine/Admin-System/blob/main/image%20wiki/bind%20vs%20dns%20vs%20power.png)
***


### Choix, descriptif précis et justification de la solution
J'ai décidé d'utiliser Bind9.

Bind est un logiciel très complet, très bien documenté, assez facile à prendre en main et facile d'installation. De plus il fait Résolveur et SOA ce qui est primordial dans le cadre de ce projet. Aussi c'est un logiciel OpenSource, il est très stable et correspond à 80% des DNS mondiaux. De nombreux tutoriels sont disponible en ligne ce qui permet de résoudre la plus part des problèmes rencontrés en un rien de temps. 

Il possède le module DNSSEC ce qui est un plus d'un point de vue sécurité.

### Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre :

 - Installer bind9 sur un vps.
 - Création de l'image avec le serveur Bind9 .
 - Mettre les ressources records pour la zone parente domaineprojetadmin.ovh.
 - Mise en place du fichier de zone.
 - Mise en place de la zone dans le fichier named.conf.
 - Sécurisation de l’accès vers le serveur DNS (il doit être accessible que par le port 53).

## Bibliographie 
[Bind9](https://linuxfr.org/forums/linux-general/posts/tout-sur-bind9#:~:text=Pour%20moi%20voici%20ce%20que,DNS%20monde%20sont%20en%20BIND)

[DNSmasq](https://www.softwaresuggest.com/dnsmasq)

[DNSMASQ](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)

[PowerDNS](https://doc.powerdns.com/)

[Logiciel DNS](https://www.cnetfrance.fr/news/trois-logiciels-pour-optimiser-les-dns-vos-mises-a-jour-hebdo-39785896.htm)

[Comparaison](https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/)
***
