Il s'agit de la page d'un CV avec un nommage pour le router de Next.js.

Les liens suivants arrivent donc sur cette page : 
* http://localhost:3001/cv/roger-82edeef8
* http://localhost:3001/cv/test
* http://localhost:3001/cv/1

# Initialisation

Le contenu de l'URL est le point d'entrée pour le fonctionnement de la page.
Afin d'utiliser correctement, nous utilisons "withRouter" vu que le component est une classe (sinon il faudrait utiliser "useRouter").

`import { withRouter } from 'next/router';`

`export default withRouter(CVPage);`

Une fois "withRouter" en place, nous avons accès au `query` de l'URL, que l'on utilise dans la fonction `getInitialProps()` pour récupérer le CV dans la BDD ayant l'attribut _url_ égal à `query.url`.

## `getInitialProps({ query })`

Axios utilise la route **GET /api/v1/cv/:url**.

### Paramètre

_query_ : Indiqué dans un objet, il donne accès aux query de l'URL. Plus de détails dans [la documentation Next.js](https://nextjs.org/docs#fetching-data-and-component-lifecycle).

### Valeur de retour

_{cv}_ : Retourne un objet représentant des props de la page, ici on retourne un _cv_

# Contenu

Il s'agit uniquement d'une structure appelant différents components pour l'affichage de la page.

Liste des components appelés : 
* Layout
* CVBackground
* CVFiche
* ContactPartial
* DiscoverPartial