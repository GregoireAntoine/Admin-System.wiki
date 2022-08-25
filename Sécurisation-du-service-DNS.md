Identification des risques
## 1. L’empoisonnement (cache poisoning)
### Attaque 
Technique permettant de leurrer les serveurs DNS afin de leur faire croire qu'ils reçoivent une réponse valide à une requête qu'ils effectuent alors qu'elle est frauduleuse. Cela laisse la possibilité à des pirates de venir leurrer les serveurs DNS afin de leur faire croire qu'ils reçoivent une réponse valide à une requête qu'ils effectuent alors que les informations transmises sont frauduleuses. Ces réponses frauduleuses vont être stockées dans la cache du serveur et redistribuées à tous les clients qui en feront la demande. Cela peut mener à une redirection d'un nom de domaine sur vers une ip non sûre et mettre les utilisateurs et leurs informations en danger.  



## 2. Le déni de service 
Cette attaque a pour objectif de rendre l’accès à un service impossible ou très pénible. Cette attaque peut se faire de manière brutale
(saturation des serveurs par envoi massif de requêtes simultanées pour surcharger le serveur et qu'il crache) ou plus subtile si
l’attaquant essaie d’épuiser une ressource rare sur le serveur. Le plus souvent, ces attaques sont menées par des milliers ou dizaines de milliers d'ordinateurs infectés d'un logiciel malveillant qui lance des requêtes de façon simultanée depuis chaque ordinateur.



## 3. DNS Spoofing
L'objectif de cette attaque est de rediriger, à leur insu, des Internautes vers des sites pirates. Le pirate va réaliser cela en sniffant le réseau afin de récupérer le numéro d'identification du dns. Une fois ce numéro récupéré, il peut rediriger le trafic d'un serveur dns vers un ip frauduleux en répondant à sa place aux requêtes reçues.




Choix des contre-mesures et justification.
### L’empoisonnement (cache poisoning)
* ajouter des vérifications supplémentaires telles que DNSSEC pour valider l'intégrité du nom de domaine.
* Mettre en place un Time to Live plus faible afin de ne pas saturer la cache avec des informations corrompues
* Remettre à 0 la mémoire cache du serveur afin de ne pas la saturer avec des informations trop vieilles
* Utiliser le cryptage de bout en bout pour toutes les requêtes et les réponses. Certificat SSL

### Le déni de service 
* Installer des systèmes d’alerte efficaces et automatiques
* Sauver régulièrement les données dans un serveur qui n'est pas toujours online
* Avoir une architecture composée de plusieurs serveurs offrant le même service 
* La mise en place d'un DNSSEC pour signer chaque requête.
* Mettre en place un Proxy DNS
* Interdire la récursion

### DNS Spoofing
* implémenter un logiciel de détection d’usurpation DNS ( xARP )
* cryptage de bout en bout via SSL
* éviter absolument d’avoir la même adresse de DNS et de passerelle


## Mise en place des contre-mesures
### DNSSEC
* Se rendre dans le fichier bind `cd /etc/bind`
* On crée une Zone Signing Key (ZSK) avec une clé de 4096 bits en RSASHA256 : `dnssec-keygen -a RSASHA256 -b 4096 -n ZONE nom de domaine`
* On crée maintenant une Key Signing Key (KSK), toujours avec une clé de 4096 bits en RSASHA256 : `dnssec-keygen -f KSK -a RSASHA256 -b 4096 -n ZONE nom de domaine`
* Ajout des clés publiques dans le fichier de zone : `for key in 's Kskyminds.net*.key'
do
echo "\$INCLUDE /etc/bind/$key">> db.nom de domaine
done`

* Signature de la zone : `dnssec-signzone -A -3 $(head -c 1000 /dev/random | sha1sum | cut -b 1-16) -N INCREMENT -o votre domaine -t svotre domaine.hosts`

* Ajout de la zone signée dans la configuration BIND : `sudo nano /etc/bind/named.conf.options`

* Ajout du bloc 
```

options {
    // ...
    // DNSSEC
    dnssec-enable yes;
    dnssec-validation yes;
    dnssec-lookaside auto;
};
```

Ajouter ce bloc dans local.conf.options 

```
zone "domaine" {
 type master;
 // zone : normale
 //file "/etc/bind/db.domaine";
 // zone : signed by DNSSEC
 file "/etc/bind/db.domaine.signed";
 allow-transfer { any; };
 allow-query { any; };
 notify yes;
};
```




Identification des risques résiduels (non-couverts par des contre-mesures)
*  Logiciel malveillant 
* La modification de données des fichiers de zone


