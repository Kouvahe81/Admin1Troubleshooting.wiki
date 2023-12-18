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
- Après vérification des fichiers named.conf du résolveur et du dns je me rends compte que tout est ok sauf que dans le fichier dhcpd.conf du serveur dhcp il manque l'intruction 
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





# Situation 3
[Fichier source GNS3](https://moodle.ephec.be/pluginfile.php/602427/mod_page/content/5/Labo-Admin-I-2021-troubleshooting-dns-3.gns3project)

Symptôme : Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.

# Résolution

## Identification du problème :




