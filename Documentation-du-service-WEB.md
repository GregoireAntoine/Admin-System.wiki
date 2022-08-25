## Organisation des configurations
![](https://github.com/GregoireAntoine/Admin-System/blob/main/image%20wiki/Capture.PNG)

Ils ont organisés de la manière suivante :

La commande de création de la base de donnée, de création de la table produit et les commandes insérant des données dans cette table se trouve dans le fichier /var/www/config/database/data.sql

Le fichier de configuration des serveurs nginx se trouve sous le chemin /var/www/nginx/siteadmin.conf. Ce fichier doit être copier dans un fichier créé au nom que vous désirez dans la directory /etc/nginx/sites-enabled/votre_fichier.conf

La page html du site vitrine se trouve dans la directory /www/sites/index.html

La page b2b du site pour les revendeurs se trouve dans la directory /www/sites/b2b.php
## Installation des services 
### Nginx 
```
sudo add-apt-repository ppa:ondrej/nginx -y
sudo apt update
sudo apt upgrade
sudo apt install nginx-core nginx-common nginx nginx-full 

```

### PHP
```
sudo apt -y install lsb-release apt-transport-https ca-certificates 
sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list
sudo apt update
sudo apt -y install php7.4
```

### installer Mysql
```
sudo apt update
sudo apt install gnupg
cd /tmp
sudo wget 
wget https://dev.mysql.com/get/mysql-apt-config_0.8.15-1_all.deb
sudo dpkg -i mysql-apt-config*
sudo apt update
sudo apt install mysql-server
```
## Maintenance

### Procédure pour mettre à jour le(s) logiciel(s) serveur
sudo apt update

### Procédure en cas de retrait d'une page web
2 possibilités : 
1. supprimer le server du fichier .conf pour ne plus avoir accès avec le navigateur à celle-ci
2. Faire l'étape 1 et supprimer le fichier 
3. faire un `sudo systemctl nginx reload`


### Procédure en cas d'ajout d'une nouvelle page web à part entière
Vous devez mettre le ou les fichiers composants la page web dans un dossier qui doit lui même se trouver dans la directory /www.

Une fois cela fait, vous devez créer un `server{}` dans le fichier site /var/www/nginx/siteadmin.conf. dans server{} vous insèrerez `server_name  [l'adresse à laquelle votre site doit être accessible];`

Ensuite toujours dans server, vous devez insérer sa location sous cette forme 
```
location / {
            root   /var/www/html;  # le chemin pour la trouver depuis la racine
            index  index.html; #nom de votre page       
        }
```

Une fois tout cela effectué, faite un `sudo systemctl nginx reload`
## Troubleshooting
### Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

Logs : Fichiers /X/Y/logs.log
Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.

### Erreurs fréquentes

Oubli de la configuration des ports UDP => le service n'est pas joignable
Permissions incorrectes sur le fichier XXX => La page demandée ne s'affiche pas