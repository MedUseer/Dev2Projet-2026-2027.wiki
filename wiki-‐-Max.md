## 2.3 Exigences non fonctionnelles

| Code | Exigences |
|:---:|---|
| **ENF-01** | L'interface de jeu doit être spécialement conçue pour un public d'enfants âgés de 8 à 12 ans[cite: 5], s'appuyant sur de grands éléments cliquables, des pictogrammes explicites (flèches de direction, couleurs distinctes) et une quantité de texte très limitée pour ne pas bloquer les enfants ayant un niveau de lecture fragile[cite: 5]. |
| **ENF-02** | Le robot exécute de manière séquentielle les instructions fournies (RM-03)[cite: 6], à la lettre et sans aucune correction automatique[cite: 5, 10]. L'enfant doit pouvoir observer l'exécution pas-à-pas ou continue pour identifier et comprendre ses erreurs par lui-même[cite: 5, 10]. |
| **ENF-03** | L'interface bannit tout ton culpabilisant, tout score négatif, tout classement inter-élèves et tout écran de défaite de type « Game over » ou « Perdu »[cite: 5]. En cas d'obstacle ou d'oubli, le système affiche un message explicatif neutre (ex. « Le robot s'est cogné dans un mur à l'étape 4 »)[cite: 12]. |
| **ENF-04** | L'interface doit permettre d'assembler et de modifier un programme immédiatement (via des blocs d'instructions)[cite: 9], sans nécessiter de formation préalable pour les élèves au niveau informatique débutant[cite: 5]. |
| **ENF-05** | L'interface de jeu doit réagir immédiatement aux interactions de l'utilisateur et le niveau doit se charger rapidement. |
| **ENF-06** | L'application doit fonctionner de manière 100 % autonome et hors-ligne, sans aucune dépendance à une connexion Internet, afin de répondre aux contraintes d'instabilité du réseau de la bibliothèque[cite: 5]. |
| **ENF-07** | S'agissant d'un public mineur, aucune donnée personnelle en dehors de l'identifiant joueur (D-02)[cite: 6] ne doit être collectée, et aucun système de compte en ligne ne doit être utilisé[cite: 5]. |
| **ENF-08** | L'application doit s'exécuter de façon stable sous le système d'exploitation Linux équipant le parc d'ordinateurs de la bibliothèque[cite: 5]. |
| **ENF-09** | L'intégralité de l'interface et des messages de retour doit être rédigée en français. |

---

# 3. Contraintes

### Jeu d'instructions & Règles d'exécution

- Le jeu d'instructions disponible est strictement limité aux blocs autorisés pour le niveau joué (D-01.6 / D-06), parmi : avancer, tourner à gauche, tourner à droite, ramasser une gemme et répéter un groupe d'instructions un nombre fixe de fois (RM-04)[cite: 6, 8].

- Les répétitions s'effectuent sur un nombre de tours fixe (ex. 3 ou 5 fois) (RM-04)[cite: 6], sans condition d'arrêt (type « tant que ») ni possibilité d'imbriquer une boucle dans une autre.

### Grille & Positionnement

- La grille de jeu respecte des dimensions paramétrées allant de 5×5 au minimum à 10×10 au maximum (RM-01 / D-01.1 / D-01)[cite: 6, 8].
- Les cases de la grille sont exclusives : une même case ne peut cumuler plusieurs objets parmi la position de départ (D-01.2 / D-02), la position d'arrivée (D-01.3 / D-05), les murs (D-01.4 / D-03) et les gemmes (D-01.5 / D-04)[cite: 6, 8].
- La case de départ (D-01.2)[cite: 6], l'orientation initiale du robot et la case d'arrivée (D-01.3)[cite: 6] sont fixes pour le niveau et non modifiables par le joueur pendant la résolution.

### Commandes de contrôle du robot

- L'interface doit obligatoirement proposer deux modes de lancement : le bouton **exécution complète** (exécution continue) et le bouton **Pas suivant** (exécution étape par étape)[cite: 9, 10].
- Un sélecteur de vitesse d'exécution doit permettre de régler le rythme de déplacement visuel du robot sur la grille[cite: 10].

### Évaluation du programme

- Le niveau impose un nombre maximal d'instructions autorisées (taille maximale du programme)[cite: 8].
- L'attribution des étoiles (1 à 3) est calculée automatiquement selon le nombre d'instructions utilisées par rapport à la solution de référence (RM-02)[cite: 6] :
  - **3 étoiles** : programme aussi court que la solution de référence (RM-02)[cite: 6].
  - **2 étoiles** : jusqu'à 2 instructions de plus (RM-02)[cite: 6].
  - **1 étoile** : au-delà de 2 instructions supplémentaires (RM-02)[cite: 6].
- Aucun classement inter-élèves n'est conservé ou affiché[cite: 5].

### Environnement & Déploiement

- Application exécutée en local sur un parc de 6 ordinateurs sous Linux installés dans la bibliothèque pour accueillir 12 enfants (travail par binôme de 2 élèves par PC)[cite: 5].
- Aucun système de compte en ligne ni de mot de passe n'est requis[cite: 5] ; la sauvegarde de la progression est associée à la sélection d'un pseudo/nom dans une liste locale (D-02)[cite: 5, 6].