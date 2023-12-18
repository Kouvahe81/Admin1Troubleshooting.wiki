# Situation 1
[Fichier source GNS3](https://moodle.ephec.be/pluginfile.php/602427/mod_page/content/5/Labo-Admin-I-2021-troubleshooting-dns-1.gns3project)

Symptôme : L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.

# Résolution

## Identification du problème :
Après démarrage des serveurs, sur le poste client-1, j'ai fait:
- un ping 8.8.8.8: Il marche car il transmet des paquets ICMP dans wireshark et dans la console client ça répond
- un ping www.google.com devrait transmettre des paquests ICMP et DNS hors ce n'est pas le cas ici
- un nslookup donne:
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/595784c9-2d7f-47bd-9447-e71f164a17b7)

Capture d'écran pour diagnostique:
![image](https://github.com/Kouvahe81/Admin1Troubleshooting/assets/93136077/3b244e43-83dd-4820-85af-39c5a2af4bbb)

L'analyse de cette capture nous indique un problème de résolution DNS. Dans ce cas ci le résolveur n'est pas atteint car c'est lui qui doit faire la requête DNS vers l'extérieur

## Proposition de solution 
- Après vérification des fichiers named.conf du résolveur et du dns je me rends compte que tout est ok sauf que dans le fichier dhcpd.conf du serveur dhcp il manque l'intruction 
option domain-name-servers 192.168.0.1;

Après ajout de cette instruction, le ping www.google.com donne:


