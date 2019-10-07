## Hooks

### beforeValidate

Afin de générer l'attribut _url_ à partir du _firstName_ et du _userId_, nous ne pouvons placer ce code dans le hook "beforeCreate" car d'après [l'ordre des opérations des hooks](https://sequelize.org/master/manual/hooks.html#order-of-operations) et les tests effectués, une erreur survient au moment de la validation avant création. Nous devons donc placer ce code dans le hook "beforeValidate" qui se place, comme son nom l'indique, juste avant la validation.

### beforeCreate

Dans ce hook se trouve la génération de l'_id_ au format uuid via le module uuid/v4.