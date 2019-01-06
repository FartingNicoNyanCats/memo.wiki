# Mise en place d'outils d'aide au développement

## Recompiler le slang

Installation de [guardian](https://github.com/f/guardian)
Création du fichier de service 
> /etc/systemd/system/crystal-deamon.service

`[Unit]
Description=deamon of cristal dev
#ConditionPathExists=/usr/sbin/commande
[Service]
RemainAfterExit=yes
Environment=LD_LIBRARY_PATH=/usr/local/lib 
#Type=forking
Type=simple
WorkingDirectory=/home/remy/lalatest/frontd
ExecStart=/home/remy/lalatest/frontd/bin/frontd
User=remy
#TimeoutSec=0
#StandardOutput=tty
RemainAfterExit=yes
#SysVStartPriority=99
[Install]
WantedBy=multi-user.target` 

Technique utiliser : 

## Recompiler le sass

Actualiser le sass






Pour gérer la compilation automatique
https://github.com/f/guardian

Pour le rafraichissement des assets
https://github.com/faustinoaq/kemal-watcher


Init du projet

https://bulma.io/documentation/customize/with-webpack/




Pour lancer la compilation 

npm run build




