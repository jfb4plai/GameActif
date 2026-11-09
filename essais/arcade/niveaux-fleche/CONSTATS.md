# Essai des niveaux à barres et de la flèche de direction (2026-11-09)

Prompts générés par l'application (`construirePrompt`, activité pilote, profil Standard) : `prompt-bulles.txt`, `prompt-briques.txt`. Jeux obtenus en faisant ce que le prompt demande (copier le fichier de référence, remplacer DONNEES par le bloc de données) : `jeu-bulles.html`, `jeu-briques.html`.

**Limites d'abord**
- Aucune IA n'a généré ces jeux : le fichier de référence a été recopié par un script, comme le prompt le demande. Cet essai prouve que le prompt contient un jeu qui marche, pas qu'une IA le recopiera sans l'abîmer.
- Animation non vérifiée dans Chrome : sous le temps virtuel de la sortie sans interface, `requestAnimationFrame` n'avance pas (les tirs restaient « en vol »). Les contrôles ci-dessous sont faits en mode calme (sans animation) ou sur la vitesse au lancer. Vol de la bulle, rebonds, feu d'artifice : non vérifiés ici.
- Non vérifié : tablette et toucher réels (glisser le canon ou la raquette), lecteur d'écran, élèves.

**Constaté (Chrome sans interface, `file://`, fichier copié du prompt)**
- Tir aux bulles, niveaux 2 et 3, les 3 amas : avant « Placer le canon », le tir était bloqué dans 4 cas sur 6 ; après « Placer le canon », la ligne était libre dans 6 cas sur 6 et le tir est parti (retour « Bien vu. » ou « Pas tout à fait. Regarde l'indice. », jamais « Une barre bloque le tir »). Aucune erreur n'a été comptée pour un blocage.
- Casse-briques, 3 visées (droite, gauche, verticale) : angle de la balle égal à l'angle de la flèche (0,661 / -0,663 / 0 rad) ; écart de 0,002 rad avec l'angle calculé à la main, dû à l'arrondi du pointeur ; vitesse 6,7 dans les trois cas ; aucun aléa.
- Rendu (captures Chrome des fichiers de référence) : barres rayées avec croix sur la ligne bloquée, canon placé au niveau 3, flèche noire à contour blanc avec trait pointillé au casse-briques.

**Taille des prompts** : bulles 32 592 caractères, briques 27 894 (seuil de test relevé à 36 000).
