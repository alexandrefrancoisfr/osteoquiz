# OstéoQuiz – classement de la classe

Quiz d'ostéologie vétérinaire (1re année, UniLaSalle Rouen) : on choisit un pseudo, on joue, et les meilleurs scores apparaissent dans un classement commun.

- **Défi chrono** : 10 questions sur les images, sans 50/50 ni indice. 100 points par bonne réponse, plus jusqu'à 50 points de rapidité.
- **Associer** : relier 6 structures à leur définition le plus vite possible (+2 s par erreur).
- 5 chapitres : os du crâne, os du tronc, membre thoracique, membre pelvien, tout le programme.
- Classement de la semaine (remis à zéro chaque lundi) et classement général.
- Les onglets Explorer, Réviser, Fiches et Mots techniques sont ceux d'OstéoQuiz.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | le jeu (contenu du cours compris) |
| `img/` | les 270 images |
| `fb.js` | connexion au classement (Firebase : connexion anonyme + Firestore) |
| `config.js` | configuration Firebase du projet (pas secrète) |
| `firestore.rules` | règles de sécurité à coller dans Firestore › Règles |

Sans `config.js` rempli, le jeu marche quand même : les scores restent sur l'appareil.

## Modération

Les scores sont dans Firestore, sous `lb/{jeu-chapitre}/{all ou semaine}/{joueur}`. Pour retirer un pseudo ou un score, supprimer le document depuis la console Firebase.
