#### [<code>GET</code> /users/:id/restaurants/visits](#get-restaurant-visits)

Retourne la liste de restaurants visités par l'utilisateur correspondant à l'id `id`.

###### Entrée

>Token d'authentification nécessaire

**Paramètres facultatifs**

`limit` donne le nombre de résultats maximums voulu. (Valeur par défault de 10)
Ex: `/users/:id/restaurants/visits?limit=20`.

`page` représente la page demandée. (Valeur par défault de 0)
Ex: `/users/:id/restaurants/visits?page=1`.

###### Sortie
Retourne une liste de restaurants visités par l'utilisateur

```JSON
[
    "items": {
            "id": "12345",
            "restaurant_id": "53ec122d27aafe77d8c37b8",
            "comment": "very good restaurant",
            "rating": 5,
            "date": "2020-08-11T00:17:58Z"
        }, {
        ...
        }
    },
    "total": 2
]
```

#### [<code>GET</code> /users/:id/restaurants/visits/:visitId](#get-restaurant-visit)

Retourne une seule visite correspondant à l'id `visitId` pour l'utilisateur correspondant à l'id `id`.

###### Entrée

>Token d'authentification nécessaire

**Aucun paramètres**

###### Sortie
Retourne une seule visite de restaurant

```JSON
{
    "id": "12345",
    "restaurant_id": "53ec122d27aafe77d8c37b8",
    "comment": "very good restaurant",
    "rating": 5,
    "date": "2020-08-11T00:17:58Z"
}
```

#### [<code>POST</code> /users/:id/restaurants/visits](#post-restaurant-visit)

Permet de créer une visite de restaurant pour l'utilisateur correspondant à l'id `id`.

###### Entrée

>Token d'authentification nécessaire

```JSON
{
    "restaurant_id": "53ec122d27aafe77d8c37b8",
    "comment": "very good restaurant",
    "rating": 5,
    "date": "2020-08-11T00:17:58Z"
}
```

###### Sortie
Retourne la visite de restaurant créée

```JSON
{
    "id": "12345",
    "restaurant_id": "53ec122d27aafe77d8c37b8",
    "comment": "very good restaurant",
    "rating": 5,
    "date": "2020-08-11T00:17:58Z"
}
```

#### [<code>GET</code> /users/:id/restaurants/:restaurant-id/visits](#get-restaurantid-visits)

Retourne la liste de visites par l'utilisateur correspondant à l'id `id` pour le restaurant correspondant à l'id `restaurant-id`.

###### Entrée

>Token d'authentification nécessaire

**Paramètres facultatifs**

`limit` donne le nombre de résultats maximums voulu. (Valeur par défault de 10)
Ex: `/users/:id/restaurants/:restaurant-id/visits?limit=20`.

`page` représente la page demandée. (Valeur par défault de 0)
Ex: `/users/:id/restaurants/:restaurant-id/visits?page=1`.

###### Sortie
Retourne une liste de visites pour le restaurant et l'utilisateur demandé

```JSON
[
    "items": {
            "id": "12345",
            "restaurant_id": "53ec122d27aafe77d8c37b8",
            "comment": "very good restaurant",
            "rating": 5,
            "date": "2020-08-11T00:17:58Z"
        }, {
        ...
        }
    },
    "total": 2
]
```