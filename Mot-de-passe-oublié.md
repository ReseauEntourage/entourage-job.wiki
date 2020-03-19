# But
Permettre à un utilisateur ne se rappelant pas de son mot de passe de pouvoir le réinitialiser en lui envoyant un email contenant un lien unique vers un formulaire de réinitialisation.

# Fonctionnement technique

1. Un lien "Mot de passe oublié ?" est présent dans le formulaire de connexion.
2. Lors du clic sur ce lien, une modal s'ouvre avec un formulaire demandant simplement l'adresse e-mail de l'utilisateur qui ne se rappelle pas de son mot de passe, et un bouton soumettre. Au clic sur le bouton soumettre, 2 résultats possibles : 
   * "Une erreur est survenue" lorsqu'un problème technique s'est produit (Code retour 401)
   * "Un email a été envoyé" pour tout les autres cas (que l'adresse email existe ou non afin de ne pas donner d'indication sur les adresses e-mail existantes dans la base de données) (Code retour 200).
3. La route POST /api/v1/auth/forgot permet de recevoir la demande de réinitialisation avec l'adresse mail associé.
4. Si aucune adresse mail n'a été saisie, un code retour 422 est envoyé indiquant que l'adresse mail est obligatoire.
5. On récupère le user associé à cette adresse mail. S'il n'y en a aucun, on retourne le code retour 200 "OK".
6. Génération d'un token en utilisant la fonction déjà prête `generateJWT(user, endDate)`. Pour la variable `endDate`, elle est la date actuelle + 24h en secondes. Cette valeur est intégrée au JWT.
7. Génération d'un `hash` et `salt` en réutilisant la fonction `encryptPassword(token)`.
8. Stockage du `hash` et `salt` dans la table Users dans les colonnes respectivement "hashReset" et "saltReset".
9. Si une erreur d'update de la base a lieu, code retour 401, "une erreur est survenue".
10. Génération d'un mail à destination de l'adresse mail associée à l'utilisateur, et avec un lien qui aura cette forme : `<SERVER_URL>/reset/<USER_ID>/<TOKEN>`

# Tickets associés

* S256