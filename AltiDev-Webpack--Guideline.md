 ## Installer npm
npm : Gestionnaire de dépot javascript, 

S'installe de preference sous arch avec  
> pacman -S npm

## Installer webpack

[Tuto débutant](https://www.sitepoint.com/beginners-guide-webpack-module-bundling/)  
[Tuto plus complet](https://www.valentinog.com/blog/webpack-tutorial/)

A la racine du répertoire de developement 
le fichier package.json contient la liste des dépendances du projets. 

Pour les installer
> npm install


Rappel il existe deux commandes car le fichier de sortie est différent en dev et en prod.

npm run build >> plus long et optimisation de prod
npm run develop >> rapide & debug


pour lancer le serveur de developpement
> cd dist/
> npx serve


compile 

./node_modules/.bin/webpack webpack.prod.js


## Test

Lancer le site via
> firefox ./index.html
