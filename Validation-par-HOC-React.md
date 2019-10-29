_**Documentation incomplete**_

***

# Voici un HOC sur les validation de champs pour les formulaires

```withValidation``` permet de coupler à un formulaire la gestion de ses regles de validation de champs.

```javascript
function withValidation(
    WrappedForm: React.Component, 
    validatorRules: Object, 
    afterCancel: function, 
    afterSubmit: function): React.Component
```

# Utilisation

Cette fonction va prendre en parametre un Composant Formulaire puis rendre un nouveau Composant Formulaire gérant la validation des champs
Il faudra lier le contexte (this) du Composant Formulaire aux fonction ```handleChange``` et ```handleSubmit```

# Fonctions

- ```handleChange(event)```: elle a pour but de mettre à jour la validation des champs dans sa state. Elle sera passé en attribut du ```onChange``` d'une entrée utilisateur (input, textarea...). 

- ```handleSubmit()```: elle a pour but de mettre à jour la validation des champs dans sa state. Elle sera passé en attribut du ```onChange``` d'une entrée utilisateur (input, textarea...). 


# A voir egalement

[Composants d’ordre supérieur - React](https://fr.reactjs.org/docs/higher-order-components.html)