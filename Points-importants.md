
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