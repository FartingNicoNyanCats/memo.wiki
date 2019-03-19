# Mise en place d'outils d'aide au développement

## Recompiler le slang

1- Installation de [guardian](https://github.com/f/guardian)

Initialisation via 

>$ guardian --init

2- Création du fichier de service

> /etc/systemd/system/crystal-deamon.service

```bash
[Unit]
Description=deamon crystal dev

[Service]
RemainAfterExit=yes
Environment=LD_LIBRARY_PATH=/usr/local/lib
Type=simple
WorkingDirectory=/home/remy/lalatest/frontd
ExecStart=/home/remy/lalatest/frontd/bin/frontd
User=remy
RemainAfterExit=yes
#SysVStartPriority=99

[Install]
WantedBy=multi-user.target
```

3- Création du fichier de gestion des droits su

> /etc/sudoers.d/crystaldev 

```bash
remy ALL=NOPASSWD: /bin/systemctl start crystal-deamon  
remy ALL=NOPASSWD: /bin/systemctl stop crystal-deamon
```

4- Ajout au fichier .guardian.yml 

```bash
---
files: ./templates/**/*.slang
run: sudo systemctl stop crystal-deamon && shards build -Ddev && sudo systemctl start crystal-deamon
```
5-  Lancer guardian
>$ guardian

## Recompiler le sass

1- Installation de [guardian](https://github.com/f/guardian)

2- Installer bulma & sass

`npm install bulma`
`npm install node-sass`

3- Ajout au fichier .guardian.yml

```bash
---
files: ./templates/**/*.sass
run: ./node_modules/.bin/node-sass templates/style.sass > public/assets/css/style.css
```


Lien avec bulma



en cours :

Pour le rafraichissement des assets
https://github.com/faustinoaq/kemal-watcher


https://bulma.io/documentation/customize/with-webpack/


Lancer authd
./bin/authd -g group -u passwd -K 123  

Pour lancer frontd avec en lien 
./bin/frontd -k ../../../authd/123 
