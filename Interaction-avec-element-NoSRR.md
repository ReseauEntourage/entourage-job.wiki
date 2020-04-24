> En cours d'édition

Nous avons deux éléments importants du projet qui sont prime à bord incompatible.
Notre framework de style UIkit et notre framework de pré-rendu serveur Nextjs.

# Probleme:
- UIkit met à jour dynamiquement la structure HTML de la page web
- Nextjs travail sur la synchronisation entre le client et le serveur.

Lorsque UIkit fait une modification du DOM chez le client, Nextjs le voit, soulève une erreur puis la corrige.
Cela créé

## Erreur remontée:
> Warning: Can't perform a React state update on an unmounted component. This is a no-op, but it indicates a memory leak in your application. To fix, cancel all subscriptions and asynchronous tasks in a useEffect cleanup function.


## Exemple: 

UIkit possède un systeme de chargement dynamique d'image. En effet, il permet de ne charger les images dans le site que lorsque la fenêtre de scroll utilisateur arrive au niveau de la dite image. Cela permet d'accélérer le chargement de la page web. Nextjs, lui dans son fonctionnement de base ne permet pas la distinction d'élément DOM entre serveur et le client et corrigera le client si différence est.


# Solution:

Utiliser un import dynamique de composant next en lui précisant que le composant en question ne doit pas appliquer les regles de server side rendering et donc autoriser la différence entre le serveur et le client.

[https://nextjs.org/docs/advanced-features/dynamic-import#with-no-ssr](https://nextjs.org/docs/advanced-features/dynamic-import#with-no-ssr)

```jsx
export const IconNoSSR = dynamic(() => import('./Icon'), {`
  ssr: false,
});
```