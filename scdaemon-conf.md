Utiliser le scdaemon pour nettoyer le ssh-agent

L'objectif principal de cette configuration est de nettoyer l'agent ssh au retrait de la Yubikey ainsi que de verrouiller la session utilisateur.

Scdaemon permet de communiquer avec d'autres applications par rapport à l'état du lecteur usb et ses changements avec un script exécutable appelé ```scd-event``` dans le répertoire```~/.gnupg```

Première étape, créer : ```~/.gnupg/scd-event```

Faire en sorte que le script est exécutable : ```chmod +x ~/.gnupg/scd-event```

Enfin remplir ce script avec le template suivant :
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
Ce qui empêche l'ajout d'une clé ssh (```ssh-add -s /usr/lib/x86-64-linux-gnu/libykcs11.so```)

Et inversement, si PIV/CCID est actif en ajoutant une clé ssh à l'agent, GPG se retrouver "bloqué" et n'est plus actif jusqu'à ce que PIV soit désactivé

ISSUE : La mise en veille fonctionne effectivement quand GPG est actif mais pas à l'inverse. Le script ne s'exécutera pas si c'est PIV (ou les autres zones) qui est utilisé.