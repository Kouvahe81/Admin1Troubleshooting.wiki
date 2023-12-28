# Situation 1
[Fichier source GNS3](https://moodle.ephec.be/pluginfile.php/602427/mod_page/content/5/Labo-Admin-I-2021-troubleshooting-dns-1.gns3project)

Symptôme : L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.

# Résolution

## Identification du problème :
Après démarrage des serveurs, sur le poste client-1, j'ai fait:
- un ping 8.8.8.8: Il marche car il transmet des paquets ICMP dans wireshark et dans la console client ça répond
- un ping www.google.com devrait transmettre des paquests ICMP et DNS hors ce n'est pas le cas ici
- un nslookup donne:


![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/e02a5993-d49b-4a1e-bf45-ef296d919858)

Capture d'écran pour diagnostique après ping www.google.com
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/806e552f-78bb-40d2-86f5-f95c64a3ae8c)

L'analyse de cette capture nous indique un problème de résolution DNS. Dans ce cas ci le résolveur n'est pas atteint car c'est lui qui doit faire la requête DNS vers l'extérieur

## Proposition de solution 
- Après vérification des fichiers named.conf du résolveur et du dns je me rends compte que tout est ok sauf que dans le fichier dhcpd.conf du serveur dhcp il manque la directive qui doit renseigner l'ip du résolveur 
option domain-name-servers 192.168.0.1;

Après ajout de cette instruction, le ping www.google.com donne:
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/fabb161f-02c9-47f0-aa39-9c3a43dfd71b)

et la capture wireshark nous donne bien des paquets ICMP et DNS

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/ee45b647-2ca5-45ea-a9a9-ca3ae872291f)


# Situation 2
[Fichier source GNS3](https://moodle.ephec.be/pluginfile.php/602427/mod_page/content/5/Labo-Admin-I-2021-troubleshooting-dns-2.gns3project)

Symptôme : L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

# Résolution

## Identification du problème :

Après démarrage des serveurs, sur le poste client-1, j'ai fait:
ping www.formation.lab et j'obtiens:
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/d458ea2e-d85c-439b-bfb7-61162b93a640)

La capture Wireshark donne quant à elle:
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/2556a2d0-c5ef-4355-8c5f-1feed53abcd9)

Au vu de ce résultat je me rends compte que le résolveur ne redirige pas la demande vers le soa car c'est lui qui contient le fichier de zone ce qui n'est pas le cas ici. 

Dans le fichier named.conf du résolveur, il manque la directive:


          zone "formation.lab" IN {
                  type forward;
                  forwarders { 192.168.0.2; };
                  forward only;
          };

Après ajout et redémarrage du serveur resolver j'obtiens bien:
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/2768a471-c47c-4454-a07c-8b69168844b8)
Et la capture Wireshark indique bien la résolution du nom de domaine formation.lab
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/50e8eb5b-1754-4772-bf2f-66c28d66d88d)



# Situation 3
[Fichier source GNS3](https://moodle.ephec.be/pluginfile.php/602427/mod_page/content/5/Labo-Admin-I-2021-troubleshooting-dns-3.gns3project)

Symptôme : Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.

# Résolution

## Identification du problème :


![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/3d1e207c-957f-4c60-8fee-1dd295384600)

Le message "SERVFAIL" dans la réponse de la commande nslookup indique qu'il y a eu une erreur côté serveur lors de la résolution du nom de domaine [www.formation.lab](http://www.formation.lab/).
Suite à cette erreur je vais vérifier la configuration du fichier formation.lab en faisant:

named-checkzone formation.lab /etc/bind/formation.lab

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/7d3d0213-9fab-4503-9440-cd05782ae5cc)

c
qui  m'indique que le fichier ne peut être chargé car il y a une erreur.
Après avoi inspecté j'ai remarque qu'il manquait un '.' à la directive  

@ IN NS soa.formation.lab


![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/7b0358d6-ea38-4be8-b70e-a23f51804519)

Après avoir ajouter le '.' à la directive voici la réponse après nslookup www.formation.lab de même que ping www.

Après on obtient:

![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/de961f52-3ad5-4a6d-b9b1-dfd9a28dd3ab)




![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/78c86d74-b499-4fc1-b4dc-830c1166b570)





