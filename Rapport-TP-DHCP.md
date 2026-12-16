![](./media/d2e89238c5043a9b0e0fa6dffb3eeb1bded9628a.jpg)

**Université Cheikh Anta Diop de Dakar**

**École Supérieure Polytechnique de Dakar**

**Département Génie Informatique**

**Année universitaire 2026/2027**

**Cours : Services Réseaux Avancés**

**Compte rendu du TP DHCP avec Kea**

**Prénoms et Noms :**

Serigne Saliou Gningue

Mouhamadou Mourtala Mbacké

Classe : GLSI-3A

Enseignant : Dr GUEYE

# **Introduction**

Ce TP porte sur le protocole DHCP, qui donne automatiquement une adresse IP à une machine qui arrive sur un réseau. Nous avons utilisé Kea, le serveur DHCP de l'ISC. Le TP comporte cinq étapes : installer Kea et configurer un sous-réseau avec une plage d'adresses et une réservation, valider la configuration, observer l'échange entre un client et le serveur, vérifier la réservation, puis ranger les baux dans une base MySQL.

Nous avons travaillé avec deux machines virtuelles Ubuntu 24.04 dans VirtualBox. Pour ne pas gêner un autre serveur DHCP, elles sont reliées entre elles par un réseau interne VirtualBox nommé lab-dhcp, qui ne touche ni le Wi-Fi ni le réseau de l'école.

| **Machine**                          | **Rôle**                                    | **Adresse**                                           |
|--------------------------------------|---------------------------------------------|-------------------------------------------------------|
| vault-node-1 (utilisateur vboxuser)  | Serveur DHCP Kea et base de données MariaDB | 192.168.10.1/24 sur la carte enp0s9 (réseau lab-dhcp) |
| vault-node-2 (clone de vault-node-1) | Client DHCP                                 | Aucune adresse fixe : elle est donnée par Kea         |

Une partie des captures (installation, création de la base, sauvegarde et droits du fichier de configuration) a été faite sur la machine virtuelle de Serigne Saliou, qui a suivi les mêmes commandes ; nous l'indiquons dans la légende. Toutes les autres viennent de vault-node-1 et vault-node-2.

## **Rappel : les quatre messages DHCP (DORA)**

Quand un client démarre, il n'a pas d'adresse et ne connaît pas le serveur. Il parle donc en diffusion (broadcast), du port UDP 68 vers le port UDP 67 :

- **Discover** : le client demande s'il y a un serveur DHCP.

- **Offer** : le serveur propose une adresse.

- **Request** : le client demande à utiliser l'adresse proposée.

- **Acknowledge (ACK)** : le serveur confirme. Le client reçoit un bail, c'est-à-dire un droit d'utiliser l'adresse pendant une durée donnée.

# **Étape 1 : installer Kea et configurer un sous-réseau**

## **Installation**

| **Commande (sur le serveur)**                                 | **Explication**                                                                                                         |
|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| sudo apt install -y kea-dhcp4-server kea-admin mariadb-server | Installe le serveur DHCP pour IPv4, les outils d'administration de Kea (dont kea-admin, utile pour la base) et MariaDB. |
| dpkg -l \| grep -E "kea\|mariadb-server"                      | Vérifie les paquets installés et leur version.                                                                          |

![](./media/d81837eb415157c929a4062190d3a6b692586e40.png)

*Capture 1 : installation de Kea et de MariaDB (machine de Serigne Saliou)*

![](./media/38a7a0f0db8aba7335441abccef4028311ec3d65.png)

*Capture 2 : paquets installés sur vault-node-1 : Kea 2.4.1 et MariaDB 10.11.14*

## **Le réseau du laboratoire**

Les deux machines ont déjà une carte réseau pour internet et pour l'accès SSH. Pour le TP, nous avons ajouté à vault-node-1 une troisième carte (adaptateur 3), en mode « Réseau interne » et nommée lab-dhcp. Seules les machines qui utilisent ce nom se voient, et aucun autre serveur DHCP n'y répond.

![](./media/096dbede03f53d9359d453a1c6e53658b169caf4.png)

*Capture 3 : adaptateur 3 de vault-node-1 sur le réseau interne lab-dhcp*

Le serveur DHCP doit avoir une adresse fixe sur ce réseau. Nous lui avons donné 192.168.10.1 avec Netplan, sur la nouvelle carte enp0s9 :

| **Commande (sur vault-node-1)**              | **Explication**                                                                                                                                          |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| sudo tee /etc/netplan/60-dhcp-lab.yaml       | Crée le fichier de configuration réseau avec l'adresse 192.168.10.1/24 pour enp0s9.                                                                      |
| sudo chmod 600 /etc/netplan/60-dhcp-lab.yaml | Réserve le fichier à root, car Netplan refuse les fichiers lisibles par tous.                                                                            |
| sudo netplan apply                           | Applique la configuration. Les avertissements affichés concernent un autre fichier (01-network-manager-all.yaml) et n'ont pas d'effet sur notre travail. |
| ip -br address show enp0s9                   | Vérifie que la carte est UP avec l'adresse 192.168.10.1/24.                                                                                              |

![](./media/922a02b4a1fe2d29faf20eac753167c445ff8948.png)

*Capture 4 : adresse 192.168.10.1/24 donnée à enp0s9*

Pour le client, nous avons cloné vault-node-1 en vault-node-2, puis nous l'avons relié au même réseau interne, uniquement sur son adaptateur 1. Un clone garde la même adresse MAC que la machine d'origine, ce qui poserait un conflit : nous avons donc généré une nouvelle adresse avec le bouton à droite du champ. Nous avons noté la nouvelle adresse, 08:00:27:0B:AF:17, car la réservation s'appuie dessus.

![](./media/50ef23444ddefc6c2113b3d1f0a872f57de9f032.png)

*Capture 5 : adaptateur 1 de vault-node-2 sur lab-dhcp, avec sa nouvelle adresse MAC*

## **Le fichier de configuration**

Kea se configure dans le fichier /etc/kea/kea-dhcp4.conf, au format JSON. Nous avons suivi l'exemple du cours en changeant seulement la carte réseau (enp0s9) et en ajoutant la réservation :

![](./media/c5fe5a29e89b1e4d6d531f63d90a5154df59f937.png)

*Capture 6 : fichier /etc/kea/kea-dhcp4.conf (version de départ, bail dans un fichier)*

| **Partie du fichier**                     | **Rôle**                                                                                                                                        |
|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| interfaces-config                         | Carte sur laquelle Kea écoute : enp0s9, celle du réseau lab-dhcp.                                                                               |
| lease-database                            | Où Kea range les baux. Au départ : un fichier (type memfile) /var/lib/kea/kea-leases4.csv.                                                      |
| valid-lifetime, renew-timer, rebind-timer | Durée d'un bail (3600 s), moment où le client essaie de le renouveler (900 s) et moment où il cherche un autre serveur (1800 s).                |
| authoritative                             | Le serveur répond « NACK » aux demandes d'adresses qui ne viennent pas de lui.                                                                  |
| subnet4 et pools                          | Le sous-réseau 192.168.10.0/24 et la plage d'adresses distribuées : de 192.168.10.100 à 192.168.10.200.                                         |
| reservations                              | La réservation : la machine dont l'adresse MAC est 08:00:27:0b:af:17 reçoit toujours 192.168.10.50 (hors de la plage) et le nom client-reserve. |
| option-data                               | Informations données avec l'adresse : passerelle (192.168.10.1), serveurs DNS (1.1.1.1 et 8.8.8.8) et domaine glsi.local.                       |

# **Étape 2 : valider la syntaxe puis redémarrer**

Avant de modifier le fichier, nous en avons gardé une copie. Une erreur dans le JSON empêcherait Kea de démarrer, il faut donc toujours tester avant de redémarrer.

![](./media/139faa3f5a61ff2175c67a37031c9db9d1c6254e.png)

*Capture 7 : copie de sauvegarde du fichier de configuration (machine de Serigne Saliou)*

| **Commande (sur vault-node-1)**                             | **Explication**                                                                                                                                                      |
|-------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.old | Garde le fichier d'origine.                                                                                                                                          |
| sudo -u \_kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf          | Teste le fichier sans lancer le serveur. Nous le faisons avec l'utilisateur \_kea, celui qui lancera le service, pour être sûrs qu'il a le droit de lire le fichier. |
| sudo systemctl restart kea-dhcp4-server                     | Redémarre le service pour qu'il lise la configuration.                                                                                                               |
| sudo systemctl status kea-dhcp4-server --no-pager           | Affiche l'état du service.                                                                                                                                           |

![](./media/7b3d98c38a8ce555b50a48efdc0f7ca9f1a5346f.png)

*Capture 8 : test de la configuration, redémarrage et service actif*

Le test affiche que le sous-réseau 192.168.10.0/24 a été ajouté et que Kea écoute sur enp0s9. Le service est active (running).

# **Étape 3 : observer l'échange DORA**

Un client demande son adresse au démarrage. Nous avons donc lancé la capture sur le serveur avant d'allumer le client. Le TP propose Wireshark ; nous avons utilisé tcpdump directement dans la machine virtuelle, car il fait la même chose en ligne de commande et enregistre un fichier .pcap que Wireshark peut ouvrir ensuite.

| **Commande**                                                             | **Explication**                                                                                                                                          |
|--------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| sudo tcpdump -i enp0s9 -n -w /tmp/dora.pcap ; 'port 67 or port 68'       | Sur vault-node-1 : capture sur enp0s9, sans résoudre les noms (-n), dans le fichier dora.pcap, en ne gardant que les ports DHCP (67 serveur, 68 client). |
| ip -br address                                                           | Sur vault-node-2, une fois démarré : affiche l'adresse reçue.                                                                                            |
| sudo tcpdump -r /tmp/dora.pcap -n                                        | Relit le fichier : une ligne par paquet.                                                                                                                 |
| sudo tcpdump -r /tmp/dora.pcap -n -v \| grep -E "^\[0-9\]\|DHCP-Message" | Relit en détail et ne garde que l'heure et le type de chaque message.                                                                                    |

![](./media/7f453d1008931dbb2f701d4c8159ebd2087c0445.png)

*Capture 9 : capture lancée sur vault-node-1 : 8 paquets reçus, aucun perdu*

![](./media/5734afd77410d4528e8fd30490c78fda047a8631.png)

*Capture 10 : vault-node-2 a reçu l'adresse 192.168.10.50/24*

![](./media/f33a8b681fc58e5d04191900dbd59dcec61ad33f.png)

*Capture 11 : les messages DHCP échangés, dans l'ordre*

Voici ce que montrent les huit paquets :

| **Heure**    | **Sens**                   | **Message**                                                                 |
|--------------|----------------------------|-----------------------------------------------------------------------------|
| 17:20:45.555 | client vers serveur        | Request : le client redemande 10.0.2.15, son ancienne adresse du réseau NAT |
| 17:20:45.558 | serveur vers client        | NACK : refusé, cette adresse n'appartient pas à 192.168.10.0/24             |
| 17:20:45.589 | client vers serveur        | Discover : le client repart de zéro                                         |
| 17:20:45.591 | serveur vers 192.168.10.50 | Offer : le serveur propose 192.168.10.50                                    |
| 17:20:45.595 | client vers serveur        | Request : le client demande 192.168.10.50                                   |
| 17:20:45.597 | serveur vers 192.168.10.50 | ACK : le serveur confirme                                                   |
| 17:22:56     | client vers serveur        | Request : nouvelle demande                                                  |
| 17:22:56     | serveur vers 192.168.10.50 | ACK : même adresse                                                          |

**Le premier échange (Request puis NACK) est normal.** Le client se souvenait de l'adresse reçue sur son ancien réseau (le NAT de VirtualBox) et a essayé de la reprendre. Comme Kea est authoritative, il l'a refusée tout de suite, et le client a recommencé par un Discover. Les quatre messages Discover, Offer, Request et ACK sont bien présents ensuite.

**Les adresses des paquets.** Le client n'a pas encore d'adresse : il écrit depuis 0.0.0.0 vers 255.255.255.255 (diffusion), du port 68 au port 67. Le serveur répond depuis 192.168.10.1. Le message de détail contient aussi l'adresse MAC du client (08:00:27:0b:af:17), qui sert à reconnaître la réservation, et son nom (vault-node-2).

![](./media/e513dba2905aa212f4c9b0f8d83a5a5184146aa5.png)

*Capture 12 : lecture détaillée du fichier (début) : Request, NACK et Discover*

# **Étape 4 : vérifier la réservation**

Le client a reçu 192.168.10.50, qui est l'adresse réservée pour sa MAC et qui se trouve hors de la plage .100 à .200. C'est donc bien la réservation qui a servi, et non la plage. Pour voir ce que Kea a noté, nous avons lu le fichier des baux :

| **Commande (sur vault-node-1)**       | **Explication**                                                 |
|---------------------------------------|-----------------------------------------------------------------|
| sudo cat /var/lib/kea/kea-leases4.csv | Affiche les baux : adresse, MAC, durée, date d'expiration, nom. |

![](./media/9af9cae0c071c67a3ac26fe886b03361c9611e73.png)

*Capture 13 : fichier des baux : 192.168.10.50 pour 08:00:27:0b:af:17 (client-reserve)*

Il y a deux lignes pour la même adresse, avec la même MAC et le même nom. Elles correspondent aux deux ACK de la capture : la première expire à 18:20:45 (17:20:45 plus 3600 secondes) et la seconde à 18:22:56 (17:22:56 plus 3600 secondes). À chaque demande, le client reçoit la même adresse, ce qui répond au point de contrôle de l'étape.

# **Étape 5 : passer à une base MySQL**

Jusqu'ici, Kea range les baux dans un fichier texte. Une base de données est plus fiable et permet de les interroger. Nous avons utilisé MariaDB, compatible avec MySQL.

## **Préparer la base**

| **Commande (dans le client mariadb)**                      | **Explication**                                                                                                                               |
|------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| CREATE DATABASE kea;                                       | Crée la base qui contiendra les tables de Kea.                                                                                                |
| CREATE USER 'kea'@'localhost' ; IDENTIFIED BY 'Passer123'; | Crée l'utilisateur kea, qui ne peut se connecter que depuis la machine elle-même. Le mot de passe est un mot de passe de test du laboratoire. |
| GRANT ALL PRIVILEGES ON kea.\* TO 'kea'@'localhost';       | Lui donne tous les droits sur la base kea, et seulement sur elle.                                                                             |
| FLUSH PRIVILEGES;                                          | Applique les droits tout de suite.                                                                                                            |

![](./media/facfa22a0aab8f9603423b35c505dc298456a6c6.png)

*Capture 14 : création de la base kea (machine de Serigne Saliou)*

![](./media/6736aa11bd54e4155c27c9cb9bb915774dd952da.png)

*Capture 15 : création de l'utilisateur kea et de ses droits sur vault-node-1*

Sur cette capture, les deux commandes SHOW USERS; et SHOW USER; renvoient une erreur de syntaxe, car elles n'existent pas dans MariaDB. Cela n'a pas d'effet sur la suite.

Ensuite, kea-admin crée toutes les tables dont Kea a besoin :

| **Commande**                                              | **Explication**                                                                         |
|-----------------------------------------------------------|-----------------------------------------------------------------------------------------|
| sudo kea-admin db-init mysql -u kea -p 'Passer123' -n kea | Crée les tables dans la base kea. Le message final indique la version du schéma (19.0). |
| sudo mariadb -e "SHOW TABLES;" kea                        | Liste les tables créées.                                                                |
| sudo mariadb -e "DESCRIBE lease4;" kea                    | Montre la table lease4, qui contiendra les baux IPv4.                                   |

![](./media/691edc08f3782874fac480b984928fd1c6d5d16b.png)

*Capture 16 : initialisation de la base et liste des tables (début)*

![](./media/ad98d140e6b08c1a5e6b543d649fb0c3f8e54db2.png)

*Capture 17 : structure de la table lease4 : adresse, MAC, expiration, nom, etc.*

La table lease4 garde, pour chaque bail, l'adresse (address, sous forme de nombre), l'adresse MAC (hwaddr), la date d'expiration (expire) et le nom de la machine (hostname).

## **Changer la configuration de Kea**

Il suffit de remplacer le bloc lease-database, qui pointait vers le fichier CSV, par un bloc qui pointe vers la base :

> "lease-database": {
>
> "type": "mysql",
>
> "name": "kea",
>
> "user": "kea",
>
> "password": "Passer123",
>
> "host": "127.0.0.1",
>
> "port": 3306
>
> },

Le fichier contient maintenant un mot de passe. Nous avons donc réservé sa lecture à root et au groupe \_kea, celui du service :

| **Commande (sur vault-node-1)**               | **Explication**                                                       |
|-----------------------------------------------|-----------------------------------------------------------------------|
| sudo chown root:\_kea /etc/kea/kea-dhcp4.conf | Le fichier appartient à root, groupe \_kea.                           |
| sudo chmod 640 /etc/kea/kea-dhcp4.conf        | Root lit et écrit, le groupe \_kea lit, les autres n'ont aucun droit. |

![](./media/abe1d0f13da77ac65c5063df04765330884a892d.png)

*Capture 18 : droits du fichier de configuration (machine de Serigne Saliou)*

## **Un problème rencontré : l'erreur de connexion à la base**

Avec "host": "localhost", le test de syntaxe -t passait, mais le service ne démarrait pas (failed). Le test de syntaxe ne se connecte pas à la base ; c'est le démarrage qui le fait. Le journal (journalctl -u kea-dhcp4-server) donnait l'erreur : Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (13). Avec localhost, Kea passe par le fichier-socket de MySQL, et le code 13 veut dire « permission refusée » : le service n'a pas le droit de l'ouvrir. Notre commande mysql -u kea fonctionnait pourtant, ce qui montre que l'utilisateur et ses droits étaient bons.

Nous avons remplacé localhost par 127.0.0.1, pour que Kea passe par le réseau local et non par le fichier-socket :

| **Commande**                                                                     | **Explication**                                |
|----------------------------------------------------------------------------------|------------------------------------------------|
| sudo sed -i 's/"host": "localhost"/"host": "127.0.0.1"/' /etc/kea/kea-dhcp4.conf | Remplace l'adresse de la base dans le fichier. |
| sudo systemctl restart kea-dhcp4-server                                          | Redémarre le service.                          |

![](./media/938fe16265d1159a93d8b9282539c802201ca2bd.png)

*Capture 19 : le service Kea démarre avec la base MySQL (host 127.0.0.1)*

## **Vérification : le bail est dans la base**

Pour que le client redemande une adresse, nous avons redémarré vault-node-2 avec sudo reboot. Il a de nouveau reçu 192.168.10.50 :

![](./media/3d0f448d7a38ebf17ca2f23a6548ea2886539b2e.png)

*Capture 20 : vault-node-2 reçoit toujours 192.168.10.50 avec la base MySQL*

Puis nous avons lu le bail directement dans la base :

| **Commande (sur vault-node-1)**                                                                        | **Explication**                                                                                                                  |
|--------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| sudo mysql -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, hostname, expire FROM kea.lease4;" | Affiche les baux. INET_NTOA convertit l'adresse, stockée comme un nombre, en écriture 192.168.10.50 ; HEX affiche l'adresse MAC. |

![](./media/a318deafec4a3026e8719520ee2e839153fd75bc.png)

*Capture 21 : le bail de 192.168.10.50 lu dans la table lease4*

La ligne montre l'adresse 192.168.10.50, la MAC 0800270BAF17 (celle du client, sans les deux-points) et le nom client-reserve, avec une expiration une heure plus tard. Les baux sont donc maintenant rangés dans MySQL et non plus dans le fichier CSV.

## **Ce que nous n'avons pas fait : l'API REST**

La dernière partie du TP demande d'interroger les baux par l'API REST de Kea (kea-ctrl-agent, commande lease4-get-all). Nous ne l'avons pas réalisée : nous nous sommes arrêtés à la vérification directement dans la base, qui prouve déjà que Kea utilise MySQL. L'API REST nécessite d'installer kea-ctrl-agent et d'activer la bibliothèque des commandes de baux.

# **Conclusion**

Ce TP nous a montré le fonctionnement complet d'un serveur DHCP : le client sans adresse appelle en diffusion, le serveur propose, le client demande, le serveur confirme. Nous l'avons vu paquet par paquet avec tcpdump, y compris un refus (NACK) causé par l'ancienne adresse du client.

Nous avons aussi retenu plusieurs points pratiques. Le sous-réseau configuré dans Kea doit correspondre à la carte sur laquelle il écoute. Une réservation attribue toujours la même adresse à une adresse MAC, et un clone de machine virtuelle doit recevoir une nouvelle adresse MAC. Le test kea-dhcp4 -t ne vérifie que la syntaxe : une erreur de connexion à la base n'apparaît qu'au démarrage du service. Enfin, passer à MySQL a demandé de protéger le fichier de configuration et d'utiliser 127.0.0.1 à la place de localhost.
