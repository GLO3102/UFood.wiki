#### [<code>GET</code> /users](#get-users)

Permet de lister tous les utilisateurs enregistrés dans le service UFood

###### Entrée

>Token d'authentification nécessaire

**Paramètres facultatifs**

`limit` donne le nombre de résultats maximums voulu. (Valeur par défault de 10)
Ex: `/users?limit=20`.

`page` représente la page demandée. (Valeur par défault de 0)
Ex: `/users?page=1`.

`q` est le paramètre de recherche dans l'URL.
Ex: `/users?q=vincent`.


###### Sortie
Retourne la liste de tous les utilisateurs
```JSON
{
   "items":[
      {
         "id":"5f39e2dbf7dbaa0004409a66",
         "name":"vseguin",
         "email":"test@test.com"
      }
   ],
   "total":1
}
```

#### [<code>GET</code> /users/:id](#get-user)

Permet d'afficher l'utilisateur à l'`id` demandé ainsi que ses amis.

###### Entrée

>Token d'authentification nécessaire

**Aucun paramètres**


###### Sortie
Retourne l'utilisateur et ses followers/following
```JSON
{
    "email": "john.smith@mail.com",
    "name": "John Smith",
    "id": "53ec122d27aafe77d8c37b8",
    "rating": 4.3,
    "followers": [{
            "id": "53ec12122121afe77d8c37b8",
            "name": "Walter White",
            "email": "walter.white@mail.com"
    }],
    "following": [{
            "id": "53ec12122121afe77d8c37b8",
            "name": "Walter White",
            "email": "walter.white@mail.com"
    }]
}
```

#### [<code>GET</code> /users/:id/favorites](#get-user-favorites)

Permet de lister tous les listes de restaurants favoris d'un usager

###### Entrée

>Token d'authentification nécessaire

**Paramètres facultatifs**

`limit` donne le nombre de résultats maximums voulu. (Valeur par défault de 10)
Ex: `/users/:id/favorites?limit=20`.

`page` représente la page demandée. (Valeur par défault de 0)
Ex: `/users/:id/favorites?page=1`.


###### Sortie
Retourne la liste de tous les listes de restaurants favoris d'un usager
```JSON
[
    "items": {
        "restaurants": [],
        "owner": {
            "email": "name@mail.com",
            "name": "username",
            "id": "5678"
        },
        "name": "My super favorite list",
        "id": "1234"
        }, {
        ...
        }
    },
    "total": 2
]
```

#### [<code>POST</code> /follow](#post-user-follow)

Permet de suivre un utilisateur.

###### Entrée _body_

Le `content-type` doit être `application/json`

```
id: String
```

`id` est l'`id` de l'utilisateur que vous désirer suivre.

>Token d'authentification nécessaire

###### Sortie
Retourne une liste d'utilisateurs correspondants à la requête.
```JSON
[
    {
        "email": "john.smith@mail.com",
        "name": "John Smith",
        "id": "53ec122d27aafe77d8c37b8",
        "followers": [{
             "id": "53ec12122121afe77d8c37b8",
             "name": "Walter White",
             "email": "walter.white@mail.com"
        }]
        "following": [{
             "id": "53ec12122121afe77d8c37b8",
             "name": "Walter White",
             "email": "walter.white@mail.com"
        }]
    }
]
```

#### [<code>DELETE</code> /follow/:id](#delete-user-follow)

Permet d'arrêter de suivre un utilisateur.

###### Entrée _url_

Remplacer `:id` par l'`id` de l'utilisateur que vous désirer arrêter de suivre.

>Token d'authentification nécessaire

###### Sortie
```JSON
[
    {
        "email": "john.smith@mail.com",
        "name": "John Smith",
        "id": "53ec122d27aafe77d8c37b8",
        "followers": []
        "following": []
    }
]
```