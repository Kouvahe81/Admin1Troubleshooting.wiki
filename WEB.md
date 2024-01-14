# Première situation


Contexte:

Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

Lien vers le labo :

https://ephec-my.sharepoint.com/:u:/g/personal/j_noel_ephec_be/Eafc_GlFbdpBjM0dv-Lj4e0BXSLBJqKxi1-szWXrB-HaIQ?e=QdWNt2


##  Description du problème 
 ### Etape 1:  
* Démarrage des serveurs:


            resolver et dns : * named -g &
            dhcp:             * dhcpd -cf /etc/dhcp/dhcpd.conf


* Sur le serveur web;  


            création dans etc/apache2 du dossier mods-enabled:
            mkdir /etc/apache2/mods-enable 
            activation des modules 
              * a2enmod authz_core: Fournit des directives de contrôle d'accès pour Apache. Ces directives permettent de définir des règles d'accès 
              basées sur des critères tels que l'adresse IP, le nom d'utilisateur, ou d'autres attributs de la requête. 
              * a2enmod mpm_prefork: Le module mpm_prefork est un module de gestion des processus multiples (MPM) pour Apache. 
              * a2enmod mime: Permet au serveur de renvoyer correctement les en-têtes.Content-Type dans les réponses HTTP, indiquant au navigateur 
              comment interpréter le contenu.
              * a2enmod dir: ajoute DirectoryIndex pour rechercher un fichier par défaut (par exemple, index.html)

            démarrage  du serveur apache:  apache2ctl start 
            vérification ps -A pour voir s'il tourne.

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/3fa51087-69e6-47d0-8924-1ad27bc5f805)


### Etape 2:
Où se trouve l'erreur?
Sur le client1 links http://www.formation.lab   nous donne:
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/6d91444f-53df-479b-88b5-6e47e73a1e88)

Les filtarge wireshark nous donnent:

tcp.port==80
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/4febf51e-d086-4bc6-a0ed-74b13a75d2c8)

[RST] : Cela indique les flags TCP présents dans le segment. "RST" signifie Réinitialisation, ce qui indique une demande de réinitialisation de la connexion; dans le cas présent il se produit en réponse à une tentative de connexion vers une destination qui ne peut pas être atteinte. 

tcp.port==8080
Ce filtrage est fait pour voir si le port d'écoute est aussi 8080 vu que le filtrage de 80 nous donne un résultat.
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/c6d2f69e-c44a-4184-a385-36dc5b6cd904)

Ce filtrage donnant aucun resultat ce qui veut dire que le Listen est uniquement 80.

Un ping www.formation.lab donne:

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/c92ba89e-24dd-462a-9e79-15db5d6ff4f1)

ça marche; ce qui veut dire c'est un problème  qui peut probalblement provenir DNS ou de config web. Le DNS est à exclure dans ce cas vu que le résolution de ce travail est lié au web. 

Je retourne sur mon serveur web  et je lance netstat -nltp qui me donne:

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/8b64b280-dace-4e21-a282-5f418be8742e)

Je me rends compte que le port d'écoute est le 8080 qui vient du fichier apache2.conf

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/5b9db231-ff7f-469a-85a5-c1b9eaee0f19)


# Proposition de solution 
Je vais dans le fichier port.conf pour vérification en faisant cat port.conf et je constate que le port d'écoute est le 80

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/34262f4c-bcfe-4056-a3e0-b65f55e74983)

Je retourne dans le fichier apache2.conf pour changer le listen 8080 en 80 et je redémarre mon serveur apache pour que la configuration soit prise en compte.

Après redémmarage du sereur web le link http://www.formation.lab donne:

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/cd8c7b50-52e0-4ac6-bd82-52926997180f)




# Seconde situation


Contexte:

La page d'accueil du site web interne de l'entreprise qui vous consulte a toujours été accessible depuis www.formation.lab ou encore 192.168.0.4. Aujourd'hui, ce lien ne donne plus de résultats.... Étrange car le site reste pourtant accessible via 192.168.0.4/index.html.  Qu'a-t-il pu se passer ?

Lien vers le labo :

https://ephec-my.sharepoint.com/:u:/g/personal/j_noel_ephec_be/EVL8o_OkdHNNr9IpqESROisBO-v_de6a58leYRWN2CZCzg?e=nGbQZl

## Description du problème 
 Tout d'abord suivre intégralement l'étape 1 comme dans le labo ci dessus.

 Sur le client links http://www.formation.lab donne Not Found et la trame wireshark suivante l'indique à la ligne 24
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/def8b795-8030-4557-8554-8e9d30ad2c52)

links 192.168.0.4/index.html donne

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/fe7115ef-5d02-4656-88e2-3c0f287feddc)


A la ligne 48 on remarque que le statut de la page est 200 qui signifie un succes.

Après inspection des fichiers, je remarque que le fichier virtualhost n'existe pas dans sites-available


## Proposition de solution 


Définition de DocumentRoot : La directive DocumentRoot indique à Apache le répertoire dans lequel il doit chercher les fichiers à servir en réponse aux requêtes HTTP. Dans la configuration, DocumentRoot est défini sur /var/www/html/, ce qui signifie que lorsqu'on  accede à http://www.formation.lab, Apache cherchera les fichiers dans ce répertoire qui contient bien index.html

        Aller dans etc/apache2/sites-availables pour créer le fichier www-formation-lab.conf : nano www-formation-lab.conf
        

                       <VirtualHost *:80>
                            ServerName www.formation.lab
                            DocumentRoot /var/www/html/
                            ErrorLog /var/log/apache2/error.log
                            CustomLog /var/log/apache2/www/formationLab_access.log combined
                       </VirtualHost>


        Le fichier Virtualhost est ainsi crée
        Exécuter: a2ensite www-formation-lab pour l'activer après avoir crée le dossier sites-enable
        relancer le serveur apache: apache2ctl stop puis apache2ctl start

 Après redémmarage du sereur web le link http://www.formation.lab donne:

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/cd8c7b50-52e0-4ac6-bd82-52926997180f)
