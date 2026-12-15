# UX

## 1. Pour qui, pour quoi

1. **Thomas**, 19 ans, apprenti médiamaticien : il rentre des cours sans beaucoup de temps ni d'argent, et ne sait pas quoi cuisiner de simple et pas cher. → [design/persona.md](design/persona.md)
2. **Sa tâche principale :** « trouver une recette pas chère et rapide qui me donne envie, et la garder pour la cuisiner ». → [design/user-flow.md](design/user-flow.md)

Sur le site, ça donne : il swipe dans « Découvrir », smashe une recette, la retrouve dans « Mes recettes » et ouvre sa fiche pour la cuisiner.

## 2. Du brief au site

Écrans repris de [design/brief.md](design/brief.md) et de [design/user-flow.md](design/user-flow.md).

| Écran du brief | Ce que le site fait maintenant | Différence avec le brief, et pourquoi | Où le voir |
|---|---|---|---|
| 1. Accueil / Découverte | Une carte recette avec l'emoji, le prix en pastille, le temps, la difficulté, les protéines et les étiquettes. Smash ou Passer avec les boutons, en glissant la carte ou avec les flèches du clavier. | Un emoji au lieu d'une photo : je n'ai pas de photos libres de droits pour les 30 recettes. | Page « Découvrir », au centre |
| 2. Filtrage / Recherche | Un champ de recherche (nom, ingrédient, régime) et un bouton « Filtrer » : budget, temps, Végétarien, Vegan, Halal, Sans lactose, Sans gluten, Protéiné. | Pas de filtre « Difficulté » : presque toutes mes recettes sont « Facile », le filtre n'aurait rien trié. | Page « Découvrir », en haut |
| 3. Consultation détaillée | Une fiche avec le prix, le temps, la difficulté, les protéines, les étiquettes, les ingrédients à cocher et les étapes numérotées. | Les ingrédients se cochent, ce qui n'était pas dans le brief : Thomas peut suivre ses courses sur la fiche. | Clic sur la carte dans « Découvrir », ou sur une recette dans « Mes recettes » |
| 4. Action / Clôture | Smash range la recette dans « Mes recettes › Mes smash ». Une notification « Smash ! Ajoutée à tes recettes ❤️ » apparaît, et le lien « Mes recettes » saute. | Aucune. | Bouton Smash, puis la notification en bas de l'écran |

## 3. Les cinq critères

Mesures faites sur `index.html` à 390 px de large. Les ratios de contraste sont calculés avec la formule WCAG (la même que WebAIM). ✏️ *À revérifier dans WebAIM Contrast Checker avant le rendu.*

| Critère | Preuve | Où l'ouvrir |
|---|---|---|
| Lisibilité | Texte courant à **16 px** (`body`), relevé dans F12 › Éléments › Calculé › `font-size`. | F12 sur n'importe quelle page, élément `<body>` |
| Navigation | L'onglet de la page en cours change de fond : noir dans la barre latérale (ordinateur), blanc translucide dans la barre du bas (mobile). Pour revenir : « Découvrir » dans la barre, et ✕ ou Échap pour fermer une fiche. | Barre latérale ou barre du bas, sur chaque page |
| Retour visuel | Après Smash : la carte s'envole, le cœur bat, « Mes recettes » saute et une notification apparaît. Après une erreur : le message « Erreur : … » se secoue. Pendant le chargement : un rond orange tourne (voir « Micro-interactions » dans le [README](README.md)). | Page « Découvrir » ; formulaire « Créer » envoyé vide |
| Cohérence | Même bouton principal (fond noir, coins ronds, texte blanc gras) sur « Mes recettes » (« Ajouter une recette ») et sur « Créer » (« Publier ma recette »). Mêmes titres de page en Bricolage Grotesque gras sur les 4 pages. Mêmes cartes blanches arrondies dans « Découvrir » et « Mes recettes ». | Pages « Mes recettes » et « Créer » |
| Accessibilité visuelle | Texte blanc sur le fond gris #737373 : **4,74:1**. Texte noir sur orange #ff641b (Smash, Créer, prix) : **6,88:1**. Orange foncé #c84408 sur blanc : **4,90:1**. Une erreur n'est pas que rouge : elle commence par le mot « Erreur : » et a une bordure à gauche. | WebAIM Contrast Checker avec ces couleurs ; formulaire « Créer » envoyé vide |

## 4. Ce que le test a changé

1. **Fait observé** ([design/tests-utilisateurs.md](design/tests-utilisateurs.md)) : l'utilisateur « peut également chercher quelques secondes avant de comprendre comment consulter les détails d'une recette ». Rémy a fait la même remarque ([design/critique-remy.md](design/critique-remy.md)) : il a cliqué sur une recette et rien ne s'est passé.
2. **Le changement :** un clic sur la carte (dans « Découvrir » et dans « Mes recettes ») ouvre la fiche détaillée.
3. **Commit :** https://github.com/yegimmeluv/m291-raffaele/commit/ed34ebc3dde2d2d87cb6c507ffafb2209540c084
4. **Avant / après :** avant, seul le petit bouton ↗ en haut à droite de la photo ouvrait le détail, et les cartes de « Mes recettes » ne faisaient rien. Après, un clic n'importe où sur la carte ouvre la fiche ; glisser la carte fait toujours Smash ou Passer.

## 5. Ce qui reste faible

1. **Le critère le plus faible : la lisibilité des petits textes.** Le texte courant est à 16 px, mais plusieurs textes secondaires sont plus petits : 11 px sous les boutons Passer / Smash, 12 px pour les étiquettes (Vegan, Végétarien…), 13 px pour l'auteur et le temps sur la carte (mesuré dans F12 › Calculé › `font-size`, à 390 px). Dans les transports, Thomas doit rapprocher son téléphone pour lire les étiquettes.
2. **Avec une semaine de plus :** je passerais tous ces textes à 14 px minimum, je remplacerais les mots sous les boutons par une étiquette plus grande, et je refairais le test avec Thomas dans le bus pour vérifier qu'il lit les étiquettes sans zoomer.
