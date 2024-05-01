Pour faciliter le déploiement du projet, nous utilisons Docker.
Chaque élément (api, base de donnée, Redis) est lancé dans un Docker différent et certains de ces dockers peuvent interagir via des networks.
L'orchestration du déploiement des différents services et de la création des networks se fait via le fichier compose.yaml

# Services
## api
Le service d'api développé en Rust est lancé via l'exécution d'une image Docker présente dans le dossier _api_. Si aucune image ne correspond, elle est construite automatiquement en exécutant le Dockerfile présent dans ce dossier.  
L'api est accessible sur le port 8000.  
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
La base de données est automatiquement rempli (table+données) via le script init.sql ([Page du wiki pour la base de données](https://github.com/Kamin0/CBT_OnlineSystem/wiki/Base-de-données)).  
La base de données est accessible sur le port 5432.  
Le service est dans le network **db** et peut ainsi interagir avec le service api et adminer.  
  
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
## adminer  
Le service adminer nous permet de consulter et modifier facilement la base de donnée via une interface web. Il est lancé via l'exécution de l'image Docker officiel `adminer`.  
Le service est disponible sur le port 8080.  
Le service est dans le network **db** pour qu'il puisse interagir facilement avec la base de donnée.  
  
Code du compose.yaml pour le service adminer:
```
adminer:
  image: adminer
  restart: always
  ports:
    - 8080:8080
  networks:
    - db
```  
## redis
Le service redis permet de mettre en place une base de donnée Redis qui sera utilisé pour stocker les sessions accessibles par les joueurs. Il est lancé via l'exécution de l'image Docker officiel `redis`.  
Le service est disponible sur le port 6379.  
Le service est dans le network **redis** et peut ainsi interagir avec le service api.  
  
Code du compose.yaml pour le service redis:
```
redis:
  image: redis
  restart: always
  ports:
    - '6379:6379'
  networks:
    - redis
```
# Networks
L'utilisation de networks nous permet d'assurer une isolation des dockers pour contrôler quels services peuvent interagir entre eux. Il nous permet également d'utiliser les hostnames des dockers pour accéder à ces services. 
## db
Permet l'interaction entre l'api et la base de données et entre la base de données et adminer.  
## redis
Permet l'interaction entre l'api et redis.