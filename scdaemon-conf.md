Utiliser le scdaemon pour nettoyer le ssh-agent
-------------------------------------------------
L'objectif principal de cette configuration est de nettoyer l'agent ssh au retrait de la Yubikey ainsi que de verrouiller la session utilisateur.

Scdaemon permet de communiquer avec d'autres applications par rapport à l'état du lecteur usb et ses changements avec un script exécutable appelé ```scd-event``` dans le répertoire```~/.gnupg```

- Première étape, créer : ```~/.gnupg/scd-event```

- Faire en sorte que le script est exécutable : ```chmod +x ~/.gnupg/scd-event```

- Enfin remplir ce script avec le template suivant :
```
#!/bin/sh
PGM=scd-event

reader_port=
old_code=0x0000
new_code=0x0000
status=

tick='`'
prev=
while [ $# -gt 0 ]; do
  arg="$1"
  case $arg in
      -*=*) optarg=$(echo "X$arg" | sed -e '1s/^X//' -e 's/[-_a-zA-Z0-9]*=//')
            ;;
         *) optarg=
            ;;
  esac
  if [ -n "$prev" ]; then
    eval "$prev=\$arg"
    prev=
    shift
    continue
  fi
  case $arg in
      --help|-h)
          cat <<EOF
Usage: $PGM [options]
$PGM is called by scdaemon on card reader status changes

Options:
  --reader-port N        Reports change for port N
  --old-code 0xNNNN      Previous status code
  --old-code 0xNNNN      Current status code
  --status USABLE|ACTIVE|PRESENT|NOCARD 
                         Human readable status code

Environment:

GNUPGHOME=DIR            Set to the active homedir

EOF
          exit 0
          ;;
    
      --reader-port)  
          prev=reader_port
          ;;
      --reader-port=*)
          reader_port="$optarg"
          ;;
      --old-code)  
          prev=old_code
          ;;
      --old-code=*)
          old_code="$optarg"
          ;;
      --new-code)  
          prev=new_code
          ;;
      --new-code=*)
          new_code="$optarg"
          ;;
      --status)  
          prev=status
          ;;
      --new-code=*)
          status="$optarg"
          ;;

      -*)
          echo "$PGM: invalid option $tick$arg'" >&2
          exit 1
          ;;

      *)
          break
          ;;
  esac
  shift
done
if [ -n "$prev" ]; then
  echo "$PGM: argument missing for option $tick$prev'" >&2
  exit 1
fi

cat <<EOF
========================
port:     $reader_port
old-code: $old_code
new-code: $new_code
status:   $status
EOF

if [ x$status = xNOCARD -a x$prev != xNOCARD ]; then
	# Clear the ssh-agent
	ssh-add -e /usr/x86_linux-gnu/libykcs11.so
	# Lock your screen
    qdbus org.freedesktop.ScreenSaver /ScreenSaver Lock
fi
```

Il faut utiliser la commande ```gpg --card-status``` pour que gpg reconnaisse la Yubikey et le script aussi.

Note supplémentaire : 

GPG est raciste, une fois actif il "désactive" les autres zones tel que PIV, CCID, etc.
Ce qui empêche l'ajout d'une clé ssh ( ```ssh-add -s /path/to/lib``` )

Et inversement, si PIV/CCID est actif en ajoutant une clé ssh à l'agent, GPG se retrouver "bloqué" et n'est plus actif jusqu'à ce que PIV soit désactivé

ISSUE : La mise en veille fonctionne effectivement quand GPG est actif mais pas à l'inverse. Le script ne s'exécutera pas si c'est PIV (ou les autres zones) qui est utilisé.

Configuration ssh 
------------------
Pour la configuration de la connexion ssh il est nécessaire d'avoir les paquets suivants :
```opensc - pkcs11```

Et d'avoir les modes OTP, FIDO et CCID activé : ```ykman config mode OTP+FIDO+CCID ```

Vous pouvez réaliser cette opération manuellement ou grâce à un script indiquer ci-dessous

- Première étape, récupérer la clés ssh sur la Yubikey et la garde dans un fichier temporaire : ```ssh-keygen -D /path/to/lib -e | tee key.pub```

La bibliothèque que nous utiliserons sera la suivante : ```/usr/lib/x86_64-linux-gnu/libykcs11.so```

- La deuxième étape est de rajouter la bibliothèque à notre agent ssh : ```ssh-add -s /path/to/lib```
- Enfin, on ajoute la clé ssh dans le fichier ```authorized_keys``` de la machine distante à laquelle on souhaite se connecter : ```ssh-copy-id -f -i key.pub user@server.example.com ```

La totalité de la configuration de la connection ssh est disponible en script bash ci-dessus, assurez-vous que le fichier est exécutable.

``` 
#! /usr/bin/env bash

#Fail on error
set -e
#Stop le shell dés qu'il rencontre une instruction qui échoue
set -u
#Désactive l'auto écriture de variables non définies                                                    
set -o pipefail
#Cette option change le comportement du shell pour les pipelines, l'output du pipeline correspond à la première commande qui a échoué dans le pipeline

#Define variables
YKCS11_LIB=/usr/lib/x86_64-linux-gnu/libykcs11.so

#Pre-script
#This function checks if packages are present on this system                                             
check_pkg () {
    set +e
    dpkg --list | grep -q "$1"
    if [[ $? -eq 1 ]] ; then
        echo "You have to install : sudo apt install $1" >&2
        exit 1
    else
        echo "$1 found"
    fi
    set -e
}

#Check if mandatory packages are present, using a yubi_init function
echo "Check up required package"
check_pkg opensc
check_pkg ykcs11

#Check the requirements modes
echo "Activate the require mods"
ykman config mode OTP+FIDO+CCID

#Return the public ssh key from the YubiKey
echo "Get the PIV ssh public key"
ssh-keygen -D "${YKCS11_LIB}" -e | tee key.pub
echo "This key is going to be add in the remote device's 'authorize_keys' file"

#Ask for the remote device  
echo "Adding the ssh public key to the remote device"
while true; do
    read -p "Please enter the domain name of the remote device (ex: user@server.example.com) : " -r DOMAIN
    if [[ "{$DOMAIN}" =~ ^^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,4}$ ]]; then
        break
    else
        echo "Error, the domain name you enter is incorrect, please retry with the right format: user@ser\
ver.example.com"
    fi
done

#Add lib to the ssh-agent and keys to the remote device 
echo "Add the keys to the ssh-agent and to the remote host"

#Ajoute la bibliothèque ykcs11 à l'agent ssh                                                             
ssh-add -s "${YKCS11_LIB}"

#Copie les clés dans le fichier authorized key de la machine distante                                    
ssh-copy-id -f -i key.pub "${DOMAIN}"

echo "End of the ssh piv conf"

exit 0 
```
