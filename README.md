# Mes petit entrainement 
Au debut j'ai pensé que j'allais vite apprendre le **git** et **github**, puis je me suis rendu compte que ce n'etait
pas aussi simple que cela. Donc j'ai decider de mieux le comprendre en fesant des petites manipulation.
finalement je vais commencer par faire du simple, Tous dabords je vais inscrire les commandes importantes.

# Commande git en local
inline code pouvez principalement démarrer un dépôt Git de deux manières :
1. Tu peux prendre un répertoire existant et le transformer en dépot Git.
2. Tu peux cloner un dépôt Git existant sur un autre serveur.
Dans les deux cas, vous vous retrouvez avec un dépôt Git sur votre machine locale, prêt pour y
travailler.

## Initialisation d’un dépôt Git dans un répertoire existant
Si vous commencez à suivre dans Git un projet **existant** qui n’est pas suivi en gestion de version,
vous n’avez qu’à vous positionner dans le répertoire du projet. Si vous ne l’avez jamais fait, cela se
présente de différentes manières selon votre système d’exploitation :
    windows :
   - `$ cd C:/Users/user/my_project`
    Entrer :
   - `$ git init`
   
Cela crée un nouveau sous-répertoire nommé .git qui contient tous les fichiers nécessaires au
dépôt — un squelette de dépôt Git. Pour l’instant, aucun fichier n’est encore versionné.

Si vous souhaitez démarrer le contrôle de version sur des fichiers existants (par opposition à un
répertoire vide), vous devrez probablement suivre ces fichiers et faire un commit initial. Vous
pouvez le réaliser avec quelques commandes add qui spécifient les fichiers que vous souhaitez
suivre, suivies par un git commit :
- `$ git add *.c`
- `$ git add LICENSE`
- `$ git commit -m 'initial project version'`
