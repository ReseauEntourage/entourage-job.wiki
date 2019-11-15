Afin d'éviter les longueurs dans les logs notamment lors des tests automatisés, Sequelize a été mis en mode silencieux.
Si une variable d'environnement DEBUG_MODE=true existe, alors il reprendra son logging normalement.

Cela ce passe dans le fichier de config dédié à la connexion à la base de données via Sequelize (`/backend/db/config/databaseConnect.js`) :

> const db = new Sequelize(process.env.DATABASE_URL, {
>   logging: process.env.DEBUG_MODE ? console.log : false,
> });

Source : [https://sequelize.org/master/manual/getting-started.html#note--setting-up-logging](https://sequelize.org/master/manual/getting-started.html#note--setting-up-logging)