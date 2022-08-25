## Identification des risques
Le serveur Nginx est une partie extrêmement sensible et très susceptible d'être attaquée. Ces attaques sont diverses : 
* Attaque XSS, c'est une faille de sécurité qui permet à un attaquant d'injecter dans un site web un code client malveillant

* Attaque DDOS, l'attaquant aura au préalable pris le contrôle d'énormément d'ordinateurs et va ordonner à tous les ordinateurs sous son contrôle d'envoyer une requête en même temps au serveur dans le but de le surcharger et de le bloquer 

* Injections SQL, L'attaquant va rentrer des commandes sql dans le but d'affecter la base de données. Ces commandes vont souvent viser les données sensibles telles que les données des utilisateurs.

* MITM, L'attaquant va "écouter" la conversation entre l'utilisateur et le serveur. Cela veut dire qu'il voit tous les paquets échangés entre les deux entités. Le pirate peut alors avoir accès à l'ensemble des données transitant entre l'utilisateur et le serveur et donc avoir accès aux données sensibles.  
Contre-mesures contrant les risques identifiés

Choix des contre-mesures et justification.

* Installer un pare-feu afin de limiter les ports d'accès. 

* Installer fail-to-ban afin d'empêcher les attaques de type brut force.

* Utiliser certbot pour mettre le site en https afin d'avoir un transfert de données sécurisées. 

* Vérifier les inputs de l'utilisateur afin d'éviter les injections sql.

* Changer le port SSH du port 22.

* Désactiver l'utilisateur root afin de ne pas laisser l'occasion aux pirates d'avoir accès à un utilisateur ayant tous les droits.

* Définir un client alive interval assez court pour ne pas laisser des sessions ouvertes occupant un port alors qu'elles ne sont plus utilisées

* Obliger chaque utilisateur à utiliser un mot de passe fort


Mise en oeuvre des mesures 

installation de fail2ban 

```
sudo apt-get install fail2ban
sudo service fail2ban status
sudo nano /etc/fail2ban/jail.local


[DEFAULT]
 bantime = 8h
 ignoreip = 127.0.0.1/8 xxx.xxx.xxx.xxx
 ignoreself = true

sudo service fail2ban restart
```
Pare-feu laissant accès ssh port 222 : 
```
sudo ufw allow ssh;

[sshd]
 enabled = true
 port = 222
 filter = sshd
 logpath = /var/log/auth.log
 maxretry = 3
client alive interval 180secondes
```

Faire écouter le serveur sur le port 443 grâce à certbot `listen 443 ssl; # managed by Certbot`

Identification des risques résiduels (non-couverts par des contre-mesures)

Panne de courant qui ne permettrait plus au serveur d'être allumé et donc le site ne serait pas accessible.


