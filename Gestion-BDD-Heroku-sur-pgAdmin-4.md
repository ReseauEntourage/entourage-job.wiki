Tuto à suivre : [https://medium.com/@vapurrmaid/getting-started-with-heroku-postgres-and-pgadmin-run-on-part-2-90d9499ed8fb](https://medium.com/@vapurrmaid/getting-started-with-heroku-postgres-and-pgadmin-run-on-part-2-90d9499ed8fb)

INSTALLATION BD LOCAL
- telechargement des binaire postgres
  $ .\initdb.exe --username=postgres --auth=trust -D ..\data\
  $ .\pg_ctl.exe start -D ../data # lancement de la db
- on peut verifier par pgadmin
- creation de la base
- installation de sequelize, sequelize-cli et pg en global
  $ sequelize db:migrate
- fini !

