# Critique de Rémy · Swipeat

- **Projet :** Swipeat, appli de recettes « smash or pass » pour étudiants
- **Critique faite par :** Rémy
- **Date :** 8 décembre 2026
- **Version testée :** site avec le nouveau design, la recherche, les formulaires et les animations `@keyframes`

## Résumé

Rémy a testé le site sur mobile et sur ordinateur. Il a relevé trois points sur la navigation et l'accès aux recettes.

| # | Retour | Où | Priorité | Statut |
|---|---|---|---|---|
| 1 | Le bouton « Créer » doit être au milieu de la barre du bas | Mobile | Haute |  Fait |
| 2 | Enlever le menu burger sur ordinateur | Ordinateur | Moyenne | ⏳ À faire |
| 3 | Voir le détail d'une recette en cliquant dessus | Ordinateur et mobile | Haute |  Fait |

## 1. Le bouton « Créer » au milieu

**Ce qu'il a vu :** dans la barre du bas, sur mobile, le bouton « Partager » était le dernier, à droite, au même niveau que les autres liens.

**Pourquoi c'est un problème :** partager une recette est l'action principale de la communauté. Les applis que les étudiants connaissent (Instagram, TikTok…) placent le bouton de création au centre, là où le pouce tombe naturellement.

**Ce qu'on change :**
- « Partager » est renommé **« Créer »**, un mot plus court qui tient sous l'icône.
- Le bouton est placé **au milieu** : Découvrir · **Créer** · Mes recettes.
- Il devient un **rond orange plus grand et surélevé**, pour qu'on le repère tout de suite.
- L'onglet sélectionné passe en blanc, pour que l'orange reste réservé au bouton « Créer ».

**Statut :** ✅ fait.

## 2. Enlever le menu burger sur ordinateur

**Ce qu'il a vu :** sur ordinateur, le menu burger (☰) en haut à gauche ouvre les mêmes liens que la barre latérale juste en dessous : Découvrir, Mes recettes, Partager une recette.

**Pourquoi c'est un problème :** les mêmes liens apparaissent deux fois. Le burger ajoute un clic pour rien, et sur un grand écran il n'y a aucune raison de cacher la navigation.

**Ce qu'on change :**
- On **enlève le menu burger sur ordinateur** : la barre latérale suffit.
- Le lien **« Signaler »**, qui n'était que dans le burger, va dans la barre latérale, sous les autres liens.
- Le bouton « Signaler un bug ou un abus » en bas de page reste en place.

**Statut :** ⏳ à faire. Le burger a déjà été enlevé sur mobile, mais il est encore là sur ordinateur.

## 3. Voir le détail d'une recette en cliquant dessus

**Ce qu'il a vu :** il a cliqué sur une recette, dans « Découvrir » et dans « Mes recettes », et rien ne s'est passé. Seul le petit bouton ↗ ouvrait le détail, et il ne l'avait pas remarqué.

**Pourquoi c'est un problème :** cliquer sur une carte pour l'ouvrir est un réflexe. Sans le détail, on ne voit ni les ingrédients ni les étapes, alors que c'est ce qu'il faut pour cuisiner la recette.

**Ce qu'on change :**
- **Dans « Mes recettes »** : toute la carte est cliquable (Mes créations et Mes smash).
- **Dans « Découvrir »** : un simple clic ou tap sur la carte ouvre le détail. Glisser la carte fait toujours smash ou passer.
- La fiche détaillée affiche :
  - la photo, l'auteur, le prix, le temps, la difficulté et les protéines ;
  - les **ingrédients à cocher** pendant les courses (un ingrédient coché est barré) ;
  - les **étapes numérotées**, par exemple « 1. Pétris la pâte 5 minutes. 2. Cuis au four à 180 °C pendant 5 minutes. »
- Dans le formulaire « Créer », le champ des étapes indique **« Une étape par ligne »**, pour que chaque ligne devienne une étape numérotée.
- La fiche s'ouvre et se ferme au clavier (Entrée, Échap), et le curseur revient sur la carte d'où on est parti.

**Statut :** fait.

## Ce qu'on retient

Les trois retours vont dans le même sens : **l'action la plus importante doit être la plus facile à trouver**. Créer une recette, voir comment la cuisiner et naviguer doivent se faire en un seul geste, sans chercher.
