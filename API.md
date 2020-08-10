##### Se connecter/déconnecter
- [<code>POST</code> /login](https://github.com/wfortin/UBeat/wiki/2.1-Se-connecter-d%C3%A9connecter#post-login)
- [<code>POST</code> /logout](https://github.com/wfortin/UBeat/wiki/2.1-Se-connecter-d%C3%A9connecter#get-logout)

##### Enregistrer un nouvel utilisateur
- [<code>POST</code> /signup](https://github.com/wfortin/UBeat/wiki/2.2-Enregistrer-un-nouvel-utilisateur#post-signup)

##### Token info
- [<code>GET</code> /tokenInfo](https://github.com/wfortin/UBeat/wiki/2.3-Token-info#get-tokeninfo)

##### Recherche
- [<code>GET</code> /search](https://github.com/wfortin/UBeat/wiki/2.4.1-Recherche-globale)
- [<code>GET</code> /search/albums](https://github.com/wfortin/UBeat/wiki/2.4.2-Recherche-par-album)
- [<code>GET</code> /search/artists](https://github.com/wfortin/UBeat/wiki/2.4.3-Recherche-par-artiste)
- [<code>GET</code> /search/tracks](https://github.com/wfortin/UBeat/wiki/2.4.3-Recherche-par-chanson)
- [<code>GET</code> /search/users](https://github.com/wfortin/UBeat/wiki/2.5-Utilisateurs#get-searchuser)

##### Utilisateurs
- [<code>GET</code> /users](https://github.com/wfortin/UBeat/wiki/2.5-Utilisateurs#get-users)
- [<code>GET</code> /users/:id](https://github.com/wfortin/UBeat/wiki/2.5-Utilisateurs#get-usersid)
- [<code>GET</code> /users/:id/playlist](https://github.com/GLO3102/UBeat/wiki/2.5-Utilisateurs#get-userplaylists)
- [<code>GET</code> /search/users](https://github.com/wfortin/UBeat/wiki/2.5-Utilisateurs#get-searchuser)
- [<code>POST</code> /follow](https://github.com/GLO3102/UBeat/wiki/2.5-Utilisateurs#post-follow)
- [<code>DELETE</code> /follow/:id](https://github.com/GLO3102/UBeat/wiki/2.5-Utilisateurs#delete-followid)

##### Album
- [<code>GET</code> /albums/:id](https://github.com/GLO3102/UBeat/wiki/2.6-Albums#get-albumsid)
- [<code>GET</code> /albums/:id/tracks](https://github.com/GLO3102/UBeat/wiki/2.6-Albums#get-albumidtracks)

##### Artiste
- [<code>GET</code> /artists/:id](https://github.com/GLO3102/UBeat/wiki/2.7-Artiste#get-artistsid)
- [<code>GET</code> /artists/:id/albums](https://github.com/GLO3102/UBeat/wiki/2.7-Artiste#get-artistsidalbums)

##### Listes de lectures
- [<code>GET</code> /playlists](https://github.com/GLO3102/UBeat/wiki/2.8-Playlists#get-playlists)
- [<code>GET</code> /playlists/:id](https://github.com/GLO3102/UBeat/wiki/2.8-Playlists#get-playlistsid)
- [<code>POST</code> /playlists](https://github.com/GLO3102/UBeat/wiki/2.8-Playlists#post-playlists)
- [<code>PUT</code> /playlists/:id](https://github.com/GLO3102/UBeat/wiki/2.8-Playlists#put-playlistsid)
- [<code>POST</code> /playlists/:id/tracks](https://github.com/GLO3102/UBeat/wiki/2.8-Playlists#post-playlistsidtracks)
- [<code>DELETE</code> /playlists/:playlistId/tracks/:trackId](https://github.com/GLO3102/UBeat/wiki/2.8-Playlists#delete-playlistsplaylistidtrackstrackid)

##### Authentification
Tous les appels sécurisés nécessitent le header `Authentication`.

Ex: `"Authorization": <TOKEN>` ou `Authorization: Bearer <TOKEN>`

Ajouter `/unsecure` devant tous les urls pour éviter d'avoir à passer un token d'accès.

Ex: GET `/search/users` devient GET `/unsecure/search/users`