# Bookflix du CDI

Vitrine de lecture du CDI : rayons, recherche, fiches avec la cote, pile à lire et Biblibot.
Aucun compte, aucun nom d'élève : la pile à lire reste sur l'appareil de chacun.

## Modifier le site

- **`livres.csv`** : le catalogue, une ligne par livre, colonnes séparées par des points-virgules.
  `titre ; auteur ; cote ; genre ; accroche ; nouveaute ; couverture` (mettre `x` dans `nouveaute` pour l'étiquette « Nouveau »).
  Avec Excel, enregistrer au format « CSV UTF-8 (délimité par des points-virgules) ».
- **`rayons.csv`** : les rayons de l'accueil, dans l'ordre. La page `#atelier` du site aide à le composer.
- **`selections.csv`** : les sélections et parcours (`code ; type ; nom ; intro ; oiseau ; visible ; debut ; fin`). Type : `selection` ou `parcours`.
  L'oiseau est un code de genre ; mettre `non` dans `visible` pour en retirer un sans l'effacer.
  `debut` et `fin` (jour/mois, ex. `15/03`) placent une sélection en tête de l'accueil chaque année à cette période ; vides, elle tourne avec les autres.
- **`etapes.csv`** : les livres de chaque sélection, dans l'ordre (`code ; titre ; mot`). Le titre doit être identique à celui de `livres.csv`.
- Genres possibles : aventure, fantasy, sf, enquete, fantastique, histoire, manga, bd, reel, humour, animaux,
  romance, classique, conte, theatre, poesie, doc, album, roman.

## Couvertures

- Dossier `couvertures/` : images du Service Couvertures de la BnF, récupérées les 22 et 23 décembre 2026
  (source : Bibliothèque nationale de France). Le nom du fichier est l'identifiant de la notice.
- Les autres viennent d'Open Library et sont affichées depuis son site.
- Sans couverture, ou en vidant la colonne `couverture`, la page en dessine une.
- Pour en remplacer une : déposer l'image dans `couvertures/` et écrire son chemin dans la colonne.
