> En cours d'édition

Nous avons deux éléments importants du projet qui sont prime à bord incompatible.
Notre framework de style UIkit et notre framework de pré-rendu serveur Nextjs.

# Probleme :
- UIkit met à jour dynamiquement la structure HTML de la page web
- Nextjs travail sur la synchronisation entre le client et le serveur.

Lorsque UIkit fait une modification du DOM chez le client, Nextjs le voit, soulève une erreur puis la corrige.
Cela créé

## Erreur rencontrées :

> Warning: Can't perform a React state update on an unmounted component. This is a no-op, but it indicates a memory leak in your application. To fix, cancel all subscriptions and asynchronous tasks in a useEffect cleanup function.

> Warning: A component is changing an uncontrolled input of type checkbox to be controlled. Input elements should not switch from uncontrolled to controlled (or vice versa). Decide between using a controlled or uncontrolled input element for the lifetime of the component. More info: https://fb.me/react-controlled-components

| composant | erreur |
|-------------|--------|
| img | Warning: Extra attributes from the server: src |
| grid | Warning: Prop `className` did not match. Server: "uk-grid-medium uk-flex-middle uk-flex-column uk-grid uk-grid-stack" Client: " uk-grid-medium uk-flex-middle uk-flex-column" |
| hamburger | Warning: Did not expect server HTML to contain a <svg> in <button>. |
| nav | Warning: Prop `className` did not match. Server: "uk-navbar-container uk-background-secondary uk-navbar-transparent uk-light ent-home uk-navbar uk-sticky" Client: "uk-navbar-container uk-background-secondary uk-navbar-transparent uk-light ent-home" |
| closemodal | Warning: Did not expect server HTML to contain a <svg> in <button>. |
| Offcanvas | Warning: Extra attributes from the server: class |
| Grid | Warning: Prop `className` did not match. Server: "uk-align-center uk-text-center uk-width-1-2@s uk-grid uk-grid-stack" Client: "uk-align-center uk-text-center uk-width-1-2@s" |

## Exemple :

UIkit possède un systeme de chargement dynamique d'image. En effet, il permet de ne charger les images dans le site que lorsque la fenêtre de scroll utilisateur arrive au niveau de la dite image. Cela permet d'accélérer le chargement de la page web. Nextjs, lui dans son fonctionnement de base ne permet pas la distinction d'élément DOM entre serveur et le client et corrigera le client si différence est.


# Solution :

Utiliser un import dynamique de composant next en lui précisant que le composant en question ne doit pas appliquer les regles de server side rendering et donc autoriser la différence entre le serveur et le client.

[https://nextjs.org/docs/advanced-features/dynamic-import#with-no-ssr](https://nextjs.org/docs/advanced-features/dynamic-import#with-no-ssr)

```jsx
export const IconNoSSR = dynamic(() => import('./Icon'), {`
  ssr: false,
});
```