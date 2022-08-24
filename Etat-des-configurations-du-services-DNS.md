## Etat de fonctionnement
**Toutes les modifications se font dans le chemin de fichier /etc/bind sur deux fichiers spécifique**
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
@           IN      A       51.83.98.86
www         IN      A       51.83.98.86
ns          IN      A       51.83.98.86
b2b         IN      A       51.83.98.86
mail        IN	    A	    51.83.98.86
@	    IN      MX  10  mail.wood.domaineprojetadmin.ovh. 

```


### 2. fichier : named.conf 
* Ce fichier est déjà présent lors de l'installation de bind9. 
* **Ajouter votre zone**
* Vous devez y rajouter le code ci-dessous en l'adaptant à votre zone. 
```
zone "wood.domaineprojetadmin.ovh" IN {
    type master;
    file "/etc/bind/db.wood.domaineprojetadmin.ovh";
};

```







Voici les fonctionnalités qui fonctionnent :

* L'accès au site vitrine. 
* L'accès au site des revendeurs.
* Le mail