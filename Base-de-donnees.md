## MR
Grille (id_grille, difficulte, taille, base, solution) PK => id_grille

Joueur (id_joueur, pseudo, mdp, avatar) PK => id_joueur

Score (id_score, id_joueur, id_grille, _statsDePartie_, fini?) PK => id_score, FK => id_joueur, id_grille

Temp (id_temp, id_joueur, id_grille, id_score) PK => id_temp, FK => id_joueur, id_grille, id_score

## Avec les types
Grille (int id_grille, int difficulte, int taille, string base, string solution)

Joueur (int id_joueur, string pseudo, string mdp, string avatar)

Score (int id_score, int id_joueur, int id_grille, int _statsDePartie_, bool fini?)

Temp (int id_temp, int id_joueur, int id_grille, int id_score)
