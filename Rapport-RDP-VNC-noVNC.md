![logo UCAD](./media/image1.jpg "logo")

**Université Cheikh Anta Diop de Dakar**

**École Supérieure Polytechnique de Dakar**

**Département Génie Informatique**

**Année universitaire 2026/2027**

**Cours : Services Réseaux Avancés**

**Compte rendu des TP RDP, VNC et noVNC**

**Prénoms et Noms :  
Serigne Saliou Gningue**

**Mouhamadou Mourtala Mbacké**

**Classe : GLSI-3A**

Enseignant : Dr GUEYE

# Introduction

Ces trois TP portent sur la prise de contrôle d'un ordinateur à distance. Nous commençons par RDP, le protocole de Windows, puis nous passons à VNC, et enfin à noVNC qui permet de voir le bureau dans un navigateur.

Nous avons travaillé avec notre PC sous Windows 11 Professionnel et une machine virtuelle Ubuntu 24.04 dans VirtualBox. Pour chaque TP, nous donnons les commandes utilisées avec leur explication, puis les captures de nos manipulations. Lorsque nous nous sommes écartés de l'énoncé, nous l'indiquons et nous expliquons pourquoi.

| **Machine**                             | **Adresses**                                                           |
|-----------------------------------------|------------------------------------------------------------------------|
| PC Windows 11 Pro (Ahmadou-9959)        | 192.168.1.16 en Wi-Fi ; 192.168.56.1 sur le réseau privé de VirtualBox |
| Machine virtuelle Ubuntu (vault-node-1) | 192.168.56.11, utilisateur vboxuser                                    |

# TP 1 : RDP (Bureau à distance)

RDP utilise le port 3389. Il y a toujours deux rôles : le serveur, qui est la machine contrôlée, et le client, qui est la machine depuis laquelle on contrôle.

## Partie 1 : activer le Bureau à distance sur Windows

Nous avons d'abord vérifié l'édition de Windows. Le Bureau à distance ne peut servir de serveur que sur les éditions Pro, Entreprise et Éducation, pas sur Famille. Notre PC est en Windows 11 Professionnel, c'est donc bon.

![édition de Windows](./media/image2.png "édition de Windows")

*Capture 1 : édition de Windows*

Dans Paramètres, Système, Bureau à distance, nous avons activé l'option et noté le nom du PC (Ahmadou-9959). L'authentification au niveau du réseau, qui oblige le client à s'identifier avant d'ouvrir la session, est cochée par défaut, et le compte HP a déjà l'accès car il est administrateur.

![Bureau à distance activé](./media/image3.png "Bureau à distance activé")

*Capture 2 : Bureau à distance activé*

Pour le pare-feu, nous avons affiché les règles du groupe « Bureau à distance » avec PowerShell, à la place de l'interface graphique. Les trois règles entrantes sont activées.

| **Commande (PowerShell sur Windows)**                                                                | **Explication**                                                                |
|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| Get-NetFirewallRule -DisplayGroup "Bureau à distance" \| Select-Object DisplayName, Enabled, Profile | Liste les règles du groupe et indique si elles sont activées (Enabled à True). |
| ipconfig                                                                                             | Affiche l'adresse IP du PC, à donner au client : 192.168.1.16 en Wi-Fi.        |

![règles du pare-feu pour le Bureau à distance (TCP et UDP activées)](./media/image4.png "règles du pare-feu pour le Bureau à distance (TCP et UDP activées)")

*Capture 3 : règles du pare-feu pour le Bureau à distance (TCP et UDP activées)*

![adresse IP du PC](./media/image5.png "adresse IP du PC")

*Capture 4 : adresse IP du PC*

## Partie 2 : connexion depuis un client Windows

Notre PC est à la fois le serveur Windows et le poste client, donc nous ne pouvons pas nous y connecter avec l'outil Connexion Bureau à distance (mstsc). Nous avons fait de la machine virtuelle le serveur RDP, avec le logiciel xrdp, et nous avons gardé mstsc comme client. Le principe de la manipulation est le même.

| **Commande**                                             | **Explication**                                                                                                                                                                                                |
|----------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| sudo apt install xrdp                                    | Installe le serveur RDP sur la machine virtuelle (il écoute sur le port 3389).                                                                                                                                 |
| echo startxfce4 \> ~/.xsession                           | Indique à xrdp de lancer le bureau XFCE à l'ouverture de session. Sans ce fichier, la session se fermait aussitôt après la saisie du mot de passe.                                                             |
| sudo systemctl restart xrdp ; sudo systemctl status xrdp | Redémarre le service puis vérifie qu'il est « active (running) ».                                                                                                                                              |
| ssh -L 13389:127.0.0.1:3389 vboxuser@192.168.56.11       | Depuis Windows : ouvre un tunnel SSH. Le port 13389 de notre PC est relié au port 3389 de la machine virtuelle. Nous avons pris 13389 car le port 3389 de Windows est déjà utilisé par son propre serveur RDP. |

![ouverture du tunnel SSH depuis PowerShell](./media/image6.png "ouverture du tunnel SSH depuis PowerShell")

*Capture 5 : ouverture du tunnel SSH depuis PowerShell*

Dans mstsc, nous avons saisi 127.0.0.1:13389 dans le champ Ordinateur, puis les identifiants de la machine virtuelle. Le tunnel doit rester ouvert pendant toute la connexion : s'il est fermé, mstsc affiche une erreur de connexion.

Le bureau de la machine virtuelle s'affiche. Nous avons ouvert un terminal et tapé hostname et whoami, qui répondent vault-node-1 et vboxuser : c'est bien la machine distante qui réagit.

![bureau XFCE de la machine virtuelle dans mstsc, avec un terminal](./media/image7.png "bureau XFCE de la machine virtuelle dans mstsc, avec un terminal")

*Capture 6 : bureau XFCE de la machine virtuelle dans mstsc, avec un terminal*

Nous avons ensuite regardé les options de connexion demandées par le TP : Affichage (résolution et profondeur de couleur), Ressources locales (son, presse-papiers, imprimantes) et Expérience (qualité de connexion selon le débit).

![options de mstsc : Général, Affichage, Ressources locales et Expérience](./media/image8.png "options de mstsc : Général, Affichage, Ressources locales et Expérience")

*Capture 7 : options de mstsc : Général, Affichage, Ressources locales et Expérience*

## Partie 3 : connexion depuis un client Linux

| **Commande**                                | **Explication**                                                                                                         |
|---------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| sudo apt install remmina remmina-plugin-rdp | Installe Remmina, le client de Bureau à distance de Linux, avec son module RDP. Il était déjà à jour sur notre machine. |

Dans Remmina, nous avons choisi le protocole RDP, saisi l'adresse 192.168.56.1 (le PC Windows vu depuis la machine virtuelle) et l'utilisateur HP. Le serveur Windows a répondu et nous a présenté son certificat (CN = Ahmadou-9959), que nous avons accepté.

![certificat présenté par le serveur Windows](./media/image9.png "certificat présenté par le serveur Windows")

*Capture 8 : certificat présenté par le serveur Windows*

Nous n'avons pas pu afficher le bureau Windows. Windows 11 Pro n'accepte qu'une seule session à la fois, et ici le client Remmina tourne dans une machine virtuelle hébergée par ce même PC. La connexion a pris la place de notre session, ce qui a fait planter VirtualBox. Le TP suppose deux machines distinctes : avec un second PC Windows, le test se ferait sans problème.

![la connexion se termine : la session Windows est reprise et la machine virtuelle s'arrête](./media/image10.png "la connexion se termine : la session Windows est reprise et la machine virtuelle s'arrête")

*Capture 9 : la connexion se termine : la session Windows est reprise et la machine virtuelle s'arrête*

## Partie 4 : le Bureau à distance de VirtualBox

VirtualBox sait lui-même diffuser l'écran d'une machine virtuelle en RDP. Nous avons installé l'Extension Pack de la même version que VirtualBox (7.2.6), même si le serveur d'affichage à distance est déjà intégré à cette version.

![Extension Pack installé](./media/image11.png "Extension Pack installé")

*Capture 10 : Extension Pack installé*

Dans Configuration, Affichage, onglet Bureau à distance (visible en mode Expert), nous avons activé le serveur. Nous avons pris le port 3390 au lieu de 3389 de l'énoncé, parce que 3389 est déjà occupé par le serveur RDP de Windows. L'authentification est sur « Aucune », comme dans le TP. Nous la désactivons après les tests, car n'importe qui sur le réseau pourrait voir l'écran.

![réglages du Bureau à distance de VirtualBox](./media/image12.png "réglages du Bureau à distance de VirtualBox")

*Capture 11 : réglages du Bureau à distance de VirtualBox*

Après avoir démarré la machine virtuelle, nous nous sommes connectés avec mstsc à l'adresse du PC suivie du port : 192.168.1.16:3390. Le bureau Ubuntu s'affiche, et cette fois la session Windows n'est pas touchée.

![machine virtuelle affichée dans mstsc via VirtualBox](./media/image13.png "machine virtuelle affichée dans mstsc via VirtualBox")

*Capture 12 : machine virtuelle affichée dans mstsc via VirtualBox*

# TP 2 : VNC

VNC partage le bureau d'une machine Linux. Le port est 5900 plus le numéro d'écran : l'écran :2 est donc sur le port 5902. Ce protocole ne chiffre pas les échanges, d'où le tunnel SSH de la partie 3.

## Partie 1 : installation et configuration du serveur

TigerVNC et XFCE étaient déjà installés sur la machine virtuelle, nous l'avons vérifié avant de continuer.

| **Commande**                                      | **Explication**                                                                                                                                                     |
|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| dpkg -l \| grep -E "tigervnc\|xfce4 "             | Vérifie que TigerVNC (version 1.13.1) et XFCE sont installés. Sinon : sudo apt install tigervnc-standalone-server xfce4 xfce4-goodies.                              |
| cat \> ~/.vnc/xstartup ; chmod +x ~/.vnc/xstartup | Crée le fichier lu au démarrage de la session VNC, qui doit lancer XFCE (contenu ci-dessous), puis le rend exécutable. Le TP utilise nano, le résultat est le même. |
| vncserver :2                                      | Démarre le serveur sur l'écran :2. Le mot de passe VNC est demandé à la première utilisation.                                                                       |
| vncserver -list ; ss -tlnp \| grep 5902           | Vérifie que la session existe et que le port 5902 est ouvert.                                                                                                       |

Contenu du fichier ~/.vnc/xstartup :

> \#!/bin/bash
>
> unset SESSION_MANAGER
>
> unset DBUS_SESSION_BUS_ADDRESS
>
> xrdb \$HOME/.Xresources
>
> exec startxfce4

Résultat obtenu :

> \$ vncserver :2
>
> New Xtigervnc server 'vault-node-1.interne:2 (vboxuser)' on port 5902 for display :2.
>
> \$ vncserver -list
>
> X DISPLAY \# RFB PORT \# RFB UNIX PATH PROCESS ID \#SERVER
>
> 2 5902 4649 Xtigervnc

Nous avons fait deux changements par rapport à l'énoncé :

Le premier concerne l'écran. Nous utilisons :2 au lieu de :1, car le serveur graphique de la session locale d'Ubuntu occupe déjà :1 (message « A X11 server is already running for display :1 »).

Le second concerne le fichier xstartup. Nous avons écrit exec startxfce4 au lieu de startxfce4 &. Avec le « & », le script se termine aussitôt, TigerVNC croit que la session est finie et l'arrête, ce qui donnait un écran noir.

## Partie 2 : connexion depuis une machine cliente

Dans la configuration, le serveur n'accepte que les connexions venant de la machine virtuelle elle-même (localhost=yes). Pour suivre l'ordre du TP, nous avons autorisé temporairement l'accès direct, sur le réseau privé de VirtualBox. Côté Windows, nous avons téléchargé TigerVNC Viewer (version 1.16.2, un exécutable sans installation).

| **Commande**                                    | **Explication**                                                                                                 |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| vncserver -kill :2 ; vncserver :2 -localhost no | Arrête la session puis la relance en acceptant les connexions du réseau. Le port 5902 écoute alors sur 0.0.0.0. |
| 192.168.56.11:2                                 | Adresse saisie dans TigerVNC Viewer : le serveur, deux-points, le numéro d'écran.                               |

Après le mot de passe VNC, le bureau XFCE s'affiche. Nous avons ouvert un terminal pour tester : hostname et whoami donnent vault-node-1 et vboxuser.

![bureau de la machine virtuelle dans TigerVNC Viewer](./media/image14.png "bureau de la machine virtuelle dans TigerVNC Viewer")

*Capture 13 : bureau de la machine virtuelle dans TigerVNC Viewer*

## Partie 3 : sécuriser avec un tunnel SSH

Nous avons refermé l'accès direct, puis ouvert un tunnel SSH depuis Windows. Le client VNC se connecte alors à notre propre PC (localhost), et SSH transporte les données chiffrées jusqu'au serveur.

| **Commande**                                      | **Explication**                                                                                                    |
|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| vncserver -kill :2 ; vncserver :2 -localhost yes  | Relance le serveur pour qu'il n'écoute plus que sur 127.0.0.1 (accès direct fermé).                                |
| ssh -L 5902:127.0.0.1:5902 vboxuser@192.168.56.11 | Sur Windows : relie le port 5902 de notre PC au port 5902 de la machine virtuelle. La fenêtre doit rester ouverte. |
| localhost:5902                                    | Adresse saisie dans TigerVNC Viewer à la place de l'IP du serveur.                                                 |
| ss -tnp \| grep 5902                              | Sur la machine virtuelle : montre d'où vient la connexion VNC.                                                     |

![bureau de la machine virtuelle affiché par le tunnel (localhost:5902)](./media/image15.png "bureau de la machine virtuelle affiché par le tunnel (localhost:5902)")

*Capture 14 : bureau de la machine virtuelle affiché par le tunnel (localhost:5902)*

Pour vérifier que la connexion passe bien par SSH, nous avons regardé l'origine de la connexion côté serveur. Elle vient de 127.0.0.1 et non de l'adresse de notre PC (192.168.56.1) : c'est l'extrémité du tunnel qui parle au serveur VNC.

![la connexion VNC arrive de 127.0.0.1, donc du tunnel](./media/image16.png "la connexion VNC arrive de 127.0.0.1, donc du tunnel")

*Capture 15 : la connexion VNC arrive de 127.0.0.1, donc du tunnel*

# TP 3 : noVNC

noVNC est un client VNC écrit pour le navigateur : rien à installer sur le poste client. Le navigateur ne sait parler qu'en HTTP et WebSocket, alors que le serveur VNC utilise son propre protocole. Websockify fait la traduction entre les deux.

## Installation et lancement (étapes 1 à 3)

| **Commande**                                                | **Explication**                                                                                                                                  |
|-------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| sudo apt install git python3-pip -y                         | Installe git (pour télécharger noVNC) et pip (pour installer Websockify).                                                                        |
| cd /opt ; sudo git clone https://github.com/novnc/noVNC.git | Télécharge noVNC dans /opt/noVNC.                                                                                                                |
| sudo pip3 install websockify --break-system-packages        | Installe Websockify. L'option est nécessaire sur Ubuntu 24.04, que l'énoncé ne prévoit pas.                                                      |
| cd /opt/noVNC ; ./utils/novnc_proxy --vnc localhost:5902    | Lance le serveur web de noVNC sur le port 6080 et le relie à la session VNC. Nous avons mis 5902 à la place de 5901 de l'énoncé, comme pour VNC. |

![noVNC lancé : le port 6080 est relié au port 5902](./media/image17.png "noVNC lancé : le port 6080 est relié au port 5902")

*Capture 16 : noVNC lancé : le port 6080 est relié au port 5902*

La session VNC et son fichier xstartup (étape 2 de l'énoncé) sont ceux du TP précédent, nous ne les avons pas refaits.

## Accès depuis le navigateur

Dans le navigateur de Windows, nous avons ouvert http://192.168.56.11:6080/vnc.html, cliqué sur Connecter et saisi le mot de passe VNC. Le bureau s'affiche dans la page. Le bandeau rouge indique que la connexion n'est pas en HTTPS.

![bureau de la machine virtuelle dans le navigateur (accès direct)](./media/image18.png "bureau de la machine virtuelle dans le navigateur (accès direct)")

*Capture 17 : bureau de la machine virtuelle dans le navigateur (accès direct)*

## Tunnel SSH (étape 5)

Comme pour VNC, nous avons passé par un tunnel pour chiffrer les échanges. Le navigateur se connecte alors à localhost.

| **Commande**                                      | **Explication**                                                                                          |
|---------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| ssh -L 6080:localhost:6080 vboxuser@192.168.56.11 | Sur Windows : relie le port 6080 de notre PC à celui de la machine virtuelle. Fenêtre à laisser ouverte. |
| http://localhost:6080/vnc.html                    | Adresse ouverte dans le navigateur.                                                                      |

![bureau affiché dans le navigateur par le tunnel (localhost:6080)](./media/image19.png "bureau affiché dans le navigateur par le tunnel (localhost:6080)")

*Capture 18 : bureau affiché dans le navigateur par le tunnel (localhost:6080)*

## Démarrage automatique et redémarrage (étape 6)

Tels que nous les avons lancés, VNC et noVNC ne repartent pas tout seuls après un redémarrage. Nous avons donc créé deux services systemd. Le premier lance la session VNC :2, le second lance noVNC une fois la session démarrée.

Fichier /etc/systemd/system/vncserver@.service :

> \[Unit\]
>
> Description=TigerVNC sur l'ecran :%i
>
> After=network.target
>
> \[Service\]
>
> Type=forking
>
> User=vboxuser
>
> WorkingDirectory=/home/vboxuser
>
> ExecStartPre=-/usr/bin/vncserver -kill :%i
>
> ExecStart=/usr/bin/vncserver :%i -localhost yes
>
> ExecStop=/usr/bin/vncserver -kill :%i
>
> Restart=on-failure
>
> \[Install\]
>
> WantedBy=multi-user.target

Fichier /etc/systemd/system/novnc.service :

> \[Unit\]
>
> Description=noVNC (navigateur vers VNC :2)
>
> After=vncserver@2.service
>
> Requires=vncserver@2.service
>
> \[Service\]
>
> Type=simple
>
> User=vboxuser
>
> ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5902
>
> Restart=on-failure
>
> \[Install\]
>
> WantedBy=multi-user.target

| **Commande**                                                                                                            | **Explication**                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| sudo systemctl daemon-reload                                                                                            | Fait relire les fichiers de service à systemd.                                                                           |
| sudo systemctl enable --now vncserver@2.service novnc.service                                                           | Active les deux services au démarrage (enable) et les lance tout de suite (--now).                                       |
| sudo reboot                                                                                                             | Redémarre la machine virtuelle pour le test.                                                                             |
| systemctl is-enabled vncserver@2.service novnc.service ; systemctl is-active vncserver@2.service novnc.service ; uptime | Après le redémarrage : les services sont-ils activés et en marche, et depuis combien de temps la machine tourne-t-elle ? |

Après le redémarrage, uptime indique une minute, les deux services sont enabled et active, et les ports 5902 et 6080 sont à l'écoute, sans que nous ayons rien lancé à la main.

![services actifs après le redémarrage](./media/image20.png "services actifs après le redémarrage")

*Capture 19 : services actifs après le redémarrage*

![bureau affiché dans le navigateur après le redémarrage](./media/image21.png "bureau affiché dans le navigateur après le redémarrage")

*Capture 20 : bureau affiché dans le navigateur après le redémarrage*

## Questions de réflexion

**À quoi sert Websockify dans noVNC ?** Le navigateur ne parle qu'en HTTP et WebSocket, alors que le serveur VNC utilise son propre protocole. Websockify reçoit ce que dit le navigateur sur le port 6080, le traduit en VNC pour le port 5902, et fait l'inverse pour l'image. Sans lui, un navigateur ne peut pas parler à un serveur VNC.

**Quelle différence entre noVNC et les autres clients VNC ?** Un client VNC classique (TigerVNC Viewer, RealVNC) est un logiciel à installer sur chaque poste. noVNC fonctionne dans le navigateur, sur n'importe quel système, mais demande en plus Websockify sur le serveur.

**Avantages et inconvénients de noVNC par rapport à une application native ?** Son avantage est de ne rien installer sur le poste client, ce qui est pratique pour dépanner depuis n'importe quel appareil. Ses inconvénients sont des composants en plus à installer et à entretenir côté serveur, des performances un peu moindres et moins d'options qu'un client natif. Sans HTTPS, la page web n'est pas chiffrée, d'où le tunnel SSH.

# Conclusion

Ces trois TP nous ont montré trois façons de prendre le contrôle d'une machine à distance. RDP est intégré à Windows et au bureau de VirtualBox. VNC est un standard simple, mais sans chiffrement, ce que nous avons corrigé avec un tunnel SSH. noVNC rend l'accès possible depuis un simple navigateur, au prix de composants supplémentaires sur le serveur.

Nous avons aussi retenu plusieurs points pratiques : Windows 11 Pro n'autorise qu'une session à la fois, ce qui a bloqué le test de Remmina sur un seul PC ; il faut choisir un autre port quand le 3389 est déjà pris ; et un service systemd est nécessaire pour que VNC et noVNC redémarrent seuls.
