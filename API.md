##### Se connecter/déconnecter
- [<code>POST</code> /login](https://github.com/GLO3102/UFood/wiki/API:-Se-connecter-d%C3%A9connecter#post-login)
- [<code>POST</code> /logout](https://github.com/GLO3102/UFood/wiki/API:-Se-connecter-d%C3%A9connecter#post-logout)

##### Enregistrer un nouvel utilisateur
- [<code>POST</code> /signup](https://github.com/GLO3102/UFood/wiki/API:-Enregistrer-un-nouvel-utilisateur)

##### Token info
- [<code>GET</code> /tokenInfo](https://github.com/GLO3102/UFood/wiki/API:-Token-info)

##### Restaurants
- [<code>GET</code> /restaurants](https://github.com/GLO3102/UFood/wiki/API:-Restaurants#get-restaurants)
- [<code>GET</code> /restaurants/:id](https://github.com/GLO3102/UFood/wiki/API:-Restaurants#get-restaurantsid)

##### Utilisateurs
- [<code>GET</code> /users](https://github.com/GLO3102/UFood/wiki/API:-Utilisateurs#get-users)
- [<code>GET</code> /users/:id](https://github.com/GLO3102/UFood/wiki/API:-Utilisateurs#get-usersid)
- [<code>GET</code> /users/:id/favorites](https://github.com/GLO3102/UFood/wiki/API:-Utilisateurs#get-usersidfavorites)
- [<code>GET</code> /search/users](https://github.com/GLO3102/UFood/wiki/API:-Utilisateurs#get-searchusers)
- [<code>POST</code> /follow](https://github.com/GLO3102/UFood/wiki/API:-Utilisateurs#post-follow)
- [<code>DELETE</code> /follow/:id](https://github.com/GLO3102/UFood/wiki/API:-Utilisateurs#delete-followid)

##### Visites de restaurants

- [<code>GET</code> /restaurants/visits](https://github.com/GLO3102/UBeat/wiki/2.5-Utilisateurs#get-userplaylists)
- [<code>GET</code> /restaurants/visits/:id](https://github.com/GLO3102/UBeat/wiki/2.5-Utilisateurs#get-userplaylists)
- [<code>POST</code> /restaurants/visits](https://github.com/GLO3102/UBeat/wiki/2.5-Utilisateurs#get-userplaylists)
- [<code>GET</code> /users/:id/restaurants/visits](https://github.com/GLO3102/UBeat/wiki/2.5-Utilisateurs#get-userplaylists)
- [<code>GET</code> /users/:id/restaurants/visits/:id](https://github.com/GLO3102/UBeat/wiki/2.5-Utilisateurs#get-userplaylists)
- [<code>POST</code> /users/:id/restaurants/:id/visits](https://github.com/GLO3102/UBeat/wiki/2.5-Utilisateurs#get-userplaylists)

##### Listes de restaurants favoris
- [<code>GET</code> /favorites](https://github.com/GLO3102/UFood/wiki/API:-Liste-de-restaurants-favoris#get-favorites)
- [<code>GET</code> /favorites/:id](https://github.com/GLO3102/UFood/wiki/API:-Liste-de-restaurants-favoris#get-favoritesid)
- [<code>POST</code> /favorites](https://github.com/GLO3102/UFood/wiki/API:-Liste-de-restaurants-favoris#post-favorites)
- [<code>PUT</code> /favorites/:id](https://github.com/GLO3102/UFood/wiki/API:-Liste-de-restaurants-favoris#put-favoritesid)
- [<code>DELETE</code> /favorites/:id](https://github.com/GLO3102/UFood/wiki/API:-Liste-de-restaurants-favoris#delete-favoritesid)
- [<code>POST</code> /favorites/:id/restaurants](https://github.com/GLO3102/UFood/wiki/API:-Liste-de-restaurants-favoris#post-favoritesidrestaurants)
- [<code>DELETE</code> /favorites/:id/restaurants/:restaurantId](https://github.com/GLO3102/UFood/wiki/API:-Liste-de-restaurants-favoris#delete-favoritesidrestaurantsrestaurantid)

##### Authentification
Tous les appels sécurisés nécessitent le header `Authentication`.

Ex: `"Authorization": <TOKEN>` ou `Authorization: Bearer <TOKEN>`

Ajouter `/unsecure` devant tous les urls pour éviter d'avoir à passer un token d'accès.

Ex: GET `/search/users` devient GET `/unsecure/search/users`