# But
Permettre à un utilisateur ne se rappelant pas de son mot de passe de pouvoir le réinitialiser en lui envoyant un email contenant un lien unique vers un formulaire de réinitialisation.

# Fonctionnement technique

1. Un lien "Mot de passe oublié ?" est présent dans le formulaire de connexion.
2. Lors du clic sur ce lien, une modal s'ouvre avec un formulaire demandant simplement l'adresse e-mail de l'utilisateur qui ne se rappelle pas de son mot de passe, et un bouton soumettre.
2.1. Au clic sur le bouton soumettre, 2 résultats possibles : "Une erreur est survenue" lorsqu'un problème technique s'est produit ; "Un email a été envoyé" pour tout les autres cas (que l'adresse email existe ou non afin de ne pas donner d'indication sur les adresses e-mail existantes dans la base de données).
3. La route POST /api/v1/forgot permet de recevoir la demande de réinitialisation avec l'adresse mail associé.
4. Cette adresse mail 

# Tickets associés

* S256