Rôle openssh-client
============

Ce rôle ansible s'occupe de la configuration de la YubiKey sous Debian et utilise PIV pour les clés ssh afin de se connecter aux serveurs.


Pré-requis
----------

OS supportés : Toutes les distributions Linux utilisant ssh

Architectures supportées : Toutes les architectures suivantes : i386, i686, x86_64, armv5, armv6, armv7, aarch64

Le rôle a été testé avec Debian 12 sur x86_64.

S'assurer de l'installation des packets suivant :
````{verbatim}
[OpenSC]
apt install opensc

[YubiKey Manager]
apt install ykman
````

Si besoin, pour rétablir la configuration par défaut :
````{verbatim}
[Pour ré-initialiser les différentes zones de la YubiKey]
ykman [zone] reset
````

Configurer les mots de passes :
````{verbatim}
[Génère un mdp de management aléatoire et s'active en touchant la YubiKey]
ykman access change-management-key --touch --generate

[Change le code PUK de la zone choisi - code à 8 chiffres]
ykman access [piv] change-puk -P [12345678]

[Change le code PIN de la zone choisi - code à 5 chiffres]
ykman access [piv] change-pin -P [12345]
````


Configuration
----------------------

S'assurer de l'activation des modes utilisés :
````{verbatim}
ykman config mode OTP+FIDO+CCID
````

Génération d'une clé PIV - [touch] permet l'activation digital de la YubiKey :
````{verbatim}
ykman piv keys generate [--touch-policy always] 9a pulkey.pem
````

Génération d'un certificat (X.059) auto signé:
````{verbatim}
ykman piv certificates generate -s "SSH Key" 9a pubkey.pem
````

Export de la clé ssh depuis la YubiKey
````{verbatim}
ssh-keygen -D /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so
````

Il faut maintenant ajouter la clé publique dans le remote serveur ssh ````Authorize key````

On essaie de l'utiliser :
````{verbatim}
ssh -I /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so -i /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so -o IdentitiesOnly=yes server.example.com
````
Le code PIN du PIV sera demandé ainsi que l'activation par appuie sur la YubiKey

Ajouter le PKCS11 à la bibliothèque :
````{verbatim}
ssh-add -s /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so
````


License
-------

See license.md

Author Information
------------------

Jérôme MAURIN <jerome.maurin@eternilab.com>
Sylvain LEROY <sylvain.leroy@eternilab.com>
Dionys COLSON <dionys.colson@eternilab.com>
Maxime BREL <maxime.brel@eternilab.com>

https://www.eternilab.com
