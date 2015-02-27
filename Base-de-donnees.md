## Adresse Bdd
Adresse: vps120906.ovh.net/phpmyadmin

Nom: projetspi

MdP: projetspi

BdD: projetspi

## MR
Grille (id_grille, difficulte, taille, base, solution) PK => id_grille

Joueur (id_joueur, pseudo, mdp, avatar, langue, couleur, theme) PK => id_joueur

Score (id_score, id_joueur, id_grille, _statsDePartie_, fini?) PK => id_score, FK => id_joueur, id_grille

## Avec les types
Grille (int id_grille, int difficulte, int taille, string base, string solution)

Joueur (int id_joueur, string pseudo, string mdp, string avatar, string langue, int couleur, int theme)

Score (int id_score, int id_joueur, int id_grille, int _statsDePartie_, bool fini?)

## Fonctions
### Grille
choixGrille(difficulte, taille){return id_grille};

getBase(id_grille){return base};

getSolution(id_grille){return solution};

### Joueur
choixJoueur(pseudo, mdp){return id_joueur};

getAvatar(id_joueur){return avatar};

getLangue(id_joueur){return langue};

getCouleur(id_joueur){return couleur};

getTheme(id_joueur){return theme};

### Score

