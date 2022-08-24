## Etat de fonctionnement
**Toutes les modifications se font dans la directory /etc/bind sur deux fichiers spécifique**

### 1. named.conf 
( Ce fichier est déjà présent lors de l'installation de bind9. )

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




Voici les fonctionnalités qui fonctionnent :

Fonctionnalité 1
Fonctionnalité 2
...
Ne fonctionnent pas :

Fonctionnalité X : Accès refusés aux clients internes. Message de log : <..... >. Pistes suivies : <........ >