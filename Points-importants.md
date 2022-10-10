# Gestion de projet
***(En gros les points qu'il nous a demandé de remplir sur Moodle.)***

|Tâches|Détails *(Facultatif)*|Fait ?|
|------|----------------------|------|
|1. Public cible|| ❌ |
|2. Intention/objectif|| ❌ |
|3. Choix des données|| ❌ |
|4. Descriptif du projet|| ❌ |

# Mise en pratique des concepts vus en cours
***(Car on va devoir justifier de tout ce qu'on implémente.)***

|Concepts|Détails *(Facultatif)*|Fait ?|
|--------|----------------------|------|
|Public cible clairement défini|| ❌ |
|Intention/objectif clairement défini|| ❌ |
|Choix des données|| ❌ |

Peut-être faire qqch basée sur ce modèle ?

\\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ \\/ 

|Action|URL|Options|Auth|Details|Implemented|
|------|---|-------|----|-------|-----------|
|GET|/ OR /index| | No | Default page | ✔️ |
|GET| /login| | No | Form to log in | ✔️ |
|POST| /login | | No | Connect user | ✔️ |
|GET| /signup | | No | Form to sign up | ✔️ |
|POST| /user/new | | No | Create new user | ✔️ |
|GET| /home | top(optional)| Yes | Home with clips of user | ✔️ |
|POST| /home | streamer_id(required) | Yes | Toggle on/off streamer | ✔️ |
|GET| /profile | | Yes | Show user's profile | ✔️ |
|GET| /syncfollows | | Yes | Synchronize followers from API Twitch | ✔️ |
|POST| /like | id_clip(required) | Yes | Like a clip | ✔️ |
|DELETE| /like | id_clip(required) | Yes | Unlike a clip | ✔️ |
|GET| /follow | username(optionnal) | Yes | Page with user following | |
|DELETE| /follow | user_id(required) | Yes | Delete following user | |
|POST| /follow | user_id(required) | Yes | Create following user | |