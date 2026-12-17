![](./media/d2e89238c5043a9b0e0fa6dffb3eeb1bded9628a.jpg)

**Université Cheikh Anta Diop de Dakar**

**École Supérieure Polytechnique de Dakar**

**Département Génie Informatique**

**Année universitaire 2026/2027**

**Cours : Services Réseaux Avancés**

**Compte rendu du TP DNS : cache, zones, Kea, serveur secondaire et sécurisation (groupe 4)**

**Prénoms et Noms :**

Serigne Saliou Gningue

Mouhamadou Mourtala Mbacké

Classe : GLSI-3A

Enseignant : Dr GUEYE

# **Introduction**

Ce TP prolonge les TP précédents (SSH, VNC et noVNC, DHCP avec Kea, DNS avec BIND9). Nous montons un petit réseau d'entreprise complet pour le domaine `groupe4.lab`, sur le réseau `192.168.4.0/24` :

- un serveur DNS primaire (ns1) qui sert aussi de cache récursif ;
- un serveur DNS secondaire (ns2) qui copie les zones de ns1 ;
- un serveur DHCP (Kea) qui distribue les adresses, les serveurs DNS et le nom de domaine ;
- un serveur d'applications (srv-web) joignable par son nom en SSH et en noVNC ;
- un poste client (client1) qui reçoit tout par DHCP.

L'énoncé comporte six étapes : cache récursif, zone directe, zone inverse, intégration de Kea, serveur secondaire et sécurisation. Nous les présentons dans cet ordre, après une partie de préparation.

Nous ne pouvions pas travailler sur un seul ordinateur. Les machines sont donc réparties sur nos deux PC, et reliées par **ZeroTier**, un réseau virtuel qui les place dans le même réseau local, comme si elles étaient branchées sur le même commutateur.

| **Machine** | **Rôle** | **Adresse** | **Hébergée sur le PC de** | **Système** |
|---|---|---|---|---|
| dhcp | Serveur DHCP Kea | 192.168.4.5 | Mouhamadou | Ubuntu 24.04 |
| ns1 | DNS primaire et cache récursif | 192.168.4.10 | Mouhamadou | Ubuntu 24.04, BIND 9.18 |
| ns2 | DNS secondaire | 192.168.4.11 | Serigne Saliou | Ubuntu 26.04, BIND 9.20 |
| srv-web | Serveur SSH et noVNC | 192.168.4.20 | Mouhamadou | Ubuntu 24.04 |
| client1 | Poste client | 192.168.4.50 (réservation DHCP) | Serigne Saliou | Ubuntu 26.04 |
| PC Windows | Poste d'administration | 192.168.4.1 | Serigne Saliou | Windows 11 |

Chaque machine garde une carte NAT de VirtualBox pour accéder à Internet. Les adresses 192.168.4.x sont portées par l'interface ZeroTier, nommée `ztu7tmtjqh` sur toutes les machines.

# **Préparation : le réseau commun et les machines**

## **Pourquoi ZeroTier**

Le DHCP fonctionne par diffusion (broadcast) : un client qui n'a pas encore d'adresse envoie sa demande à tout le réseau. Beaucoup de VPN (WireGuard, Tailscale) relient des machines au niveau IP et ne transportent pas ces messages de diffusion. ZeroTier crée au contraire un réseau Ethernet virtuel (niveau 2) : la demande de client1, chez Serigne Saliou, arrive bien à Kea, chez Mouhamadou.

## **Retrait de l'ancien réseau host-only**

Dans les TP précédents, les machines de Mouhamadou utilisaient un réseau privé hôte de VirtualBox. Si ce réseau gardait des adresses en 192.168.4.x, la même adresse existerait deux fois sur une machine. Nous avons donc retiré les cartes 2 et 3 des trois machines, en ne gardant que la carte NAT.

| **Commande (PowerShell, PC de Mouhamadou, VM éteintes)** | **Explication** |
|---|---|
| `$vb = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"` | Chemin de l'outil en ligne de commande de VirtualBox |
| `foreach ($v in "vault-node-3","dhcp","Pserveur") { & $vb modifyvm $v --nic2 none --nic3 none }` | Retire les cartes 2 et 3 des trois machines |
| `foreach ($v in …) { $v; & $vb showvminfo $v --machinereadable \| Select-String '^nic[1-3]=' }` | Vérifie les cartes restantes |

```text
vault-node-3
nic1="nat"
nic2="none"
nic3="none"
dhcp
nic1="nat"
nic2="none"
nic3="none"
Pserveur
nic1="nat"
nic2="none"
nic3="none"
```

La carte host-only de Windows portait encore l'adresse 192.168.4.1. Nous l'avons remise à 192.168.56.1, son adresse d'origine, dans le gestionnaire de réseau de VirtualBox. Le réseau 192.168.4.0/24 est ainsi réservé à ZeroTier.

## **Création du réseau ZeroTier**

Un seul compte administre le réseau : celui de Serigne Saliou. Le réseau s'appelle `groupe4-lab`. Dans ses paramètres, nous avons :

- remplacé le sous-réseau proposé par `192.168.4.0/24` ;
- désactivé l'attribution automatique d'adresses, pour donner nous-mêmes une adresse fixe à chaque serveur et laisser client1 recevoir la sienne de Kea ;
- vérifié que la diffusion est activée, condition nécessaire pour DHCP.

![](./media/tp-dns-groupe4/01-zt-reseau-details.png)

*Capture 1 : le réseau groupe4-lab et son identifiant*

![](./media/tp-dns-groupe4/02-zt-attribution-ipv4.png)

*Capture 2 : sous-réseau 192.168.4.0/24, attribution automatique désactivée*

![](./media/tp-dns-groupe4/03-zt-diffusion.png)

*Capture 3 : la diffusion est activée*

## **Préparation de ns1**

Sur chaque machine, nous avons donné le nom d'hôte, installé ZeroTier avec le script officiel, puis demandé à rejoindre le réseau. Ensuite, sur le site de ZeroTier, nous avons autorisé la machine et lui avons donné son adresse fixe.

| **Commande (bash)** | **Explication** |
|---|---|
| `sudo hostnamectl set-hostname ns1` | Donne le nom d'hôte, qui apparaît dans l'invite et sur les captures |
| `echo "127.0.1.1 ns1" \| sudo tee -a /etc/hosts` | Associe ce nom à la machine elle-même, pour que `sudo` le reconnaisse |
| `curl -s https://install.zerotier.com \| sudo bash` | Installe ZeroTier. La dernière ligne donne l'identifiant de l'appareil |
| `sudo zerotier-cli join 8d1c312afaf88cfd` | Demande à rejoindre le réseau groupe4-lab |
| `ip -br a \| grep zt` | Vérifie l'adresse portée par l'interface ZeroTier |

![](./media/tp-dns-groupe4/04-ns1-hostname.png)

*Capture 4 : nom d'hôte de ns1. Le message « unable to resolve host » disparaît dès que la ligne 127.0.1.1 est ajoutée*

![](./media/tp-dns-groupe4/05-ns1-zerotier-install.png)

*Capture 5 : installation de ZeroTier sur ns1 (identifiant 11ed7bdf59)*

![](./media/tp-dns-groupe4/06-ns1-zerotier-join.png)

*Capture 6 : ns1 demande à rejoindre le réseau*

![](./media/tp-dns-groupe4/07-zt-ns1-adresse.png)

*Capture 7 : ns1 autorisé, avec l'adresse 192.168.4.10*

![](./media/tp-dns-groupe4/08-ns1-interface-zt.png)

*Capture 8 : l'interface ztu7tmtjqh de ns1 porte 192.168.4.10/24*

## **Accès d'administration par clé SSH**

Serigne Saliou administre toutes les machines depuis son PC Windows, qui a rejoint le réseau avec l'adresse 192.168.4.1. Il se connecte avec une paire de clés : aucun mot de passe n'est échangé entre nous. Il a envoyé sa clé publique à Mouhamadou, qui a créé un compte `serigne` sur ns1, dhcp et srv-web.

| **Commande** | **Explication** |
|---|---|
| `ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_groupe4` | Sur Windows : crée la paire de clés. Seule la clé publique (.pub) quitte le PC |
| `sudo adduser --disabled-password --gecos "" serigne` | Crée le compte, sans mot de passe |
| `echo "serigne ALL=(ALL) NOPASSWD:ALL" \| sudo tee /etc/sudoers.d/serigne` | Donne le droit sudo à ce compte (usage limité au laboratoire) |
| `sudo install -d -m 700 -o serigne -g serigne /home/serigne/.ssh` | Crée le dossier `.ssh`, lisible par serigne seul |
| `echo "<clé publique>" \| sudo tee /home/serigne/.ssh/authorized_keys` | Enregistre la clé publique |
| `sudo chmod 600 /home/serigne/.ssh/authorized_keys` | SSH refuse une clé si d'autres peuvent lire ce fichier |

![](./media/tp-dns-groupe4/09-zt-membres-ns1-pc.png)

*Capture 9 : ns1 et le PC d'administration sont autorisés*

![](./media/tp-dns-groupe4/10-pc-ping-ns1.png)

*Capture 10 : le PC joint ns1. Le TTL de 64 montre qu'aucun routeur n'est traversé*

![](./media/tp-dns-groupe4/11-pc-cle-ssh.png)

*Capture 11 : création de la paire de clés sur le PC Windows*

![](./media/tp-dns-groupe4/12-ssh-serigne-ns1.png)

*Capture 12 : connexion au compte serigne sur ns1, à travers ZeroTier*

## **Préparation de dhcp**

La machine dhcp est un clone de ns1. Elle a reçu le même traitement : nom d'hôte, ZeroTier, adresse 192.168.4.5, compte serigne.

![](./media/tp-dns-groupe4/13-dhcp-hostname.png)

*Capture 13 : nom d'hôte de dhcp. L'invite garde l'ancien nom jusqu'à la prochaine connexion*

![](./media/tp-dns-groupe4/14-dhcp-zerotier-install.png)

*Capture 14 : installation de ZeroTier sur dhcp (identifiant e8054bcf00, différent de celui de ns1)*

![](./media/tp-dns-groupe4/15-dhcp-zerotier-join.png)

*Capture 15 : dhcp demande à rejoindre le réseau*

![](./media/tp-dns-groupe4/16-zt-dhcp-adresse.png)

*Capture 16 : dhcp reçoit l'adresse 192.168.4.5*

![](./media/tp-dns-groupe4/17-dhcp-ip.png)

*Capture 17 : seules la carte NAT et l'interface ZeroTier ont une adresse*

![](./media/tp-dns-groupe4/18-ssh-serigne-dhcp.png)

*Capture 18 : connexion au compte serigne sur dhcp*

## **Préparation de srv-web**

srv-web est la machine du TP noVNC. Nous avons gardé SSH, le serveur VNC (écran :2) et noVNC, déjà installés et lancés par des services systemd.

![](./media/tp-dns-groupe4/19-srvweb-hosts.png)

*Capture 19 : ligne 127.0.1.1 srv-web dans /etc/hosts*

![](./media/tp-dns-groupe4/20-srvweb-hostname.png)

*Capture 20 : nom d'hôte de srv-web*

![](./media/tp-dns-groupe4/21-srvweb-services.png)

*Capture 21 : SSH, VNC et noVNC sont actifs*

![](./media/tp-dns-groupe4/22-srvweb-zerotier-install.png)

*Capture 22 : installation de ZeroTier sur srv-web (identifiant 1a556db467)*

![](./media/tp-dns-groupe4/23-srvweb-zerotier-join.png)

*Capture 23 : srv-web demande à rejoindre le réseau*

![](./media/tp-dns-groupe4/24-zt-srvweb-adresse.png)

*Capture 24 : srv-web reçoit l'adresse 192.168.4.20*

![](./media/tp-dns-groupe4/25-ssh-serigne-srvweb.png)

*Capture 25 : connexion au compte serigne sur srv-web*

## **Préparation de ns2 et de client1**

La machine de Serigne Saliou devient ns2. client1 est un **clone lié** de ns2 : il ne copie pas le disque, il n'enregistre que les différences, ce qui économise plusieurs gigaoctets. Le clone a été fait avant l'installation de ZeroTier, pour que les deux machines aient chacune leur propre identité ZeroTier. Nous avons aussi demandé de nouvelles adresses MAC, et retiré à client1 toutes ses cartes sauf la carte NAT.

| **Commande** | **Explication** |
|---|---|
| `& $vb modifyvm "client1" --nic2 none --nic3 none --nic4 none` | client1 ne garde que la carte NAT : il ne peut recevoir son adresse du TP que de Kea |
| `& $vb modifyvm "client1" --natpf1 "ssh,tcp,127.0.0.1,2250,,22"` | Redirection du port 2250 du PC vers SSH de client1, pour l'administrer depuis PowerShell |

![](./media/tp-dns-groupe4/26-ns2-hosts.png)

*Capture 26 : nom ns2 dans /etc/hosts*

![](./media/tp-dns-groupe4/27-client1-clone-lie.png)

*Capture 27 : création de client1 en clone lié, avec de nouvelles adresses MAC*

![](./media/tp-dns-groupe4/28-vbox-instantanes-ns2.png)

*Capture 28 : l'instantané de base sur lequel repose client1*

![](./media/tp-dns-groupe4/29-client1-zerotier.png)

*Capture 29 : ZeroTier sur client1 (identifiant 7a72f82ed7). L'invite affiche encore l'ancien nom ns2, la session ayant été ouverte avant le changement de nom*

![](./media/tp-dns-groupe4/30-zt-client1-sans-ip.png)

*Capture 30 : client1 est autorisé, sans adresse : elle viendra de Kea*

![](./media/tp-dns-groupe4/31-ns2-zerotier-install.png)

*Capture 31 : installation de ZeroTier sur ns2 (identifiant 2058df95e7)*

![](./media/tp-dns-groupe4/32-ns2-zerotier-join.png)

*Capture 32 : ns2 demande à rejoindre le réseau*

![](./media/tp-dns-groupe4/33-zt-ns2-adresse.png)

*Capture 33 : ns2 reçoit l'adresse 192.168.4.11*

![](./media/tp-dns-groupe4/34-ns2-ping-ns1.png)

*Capture 34 : ns2, chez Serigne Saliou, joint ns1, chez Mouhamadou. Les premiers temps sont longs, le temps que ZeroTier établisse le chemin direct entre les deux PC*

## **Instantanés et installations**

Avant les configurations, nous avons pris un instantané `avant-config` de ns1 et de dhcp, puis installé BIND9 sur ns1 et Kea sur dhcp.

![](./media/tp-dns-groupe4/35-ns1-instantane.png)

*Capture 35 : instantanés de ns1*

![](./media/tp-dns-groupe4/36-dhcp-instantane.png)

*Capture 36 : instantanés de dhcp*

![](./media/tp-dns-groupe4/37-ns1-bind-installe.png)

*Capture 37 : BIND9, ses outils et dig sur ns1*

![](./media/tp-dns-groupe4/38-ns1-named-actif.png)

*Capture 38 : le service named est actif sur ns1*

# **Étape 1 : cache récursif sur ns1**

Consigne : installer BIND9 sur ns1 avec un redirecteur et une ACL limitée au réseau local, lancer deux fois le même dig et comparer le Query time.

Fichier `/etc/bind/named.conf.options` de ns1 :

```text
acl "lan" {
    127.0.0.1;
    192.168.4.0/24;
};

options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.4.10; };
    listen-on-v6 { none; };
    allow-query { lan; };
    recursion yes;
    allow-recursion { lan; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    forward only;
    dnssec-validation auto;
};
```

| **Directive** | **Explication** |
|---|---|
| `acl "lan"` | La liste des clients autorisés : ns1 lui-même et le réseau du TP. C'est l'ACL demandée |
| `listen-on` | ns1 n'écoute que sur 127.0.0.1 et son adresse ZeroTier, jamais sur la carte NAT |
| `allow-query`, `allow-recursion` | Seuls les membres de l'ACL peuvent poser des questions et demander une recherche sur Internet |
| `forwarders` et `forward only` | Le redirecteur : les noms inconnus sont toujours demandés à 8.8.8.8 ou 1.1.1.1 |
| `dnssec-validation auto` | Vérifie les signatures DNSSEC des réponses signées |

| **Commande** | **Explication** |
|---|---|
| `sudo named-checkconf` | Vérifie la configuration. Aucun message veut dire aucune erreur |
| `sudo systemctl restart named` | Redémarre BIND |
| `sudo ss -tulnp \| grep ':53 '` | Montre les adresses sur lesquelles le port 53 est ouvert |
| `dig @192.168.4.10 www.ucad.sn` (deux fois) | Pose deux fois la même question pour observer le cache |

![](./media/tp-dns-groupe4/39-ns1-options.png)

*Capture 39 : écriture des options, configuration valide et service actif*

![](./media/tp-dns-groupe4/40-ns1-cache-dig.png)

*Capture 40 : port 53 et test du cache*

Le port 53 n'est ouvert par named que sur 127.0.0.1 et 192.168.4.10. Les lignes 127.0.0.53 et 127.0.0.54 appartiennent au résolveur local d'Ubuntu (systemd-resolved), sans rapport avec BIND.

| **Requête** | **Query time** | **Interprétation** |
|---|---|---|
| 1re | 199 ms | ns1 ne connaît pas la réponse : il la demande à ses redirecteurs |
| 2e | 0 ms | la réponse vient du cache de ns1 |

Les drapeaux sont `qr rd ra ad`, sans `aa` : ns1 ne fait pas autorité sur ucad.sn. `ra` indique que la récursion est disponible, et `ad` que la réponse a été validée par DNSSEC.

**Test de l'ACL.** Avec l'option `-b`, dig envoie la question depuis l'adresse NAT de ns1 (10.0.2.15), qui ne fait pas partie de l'ACL :

```text
serigne@ns1:~$ dig @192.168.4.10 -b 10.0.2.15 www.ucad.sn | grep status
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 31565
```

La réponse REFUSED montre que l'ACL bloque toute question venant d'une adresse hors du réseau du TP.

# **Étape 2 : zone directe groupe4.lab**

Consigne : créer les enregistrements SOA, NS, A (toutes les machines), CNAME (ssh et novnc vers srv-web), MX et TXT, valider avec named-checkzone, tester avec dig, puis se connecter par nom en SSH et en noVNC.

Déclaration dans `/etc/bind/named.conf.local` :

```text
zone "groupe4.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe4.lab";
};
```

Fichier `/etc/bind/zones/db.groupe4.lab` (version finale, après le test de propagation de l'étape 5) :

```text
$TTL 86400
@   IN  SOA ns1.groupe4.lab. admin.groupe4.lab. (
        2026121602 ; Serial AAAAMMJJNN
        3600       ; Refresh
        900        ; Retry
        604800     ; Expire
        86400 )    ; Negative cache TTL

@        IN  NS    ns1.groupe4.lab.
@        IN  NS    ns2.groupe4.lab.
@        IN  MX 10 srv-web.groupe4.lab.
@        IN  TXT   "TP DNS groupe 4 - Gningue et Mbacke - L3 GLSI ESP"

dhcp     IN  A     192.168.4.5
ns1      IN  A     192.168.4.10
ns2      IN  A     192.168.4.11
srv-web  IN  A     192.168.4.20
client1  IN  A     192.168.4.50

ssh      IN  CNAME srv-web
novnc    IN  CNAME srv-web
www      IN  CNAME srv-web
```

| **Élément** | **Explication** |
|---|---|
| SOA | La carte d'identité de la zone : serveur principal, contact (admin@groupe4.lab), numéro de série et délais |
| Serial | Format AAAAMMJJNN. Il doit augmenter à chaque modification, sinon ns2 ne voit pas le changement |
| Point final | `ns1.groupe4.lab.` est un nom complet. Sans le point, BIND ajouterait groupe4.lab une seconde fois |
| NS | Les deux serveurs de la zone, ns1 et ns2 |
| MX | Le serveur de messagerie, avec la priorité 10. Il pointe vers un nom qui a un A, jamais vers un CNAME |
| TXT | Un texte libre, ici la description du groupe |
| A | Toutes les machines. client1 a l'adresse .50, celle de sa réservation DHCP |
| CNAME | ssh et novnc sont des alias de srv-web |

| **Commande** | **Explication** |
|---|---|
| `sudo named-checkzone groupe4.lab /etc/bind/zones/db.groupe4.lab` | Vérifie la syntaxe du fichier de zone |
| `sudo named-checkconf -z` | Vérifie la configuration et charge toutes les zones pour test |
| `dig @192.168.4.10 srv-web.groupe4.lab` | Enregistrement A |
| `dig @192.168.4.10 ssh.groupe4.lab +short` | Alias : le CNAME puis l'adresse finale |
| `dig @192.168.4.10 groupe4.lab MX +short` | Serveur de messagerie |
| `dig @192.168.4.10 groupe4.lab TXT +short` | Texte libre |
| `dig @192.168.4.10 groupe4.lab NS +short` | Serveurs de noms |

![](./media/tp-dns-groupe4/41-ns1-zone-directe-tests.png)

*Capture 41 : zone chargée (serial 2026121601), puis tous les tests de la zone directe*

La réponse pour srv-web porte le drapeau `aa` (authoritative answer) : ns1 fait autorité sur groupe4.lab. ssh et novnc renvoient bien srv-web.groupe4.lab, puis 192.168.4.20.

## **Connexion par nom en SSH et en noVNC**

Pour que Windows utilise nos serveurs pour les noms en .groupe4.lab, et seulement pour eux, nous avons ajouté une règle de résolution (NRPT) :

| **Commande (PowerShell en administrateur)** | **Explication** |
|---|---|
| `Add-DnsClientNrptRule -Namespace ".groupe4.lab" -NameServers 192.168.4.10,192.168.4.11` | Les noms en .groupe4.lab sont demandés à ns1 puis à ns2. Le reste d'Internet n'est pas touché |
| `Resolve-DnsName ssh.groupe4.lab` | Teste la résolution |
| `ssh -i $env:USERPROFILE\.ssh\id_ed25519_groupe4 serigne@ssh.groupe4.lab` | Connexion SSH par le nom de l'alias |

![](./media/tp-dns-groupe4/42-pc-resolve-dnsname.png)

*Capture 42 : Windows résout ssh.groupe4.lab : CNAME vers srv-web, puis 192.168.4.20*

![](./media/tp-dns-groupe4/43-pc-ssh-par-nom.png)

*Capture 43 : connexion SSH par le nom ssh.groupe4.lab*

noVNC écoute sur toutes les adresses de srv-web (0.0.0.0:6080). Nous l'avons donc ouvert directement dans le navigateur, avec son nom : `http://novnc.groupe4.lab:6080/vnc.html`. Le mot de passe VNC est celui défini au TP VNC. Il n'apparaît pas dans ce rapport.

![](./media/tp-dns-groupe4/44-novnc-page.png)

*Capture 44 : la page noVNC ouverte par le nom novnc.groupe4.lab*

![](./media/tp-dns-groupe4/45-novnc-mot-de-passe.png)

*Capture 45 : saisie du mot de passe VNC (masqué)*

![](./media/tp-dns-groupe4/46-novnc-bureau.png)

*Capture 46 : le bureau de srv-web dans le navigateur*

# **Étape 3 : zone inverse**

Consigne : créer les enregistrements PTR des machines fixes et tester avec dig -x.

Le nom de la zone inverse est formé des trois premiers octets du réseau, écrits à l'envers, suivis de in-addr.arpa : `4.168.192.in-addr.arpa`.

Déclaration ajoutée dans `/etc/bind/named.conf.local` :

```text
zone "4.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.4";
};
```

Fichier `/etc/bind/zones/db.192.168.4` :

```text
$TTL 86400
@   IN  SOA ns1.groupe4.lab. admin.groupe4.lab. (
        2026121601 3600 900 604800 86400 )

@    IN  NS   ns1.groupe4.lab.
@    IN  NS   ns2.groupe4.lab.

5    IN  PTR  dhcp.groupe4.lab.
10   IN  PTR  ns1.groupe4.lab.
11   IN  PTR  ns2.groupe4.lab.
20   IN  PTR  srv-web.groupe4.lab.
50   IN  PTR  client1.groupe4.lab.
```

Ce fichier ne contient que des PTR, en plus du SOA et des NS. Le nombre devant PTR est le dernier octet de l'adresse. client1 a un PTR, car sa réservation DHCP en fait une adresse fixe.

| **Commande** | **Explication** |
|---|---|
| `sudo named-checkzone 4.168.192.in-addr.arpa /etc/bind/zones/db.192.168.4` | Vérifie la zone inverse |
| `dig @192.168.4.10 -x 192.168.4.20` | Recherche inverse : le nom à partir de l'adresse |
| `for ip in 5 10 11 50; do dig @192.168.4.10 -x 192.168.4.$ip +short; done` | Teste les autres adresses d'un coup |

![](./media/tp-dns-groupe4/47-ns1-zone-inverse.png)

*Capture 47 : zone inverse chargée, PTR de srv-web avec le drapeau aa, puis les quatre autres noms*

# **Étape 4 : intégration de Kea**

Consigne : distribuer par DHCP les serveurs DNS et le domain-name, vérifier sur client1, puis tester ping srv-web avec le nom court.

Kea tourne sur dhcp, chez Mouhamadou. client1 est chez Serigne Saliou : la demande DHCP traverse ZeroTier. Kea reconnaît client1 à l'adresse MAC de son interface ZeroTier (`fe:f6:8a:02:04:e6`), lue avec `ip -br link | grep zt`.

![](./media/tp-dns-groupe4/48-dhcp-kea-install.png)

*Capture 48 : Kea est installé sur dhcp*

![](./media/tp-dns-groupe4/49-dhcp-kea-version.png)

*Capture 49 : version 2.4.1 de Kea*

Fichier `/etc/kea/kea-dhcp4.conf` :

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "ztu7tmtjqh/192.168.4.5" ],
      "service-sockets-max-retries": 20,
      "service-sockets-retry-wait-time": 3000
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv",
      "lfc-interval": 3600
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "option-data": [
      { "name": "domain-name-servers", "data": "192.168.4.10, 192.168.4.11" },
      { "name": "domain-name", "data": "groupe4.lab" },
      { "name": "domain-search", "data": "groupe4.lab" }
    ],
    "subnet4": [
      {
        "id": 4,
        "subnet": "192.168.4.0/24",
        "pools": [ { "pool": "192.168.4.100 - 192.168.4.200" } ],
        "reservations": [
          { "hw-address": "fe:f6:8a:02:04:e6", "ip-address": "192.168.4.50", "hostname": "client1" }
        ]
      }
    ],
    "loggers": [
      { "name": "kea-dhcp4", "output_options": [ { "output": "syslog" } ], "severity": "INFO" }
    ]
  }
}
```

| **Partie** | **Rôle** |
|---|---|
| `interfaces` | Kea n'écoute que sur l'interface ZeroTier, avec 192.168.4.5 comme adresse source |
| `service-sockets-max-retries` | Au démarrage, l'interface ZeroTier peut apparaître après Kea : Kea réessaie au lieu d'abandonner |
| `lease-database` memfile | Les baux sont rangés dans un fichier : la configuration ne contient aucun mot de passe |
| `domain-name-servers` (option 6) | Les deux DNS, ns1 puis ns2 |
| `domain-name` (option 15) | Le domaine de la machine |
| `domain-search` (option 119) | Le domaine ajouté aux noms courts : srv-web devient srv-web.groupe4.lab |
| `reservations` | client1 reçoit toujours 192.168.4.50, hors du pool, ce qui correspond à son A et à son PTR |
| pas d'option `routers` | Le réseau ZeroTier n'a pas de passerelle : client1 garde Internet par sa carte NAT |

| **Commande** | **Explication** |
|---|---|
| `sudo chown root:_kea /etc/kea/kea-dhcp4.conf` et `sudo chmod 640 …` | Seuls root et le service Kea peuvent lire la configuration |
| `sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` | Teste la configuration avec l'utilisateur du service |
| `sudo systemctl restart kea-dhcp4-server` | Redémarre Kea |

![](./media/tp-dns-groupe4/50-dhcp-kea-config.png)

*Capture 50 : configuration valide, Kea écoute sur 192.168.4.5, interface ztu7tmtjqh, et le service est actif*

Les deux lignes WARN concernent le mode multi-thread de Kea et sont normales.

**Côté client1.** client1 est en Ubuntu 26.04, où l'ancien client `dhclient` n'existe plus. Nous avons utilisé `dhcpcd`, le client DHCP fourni avec ce système, uniquement sur l'interface ZeroTier :

| **Commande (client1)** | **Explication** |
|---|---|
| `sudo dhcpcd -4 -d -1 ztu7tmtjqh` | Demande une adresse IPv4 sur l'interface ZeroTier, en affichant chaque message DHCP |
| `resolvectl status ztu7tmtjqh` | Affiche les DNS et le domaine reçus |
| `ping -c 3 srv-web` | Teste le nom court |

![](./media/tp-dns-groupe4/51-client1-dora.png)

*Capture 51 : l'échange DHCP complet entre client1 et Kea*

| **Message** | **Ligne** |
|---|---|
| Discover | `sending DISCOVER` |
| Offer | `offered 192.168.4.50 from 192.168.4.5` |
| Request | `sending REQUEST` |
| Acknowledge | `acknowledged 192.168.4.50 from 192.168.4.5` |

client1 reçoit 192.168.4.50, l'adresse de sa réservation et non une adresse du pool. Les lignes ARP probing montrent qu'il vérifie que personne n'utilise déjà cette adresse.

![](./media/tp-dns-groupe4/52-client1-resolvectl.png)

*Capture 52 : client1 a reçu les deux DNS et le domaine groupe4.lab*

![](./media/tp-dns-groupe4/53-client1-ping-srvweb.png)

*Capture 53 : ping srv-web avec le nom court : il est complété en srv-web.groupe4.lab*

# **Étape 5 : serveur secondaire ns2**

Consigne : configurer ns2 en secondaire avec allow-transfer et notify, modifier la zone en incrémentant le serial et vérifier la propagation, tenter un AXFR depuis le client, arrêter ns1 et vérifier que la résolution fonctionne toujours.

## **Côté ns1 : autoriser ns2 et le prévenir**

Dans chacune des deux zones de ns1, nous avons ajouté :

```text
allow-transfer { 192.168.4.11; };
also-notify { 192.168.4.11; };
notify yes;
```

| **Directive** | **Explication** |
|---|---|
| `allow-transfer` | Seul ns2 peut copier toute la zone (transfert AXFR) |
| `notify yes` et `also-notify` | Dès que la zone change, ns1 prévient ns2, sans attendre le délai Refresh |

![](./media/tp-dns-groupe4/54-ns1-transfert-notify.png)

*Capture 54 : les deux zones de ns1 avec transfert et notification*

## **Côté ns2 : les zones secondaires**

ns2 a les mêmes options que ns1, sauf `listen-on { 127.0.0.1; 192.168.4.11; };`. Il garde le cache et les redirecteurs : si ns1 tombe, les clients résolvent aussi les noms d'Internet. Dans `/etc/bind/named.conf.local` de ns2 :

```text
zone "groupe4.lab" {
    type secondary;
    primaries { 192.168.4.10; };
    file "/var/cache/bind/db.groupe4.lab";
};

zone "4.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.4.10; };
    file "/var/cache/bind/db.192.168.4";
};
```

Un secondaire n'a pas de fichier de zone à écrire : il le reçoit de ns1 et l'enregistre lui-même.

![](./media/tp-dns-groupe4/55-ns2-secondaire.png)

*Capture 55 : installation de BIND sur ns2. Les fichiers db.groupe4.lab et db.192.168.4 apparaissent dans /var/cache/bind, copiés depuis ns1*

## **Propagation d'une modification**

| **Commande (ns1)** | **Explication** |
|---|---|
| `sudo sed -i 's/2026121601 ; Serial/2026121602 ; Serial/' …/db.groupe4.lab` | Augmente le serial |
| `echo "www IN CNAME srv-web" \| sudo tee -a …/db.groupe4.lab` | Ajoute un enregistrement de test |
| `sudo rndc reload groupe4.lab` | Recharge la zone sans redémarrer BIND : ns1 envoie un NOTIFY à ns2 |

![](./media/tp-dns-groupe4/56-ns1-serial-02.png)

*Capture 56 : la zone de ns1 passe au serial 2026121602*

![](./media/tp-dns-groupe4/57-ns2-propagation.png)

*Capture 57 : ns2 a le nouveau serial et le nouvel alias www. Le journal montre le NOTIFY reçu, puis le transfert*

Le journal de ns2 raconte toute la séquence : à 19:42, premier transfert des deux zones (serial 01) ; à 19:44:33, « received notify for zone 'groupe4.lab' », puis dans la même seconde « transferred serial 2026121602 ». La modification est arrivée sur ns2 sans attendre le délai Refresh de 3600 secondes.

## **Tentative d'AXFR**

![](./media/tp-dns-groupe4/58-client1-axfr-refuse.png)

*Capture 58 : depuis client1, le transfert est refusé : client1 n'est pas dans allow-transfer*

![](./media/tp-dns-groupe4/59-ns2-axfr-autorise.png)

*Capture 59 : depuis ns2, la zone complète s'affiche (14 enregistrements). Le transfert passe en TCP*

## **Arrêt de ns1**

Pour simuler une vraie panne de ns1, nous l'avons retiré du réseau en arrêtant ZeroTier sur ns1 (`sudo systemctl stop zerotier-one`). ns1 ne répond alors plus du tout, comme une machine éteinte.

Sur client1, `/etc/resolv.conf` contient les deux serveurs reçus de Kea, avec un délai de 2 secondes avant de passer au suivant :

```text
nameserver 192.168.4.10
nameserver 192.168.4.11
search groupe4.lab
options timeout:2 attempts:1
```

![](./media/tp-dns-groupe4/60-client1-bascule-ns2.png)

*Capture 60 : ns1 étant hors service, la réponse vient de ns2 (SERVER: 192.168.4.11) et ping srv-web fonctionne*

Nous avons ensuite remis ns1 en service.

![](./media/tp-dns-groupe4/61-ns1-remise-en-ligne.png)

*Capture 61 : ZeroTier et named relancés sur ns1*

![](./media/tp-dns-groupe4/62-pc-ping-ns1-retour.png)

*Capture 62 : ns1 répond de nouveau*

# **Étape 6 : sécurisation**

Consigne : protéger le transfert de zone par une clé TSIG, masquer la version de BIND, filtrer le port 53 en TCP et en UDP, et analyser les journaux.

## **Clé TSIG pour le transfert de zone**

Jusqu'ici, ns1 reconnaît ns2 grâce à son adresse IP, qu'une autre machine pourrait usurper. Avec TSIG, ns1 et ns2 partagent une clé secrète et signent chaque transfert avec elle (HMAC-SHA256).

| **Commande (ns1)** | **Explication** |
|---|---|
| `sudo tsig-keygen -a hmac-sha256 groupe4-xfer \| sudo tee /etc/bind/groupe4-xfer.key > /dev/null` | Crée la clé sans l'afficher à l'écran |
| `sudo chown root:bind …` et `sudo chmod 640 …` | Seuls root et BIND peuvent la lire |

Dans `/etc/bind/named.conf.local` de ns1 :

```text
include "/etc/bind/groupe4-xfer.key";

server 192.168.4.11 {
    keys { groupe4-xfer; };
};

zone "groupe4.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe4.lab";
    allow-transfer { key groupe4-xfer; };
    also-notify { 192.168.4.11; };
    notify yes;
};
```

La zone inverse reçoit la même ligne `allow-transfer { key groupe4-xfer; };`. Désormais, seules les demandes signées avec la clé sont acceptées, même si elles viennent de l'adresse de ns2.

![](./media/tp-dns-groupe4/63-ns1-tsig.png)

*Capture 63 : clé créée et configuration de ns1 (le secret n'apparaît pas)*

La clé a été copiée de ns1 vers ns2 en passant par le PC d'administration, sans jamais s'afficher à l'écran :

```text
ssh … serigne@192.168.4.10 "sudo cat /etc/bind/groupe4-xfer.key" | ssh s4l10ux@192.168.4.11 "cat > /tmp/xfer.key"
```

![](./media/tp-dns-groupe4/64-pc-copie-cle.png)

*Capture 64 : copie de la clé de ns1 vers ns2*

Sur ns2, le fichier est mis en place avec les bons droits (`sudo install -o root -g bind -m 640 …`), la copie temporaire est effacée, et ns2 signe ses demandes vers ns1 :

```text
include "/etc/bind/groupe4-xfer.key";

server 192.168.4.10 {
    keys { groupe4-xfer; };
};
```

![](./media/tp-dns-groupe4/65-ns2-tsig.png)

*Capture 65 : configuration de ns2 avec la clé (108 octets)*

![](./media/tp-dns-groupe4/66-client1-axfr-sans-cle.png)

*Capture 66 : AXFR sans clé depuis client1 : refusé*

![](./media/tp-dns-groupe4/67-ns2-tests-tsig.png)

*Capture 67 : depuis ns2, l'AXFR sans clé est refusé lui aussi. Le transfert ns1 vers ns2 réussit avec « TSIG 'groupe4-xfer' »*

Sur cette capture, la ligne « Couldn't read key » vient de dig, qui ne peut pas ouvrir le fichier de clé dans /etc/bind sur Ubuntu 26.04. Nous avons refait le test avec une copie temporaire de la clé, effacée aussitôt après :

![](./media/tp-dns-groupe4/68-ns2-axfr-avec-cle.png)

*Capture 68 : AXFR signé avec la clé : la zone complète est transmise, et la ligne TSIG porte la signature du message, et non le secret*

## **Masquer la version de BIND**

Une version précise aide un attaquant à chercher les failles connues de ce logiciel. Dans le bloc `options` de ns1 et de ns2, nous avons ajouté :

```text
version "non disponible";
hostname none;
server-id none;
```

![](./media/tp-dns-groupe4/69-version-avant.png)

*Capture 69 : avant : ns1 annonce 9.18.39 et ns2 annonce 9.20.24*

![](./media/tp-dns-groupe4/70-ns1-version-masquee.png)

*Capture 70 : ajout des trois lignes sur ns1*

![](./media/tp-dns-groupe4/71-ns2-version-masquee.png)

*Capture 71 : ajout des trois lignes sur ns2*

![](./media/tp-dns-groupe4/72-version-apres.png)

*Capture 72 : après : « non disponible » sur les deux serveurs*

## **Filtrer le port 53 avec UFW**

Le DNS utilise le port 53 en UDP pour les questions courantes, et en TCP pour les réponses longues et les transferts de zone. Sur ns1 et ns2, nous n'autorisons le DNS et SSH que depuis le réseau du TP. SSH est autorisé avant d'activer le pare-feu, pour ne pas perdre l'accès.

| **Commande** | **Explication** |
|---|---|
| `sudo ufw allow from 192.168.4.0/24 to any port 22 proto tcp` | SSH depuis le réseau du TP |
| `sudo ufw allow from 10.0.2.2 to any port 22 proto tcp` | SSH par la redirection NAT de VirtualBox (accès local) |
| `sudo ufw allow from 192.168.4.0/24 to any port 53 proto udp` | Requêtes DNS du réseau du TP |
| `sudo ufw allow from 192.168.4.0/24 to any port 53 proto tcp` | Réponses longues et transferts de zone |
| `sudo ufw allow 9993/udp` | Le port de ZeroTier, pour garder une liaison directe entre les deux PC |
| `sudo ufw default deny incoming` | Tout le reste est refusé |
| `sudo ufw logging on` puis `sudo ufw --force enable` | Active la journalisation, puis le pare-feu |

![](./media/tp-dns-groupe4/73-ns1-ufw.png)

*Capture 73 : pare-feu actif sur ns1*

![](./media/tp-dns-groupe4/74-ns2-ufw.png)

*Capture 74 : pare-feu actif sur ns2*

Pour prouver que le filtre fonctionne, nous avons bloqué le PC d'administration (192.168.4.1) sur le port 53 de ns1, avec une règle qui journalise (`sudo ufw insert 1 deny log from 192.168.4.1 to any port 53`), puis nous l'avons retirée.

![](./media/tp-dns-groupe4/75-ns1-regle-test.png)

*Capture 75 : insertion de la règle de test*

![](./media/tp-dns-groupe4/76-pc-nslookup-bloque.png)

*Capture 76 : pendant le blocage, le PC n'obtient aucune réponse de ns1*

![](./media/tp-dns-groupe4/77-ns1-ufw-block-journal.png)

*Capture 77 : les paquets bloqués dans le journal, puis la règle retirée*

![](./media/tp-dns-groupe4/78-pc-nslookup-retabli.png)

*Capture 78 : après le retrait de la règle, le PC obtient de nouveau la réponse*

## **Analyse des journaux**

| **Commande (ns1)** | **Explication** |
|---|---|
| `sudo rndc querylog on` | BIND note chaque question reçue |
| `sudo journalctl -u named … \| grep 'query:'` | Les questions reçues |
| `sudo journalctl -u named … \| grep -i 'denied'` | Les demandes refusées |
| `sudo journalctl -u named … \| grep -iE 'transfer of\|TSIG'` | Les transferts de zone et la clé utilisée |
| `sudo journalctl -k … \| grep 'UFW BLOCK'` | Les paquets arrêtés par le pare-feu |
| `sudo rndc querylog off` | Arrête la journalisation des questions, qui grossit vite |

![](./media/tp-dns-groupe4/79-ns1-journaux-bind.png)

*Capture 79 : une requête, deux refus de transfert et un transfert signé dans le journal de BIND*

| **Événement** | **Ce que dit le journal** |
|---|---|
| Requête | Le client 192.168.4.10 a demandé l'enregistrement A de srv-web.groupe4.lab |
| Refus | ns2 (192.168.4.11) a demandé un transfert de groupe4.lab sans clé : « zone transfer … denied » |
| Transfert signé | ns2 a demandé le transfert avec la clé groupe4-xfer : « AXFR started: TSIG groupe4-xfer », puis 14 enregistrements transmis |
| Blocage UFW | Le paquet venait de 192.168.4.1 (SRC), par l'interface ztu7tmtjqh (IN), en UDP vers le port 53 (DPT=53) : il a été arrêté |

# **Fichiers de configuration dans le dépôt**

Les fichiers de configuration sont versionnés dans le dossier `tp-dns/` du dépôt :

| **Fichier** | **Machine** |
|---|---|
| `tp-dns/ns1/named.conf.options` | ns1 |
| `tp-dns/ns1/named.conf.local` | ns1 |
| `tp-dns/ns1/zones/db.groupe4.lab` | ns1 |
| `tp-dns/ns1/zones/db.192.168.4` | ns1 |
| `tp-dns/ns2/named.conf.ns2` | ns2 (options et zones) |
| `tp-dns/dhcp/kea-dhcp4.conf` | dhcp |
| `tp-dns/srv-web/sshd_config` | srv-web |
| `tp-dns/client1/resolv.conf` | client1 |

La clé TSIG n'est pas dans le dépôt : le fichier `.gitignore` exclut les fichiers `*.key`. Les fichiers `named.conf.local` ne contiennent que le chemin de la clé. Une recherche du mot « secret » dans le dossier ne renvoie aucun résultat.

# **Difficultés rencontrées et solutions**

| **Difficulté** | **Cause** | **Solution** |
|---|---|---|
| ZeroTier ne s'installait pas sur srv-web | Le fichier /etc/resolv.conf pointait encore vers le serveur DNS d'un ancien TP (192.168.56.11), qui n'existait plus | Retour au résolveur d'Ubuntu : `sudo ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf` |
| Coupure de la connexion SSH vers ns1 | Un instantané VirtualBox pris sur la machine allumée l'a figée quelques instants | Ne pas prendre d'instantané pendant le travail. ns1 est revenu seul |
| client1 a perdu sa carte NAT | Un fichier netplan imposait systemd-networkd, alors que la machine est gérée par NetworkManager | Fichier retiré, puis adresse obtenue avec dhcpcd, uniquement sur l'interface ZeroTier |
| Le résolveur de client1 ne basculait pas sur ns2 | systemd-resolved prend la réponse « connexion refusée » de ns1 pour une réponse définitive | client1 interroge ns1 puis ns2 directement par /etc/resolv.conf, et la panne de ns1 est simulée en le retirant du réseau |
| Configuration Kea refusée (« Failed to convert string to address ») | Les adresses IP copiées depuis un e-mail avaient été transformées en liens | Configuration recopiée depuis une source en texte brut |
| La redirection de port vers ns2 ne répondait plus | L'adresse donnée par la box changeait | Connexion directe par l'adresse ZeroTier de ns2, 192.168.4.11 |
| Même empreinte SSH sur ns1, dhcp et srv-web | Ces machines sont des clones, et les clés d'hôte n'ont pas été régénérées | Sans effet sur le TP. En production, il faudrait régénérer les clés de chaque clone |

# **Conclusion**

Ce TP nous a permis de monter un service DNS complet et de le relier au DHCP, entre deux ordinateurs distants réunis par ZeroTier.

| **Point de l'énoncé** | **Résultat** |
|---|---|
| Cache récursif, redirecteur, ACL | Query time de 199 ms puis 0 ms. REFUSED depuis une adresse hors ACL |
| Zone directe | SOA, NS, A, CNAME, MX et TXT validés. SSH et noVNC joints par leur nom |
| Zone inverse | Les PTR de toutes les machines fixes répondent |
| Intégration de Kea | client1 reçoit 192.168.4.50, les deux DNS et le domaine. ping srv-web fonctionne avec le nom court |
| Serveur secondaire | Transfert initial, propagation immédiate par NOTIFY, AXFR refusé au client, résolution assurée par ns2 quand ns1 est hors service |
| Sécurisation | Transferts signés par TSIG, version masquée, port 53 filtré, événements retrouvés dans les journaux |

Nous retenons surtout quatre idées. Un fichier de zone se vérifie toujours avec named-checkzone avant d'être chargé. Le serial doit augmenter à chaque modification, sinon le secondaire ne suit pas. Une adresse IP ne suffit pas à prouver l'identité d'un serveur : TSIG le fait avec une clé partagée. Enfin, un pare-feu se configure en autorisant d'abord l'accès d'administration, avant de tout refuser par défaut.

# **Annexe : commandes utilisées**

| **Commande** | **Usage** |
|---|---|
| `sudo zerotier-cli join <ID>` | Rejoindre le réseau ZeroTier |
| `sudo zerotier-cli info` et `listnetworks` | État de ZeroTier |
| `sudo named-checkconf -z` | Vérifier la configuration de BIND |
| `sudo named-checkzone <zone> <fichier>` | Vérifier un fichier de zone |
| `sudo systemctl restart named` | Redémarrer BIND |
| `sudo rndc reload <zone>` | Recharger une zone |
| `sudo rndc retransfer <zone>` | Forcer un transfert sur le secondaire |
| `dig @<serveur> <nom>` | Interroger un serveur DNS |
| `dig @<serveur> -x <adresse>` | Recherche inverse |
| `dig @<serveur> <zone> AXFR` | Demander un transfert de zone |
| `dig @<serveur> version.bind CHAOS TXT +short` | Demander la version de BIND |
| `sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` | Tester la configuration de Kea |
| `sudo dhcpcd -4 -d -1 <interface>` | Demander une adresse par DHCP en affichant l'échange |
| `resolvectl status <interface>` | DNS et domaine reçus |
| `sudo ufw status numbered` | Règles du pare-feu |
| `sudo journalctl -u named` | Journal de BIND |
| `sudo journalctl -k \| grep 'UFW BLOCK'` | Paquets bloqués par le pare-feu |
| `Add-DnsClientNrptRule -Namespace ".groupe4.lab" -NameServers …` | Envoyer les noms .groupe4.lab à nos serveurs depuis Windows |
