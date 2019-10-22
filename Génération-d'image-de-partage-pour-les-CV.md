## Dépendances
* [sharp](https://sharp.pixelplumbing.com/en/stable/)
* [text-to-svg](https://www.npmjs.com/package/text-to-svg)

## Utilisation

importer le ficher `shareImage.js`

### Méthode

```javascript
function generateCVPreview(name, description, ambition, imagePath, output)
```

- `name`: Premier texte de l'image (Nom du CV)

- `description`: Deuxième texte de l'image

- `ambitions`: Troisième texte de l'image

- `imagePath`: chemin vers l'image en fond

- `output`: chemin de sortie de l'image

## Fonctionnement 

### Génération des textes (SVG)

> todo

### Génération de l'image

1. Importation de l'image `imagePath` et redefinition de sa taille

2. Création de composans de l'image

    1. Création d'un calque de couleur semi-transparent pour le bas de l'image

    2. introduction des 3 svg selon une certaine position 

3. Superposition des calques et création du fichier image `ouput`

## Exemple

![Exemple de preview de CV Entourage Jobs ](https://entourage-job-preprod.herokuapp.com/static/img/cv/ana%C3%AFs-27ed11f8-preview.jpg)