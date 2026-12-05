# TP : Mise en place du protocole SSH

**École Supérieure Polytechnique de Dakar**
**Département Génie Informatique**
**Année universitaire 2026/2027**
**Cours : Services Réseaux Avancés (L3 GLSI)**

**Réalisé par :**
- Mouhamadou Mourtala Mbacké
- Serigne Saliou Gningue

*Présentation du rapport par étapes.*

---

## Objectif

Comprendre comment utiliser SSH pour sécuriser l'accès à une machine distante.

Nous avons utilisé une machine virtuelle Ubuntu 24.04 comme serveur (adresse `192.168.56.11`, utilisateur `vboxuser`) et notre ordinateur Windows comme client (PowerShell).

---

## Étape 1 : Installation de SSH

Le serveur SSH était déjà installé sur la machine Ubuntu. Nous avons vérifié qu'il est installé, actif, et que le port 22 est ouvert :

```bash
apt policy openssh-server
systemctl status ssh
ss -tlnp | grep 22
```

**Capture — vérification du serveur SSH :**

```text
vboxuser@vault-node-1:~$ apt policy openssh-server
openssh-server:
  Installed: 1:9.6p1-3ubuntu13.19
  Candidate: 1:9.6p1-3ubuntu13.20
  Version table:
     1:9.6p1-3ubuntu13.20 500
        500 http://sn.archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages
        500 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages
 *** 1:9.6p1-3ubuntu13.19 100
        100 /var/lib/dpkg/status
     1:9.6p1-3ubuntu13 500
        500 http://sn.archive.ubuntu.com/ubuntu noble/main amd64 Packages
vboxuser@vault-node-1:~$ systemctl status ssh
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabl>
     Active: active (running) since Sat 2026-11-14 11:41:44 UTC>
TriggeredBy: ● ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 1091 (sshd)
      Tasks: 1 (limit: 3078)
     Memory: 4.1M (peak: 5.1M)
        CPU: 591ms
     CGroup: /system.slice/ssh.service
             └─1091 "sshd: /usr/sbin/sshd -D [listener] 0 of 10>

Warning: some journal files were not opened due to insufficient>
lines 1-14/14 (END)
vboxuser@vault-node-1:~$ ss -tlnp | grep 22
LISTEN 0      4096         0.0.0.0:22        0.0.0.0:*
LISTEN 0      4096            [::]:22           [::]:*
vboxuser@vault-node-1:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:3c:66:54 brd ff:ff:ff:ff:ff:ff
```

---

## Étape 2 : Connexion SSH depuis le client

Depuis Windows, nous nous sommes connectés au serveur avec son adresse IP. Le mot de passe de `vboxuser` a été demandé :

```powershell
ssh vboxuser@192.168.56.11
```

**Capture — connexion avec mot de passe :**

```text
PS C:\Users\HP> ssh vboxuser@192.168.56.11
vboxuser@192.168.56.11's password:
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 7.0.0-31-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

Expanded Security Maintenance for Applications is not enabled.

248 updates can be applied immediately.
160 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status

Last login: Sat Nov 14 23:48:45 2026 from 192.168.56.1
Script started, output log file is '/home/vboxuser/intervention.log'.
vboxuser@vault-node-1:~$
```

---

## Étape 3 : Configuration des clés SSH

Nous avons généré une paire de clés sur le client, envoyé la clé publique au serveur avec `scp`, puis ajouté cette clé dans le fichier `authorized_keys` du serveur. Comme Windows avait déjà une clé `id_rsa`, la nouvelle clé s'appelle `id_ed25519_tp`.

```powershell
# Sur le client Windows
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_tp
scp $env:USERPROFILE\.ssh\id_ed25519_tp.pub vboxuser@192.168.56.11:/home/vboxuser/
```

```bash
# Sur le serveur Ubuntu
cat ~/id_ed25519_tp.pub >> ~/.ssh/authorized_keys
```

**Capture — génération de la paire de clés :**

```text
PS C:\Users\HP> ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\id_ed25519_tp
Generating public/private ed25519 key pair.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in C:\Users\HP\.ssh\id_ed25519_tp
Your public key has been saved in C:\Users\HP\.ssh\id_ed25519_tp.pub
The key fingerprint is:
SHA256:6wPhcXxnSetUnuIUXgiJsiTXl4lGlE6w6sq1dl3BDwM hp@Ahmadou-9959
The key's randomart image is:
+--[ED25519 256]--+
|      .=o+.= .   |
|    . +.E = + o  |
|     +.B + o B . |
|     .+ + * X o  |
|    .. +S. % .   |
|   .  o  .. +    |
|    o  o..       |
| . o....o        |
|  o...  ..       |
+----[SHA256]-----+
```

Ensuite, la connexion se fait sans mot de passe :

```powershell
ssh vboxuser@192.168.56.11
```

**Capture — connexion par clé (aucun mot de passe demandé) :**

```text
PS C:\Users\HP> ssh vboxuser@192.168.56.11
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 7.0.0-31-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

Expanded Security Maintenance for Applications is not enabled.

248 updates can be applied immediately.
160 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status

New release '26.04.1 LTS' available.
Run 'do-release-upgrade' to upgrade to it.

Last login: Sun Nov 15 20:03:30 2026 from 192.168.56.1
Script started, output log file is '/home/vboxuser/intervention.log'.
vboxuser@vault-node-1:~$
```

---

## Étape 4 : Tunnel SSH en ligne de commande

Le tunnel permet de faire passer un autre protocole dans la connexion SSH. Sur le serveur, nous avons installé Apache (serveur web), puis nous l'avons limité à l'adresse `127.0.0.1` pour qu'on ne puisse plus l'ouvrir directement. Depuis Windows, nous avons créé le tunnel :

```powershell
ssh -L 1024:127.0.0.1:80 vboxuser@192.168.56.11
```

Le port 1024 de Windows est relié au port 80 du serveur. Dans le navigateur, la page `http://localhost:1024` affiche la page d'Apache du serveur.

**Capture — ouverture du tunnel dans PowerShell :**

```text
PS C:\Users\HP> ssh -L 1024:127.0.0.1:80 vboxuser@192.168.56.11
Welcome to Ubuntu 24.04.4 LTS (GNU/Linux 7.0.0-31-generic x86_64)
...
Last login: Sun Nov 15 20:06:27 2026 from 192.168.56.1
Script started, output log file is '/home/vboxuser/intervention.log'.
vboxuser@vault-node-1:~$
```

**Capture — navigateur sur `http://localhost:1024` :**

```text
URL : localhost:1024

Apache2 Default Page — Ubuntu
It works!

This is the default welcome page used to test the correct operation of the
Apache2 server after installation on Ubuntu systems. [...] You should replace
this file (located at /var/www/html/index.html) before continuing to operate
your HTTP server.

Configuration Overview
/etc/apache2/
|-- apache2.conf
|       `--  ports.conf
|-- mods-enabled
```

Nous avons fait le même test avec la base de données MariaDB du serveur, avec un tunnel sur le port 3307 (le port 3306 de Windows est déjà pris par MySQL) :

```powershell
ssh -L 3307:127.0.0.1:3306 vboxuser@192.168.56.11
mysql -h 127.0.0.1 -P 3307 -u tunnel -p tunnel_tp
```

Le nom `vault-node-1` et la version MariaDB montrent que nous sommes bien connectés à la base du serveur.

**Capture — connexion à MariaDB à travers le tunnel :**

```text
PS C:\Users\HP> mysql -h 127.0.0.1 -P 3307 -u tunnel -p tunnel_tp
Enter password: ********************
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 37
Server version: 5.5.5-10.11.14-MariaDB-0ubuntu0.24.04.1 Ubuntu 24.04

Copyright (c) 2000, 2026, Oracle and/or its affiliates.
[...]

mysql> SELECT @@hostname, @@version;
+--------------+------------------------------------+
| @@hostname   | @@version                          |
+--------------+------------------------------------+
| vault-node-1 | 10.11.14-MariaDB-0ubuntu0.24.04.1  |
+--------------+------------------------------------+
1 row in set (0.00 sec)

mysql> SELECT DATABASE(), USER();
+------------+------------------+
| DATABASE() | USER()           |
+------------+------------------+
| tunnel_tp  | tunnel@localhost |
+------------+------------------+
1 row in set (0.03 sec)

mysql> CREATE TABLE test (id INT PRIMARY KEY AUTO_INCREMENT, message VARCHAR(100));
Query OK, 0 rows affected (0.08 sec)

mysql> INSERT INTO test (message) VALUES ('Bonjour depuis le tunnel');
Query OK, 1 row affected (0.02 sec)

mysql> SELECT * FROM test;
+----+--------------------------+
| id | message                  |
+----+--------------------------+
|  1 | Bonjour depuis le tunnel |
+----+--------------------------+
1 row in set (0.01 sec)
```

---

## Conclusion

Dans ce TP, nous avons vérifié le serveur SSH, nous nous y sommes connectés avec un mot de passe puis avec une paire de clés, et nous avons utilisé un tunnel SSH pour atteindre un serveur web et une base de données sans les ouvrir sur le réseau.

---

*TP réalisé par Mouhamadou Mourtala Mbacké et Serigne Saliou Gningue — L3 GLSI, ESP Dakar, 2026/2027.*
