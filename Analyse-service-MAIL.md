## Besoins techniques

L'entreprise souhaite que ces clients et revendeurs puissent avoir accès à leurs site web. Le site vitrine devra être accessible depuis l'exterieur tout comme le site pour les revendeurs. Les employés de woodytoys, doivent avoir un accès depuis l'extérieur à leur e-mail. Il faut donc mettre un place un Name Server ayant autorité sur la zone de domaine qui m'a été attribué : `domaineprojetadmin.ovh`. Il faut donc un serveur accessible depuis l'internet et un logiciel DNS.

## Identification et comparaison des solutions possibles
### Descriptif des solutions possibles
A. Bind 9 

B. Dnsmasq

C. Power DNS

### Comparatif 
|Logiciel|IPv6|Documentation|cout|Fonctionnalité|
|----|------|-------|-------|-------|
|Bind 9|Oui|Beaucoup de documentation et tuto en ligne|Gratuit|SOA  et resolveur|
|DNSmasq|Non|Sur github mais assez mal faite|Demo gratuite mais ensuite payant|Pas de résolveur|
|Power DNS|Oui|Oui assez bien fournie mais moins d'aide en ligne que Bind9|Gratuit|SOA  et resolveur|


### Choix, descriptif précis et justification de la solution
Bind est un logiciel très complet, très bien documenté, assez facile à prendre en main et facile d'installation. De plus il fait Résolveur et SOA ce qui est primordial dans le cadre de ce projet. Aussi c'est un logiciel OpenSource, il est très stable et correspond à 80% des DNS mondiaux. 

### Eléments de configuration
Pour installer la solution, voici les étapes qu'il faudra suivre :

 Installer les disques durs dans les slots prévus.
 Connecter le NAS au réseau local et le démarrer. Y accéder depuis le navigateur d'un autre poste via l'adresse xx.xx.xx.xx, et suivre la procédure d'installation.
 Sur le PC du client, installer le logiciel ZZZZ pour permettre l'intégration du NAS à l'explorateur de fichiers

## Bibliographie 
[Bind9](https://linuxfr.org/forums/linux-general/posts/tout-sur-bind9#:~:text=Pour%20moi%20voici%20ce%20que,DNS%20monde%20sont%20en%20BIND)

[DNSmasq](https://www.softwaresuggest.com/dnsmasq)

[DNSMASQ](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)

[PowerDNS](https://doc.powerdns.com/)

[Logiciel DNS](https://www.cnetfrance.fr/news/trois-logiciels-pour-optimiser-les-dns-vos-mises-a-jour-hebdo-39785896.htm)