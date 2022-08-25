## Organisation des configurations
Les fichiers de configuration du DNS se trouvent [ici](https://github.com/GregoireAntoine/Admin-System/tree/main/DNS)

Ils sont organisés de la manière suivante :

La ou les zones ainsi que leurs chemins d'accès se trouvent dans le fichier [named.conf](https://github.com/GregoireAntoine/Admin-System/blob/main/DNS/named.conf) situé dans le chemin /etc/bind.

### Le fichier named.conf contient : 
```

zone "wood.domaineprojetadmin.ovh" IN {
    type master;
    file "/etc/bind/db.wood.domaineprojetadmin.ovh.signed";

};

```

Ce fichier permet de définir les fichiers de zones qui vont être consultés


### Le fichier db.wood.domaineprojetadmin.ovh contient :

```
$ORIGIN wood.domaineprojetadmin.ovh. : Définit l'origine de la zone.
$TTL 86400      ; 1 day              : Définit le time to live. 
@           IN      NS      ns.wood.domaineprojetadmin.ovh. : Définit le name server de la zone.
@           IN      A       51.83.98.86 : Définit l'ip d'origine de la zone.
www         IN      A       51.83.98.86 : Définit l'ip du site vitrine www
ns          IN      A       51.83.98.86 : Définit l'ip du name server de la zone.
@	    IN      MX  10  mail.wood.domaineprojetadmin.ovh.  : informe du domaine où est disponible le serveur de messagerie électronique.
```



Le fichier de zone se trouve dans le fichier [db.wood.domaineprojetadmin.ovh](https://github.com/GregoireAntoine/Admin-System/blob/main/DNS/db.woodytoys.domaineprojetadmin.ovh) situé dans le chemin /etc/bind



## Maintenance
### Procédure pour mettre à jour le(s) logiciel(s) serveur
* sudo apt-get upgrade
* sudo apt-get update

### Procédure en cas d'ajout d'une nouvelle page web
1. S'il se trouve dans une nouvelle zone alors renseigner la zone ainsi que le fichier de zone dans le fichier named.conf. Sinon passer directement à l'étape 2a.

2a. Si le site se trouve dans la même zone que celle déjà en place, simplement rajouter le sous-domaine auquel il appartient dans un record A et indiquer l'adresse ip dans le fichier db.votre_domaine.

2b. Si le site web se trouve dans une nouvelle zone, il faut recréer un nouveau fichier de zone renseigné avant dans le fichier named.conf. et le remplir avec les données qui lui sont propres tel indiqué ci-dessus dans la partie `Le fichier db.wood.domaineprojetadmin.ovh contient`

### Procédure en cas de retrait d'une page web

1. Enlever son sous-domaine du fichier db.votre_domaine_parent

2. Si ce fichier ne contient plus rien alors le supprimer et supprimer l'indication de ce fichier de zone dans named.conf.


## Troubleshooting
### Procédures et collecte d'informations

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :
* Vous pouvez tout d'abord regarder ce que votre navigateur vous indique.
* Logs : /var/log/syslog et /var/log/daemon. 

Si c'est un problème de propagation, vous pouvez consulter ce [site ](https://www.whatsmydns.net/) afin de vous renseigner sur la propagation de votre ressource à travers le monde.

Procédure de test 1 : Taper la commande `nslookup wood.domaineprojetadmin.ovh `pour tester la joignabilité du service. Si résultat ANSWER: 0 : Le problème vient du fait que votre adresse n'est pas résolvable.

Procédure de test 2 : Taper la commande `dig wood.domaineprojetadmin.ovh` pour tester la joignabilité du service. Si résultat ANSWER: 0 : Le problème vient du fait que votre adresse n'est pas résolvable.

### Erreurs fréquentes

Oubli du point à la fin du nom de domaine dans le fichier db.nom_de_domaine. au niveau du $ORIGIN => le fichier de zone n'est pas considéré

Mauvaises indications du port => Aucune résolution n'arrive dans le serveur.
