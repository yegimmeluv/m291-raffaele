# Tests

## 1. Mon plan de test

Les six cas sont écrits avant le test. ✏️ *« Résultat obtenu » et « OK ? » se remplissent en faisant chaque cas sur l'adresse du site sur mediamatique.ch, en navigation privée.*

| N° | Ce qu'on teste | Étapes | Résultat attendu | Résultat obtenu | OK ? |
| --- | --- | --- | --- | --- | --- |
| 1 | Recherche, cas normal | Dans « Découvrir », taper `lentilles` dans le champ de recherche. | La carte « Curry de lentilles coco » s'affiche. | | |
| 2 | Recherche, aucun résultat | Taper `xyz` dans le champ de recherche. | Le message « Aucune recette ne correspond à ta recherche. » s'affiche. | | |
| 3 | Formulaire vide | Dans « Créer », cliquer sur « Publier ma recette » sans rien remplir. | Le message « Erreur : Le nom de la recette doit avoir au moins 3 caractères. Le prix doit être entre 0,10 € et 5 € par personne. » s'affiche et le curseur va dans « Nom de la recette ». | | |
| 4 | Limite du nom (3 caractères) | Dans « Créer », prix `2`. Nom `Ab`, publier ; puis nom `Abc`, publier. | Avec `Ab` : erreur sur le nom. Avec `Abc` : la recette est publiée et s'affiche en premier dans « Découvrir ». | | |
| 5 | Limite du prix (5 €) | Dans « Créer », nom `Dahl express`. Prix `5.05`, publier ; puis prix `5`, publier. | Avec `5.05` : erreur sur le prix. Avec `5` : la recette est publiée. | | |
| 6 | Saisie bizarre (espaces, majuscules, accents) | Taper `   PÂTES` (trois espaces avant) dans le champ de recherche. | La carte « Pâtes crémeuses aux champignons » s'affiche, comme avec `pates`. | | |

## 2. Test croisé reçu

- **Camarade :**
- **Date :**
- **Tâche :**
- **Observations :**
- **Réussite :** réussie / réussie avec aide / abandonnée, et en combien de minutes

## 3. Ce que j'ai corrigé

| Problème | Gravité | Commit |
| --- | --- | --- |

## 4. Nouveau test

| N° | Avant | Après | OK ? |
| --- | --- | --- | --- |
