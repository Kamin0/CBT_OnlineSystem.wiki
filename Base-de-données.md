Pour la base données, nous utilisons une base PostgreSQL stocké dans un conteneur Docker.
Au lancement du docker compose, des tables sont créées dans la base de donnée et certaines données sont insérées de manière automatique.
Ceci est fait automatiquement grâce à un fichier init.sql qui est copier/coller dans le fichier /docker-entrypoint-initdb.d/create_tables.sql grâce à un volume Docker.
Pour consulter la base de donnée, nous utilisons adminer.