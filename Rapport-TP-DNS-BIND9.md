![](./media/d2e89238c5043a9b0e0fa6dffb3eeb1bded9628a.jpg)

**Université Cheikh Anta Diop de Dakar**

**École Supérieure Polytechnique de Dakar**

**Département Génie Informatique**

**Année universitaire 2026/2027**

**Cours : Services Réseaux Avancés**

**Compte rendu du TP DNS avec BIND9**

**Prénoms et Noms :**

Serigne Saliou Gningue

Mouhamadou Mourtala Mbacké

Classe : GLSI-3A


# **Introduction**

Le DNS (Domain Name System) traduit les noms que nous tapons, par exemple `www.glsi.local`, en adresses IP, et il sait aussi faire l'inverse. Sans lui, nous devrions retenir l'adresse de chaque machine. Dans ce TP, nous avons installé le serveur DNS BIND9, créé un domaine de test appelé `glsi.local`, puis vérifié son fonctionnement avec les outils `dig` et `nslookup`.

Nous avons travaillé avec une machine virtuelle Ubuntu 24.04 dans VirtualBox, qui joue le rôle de serveur DNS, et avec notre PC sous Windows, qui joue le rôle de client.

| Élément | Valeur |
|---|---|
| Serveur DNS | Machine virtuelle `vault-node-1`, Ubuntu 24.04, BIND 9.18.39, utilisateur `vboxuser` |
| Adresse du serveur | 192.168.56.11 (carte enp0s8, réseau 192.168.56.0/24) |
| Client | PC Windows, adresse 192.168.56.1 vue depuis la machine virtuelle (PowerShell) |
| Domaine | `glsi.local` |
| Zone inverse | `56.168.192.in-addr.arpa` |

# **Partie 1 : rappels sur le DNS**

Le DNS est organisé en arbre. Tout en haut se trouve la **racine**, notée par un point. En dessous viennent les domaines de premier niveau (`.com`, `.org`, `.sn`), puis les domaines que chacun peut créer (`ucad.sn`, par exemple). Chaque niveau est géré par des serveurs qui ne connaissent que leur partie de l'arbre et savent vers qui renvoyer pour le reste.

Pour voir la racine, nous avons demandé à Windows la liste des serveurs de noms du point racine. La réponse donne treize noms, de `a.root-servers.net` à `m.root-servers.net`, avec leurs adresses IPv4 et IPv6. La mention « Réponse ne faisant pas autorité » apparaît parce que la réponse vient du serveur DNS de notre box, qui l'a gardée en mémoire, et non d'un serveur racine.

![](./media/51d2f16053600b1495cd140f73ac87018fb7fc7e.png)

*Capture 1 : les treize serveurs racine, obtenus avec `nslookup -type=NS .` sous PowerShell*

Un serveur DNS stocke ses informations sous forme d'enregistrements. Voici ceux que nous avons utilisés ou rencontrés :

| Type | Rôle |
|---|---|
| A | Associe un nom à une adresse IPv4 |
| AAAA | Associe un nom à une adresse IPv6 |
| CNAME | Crée un alias : un nom qui renvoie vers un autre nom |
| MX | Indique le serveur de messagerie du domaine, avec une priorité (le plus petit nombre passe en premier) |
| NS | Indique le serveur de noms responsable de la zone |
| PTR | Associe une adresse IP à un nom (sens inverse) |
| SOA | Début de zone : serveur principal, contact, numéro de série et durées |
| TXT | Texte libre, utilisé par exemple pour des vérifications de domaine |

Notre serveur joue deux rôles. Pour `glsi.local`, il est **autoritatif** : c'est lui qui possède la zone et qui répond avec certitude. Pour tout le reste (par exemple `google.com`), il est **récursif** : il pose la question à d'autres serveurs, ici 8.8.8.8 et 1.1.1.1 qu'on appelle des forwarders, puis garde la réponse en cache.

# **Partie 2 : installation et vérification du serveur**

## **Installation**

Nous avons installé BIND9, ses outils de contrôle et sa documentation, puis nous avons vérifié que le service tourne.

| Commande | Explication |
|---|---|
| sudo apt install bind9 bind9utils bind9-doc -y | Installe le serveur (`bind9`), les outils de vérification `named-checkconf` et `named-checkzone` (`bind9utils`) et la documentation |
| sudo systemctl status named | Affiche l'état du service. Le serveur s'appelle `named` et le service `bind9` est un autre nom du même service |

![](./media/30a5ede545c2d9dda63848c5a11451bf7bbbb9ea.png)

*Capture 2 : installation de bind9, bind9utils et bind9-doc*

Le service est « active (running) » et « enabled », ce qui veut dire qu'il tourne et qu'il démarrera tout seul au prochain démarrage de la machine. Les journaux indiquent « all zones loaded » : les zones par défaut (`localhost` et les zones inverses de `127`, `0` et `255`) sont chargées.

![](./media/454fb64bb0a741e94b13bd3bd6bd7b1c7d95720d.png)

*Capture 3 : état du service named juste après l'installation*

Avec la commande `ss`, nous avons regardé les ports ouverts. Avant toute configuration, BIND écoute sur le port 53 de **toutes** les interfaces de la machine (127.0.0.1, 10.0.2.15, 192.168.56.11, 192.168.10.1, adresses IPv6). Nous allons limiter cela dans la partie suivante avec `listen-on`.

![](./media/d5f7ff505d9051ce635026b529944ae69e17a42a.png)

*Capture 4 : le port 53 en écoute sur toutes les interfaces*

## **Les fichiers de configuration**

Les fichiers de BIND se trouvent dans `/etc/bind`.

![](./media/95106ba20a424bfb810c3d7f251b1629056fa6a8.png)

*Capture 5 : contenu du dossier /etc/bind*

| Fichier | Rôle |
|---|---|
| named.conf | Fichier principal. Il se contente d'inclure les trois fichiers ci-dessous |
| named.conf.options | Options générales du serveur (adresses d'écoute, récursion, forwarders) |
| named.conf.local | Déclaration de nos propres zones |
| named.conf.default-zones | Zones par défaut (`localhost` et zones inverses de base) |
| db.local, db.127, db.0, db.255, db.empty | Modèles de fichiers de zone fournis avec BIND |
| zones/ | Dossier que nous avons créé (`sudo mkdir /etc/bind/zones`) pour ranger nos fichiers de zone |

Avant de modifier un fichier, nous en faisons une copie de sauvegarde, par exemple `sudo cp db.glsi db.glsi.old`. Si une modification casse le service, nous pouvons revenir en arrière rapidement.

# **Partie 3 : les options du serveur**

Le fichier `named.conf.options` règle le comportement général du serveur. Voici sa version finale.

![](./media/206428ef495d071824e48a9cd874753c841ec8c6.png)

*Capture 6 : fichier /etc/bind/named.conf.options*

| Directive | Explication |
|---|---|
| directory "/var/cache/bind"; | Dossier de travail de BIND, où il garde ses fichiers temporaires |
| listen-on { 127.0.0.1; 192.168.56.11; }; | Le serveur n'écoute que sur ces deux adresses : lui-même et le réseau du TP |
| allow-query { localhost; 192.168.56.0/24; }; | Seuls la machine elle-même et le réseau 192.168.56.0/24 peuvent poser des questions |
| recursion yes; | Le serveur accepte de chercher lui-même la réponse quand il ne la connaît pas |
| allow-recursion { localhost; 192.168.56.0/24; }; | La récursion n'est permise qu'à ces mêmes machines. Cela évite qu'un inconnu utilise notre serveur |
| forwarders { 8.8.8.8; 1.1.1.1; }; | Quand il ne connaît pas la réponse, le serveur la demande à ces deux serveurs publics (Google et Cloudflare) |
| dnssec-validation auto; | Le serveur vérifie les signatures DNSSEC quand une zone est signée |

Dans l'exemple du cours, le réseau autorisé est 192.168.1.0/24. Notre réseau est 192.168.56.0/24, nous avons donc adapté ces deux lignes. Nous revenons sur ce point dans la partie 7.

## **Le client : resolv.conf**

Pour que la machine virtuelle elle-même utilise notre serveur, nous avons modifié `/etc/resolv.conf`.

![](./media/8a518998a08276ee8658de6d2a2563ff72cc2248.png)

*Capture 7 : fichier /etc/resolv.conf de la machine virtuelle*

| Ligne | Explication |
|---|---|
| nameserver 192.168.56.11 | Le serveur DNS à interroger : le nôtre |
| options edns0 trust-ad | Options du résolveur : extensions EDNS0 et confiance dans l'indicateur de validation DNSSEC |
| search glsi.local | Domaine ajouté automatiquement : taper `www` revient à taper `www.glsi.local` |

# **Partie 4 : la zone directe glsi.local**

## **Déclaration des zones**

Le fichier `named.conf.local` dit à BIND quelles zones il gère et où se trouvent leurs fichiers. Nous y avons déclaré deux zones : la zone directe `glsi.local` (cette partie) et la zone inverse `56.168.192.in-addr.arpa` (partie 5).

![](./media/4d49340c4cdc602ab8ba7eb12fcdfb8cae0d8c61.png)

*Capture 8 : fichier /etc/bind/named.conf.local avec les deux zones*

`type master` signifie que ce serveur est le serveur principal de la zone : c'est chez lui que se trouvent les données d'origine. La ligne `file` donne le chemin du fichier de zone.

## **Le fichier de zone db.glsi**

![](./media/57b801398c158d9b34a7e0bbe0dc118c38ccea2f.png)

*Capture 9 : fichier de zone /etc/bind/zones/db.glsi*

| Ligne | Explication |
|---|---|
| $TTL 604800 | Durée de vie par défaut des enregistrements : 604800 secondes, soit 7 jours. C'est le temps pendant lequel les autres serveurs peuvent garder la réponse en cache |
| @ IN SOA ns1.glsi.local. mourtala.glsi.local. ( | Début de zone. `@` désigne `glsi.local`. Premier nom : le serveur principal. Second nom : le contact de l'administrateur, où le premier point remplace le `@` de l'adresse mail (`mourtala@glsi.local`) |
| 2026121601 ; Serial | Numéro de version de la zone, au format AAAAMMJJNN (année, mois, jour, numéro de modification). Il doit augmenter à chaque modification |
| 604800 ; Refresh | Délai entre deux vérifications de la zone par un serveur secondaire |
| 86400 ; Retry | Délai avant de réessayer si la vérification a échoué (1 jour) |
| 2419200 ; Expire | Au bout de ce délai sans nouvelles du principal, le secondaire arrête de répondre (28 jours) |
| 604800 ; Negative Cache TTL | Durée pendant laquelle un « ce nom n'existe pas » peut être gardé en cache |
| @ IN NS ns1.glsi.local. | Le serveur de noms de la zone est `ns1` |
| ns1 IN A 192.168.56.11 | Le nom `ns1.glsi.local` correspond à 192.168.56.11 |
| www IN A 192.168.56.12 | Le nom `www.glsi.local` correspond à 192.168.56.12 |
| mail IN A 192.168.56.11 | Le nom `mail.glsi.local` correspond à 192.168.56.11 |
| cl1 IN A 192.168.1.6 | Un poste client de démonstration |
| web IN CNAME www | `web.glsi.local` est un alias de `www.glsi.local` |
| @ IN MX 10 mail.glsi.local. | Le serveur de messagerie du domaine est `mail`, avec la priorité 10 |

Deux règles à retenir. Premièrement, un nom qui se termine par un **point** est complet (`ns1.glsi.local.`) ; un nom sans point final reçoit automatiquement le nom de la zone (`www` devient `www.glsi.local.`). Deuxièmement, il faut augmenter le numéro de série à chaque modification, sinon les autres serveurs ne voient pas que la zone a changé.

## **Validation**

| Commande | Explication |
|---|---|
| sudo named-checkzone glsi.local /etc/bind/zones/db.glsi | Vérifie la syntaxe du fichier de zone. Le résultat attendu est `loaded serial ...` puis `OK` |
| sudo systemctl restart bind9 | Redémarre le service pour prendre en compte la modification |
| dig @192.168.56.11 ns1.glsi.local +short | Interroge notre serveur et n'affiche que l'adresse trouvée |

![](./media/f72e49a19ab7f3c19d6c57bb916256fb41a35d09.png)

*Capture 10 : validation de la zone, redémarrage et premier test avec dig*

Le serveur charge la zone avec le numéro de série 2026121601 et répond 192.168.56.11 pour `ns1.glsi.local`.

# **Partie 5 : la zone inverse**

La zone directe associe un nom à une adresse. La zone inverse fait le contraire : elle retrouve le nom à partir de l'adresse, grâce à des enregistrements **PTR**. Le nom de la zone est le réseau écrit à l'envers, suivi de `in-addr.arpa`. Notre réseau est 192.168.56, la zone s'appelle donc `56.168.192.in-addr.arpa`.

Dans un fichier de zone inverse, on n'écrit que des enregistrements PTR (et le SOA et le NS), jamais de A, de CNAME ni de MX. Le nombre qui précède `PTR` est le **dernier octet** de l'adresse : `11` pour 192.168.56.11 et `12` pour 192.168.56.12.

```text
@    IN  NS   ns1.glsi.local.
11   IN  PTR  ns1.glsi.local.
12   IN  PTR  www.glsi.local.
```

Le fichier s'appelle `db.inv` et son numéro de série est 2026121602. Nous avons vérifié la configuration, validé la zone, redémarré le service puis demandé le nom de 192.168.56.12 avec `dig -x`.

| Commande | Explication |
|---|---|
| cat /etc/bind/zones/db.inv | Affiche le fichier de zone inverse |
| sudo named-checkconf | Vérifie les fichiers de configuration. Aucun message veut dire qu'il n'y a pas d'erreur |
| sudo named-checkzone 56.168.192.in-addr.arpa /etc/bind/zones/db.inv | Vérifie le fichier de la zone inverse |
| dig @192.168.56.11 -x 192.168.56.12 | Demande le nom associé à l'adresse (option `-x` pour la recherche inverse) |

![](./media/b818bc6df1e9bac74fac11714939e1e4befad51b.png)

*Capture 11 : zone inverse : fichier db.inv, vérifications, redémarrage et recherche inverse*

Le résultat est conforme : `status: NOERROR`, le drapeau `aa` est présent (la réponse vient du serveur qui possède la zone) et la section ANSWER donne `12.56.168.192.in-addr.arpa. 604800 IN PTR www.glsi.local.`. La question est posée avec l'adresse à l'envers, `12.56.168.192`, ce qui est normal pour une zone inverse.

# **Partie 6 : les tests**

## **Tests depuis la machine virtuelle avec dig**

Dans chaque test, nous avons précisé le serveur avec `@192.168.56.11`. Nous avons regardé le statut de la réponse, les drapeaux, la section ANSWER et le temps de réponse (`Query time`). Les drapeaux se lisent ainsi : `qr` (c'est une réponse), `aa` (réponse faisant autorité), `rd` (récursion demandée), `ra` (récursion disponible).

| Commande | Ce que nous observons |
|---|---|
| dig @192.168.56.11 www.glsi.local | NOERROR, drapeaux `qr aa rd ra`, enregistrement A 192.168.56.12, 1 ms |
| dig @192.168.56.11 web.glsi.local | Deux réponses : le CNAME `web.glsi.local` vers `www.glsi.local.`, puis l'adresse 192.168.56.12 de `www` |
| dig @192.168.56.11 MX glsi.local | `10 mail.glsi.local.` en réponse, et l'adresse 192.168.56.11 de `mail` dans la section ADDITIONAL |
| dig @192.168.56.11 google.com (1re fois) | NOERROR, drapeaux `qr rd ra` (sans `aa`), six adresses, TTL 300, 456 ms |
| dig @192.168.56.11 google.com (2e fois) | Mêmes six adresses, TTL 293, 6 ms |

![](./media/0f1cc1d69a151cba92c105609b295f4a31d32dc0.png)

*Capture 12 : dig sur www.glsi.local, puis sur web.glsi.local (CNAME)*

Le message « WARNING: .local is reserved for Multicast DNS » est normal : le suffixe `.local` est normalement réservé à une autre technique (mDNS), et nous l'utilisons ici comme domaine de test. Il ne signale pas une erreur de notre configuration.

Pour `web.glsi.local`, le serveur suit lui-même l'alias et renvoie dans la même réponse le CNAME et l'adresse finale. Pour l'enregistrement MX, il ajoute l'adresse de `mail` pour éviter une deuxième question.

![](./media/729450a61c6c285f2ca1285f5132b485059caeae.png)

*Capture 13 : dig sur MX glsi.local, puis première requête sur google.com*

La première requête sur `google.com` est **non autoritative** (pas de drapeau `aa`) : le serveur ne possède pas cette zone. Il a transmis la question à ses forwarders, ce qui explique le temps de 456 ms.

![](./media/7072958e16a818f45583a21cd2b8aa06903d9164.png)

*Capture 14 : deuxième requête sur google.com : réponse tirée du cache*

La deuxième requête est beaucoup plus rapide : 6 ms au lieu de 456 ms. La réponse vient du **cache** du serveur. On le voit aussi au TTL, qui est passé de 300 à 293 : il diminue au fur et à mesure que le temps passe, et la réponse disparaîtra du cache quand il arrivera à zéro.

## **Test depuis le client Windows**

Depuis PowerShell sur le PC Windows, nous avons interrogé notre serveur.

| Commande | Explication |
|---|---|
| nslookup www.glsi.local 192.168.56.11 | Demande l'adresse de `www.glsi.local` au serveur 192.168.56.11 |

![](./media/b8715b0b6a16ea77e99cc2a2fc907b634569137b.png)

*Capture 15 : nslookup depuis Windows vers notre serveur DNS*

Windows affiche d'abord le serveur interrogé : `ns1.glsi.local` (192.168.56.11). Il a retrouvé ce nom grâce à la zone inverse, ce qui confirme qu'elle fonctionne aussi pour un client extérieur à la machine virtuelle. La réponse donne ensuite `www.glsi.local` à l'adresse 192.168.56.12. Le PC (192.168.56.1) est accepté par le serveur parce que `allow-query` autorise tout le réseau 192.168.56.0/24.

# **Partie 7 : erreurs rencontrées et corrections**

Au cours du TP, nous avons relevé plusieurs défauts dans nos premiers fichiers. Nous les avons corrigés avant les tests finaux.

![](./media/f6de2ac128107d82365b454bf0223066f737a26e.png)

*Capture 16 : db.glsi avant correction : adresse 198.168.56.11, série 2 et contact en localhost*

![](./media/9fcdfa5ca4af0a67c88c5bc1603f7386246ade09.png)

*Capture 17 : named.conf.options avant correction : réseau 192.168.1.0/24*

![](./media/2802e45de864bf52da91c163f6313bb7b1362f61.png)

*Capture 18 : named.conf.local avant correction : zone inverse pour le réseau 1.168.192*

| Problème | Conséquence | Correction |
|---|---|---|
| `ns1` écrit avec l'adresse 198.168.56.11 (faute de frappe) | Le serveur de noms pointait vers une adresse qui n'est pas la nôtre | 192.168.56.11 |
| `allow-query` et `allow-recursion` sur 192.168.1.0/24 (réseau de l'exemple du cours) | Notre PC (192.168.56.1) n'étant pas dans ce réseau, le serveur aurait refusé ses requêtes | 192.168.56.0/24 |
| Zone inverse déclarée pour `1.168.192.in-addr.arpa` | Cette zone correspond au réseau 192.168.1.x : aucun PTR n'était utile pour 192.168.56.12 | `56.168.192.in-addr.arpa` |
| Contact du SOA en `mourtala.glsi.localhost.` | Contact en dehors de notre domaine | `mourtala.glsi.local.` |
| Numéro de série égal à 2 | Valeur peu parlante, difficile à faire évoluer proprement | Format AAAAMMJJNN : 2026121601 (directe) et 2026121602 (inverse) |

L'enregistrement `cl1` (192.168.1.6) est resté dans la zone. Il sert d'exemple de poste client et n'a aucune influence sur les tests.

# **Conclusion**

Ce TP nous a permis de monter un serveur DNS complet avec BIND9. Notre serveur est autoritatif pour `glsi.local` et pour sa zone inverse, et il résout les autres noms par ses forwarders en gardant les réponses en cache. Les tests ont confirmé chaque point.

| Point vérifié | Résultat |
|---|---|
| Zone directe `glsi.local` (A, CNAME, MX, NS, SOA) | Validée avec `named-checkzone`, réponses avec le drapeau `aa` |
| Zone inverse `56.168.192.in-addr.arpa` (PTR) | Validée, `dig -x 192.168.56.12` renvoie `www.glsi.local.` |
| Résolution d'un nom externe | `google.com` résolu par les forwarders (456 ms) |
| Cache | Deuxième requête en 6 ms, TTL qui diminue |
| Client Windows | `nslookup www.glsi.local 192.168.56.11` renvoie 192.168.56.12 |

Nous retenons surtout trois idées. Un fichier de zone doit toujours être vérifié avec `named-checkzone` avant le redémarrage. Le numéro de série doit augmenter à chaque modification. Et les réseaux autorisés dans les options doivent correspondre au réseau réel de la machine, sinon le serveur refuse les requêtes.

# **Annexe : commandes utilisées**

| Commande | Usage |
|---|---|
| sudo apt install bind9 bind9utils bind9-doc -y | Installer BIND9 |
| sudo systemctl status named | Voir l'état du service |
| sudo systemctl restart bind9 | Redémarrer le service |
| sudo cp fichier fichier.old | Sauvegarder un fichier avant modification |
| sudo nano /etc/bind/named.conf.options | Modifier les options |
| sudo nano /etc/bind/named.conf.local | Déclarer les zones |
| sudo named-checkconf | Vérifier la configuration |
| sudo named-checkzone zone fichier | Vérifier un fichier de zone |
| dig @192.168.56.11 nom | Interroger notre serveur (enregistrement A) |
| dig @192.168.56.11 MX glsi.local | Interroger l'enregistrement MX |
| dig @192.168.56.11 -x 192.168.56.12 | Recherche inverse |
| nslookup www.glsi.local 192.168.56.11 | Test depuis Windows |
