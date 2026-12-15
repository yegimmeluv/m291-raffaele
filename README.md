# Swipeat

Une appli de recettes « smash or pass » pour les étudiants qui ont peu de temps et peu d'argent : on swipe des recettes simples à moins de 5 € par personne, on garde celles qui donnent envie et on les cuisine pas à pas.

Site : ✏️ *à compléter : l'adresse de ton site sur mediamatique.ch*

Projet du module ICT 291 de Raffaele Carlo Chiffi, médiamaticien en 3e année.

## Écarts avec la maquette

La maquette de départ est décrite dans [design/brief.md](design/brief.md), [design/user-flow.md](design/user-flow.md) et l'arbitrage de [design/critique.md](design/critique.md).

| Dans la maquette | Dans le site | Pourquoi |
|---|---|---|
| Piste B « chaleureuse & terroir » : teintes végétales et minérales | Gris (#737373), blanc, noir et orange (#ff641b) | J'ai gardé la palette du wireframe Swipeat, plus contrastée : le texte blanc sur le gris passe à 4,74:1, et l'orange ne sert qu'aux actions importantes (Smash, Créer, prix). |
| Photos des recettes | Un emoji par recette sur un fond dégradé, et la photo de l'utilisateur pour ses propres recettes | Je n'ai pas de photos libres de droits pour 30 recettes ; l'emoji garde une carte lisible et légère à charger. |
| Filtre par difficulté | Filtres par budget, temps et régime (Végétarien, Vegan, Halal, Sans lactose, Sans gluten, Protéiné) | La difficulté est presque toujours « Facile » dans mes recettes : le filtre n'aurait rien trié. Elle reste affichée sur chaque carte. |
| Enregistrer en favoris | Bouton Smash : la recette va dans « Mes recettes », onglet « Mes smash » | Même fonction, avec le vocabulaire du swipe. |
| Navigation par menu | Mobile : barre du bas Découvrir · Créer · Mes recettes. Ordinateur : barre latérale | Suite à la critique de Rémy ([design/critique-remy.md](design/critique-remy.md)), le bouton Créer est au centre sur mobile et le menu burger a disparu. |

## Ce que j'ai ajouté

**1. La fiche détaillée avec ingrédients à cocher et étapes numérotées**
- *Ce que c'est :* un clic sur une recette ouvre une fiche avec le prix, le temps, la difficulté, les protéines, les ingrédients (on peut les cocher, ils se barrent) et les étapes numérotées (1. Pétris la pâte… 2. Cuis au four à 180 °C…).
- *Pourquoi c'est utile à Thomas :* il fait ses courses et cuisine avec son téléphone dans la main. Cocher ce qu'il a déjà dans son sac et suivre les étapes une par une lui évite de relire toute la recette.
- *Où le voir :* clique sur la carte dans « Découvrir », ou sur une recette dans « Mes recettes ».
- *Alternative écartée :* une liste de courses séparée, sur un autre écran. Écartée parce que Thomas veut « peu de clics » (persona) : tout est sur la même fiche.

**2. La section « Signaler » (bug ou abus)**
- *Ce que c'est :* un formulaire pour signaler un bug de l'appli ou une recette qui pose problème (contenu choquant, faux, copié), avec deux règles et des erreurs dans la page.
- *Pourquoi c'est utile à Thomas :* les recettes sont publiées par d'autres étudiants. S'il tombe sur une recette fausse ou déplacée, il peut la signaler en quelques secondes.
- *Où le voir :* bouton « ⚑ Signaler un bug ou un abus » en bas de chaque page (et dans le menu ☰ sur ordinateur).
- *Alternative écartée :* un simple lien e-mail. Écarté parce qu'un e-mail ne dit pas quelle recette pose problème, ni s'il s'agit d'un bug ou d'un abus.

**3. Le prix en pastille sur la photo et la limite de 5 € dans le formulaire**
- *Ce que c'est :* le prix par personne est affiché en gros sur chaque carte, dans une pastille orange. Le formulaire « Créer » refuse une recette à plus de 5 € par personne.
- *Pourquoi c'est utile à Thomas :* son budget est limité, et au test il a dit « J'aimerais voir le prix avant de choisir la recette » ([design/tests-utilisateurs.md](design/tests-utilisateurs.md)).
- *Où le voir :* en bas à gauche de la photo de chaque carte ; la règle du prix dans « Créer ».

## Micro-interactions

- **La carte s'envole à gauche (Smash) ou à droite (Passer).** Il dit : « C'est noté, voici la recette suivante. »
- **Le lien « Mes recettes » saute quand on smashe.** Il dit : « Ta recette est rangée ici. »
- **Le cœur du bouton Smash bat une fois.** Il dit : « J'ai bien reçu ton clic. »
- **Le message d'erreur du formulaire se secoue.** Il dit : « Non, il manque encore quelque chose. »
- **Un rond orange tourne pendant le chargement.** Il dit : « Les recettes arrivent, attends un instant. »
- **La carte lâchée trop tôt revient au centre.** Il dit : « Tu n'as pas glissé assez loin, rien n'a changé. »

Toutes les animations sont faites en CSS avec `@keyframes`, sans librairie. Elles sont détaillées dans [design/transitions.md](design/transitions.md) et coupées si « Réduire les animations » est activé.

## Sources des icônes

| Élément | Source | Licence |
|---|---|---|
| `icones/loupe.svg` (champ de recherche) | Dessinée par moi | Création personnelle, libre d'utilisation dans ce projet |
| `icones/logo.svg` (icône de l'onglet) | Dessinée par moi | Création personnelle, libre d'utilisation dans ce projet |
| Emojis des recettes (🍝, 🍛, 🥞…) | Caractères Unicode, dessinés par la police emoji du système (Segoe UI Emoji sur Windows, Apple Color Emoji sur Mac, Noto Color Emoji sur Android) | Aucun fichier image dans le projet : ce sont des caractères de texte affichés par le système |
| Symboles de l'interface (☰ ✳ ▤ ＋ ⚑ ↗ ✕ ♥) | Caractères Unicode | Caractères de texte, sans fichier |
| Polices Bricolage Grotesque et DM Sans | Google Fonts | SIL Open Font License 1.1 |
| Photos des recettes publiées | Envoyées par l'utilisateur dans le formulaire « Créer », gardées dans son navigateur | Appartiennent à la personne qui les envoie ; aucune photo n'est fournie avec le site |

## Journal IA

J'ai utilisé Claude (Anthropic) pour m'aider à coder. ✏️ *La ligne « Ce que j'ai corrigé à la main » est à remplir par moi : c'est ce que j'ai changé moi-même dans le code après la proposition de l'IA.*

**Entrée 1 · Connecter `data.json` (atelier e3-3)**
- *Prompt :* « Connecte data.json à l'interface via fetch et pilote les 4 états UI » (avec ma maquette en pièce jointe).
- *Ce que l'IA a proposé :* déplacer les recettes dans `data.json`, les charger avec `fetch()` et afficher un message pour le chargement, la liste vide et l'erreur.
- *Ce que j'ai corrigé à la main :* ✏️
- *Où le voir dans le code :* `js/app.js`, bloc « e3-3 · Chargement de data.json ».

**Entrée 2 · Recherche et formulaire (semaine 12)**
- *Prompt :* « fais ces exercices » (fiches « La recherche de Phare », « Proposer un lieu » et « Dans votre projet »).
- *Ce que l'IA a proposé :* une recherche sans accents ni majuscules dans le nom, les étiquettes et les ingrédients, et un formulaire avec deux règles et les erreurs dans `#erreurs`.
- *Ce que j'ai corrigé à la main :* ✏️
- *Où le voir dans le code :* `js/app.js`, fonctions `filtered()` et `simplifier()`, et le bloc « le formulaire Partager une recette ».

**Entrée 3 · Les animations**
- *Prompt :* « améliore le site en mettant des animations […] sans prendre dans des librairies », puis « fais les animations avec @keyframes ».
- *Ce que l'IA a proposé :* 26 `@keyframes` (carte qui s'envole, cœur qui bat, secousse des erreurs…) et la fonction `rejouer()`.
- *Ce que j'ai corrigé à la main :* ✏️
- *Où le voir dans le code :* `style.css`, bloc « Animations (@keyframes…) » ; `js/app.js`, fonctions `rejouer()` et `animerSortie()`.

**Entrée 4 · La fiche détaillée**
- *Prompt :* « quand on va dans "mes recettes" on puisse avoir le détail de la recette quand on clique dessus (pétrir la pâte, cuire à 180° pendant 5min) ».
- *Ce que l'IA a proposé :* une fiche avec ingrédients à cocher et étapes numérotées, ouverte au clic sur la carte.
- *Ce que j'ai corrigé à la main :* j'ai rajouté les fiches des cartes (le détail de chaque recette).
- *Où le voir dans le code :* `js/app.js`, fonctions `ouvrirDetail()` et `decouperEtapes()`.

**Entrée 5 · La navigation sur téléphone**
- *Prompt :* « Pour la version mobile fais disparaître le menu burger et mets en bas le partager en créer, et au milieu ».
- *Ce que l'IA a proposé :* cacher le menu burger sous 768 px et mettre une barre en bas : Découvrir · Créer (gros bouton orange au centre) · Mes recettes, avec un lien « Signaler » en bas de page.
- *Ce que j'ai corrigé à la main :* j'ai changé le menu burger pour le téléphone.
- *Où le voir dans le code :* `index.html`, la barre `bottom-nav` ; `style.css`, bloc « Mobile (moins de 768 px) : pas de menu burger ».

## État du projet

**Sprint du 15 décembre 2026**

| Fonction | État |
|---|---|
| 30 recettes dans `data.json`, chargées par `fetch("data.json")` | ✅ Fait |
| Swipe Smash / Passer (boutons, glisser, flèches du clavier) | ✅ Fait |
| Recherche + filtres (budget, temps, régimes) + message « aucune recette » | ✅ Fait |
| Fiche détaillée (ingrédients à cocher, étapes numérotées) | ✅ Fait |
| Formulaire « Créer » avec 2 règles et erreurs dans `#erreurs` | ✅ Fait |
| Section « Signaler » (bug ou abus) | ✅ Fait |
| Navigation mobile : Créer au centre, sans menu burger | ✅ Fait |
| Retirer le menu burger sur ordinateur (critique de Rémy) | ⏳ À faire |
| `UX.md` parties 1 à 5 | 🟡 En cours (mesures à vérifier dans WebAIM) |
| `TESTS.md` : plan de test écrit, test croisé et corrections | 🟡 En cours |
| Publication sur mediamatique.ch | ⏳ À faire |
| Dossier `release/` | ⏳ À la dernière séance |

**Limite connue :** il n'y a pas de serveur. Les smash, les recettes créées et les signalements sont gardés dans le navigateur (`localStorage`) : ils restent sur l'appareil de la personne. Une recette créée apparaît dans le swipe jusqu'au rechargement de la page, et reste ensuite dans « Mes créations ».
