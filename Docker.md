Pour faciliter le déploiement du projet, nous utilisons Docker.
Chaque élément (api, base de donnée, Redis) est lancé dans un Docker différent et certains de ces dockers peuvent interagir via des networks.
L'orchestration du déploiement des différents service et de la création des networks se fait via le fichier compose.yaml

# Services
## api
Le service d'api développé en Rust est lancé via l'exécution d'une image Docker présente dans le dossier _api_. Si aucune image ne correspond, elle est construite automatiquement en exécutant le Dockerfile présent dans ce dossier.  
L'api est accessible sur le port 8000 de la machine.  
Le service est dans les networks **db** et **redis** et peut ainsi intéragir avec les services db et redis.  
Code du compose.yaml pour le service api :   
```
api:
    build: ./api
    restart: always
    ports:
      - '8000:8000'
    networks:
      - db
      - redis
```

## db
Le service de base de données est lancé via l'exécution de l'image officielle de PostgreSQL `postgres`.  
La base de données est automatiquement rempli (table+données) via le script init.sql (voir page correspondante pour plus de détails).  
La base de données est accessible sur le port 5432 de la machine.  
Le service est dans le network **db** et peut ainsi intéragir avec le service api et adminer.  
Code du compose.yaml pour le service db:  
```
db:
    image: postgres
    restart: always
    # set shared memory limit when using docker-compose
    shm_size: 128mb
    ports:
      - '5432:5432'
    environment:
      POSTGRES_PASSWORD: example
    volumes:
      - ./db/init.sql:/docker-entrypoint-initdb.d/create_tables.sql
    networks:
      - db
```