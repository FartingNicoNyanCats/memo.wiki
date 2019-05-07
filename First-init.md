## installer ipc

git clone https://git.karchnu.fr/JunkOS/libipc

faire un 'make install' pour installer les élements

créer le répertoire (a chaque fois) 
/run/ipc
+ changer les droits pour y ecrire.

+ penser au path : 
> export LD_LIBRARY_PATH=/usr/local/lib



##  installer/lancer authd

git clone https://github.com/FartingNicoNyanCats/authd

avec les fichiers dans /authd/dev à la racine du [projet](https://github.com/FartingNicoNyanCats/memo) lancer via la commande

./bin/authd -g group -u passwd -K db-password-file

## Lancer blogd

### note : dans l'attente du merge après révision du code, la branche master est sur le dépot de Lukc 
git clone https://github.com/Lukc/frontd/

Lancement avec

> ./bin/frontd -k [/../]db-password-file

