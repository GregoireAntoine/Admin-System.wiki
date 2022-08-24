## Etat de fonctionnement
**Toutes les modifications se font dans le chemin de fichier /etc/bind sur deux fichiers spécifiques**
### 1. fichier : db.wood.domaineprojetadmin.ovh
* Ce fichier doit être créer. 
* **Pour l'adapter à votre zone, vous devez modifier tous les `wood.domaineprojetadmin.ovh`, par votre propre `zone`.**
```
$ORIGIN wood.domaineprojetadmin.ovh.
$TTL 86400      ; 1 day
@           IN     SOA      ns.wood.domaineprojetadmin.ovh.  ns.wood.domaineprojetadmin.ovh.(
                                1          ; serial  
                                21600      ; refresh (6 hours)
                                3600       ; retry (1 hour)
                                604800     ; expire (1 week)
                                86400      ; minimum (1 day)
                                )
;
@           IN      NS      ns.wood.domaineprojetadmin.ovh.
@           IN      A       51.83.98.86                         # à remplacer pour votre ip
www         IN      A       51.83.98.86                         # à remplacer pour votre ip
ns          IN      A       51.83.98.86                         # à remplacer pour votre ip
b2b         IN      A       51.83.98.86                         # à remplacer pour votre ip
mail        IN	    A	    51.83.98.86                         # à remplacer pour votre ip
@	    IN      MX  10  mail.wood.domaineprojetadmin.ovh. 

# Inclus les les clés nécessaires à DNSSEC
$INCLUDE "/etc/bind/keys/Kwood.domaineprojetadmin.ovh.+008+57526.key" ;
$INCLUDE "/etc/bind/keys/Kwood.domaineprojetadmin.ovh.+008+21354.key" ;

```


### 2. fichier : named.conf 
* Ce fichier est déjà présent lors de l'installation de bind9. 
* **Ajouter votre zone**
* Vous devez y rajouter le code ci-dessous en l'adaptant à votre zone. 
```
// This is the primary configuration file for the BIND DNS server named.
//
// Please read /usr/share/doc/bind9/README.Debian.gz for information on the 
// structure of BIND configuration files in Debian, *BEFORE* you customize 
// this configuration file.
//
// If you are just adding zones, please do that in /etc/bind/named.conf.local

include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.default-zones";

 
zone "wood.domaineprojetadmin.ovh" IN {
    type master;
    file "/etc/bind/db.wood.domaineprojetadmin.ovh.signed"; #Chemin vers le fichier de zone

};


```


## Configurer le service
### configurer le fichier /etc/bind/named.conf
Ce fichier vous permet d'y déclarer votre fichier de zone.
`
zone "votre_domaine_parent" IN {
    type master;
    file "/etc/bind/db.votre_domaine_parent"; #Chemin vers le fichier de zone

};
`
### configurer le fichier /etc/bind/db.votre_domaine_parent
 Ce fichier va définir les ressources records qui seront utilisées

```
$ORIGIN votre_domaine_parent.
$TTL 86400      ; 1 day
@           IN     SOA      ns.votre_domaine_parent.  votre_domaine_parent.(
                                1          ; serial  
                                21600      ; refresh (6 hours)
                                3600       ; retry (1 hour)
                                604800     ; expire (1 week)
                                86400      ; minimum (1 day)
                                )
;
@           IN      NS      ns.votre_domaine_parent.
@           IN      A       votre_ip                         
www         IN      A       votre_ip                         
ns          IN      A       votre_ip                         
b2b         IN      A       votre_ip                       
mail        IN	    A	    votre_ip                        
@	    IN      MX  10  mail.votre_domaine_parent. 

# Inclus les les clés nécessaires à DNSSEC
$INCLUDE "/etc/bind/keys/nom de votre clé 1 pour DNSSEC" ;
$INCLUDE "/etc/bind/keys/nom de votre clé 2 pour DNSSEC" ;

```


Voici les fonctionnalités qui fonctionnent :

* L'accès au site vitrine. 
* L'accès au site des revendeurs.
* Le mail