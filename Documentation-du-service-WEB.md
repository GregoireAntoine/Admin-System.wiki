## Organisation des configurations
![](https://github.com/GregoireAntoine/Admin-System/blob/main/image%20wiki/Capture.PNG)

Ils sont organisés de la manière suivante :

La commande de création de la base de données, de création de la table produit et les commandes insérant des données dans cette table se trouvent dans le fichier /var/www/config/database/data.sql

Le fichier de configuration des serveurs nginx se trouve sous le chemin /var/www/nginx/siteadmin.conf. Ce fichier doit être copié dans un fichier créé au nom que vous désirez dans la directory /etc/nginx/sites-enabled/votre_fichier.conf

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
1. supprimer le serveur du fichier .conf pour ne plus avoir accès avec le navigateur à celle-ci
2. Faire l'étape 1 et supprimer le fichier 

faire un `sudo systemctl nginx reload`

### Procédure en cas de modification du fichier html ou php

Simplement modifier le fichier et ensuite le sauver. 

Toujours préférable de faire un `sudo systemctl nginx reload`

### Procédure en cas d'ajout d'une nouvelle page web à part entière

Vous devez mettre le ou les fichiers composant la page web dans un dossier qui doit lui même se trouver dans la directory /www.

Une fois cela fait, vous devez créer un `server{}` dans le fichier site /var/www/nginx/siteadmin.conf. Dans server{} vous insèrerez `server_name  [l'adresse à laquelle votre site doit être accessible];`

Ensuite toujours dans server, vous devez insérer sa location sous cette forme 
```
location / {
            root   /var/www/html;  # le chemin pour la trouver depuis la racine
            index  index.html; #nom de votre page       
        }
```
effectuer une `sudo certbot certonly -d nom de domaine complet --nginx` afin d'avoir la page en https.

Une fois tout cela effectué, faites un `sudo systemctl nginx reload`.


## Troubleshooting
### Procédures et collecte d'information
`sudo systemctl status nginx` vous permettra de voir des informations sur le service comme son état (active/inactive) la place qu'il utilise en mémoire vive, etc)

Lorsque vous effectuez un changement dans le fichier .conf , veillez à effectuer un `sudo nginx -t `

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

Logs : 

access_log /var/log/nginx/vhost/example.com_access.log upstream;

error_log /var/log/nginx/vhost/example.com_error.log;


Procédure de test 1 : Taper la commande sudo nginx -t pour tester le code des fichiers utilisés par nginx. Si résultat affiche errors : Le problème vient de la ligne qu'il indique, sinon, le problème est ailleurs.

Procédure de test 2 : taper l'url du site du client ou des revendeurs. Certaines erreurs s'affichent directement sur le navigateur.

### Erreurs fréquentes

Oubli d'accolades dans le fichier .conf => nginx ne démarre pas

Permissions incorrectes sur le fichier .conf => La page demandée ne s'affiche pas

Le driver php n'est pas démarré => la page php affiche could not find the driver 
