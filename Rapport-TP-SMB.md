![](./media/d2e89238c5043a9b0e0fa6dffb3eeb1bded9628a.jpg)

**Université Cheikh Anta Diop de Dakar**

**École Supérieure Polytechnique de Dakar**

**Département Génie Informatique**

**Année universitaire 2026/2027**

**Cours : Services Réseaux Avancés**

**Compte rendu du TP : partage de ressources en environnement hétérogène avec SMB/CIFS et Samba**

**Prénoms et Noms :**

Serigne Saliou Gningue

Mouhamadou Mourtala Mbacké

Classe : GLSI-3A

Enseignant : Dr Kéba GUEYE

---

# Introduction

Dans ce TP, on a mis en place le partage de fichiers entre Windows et Linux avec le protocole SMB.

- D'abord, on a transformé le PC Windows 11 en serveur de fichiers, puis on a accédé à son partage depuis une machine Linux.
- Ensuite, on a fait l'inverse : on a installé Samba sur la machine Linux pour partager un dossier vers Windows.

| Machine | Système | Interface | Adresse | Rôle |
|---|---|---|---|---|
| PC-WIN (S4L110UX) | Windows 11, machine physique | Wi-Fi | 192.168.1.64 (DHCP de la box) | Serveur SMB, puis client |
| client1 | Ubuntu, VM en accès par pont | enp0s3 | 192.168.1.65 (DHCP de la box) | Client CIFS, puis serveur Samba |

Pour la VM, on a repris client1, la machine Linux de nos TP précédents.

---

# 1. Le protocole SMB/CIFS

SMB (Server Message Block) est le protocole de Windows pour partager des fichiers et des imprimantes. CIFS est l'ancien nom de sa version 1.0. Cette version est dangereuse : c'est par une faille de SMBv1 que le rançongiciel WannaCry s'est propagé en 2017. On utilise donc SMB 2 et SMB 3, qui gèrent la signature et le chiffrement. Aujourd'hui, SMB passe par le port **TCP 445**. Les ports NetBIOS 137, 138 et 139 sont anciens et à éviter.

**Q1. Pourquoi un même poste peut-il être à la fois client et serveur SMB ?**

Le rôle client et le rôle serveur sont assurés par deux composants séparés, qui peuvent tourner en même temps sur une même machine.

- **Sous Windows**, le service **Serveur (LanmanServer)** partage les dossiers, et le service **Station de travail (LanmanWorkstation)** se connecte aux partages des autres machines.
- **Sous Linux**, le démon **smbd** de Samba joue le rôle de serveur. Côté client, on a **smbclient** et le module noyau **cifs** (utilisé par `mount -t cifs`).

Dans notre TP, client1 a d'abord été client du partage Windows, puis serveur Samba pour Windows.

---

# 2. Préparation du poste Windows

## 2.1 Profil réseau

Windows classe chaque réseau en Public, Privé ou Domaine. En profil Public, le partage est bloqué. On a donc vérifié le profil et passé le Wi-Fi en Privé.

```
Get-NetConnectionProfile
Set-NetConnectionProfile -InterfaceAlias "Wi-Fi" -NetworkCategory Private
Get-NetConnectionProfile | Select-Object InterfaceAlias, NetworkCategory
```

![](./media/tp-smb/01-win-profils-reseau.png)

*Capture 1 : les profils réseau du PC*

![](./media/tp-smb/02-win-wifi-prive.png)

*Capture 2 : passage du Wi-Fi en réseau privé*

![](./media/tp-smb/03-win-profils-verif.png)

*Capture 3 : le Wi-Fi est en Private*

En reprenant le TP à la maison, le PC était connecté à la box et le Wi-Fi était repassé en Public. On l'a remis en Private avec la même commande avant de continuer.

## 2.2 Pare-feu

On a ouvert le groupe de règles « Partage de fichiers et d'imprimantes » pour le profil Privé uniquement. On désigne ce groupe par son identifiant interne, qui marche quelle que soit la langue de Windows.

```
$grp = "@FirewallAPI.dll,-28502"
Get-NetFirewallRule -Group $grp | Where-Object { $_.Profile -match "Private" } | Enable-NetFirewallRule
Get-NetFirewallRule -Group $grp | Where-Object Enabled -eq True | Format-Table DisplayName, Profile, Direction -AutoSize
```

![](./media/tp-smb/04-win-parefeu-partage.png)

*Capture 4 : les règles de partage activées*

## 2.3 Service Serveur et port 445

```
Get-Service LanmanServer
Get-NetTCPConnection -LocalPort 445 -State Listen
```

![](./media/tp-smb/05-win-lanmanserver.png)

*Capture 5 : le service Serveur est démarré*

![](./media/tp-smb/06-win-port-445.png)

*Capture 6 : le port 445 est en écoute*

## 2.4 SMBv1 désactivé

```
Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol | Select-Object FeatureName, State
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol, EnableSMB2Protocol
```

![](./media/tp-smb/07-win-smb1-desactive.png)

*Capture 7 : la fonctionnalité SMB1 est désactivée*

![](./media/tp-smb/08-win-smb-config.png)

*Capture 8 : SMB1 à False, SMB2 à True*

`EnableSMB2Protocol` couvre à la fois SMB 2 et SMB 3 : il ne faut jamais le désactiver.

---

# 3. Création du partage Windows

On a créé le dossier `C:\Partages\Projets`, puis le partage `Projets`. Au départ, seul notre compte administrateur y a accès.

```
New-Item -Path "C:\Partages\Projets" -ItemType Directory
New-SmbShare -Name "Projets" -Path "C:\Partages\Projets" `
  -Description "Partage TP L3 GLSI" `
  -FullAccess "$env:COMPUTERNAME\$env:USERNAME" `
  -FolderEnumerationMode AccessBased
Get-SmbShare
Get-SmbShareAccess -Name "Projets"
```

![](./media/tp-smb/09-win-creation-partage.png)

*Capture 9 : création du dossier et du partage*

![](./media/tp-smb/10-win-liste-partages.png)

*Capture 10 : le partage Projets dans la liste*

![](./media/tp-smb/11-win-acces-partage-initial.png)

*Capture 11 : au départ, seul le compte HP a accès (Full)*

Sous Windows, deux niveaux de permissions s'appliquent ensemble :
- les **permissions de partage**, pour l'accès par le réseau ;
- les **permissions NTFS**, pour l'accès au fichier lui-même.

Le droit réel est toujours **le plus restrictif des deux**.

**Q2. Que montre `Get-SmbShareAccess -Name Projets` ? Pourquoi `-FolderEnumerationMode AccessBased` améliore-t-il la confidentialité ?**

`Get-SmbShareAccess` affiche les permissions **de partage** : qui a accès (AccountName), si c'est autorisé ou refusé (Allow ou Deny) et avec quel niveau (Full, Change, Read). Au départ, on voit seulement `S4L110UX\HP` en Full.

`AccessBased` active l'énumération basée sur l'accès : un utilisateur ne voit dans le partage que les fichiers et dossiers qu'il a le droit d'ouvrir. Les autres lui sont cachés, il ne connaît même pas leur nom.

---

# 4. Utilisateurs et groupes locaux

On a créé un groupe `GRP_Etudiants` et deux comptes locaux, `mouhamadou` et `mourtala`. Pour le premier compte, on a utilisé la version de démonstration, où le mot de passe apparaît dans la commande. Pour le second, on a utilisé la version recommandée, avec saisie masquée. Sur la capture 14, on a flouté le mot de passe.

```
New-LocalGroup -Name "GRP_Etudiants" -Description "Etudiants L3 GLIS A - acces au partage Projets"
Get-LocalGroup GRP_Etudiants
$password = ConvertTo-SecureString "********" -AsPlainText -Force
New-LocalUser -Name "mouhamadou" -Password $password -FullName "Etudiant L3 GLSI" -Description "Compte TP SMB"
$password = Read-Host "Mot de passe" -AsSecureString
New-LocalUser -Name "mourtala" -Password $password -FullName "Etudiant L3 GLSI"
```

![](./media/tp-smb/12-win-creation-groupe.png)

*Capture 12 : création du groupe GRP_Etudiants*

![](./media/tp-smb/13-win-verif-groupe.png)

*Capture 13 : vérification du groupe*

![](./media/tp-smb/14-win-creation-mouhamadou.png)

*Capture 14 : création du compte mouhamadou (version de démonstration, mot de passe flouté)*

![](./media/tp-smb/15-win-creation-mourtala.png)

*Capture 15 : création du compte mourtala avec saisie masquée*

Pour le TP uniquement, on a désactivé l'expiration des mots de passe. Ensuite, on a ajouté les deux comptes au groupe.

```
Set-LocalUser -Name "mouhamadou" -PasswordNeverExpires $true
Set-LocalUser -Name "mourtala" -PasswordNeverExpires $true
Get-LocalUser mouhamadou | Select-Object Name, Enabled, PasswordExpires, LastLogon
Add-LocalGroupMember -Group "GRP_Etudiants" -Member "mouhamadou", "mourtala"
Get-LocalGroupMember -Group "GRP_Etudiants"
net user mouhamadou
```

![](./media/tp-smb/16-win-mdp-sans-expiration.png)

*Capture 16 : le mot de passe de mouhamadou n'expire plus*

![](./media/tp-smb/17-win-ajout-groupe.png)

*Capture 17 : les deux comptes sont membres de GRP_Etudiants*

![](./media/tp-smb/18-win-net-user.png)

*Capture 18 : détail du compte mouhamadou*

Enfin, on a donné au groupe le droit **Modifier** sur le partage.

```
Grant-SmbShareAccess -Name "Projets" -AccountName "S4L110UX\GRP_Etudiants" -AccessRight Change -Force
```

![](./media/tp-smb/19-win-acces-groupe-partage.png)

*Capture 19 : GRP_Etudiants a le droit Change sur Projets*

---

# 5. Accès au partage Windows depuis Linux

## 5.1 Préparation de client1

On a mis la carte réseau de client1 en **accès par pont** sur la carte Wi-Fi du PC. client1 a reçu l'adresse 192.168.1.65 de la box, dans le même réseau que le PC.

![](./media/tp-smb/20-vbox-acces-par-pont.png)

*Capture 20 : client1 en accès par pont sur la carte Wi-Fi*

![](./media/tp-smb/21-client1-adresse.png)

*Capture 21 : client1 a l'adresse 192.168.1.65*

Lors du TP DNS, on avait mis dans `/etc/resolv.conf` de client1 nos serveurs ns1 et ns2. Sur le réseau de la box, ils ne sont pas joignables. On a donc gardé une copie de ce fichier, puis mis la box comme serveur DNS pour pouvoir installer les paquets.

![](./media/tp-smb/22-client1-dns-box.png)

*Capture 22 : client1 retrouve Internet*

```
apt update
apt install cifs-utils smbclient netcat-openbsd nmap
```

![](./media/tp-smb/23-client1-installation-outils.png)

*Capture 23 : installation des outils clients*

## 5.2 Test du port SMB

```
nc -zv 192.168.1.64 445
nmap -Pn -p 139,445 192.168.1.64
nmap -Pn -p 445 --script smb-protocols,smb2-security-mode 192.168.1.64
```

![](./media/tp-smb/24-client1-nc-nmap.png)

*Capture 24 : les ports 139 et 445 sont ouverts sur le PC*

![](./media/tp-smb/25-client1-nmap-versions-smb.png)

*Capture 25 : le PC accepte SMB 2.0.2 à 3.1.1*

Le PC n'accepte que SMB 2 et SMB 3, ce qui confirme que SMBv1 est bien coupé. La signature est activée, mais elle n'est pas obligatoire (« enabled but not required »).

## 5.3 Liste des partages et accès interactif

```
smbclient -L //192.168.1.64 -U mouhamadou -W S4L110UX
smbclient //192.168.1.64/Projets -U mouhamadou -W S4L110UX -m SMB3
```

![](./media/tp-smb/26-client1-liste-partages-windows.png)

*Capture 26 : les partages du PC vus depuis client1*

À l'invite `smb: \>`, on a tapé `ls`, puis on a envoyé le fichier `rapport.txt` avec `put`.

![](./media/tp-smb/27-client1-smbclient-interactif.png)

*Capture 27 : envoi de rapport.txt dans le partage Projets*

## 5.4 Permissions NTFS

**Q3. La connexion réussit mais l'écriture est refusée, alors que le partage accorde « Modifier » au groupe. Quel est le second niveau de permission qui bloque ?**

Ce sont les **permissions NTFS** du dossier. Le partage laisse passer en écriture, mais si NTFS ne donne que la lecture, c'est la lecture qui s'applique, puisque la permission la plus restrictive l'emporte. Chez nous, l'écriture passait déjà, parce que par défaut NTFS donne `Modify` aux « Utilisateurs authentifiés ». On a quand même donné le droit Modification au groupe, comme le demande le TP. Le droit s'applique aux fichiers (OI) et aux sous-dossiers (CI).

```
icacls "C:\Partages\Projets"
icacls "C:\Partages\Projets" /grant "S4L110UX\GRP_Etudiants:(OI)(CI)M"
(Get-Acl "C:\Partages\Projets").Access | Format-Table IdentityReference, FileSystemRights, IsInherited
```

![](./media/tp-smb/28-win-permissions-ntfs.png)

*Capture 28 : GRP_Etudiants a Modify sur le dossier, et ce droit n'est pas hérité*

## 5.5 Montage sécurisé

Pour ne pas taper le mot de passe dans la commande, on l'a mis dans un fichier d'identifiants que seul root peut lire. Le fichier `/root/.smbcred-win` contient trois lignes : `username=`, `password=` et `domain=S4L110UX`. On ne montre pas son contenu, car il contient le mot de passe.

```
sudo mkdir -p /mnt/partage_win
sudo nano /root/.smbcred-win
chown root:root /root/.smbcred-win
chmod 600 /root/.smbcred-win
ls -l /root/.smbcred-win
```

![](./media/tp-smb/29-client1-fichier-identifiants.png)

*Capture 29 : le fichier d'identifiants est en 600 et appartient à root*

```
mount -t cifs //192.168.1.64/Projets /mnt/partage_win \
    -o credentials=/root/.smbcred-win,vers=3.1.1,uid=$(id -u),gid=$(id -g),file_mode=0664,dir_mode=0775
mount | grep cifs
df -hT /mnt/partage_win
ls -l /mnt/partage_win/
cp rapport.txt /mnt/partage_win/ && echo "Ajout" >> /mnt/partage_win/rapport.txt
ls -l /mnt/partage_win
```

![](./media/tp-smb/30-client1-montage-cifs.png)

*Capture 30 : le partage est monté en SMB 3.1.1*

![](./media/tp-smb/31-client1-verif-montage.png)

*Capture 31 : écriture dans le partage monté, le fichier passe à 27 octets*

Côté Windows, on a vérifié la session ouverte par client1 et le contenu du fichier.

```
Get-SmbSession | Select-Object ClientComputerName, ClientUserName, Dialect, NumOpens
Get-ChildItem C:\Partages\Projets
Get-Content C:\Partages\Projets\rapport.txt
```

![](./media/tp-smb/32-win-verif-session.png)

*Capture 32 : client1 est connecté en 3.1.1, et le fichier contient les deux lignes*

On ne met jamais `password=` dans `/etc/fstab`, car ce fichier est lisible par tout le monde. Pour un montage automatique, on utilise `credentials=` avec les options `_netdev` et `nofail`.

---

# 6. Partager un dossier Linux vers Windows avec Samba

## 6.1 Installation

```
apt install samba
smbd -V
systemctl status smbd --no-pager
ss -tlnp | grep smbd
```

![](./media/tp-smb/33-client1-samba-installe.png)

*Capture 33 : Samba 4.23.6 est actif et écoute sur 445 et 139*

## 6.2 Utilisateur, groupe et mot de passe Samba

Samba a sa propre base de mots de passe. L'utilisateur doit donc exister à la fois comme compte Linux et comme compte Samba. Le compte Linux n'a pas besoin de shell (`/usr/sbin/nologin`).

```
groupadd glsi
useradd -M -s /usr/sbin/nologin -G glsi mouhamadou
smbpasswd -a mouhamadou
pdbedit -L
```

![](./media/tp-smb/34-client1-utilisateur-samba.png)

*Capture 34 : création du compte Samba mouhamadou*

## 6.3 Dossier de partage

Le bit setgid (le `2` de `2770`) fait que les nouveaux fichiers du dossier prennent le groupe `glsi`.

```
mkdir -p /srv/samba/partage
chown root:glsi /srv/samba/partage
chmod 2770 /srv/samba/partage
ls -ld /srv/samba/partage
```

![](./media/tp-smb/35-client1-dossier-partage.png)

*Capture 35 : le dossier en drwxrws--- root glsi*

## 6.4 Configuration de Samba

On a gardé une copie du fichier d'origine (`smb.conf.orig`), puis on a remplacé `/etc/samba/smb.conf` par :

```
[global]
   workgroup = WORKGROUP
   server string = Serveur Samba L3 GLSI
   server role = standalone server
   security = user
   map to guest = Never
   server min protocol = SMB2_10
   log file = /var/log/samba/log.%m
   max log size = 1000
   load printers = no
   printcap name = /dev/null
   disable spoolss = yes

[partage]
   comment = Partage Linux pour postes Windows
   path = /srv/samba/partage
   browseable = yes
   read only = no
   valid users = @glsi
   force group = glsi
   create mask = 0660
   directory mask = 2770
```

| Paramètre | Rôle |
|---|---|
| `security = user` | Connexion avec un nom d'utilisateur et un mot de passe Samba |
| `map to guest = Never` | Aucune connexion invité, même pour un utilisateur inconnu |
| `server min protocol = SMB2_10` | SMBv1 refusé |
| `valid users = @glsi` | Seuls les membres du groupe glsi peuvent se connecter |
| `force group = glsi` | Les fichiers créés appartiennent au groupe glsi |
| `create mask` / `directory mask` | Permissions maximales des fichiers et dossiers créés |

```
testparm
systemctl restart smbd
```

![](./media/tp-smb/36-client1-testparm.png)

*Capture 36 : testparm valide la configuration*

## 6.5 Test depuis Linux

```
smbclient -L //localhost -U mouhamadou
echo "Depose depuis Linux" > /srv/samba/partage/test-linux.txt
smbclient //localhost/partage -U mouhamadou -c "put /srv/samba/partage/test-linux.txt test-linux.txt; ls"
```

![](./media/tp-smb/37-client1-test-local.png)

*Capture 37 : le partage est visible, et test-linux.txt apparaît dans la liste*

Le `put` affiche `NT_STATUS_ACCESS_DENIED`. C'est normal : le fichier est déjà dans le dossier, puisque `echo` l'y a écrit directement. Le `put` essaie donc de le réécrire sur lui-même, alors que ce fichier appartient à root et que mouhamadou ne peut pas le modifier. Le `ls` fait à travers Samba montre bien `test-linux.txt`.

## 6.6 Accès depuis Windows

```
net use S: "\\192.168.1.65\partage" /user:mouhamadou *
Set-Content -Path S:\depuis-windows.txt -Value "Cree depuis Windows"
Get-ChildItem S:\
Get-SmbConnection | Format-Table ServerName, ShareName, Dialect, Signed, Encrypted
```

![](./media/tp-smb/38-win-acces-partage-linux.png)

*Capture 38 : Windows monte le partage Linux en S: et y crée un fichier*

La connexion utilise SMB 3.1.1. Signed et Encrypted sont à False, parce que ni la signature ni le chiffrement ne sont imposés dans notre `smb.conf`.

## 6.7 Vérification sur Linux

```
ls -l /srv/samba/partage/
smbstatus
```

![](./media/tp-smb/39-client1-verif-fichier-smbstatus.png)

*Capture 39 : depuis-windows.txt appartient au groupe glsi, et smbstatus montre la session du PC en SMB3_11*

**Q4. Pourquoi le fichier `depuis-windows.txt` appartient-il au groupe glsi et non au groupe principal de l'utilisateur ? Que se passerait-il sans `force group` ni bit setgid si un second utilisateur voulait le modifier ?**

Deux réglages donnent le groupe `glsi` au fichier :
- `force group = glsi` impose ce groupe à tout fichier créé par Samba ;
- le bit setgid du dossier (le `2` de `2770`) fait hériter le groupe du dossier.

Le fichier est en `rw-rw----`, donc tous les membres de glsi peuvent le lire et le modifier.

Sans ces deux réglages, le fichier prendrait le groupe principal de son créateur (ici `mouhamadou`). Un second membre de glsi ne ferait pas partie de ce groupe : il tomberait dans « les autres », qui n'ont aucun droit (`---`). Il ne pourrait donc ni lire ni modifier le fichier, et le travail en commun serait impossible.

---

# 7. Sécurité du partage

| Menace | Ce qu'on a fait dans le TP |
|---|---|
| Failles de SMBv1 (WannaCry) | SMB1 désactivé sur Windows, `server min protocol = SMB2_10` sur Samba |
| Partage trop permissif | Droits donnés à un groupe (GRP_Etudiants, glsi), pas à « Tout le monde » |
| Identifiants en clair | Fichier `/root/.smbcred-win` en 600, saisie masquée du mot de passe |
| Accès invité | `map to guest = Never` |
| Ports exposés | Pare-feu ouvert seulement sur le profil Privé |

---

# 8. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Partage bloqué à la maison | En changeant de réseau, le Wi-Fi de la box était classé en Public | `Set-NetConnectionProfile -InterfaceAlias "Wi-Fi" -NetworkCategory Private` |
| `apt install` impossible sur client1 | `/etc/resolv.conf` pointait encore vers ns1 et ns2 du TP DNS | Copie du fichier, puis la box mise comme serveur DNS |
| `NT_STATUS_LOGON_FAILURE` avec smbclient | Mauvais mot de passe tapé | Nouvelle saisie du bon mot de passe du compte local |
| `mount.cifs: permission denied` | Commande lancée sans être root | `sudo -i`, puis nouveau montage |

---

# Conclusion

Ce TP nous a permis de faire communiquer Windows et Linux dans les deux sens avec SMB. On retient trois choses :

- l'accès réel à un partage Windows dépend à la fois des permissions de partage et des permissions NTFS, et c'est la plus restrictive qui gagne ;
- un mot de passe ne doit jamais apparaître dans une commande ou dans `/etc/fstab` : on utilise un fichier d'identifiants en 600 ;
- côté Samba, `force group` et le bit setgid permettent à un groupe de travailler sur les mêmes fichiers.

Le fichier `smb.conf` utilisé se trouve dans le dossier `tp-smb/` du dépôt.
