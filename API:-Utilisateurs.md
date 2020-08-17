#### [<code>GET</code> /users](#get-users)

Permet de lister tous les utilisateurs enregistrés dans le service UFood

###### Entrée

>Token d'authentification nécessaire

**Paramètres facultatifs**

`limit` donne le nombre de résultats maximums voulu. (Valeur par défault de 10)
Ex: `/users?limit=20`.

`q` est le paramètre de recherche dans l'URL.
Ex: `/users?q=vincent`.


###### Sortie
Retourne la liste de tous les utilisateurs
```JSON
[
    {
        "email": "john.smith@mail.com",
        "name": "John Smith",
        "id": "53ec122d27aafe77d8c37b8"
    }
]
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

#### [<code>GET</code> /search/users](#get-searchuser)

Permet de trouver un utilisateur par son nom ou une partie de son nom

###### Entrée

>Token d'authentification nécessaire

**Paramètres obligatoires**

`q` est le paramètre de recherche dans l'URL.
Par exemple pour rechercher pour l'utilisateur `John Smith` l'URL sera `/search/users?q=John%20Smith`.

>La requête doit être URL encodée [(Comment URL encoder en JavaScript)](http://stackoverflow.com/questions/332872/how-to-encode-a-url-in-javascript)

###### Sortie
Retourne une liste d'utilisateurs correspondants à la requête.
```JSON
[
    {
        "email": "john.smith@mail.com",
        "name": "John Smith",
        "id": "53ec122d27aafe77d8c37b8"
    }
]
```

#### [<code>GET</code> /users/:id/favorites](#get-user-favorites)

Permet de lister tous les restaurants favoris d'un usager

###### Entrée

>Token d'authentification nécessaire

**Aucun paramètres**


###### Sortie
Retourne la liste de tous les restaurants favoris d'un usager
```JSON
[
    {
        "name": "La Barberie",
        "id": "53ec122d27aafe77d8c37b8",
        "address": "310 Rue Saint-Roch, Québec, QC G1K 6S2",
        "tel": "(418) 522-4373",
        "position": {
           "lon": 46.8178912,
           "lat": -71.2180951
        },
        "opening_hours": {
           "monday": "12h-24h"
           ...
        },
        "pictures": [
           "picture.com",
           ...
        ],
        "genres": [
           "casual",
           ...
        ],
        "price_range": 3,
        "rating": 4.2
    }, {
    ...
    }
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