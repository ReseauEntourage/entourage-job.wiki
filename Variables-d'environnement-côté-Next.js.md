Next.js ne se contente pas de lire simplement les variables d'environnement (`process.env.<VAR_NAME>`) avec un simple import de _dotenv_ : il faut configurer cela dans le fichier _next.config.js_.

En effet en éxécutant l'allumage du serveur, on lui indique dans la commande `node(mon) -r dotenv/config serveur-express.js` afin qu'il prenne en compte le fichier _.env_.
Seulement côté front, `process.env` restait égal à {}.

Même en chargeant la config dotenv dans le fichier js ayant besoin des variables d'environnement, rien n'était chargé et nos valeurs étaient à _undefined_. Pour palier à cela après quelques recherches, il faut simplement modifier le fichier _next.config.js_ en utilisant webpack (à installer donc sur le projet  : `npm i webpack`) : 


    const withCSS = require('@zeit/next-css');
    require('dotenv').config();
    const webpack = require('webpack');

    module.exports = withCSS({
      /* config options here */
      webpack: (config) => {
        config.plugins.push(new webpack.EnvironmentPlugin(process.env));
        return config;
      },
    });

Sources des recherches : 
* [https://medium.com/the-tech-bench/next-js-environment-variables-d2f6ea1a1dca](https://medium.com/the-tech-bench/next-js-environment-variables-d2f6ea1a1dca)
* [https://github.com/zeit/next.js/blob/canary/examples/with-dotenv/next.config.js](https://github.com/zeit/next.js/blob/canary/examples/with-dotenv/next.config.js)