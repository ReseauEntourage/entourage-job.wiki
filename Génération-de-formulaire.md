> incomplet
# Schema de formulaire

Ces schemas sont des fichier json comprennant les informations des formulaire. 
Il y a les rêgles de validation du formulaire, mais aussi les informations de ces champs.

Ces informations serviront à la création du formulaire et de ses champs dans le DOM React ainsi que la validation des champs du formulaire

## Structure
| attribut | type | description |
|--------|--------|--------------------------------------------------------------------------|
| id | `string `| identifiant du formulaire |
| fields | `array<Field>` | les informations de chacun des champs du formulaire |
| rules | `array<Validator>` | les règles de validation du formulaires |

### Fields

Voici les informations que peuvent prendre un champs Fields:

| attribut | type | description | obligatoire |
|-------------|--------|------------------------------------------------------------------------------------------------------|-------------|
| id | string | l'identifiant du champs | x |
| name | string | le nom du champs | x |
| type | string | le type du champs | |
| title | string | Texte du label qui s'affichera au dessus du champs | |
| component | string | le composant react du champs (input, textarea, datepicker, select, cgu, fieldgroup) | x |
| row | number | nombre de ligne du champs | |
| value | string | valeur par défaut du champs | |
| placeholder | string | placeholder | |
| options | object | pour les component select, possibilitée de renseigner les options par un couple value et text | |
| generate | object | pour les components select, possibilité de générer une suite d'options (placeholder, type, min, max) | |


### Validator
Le validator provient directement du validator npm

## Source
[validator - npm](https://www.npmjs.com/package/validator)