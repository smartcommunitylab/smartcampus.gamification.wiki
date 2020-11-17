Gamification-engine provides two mechanism of authentication:
* Basic Auth
* OAuth2

# Basic Authentication

To activate the Basic authentication run the gamification-engine with the `sec` profile

`java -jar game-engine.web.jar  --spring.profiles.active=sec  --server.servlet.context-path=/gamification`


# Oauth2 Authentication

To activate the OAuth2 authentication run the gamification-engine with the `platform` profile

`java -jar game-engine.web.jar  --spring.profiles.active=platform  --server.servlet.context-path=/gamification`