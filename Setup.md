
Available setup:

* as a standalone Web application.
* using Docker.


## Standalone installation

### Requirements

* jdk8+(tested Java 8)
* mongodb v2.6+ (tested on version 3.6.2)
* git client
* Apache maven 3+ (tested on 3.3.x)
* bower 1.7+
  
### Build

1. Clone the sources:  
    `git checkout https://github.com/smartcommunitylab/smartcampus.gamification.git`
2. Go to folder `game-engine.web/src/main/resources/consoleweb-assets`
3. run `bower install`
4. build core with Apache Maven (from the smartcampus.gamification/game-engine.core):  
    `mvn install`
5. build web app with Apache Maven (from the smartcampus.gamification/game-engine.web):  
    `mvn package`

This will produce the ready-to-use executable jar with embedded web server (in the game-engine.web/target folder).

### Execution

Run

`java -jar game-engine.web.jar --server.contextPath=/gamification`

and access to the administration console [http://localhost:8080/gamification/consoleweb/](http://localhost:8080/gamification/consoleweb/)

Read the tutorial to learn how to use console [here](Tutorial).

## Docker installation

### Requirements

* docker > 1.18
* docker-compose > 1.25.0
   

You can find configurations into [gamification.env](https://github.com/smartcommunitylab/smartcampus.gamification/blob/master/gamification.env).

### Setup BASIC AUTH security

1. Copy `run-configs/users.yml` where you want (ex: `/your-path/users.yml`)
2. Open `/your-path/users.yml` and modify `username` and `password`
3. In `gamification.env` modify `SPRING_PROFILE` to `sec`
4. In `gamification.env` modify `USERS_FILE` to `/app/config/users.yml`
5. In `docker-compose.yml` modify `volumes` as:
```
 volumes:
   - ./logs:/app/game-engine.web/logs
   - /your-path:/app/config
```

### Run

1. run `sudo COMPOSE_DOCKER_CLI_BUILD=1 DOCKER_BUILDKIT=1 docker-compose up` from the root folder.

**NOTE**
* gamification-engine will be up and running on host port **8010** 
* administration console is available at url **http://localhost:8010/gamification/consoleweb/**
* APIs can be invoked using the url prefix **http://localhost:8010/gamification**
* APIs are protected with the user you put in file `users.yml`
* mongodb container exposes to host port **50000** to inspect the data inside
* gamification-engine exposes a JMX connection on host port **7777**
