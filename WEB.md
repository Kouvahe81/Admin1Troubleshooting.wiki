**1. Première situation**
Contexte:

Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

Lien vers le labo :

https://ephec-my.sharepoint.com/:u:/g/personal/j_noel_ephec_be/Eafc_GlFbdpBjM0dv-Lj4e0BXSLBJqKxi1-szWXrB-HaIQ?e=QdWNt2


# Description du problème 
 ### Etape 1:  
* Démarrage des serveurs:


            resolver et dns : * named -g &
            dhcp:             * dhcpd -cf /etc/dhcp/dhcpd.conf


* Sur le serveur web;  


            création dans etc/apache2 du dossier mods-enabled:
            mkdir /etc/apache2/mods-enabled  et 
            activation des modules a2enmod authz_core et a2enmod mpm_prefork
            démarrage  du serveur apache:  apache2ctl start 
            vérification ps -A pour voir s'il tourne.

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/3fa51087-69e6-47d0-8924-1ad27bc5f805)


### Etape 2:
Où se trouve l'erreur?
Sur le client1 links http://www.formation.lab   nous donne:
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/6d91444f-53df-479b-88b5-6e47e73a1e88)


Ce qui indique que le site n'est pas accessible 


et la tramme wireshark nous donne  :
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/fbcdbd14-adb0-4efa-8f5f-9972152fcbc6)


afin d'être sur j'ai fait ping www.formation.lab et ça marche ce qui veut dire c'est un problème DNS

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/c92ba89e-24dd-462a-9e79-15db5d6ff4f1)

Je retourne sur mon serveur web  et je lance netstat -nltp qui me donne:

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/8b64b280-dace-4e21-a282-5f418be8742e)

Je me rends compte que le port d'écoute est le 8080 qui vient du fichier apache2.conf

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/5b9db231-ff7f-469a-85a5-c1b9eaee0f19)

Dans ma trame wireshark je vois le port 80 hors le port d'écoute est le 8080


# Proposition de solution 
Je vais dans le fichier port.conf pour vérification en faisant cat port.conf et je constate que le port d'écoute est le 80

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/34262f4c-bcfe-4056-a3e0-b65f55e74983)

Je retourne dans le fichier apache2.conf pour changer le listen en 80 et je redémarre mon serveur apache pour que la configuration soit prise en compte.

Après redémmarage du sereur web ça marche:

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/cd8c7b50-52e0-4ac6-bd82-52926997180f)



**2. Seconde situation**


Contexte:

La page d'accueil du site web interne de l'entreprise qui vous consulte a toujours été accessible depuis www.formation.lab ou encore 192.168.0.4. Aujourd'hui, ce lien ne donne plus de résultats.... Étrange car le site reste pourtant accessible via 192.168.0.4/index.html.  Qu'a-t-il pu se passer ?

Lien vers le labo :

https://ephec-my.sharepoint.com/:u:/g/personal/j_noel_ephec_be/EVL8o_OkdHNNr9IpqESROisBO-v_de6a58leYRWN2CZCzg?e=nGbQZl