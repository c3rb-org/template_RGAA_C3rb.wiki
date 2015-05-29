### Pré-requis : 
- Node.js
- Npm
- la variable d'environnement doit pouvoir accéder à node depuis la totalité des répertoires de votre poste.

### ACTIVER GRUNT POUR UN PROJET LOCAL
1. Lancer une console
2. Se placer dans le dossier projet/sources pour dialoguer avec le systeme grunt mis en place.

`cd ...Chemin d'installation...\template_RGAA_C3rb\Sources`

### METTRE A JOUR / INSTALLER LES DEPENDANCES GITHUB
1. Se placer dans le dossier projet/sources pour dialoguer avec le systeme grunt mis en place.
	
> Permet de lancer la mise a jour des dépendances git :
	
>`npm install`

### Intégrer les mises à jour des dépendances github dans le dossier local (il est nécessaire de mettre à jour les dépendances git en amont) :
1. Se placer dans le dossier projet/sources pour dialoguer avec le systeme grunt mis en place.
2. Mise à jour du dossier local

>Permet la maj en local 

>`grunt copy:golocal`

### TRAVAILLER SUR LE PROJET LOCAL
1. Se placer dans le dossier projet/sources 
2. Mettre à jour les dépendances
3. Lancer un "watch" pour avoir un regard sur les fichiers en modification et les traiter le cas échéant (ex : à la sauvegarde d'un fichier less, une compilation est réalisée)
	
>Permet de lancer un watch : 
	
>`grunt watch`

***

### CREER LE DOSSIER DIST POUR LES PROJETS FINIS
1. Se placer dans le dossier projet/sources
2. lancer la commande de construction :
	
>Permet la construction du dossier dist : 

>`grunt copy:godist`


