#### [<code>GET</code> /restaurants](#get-restaurants)

Permet de lister tous les restaurants enregistrés dans le service UFood.

###### Entrée

>Token d'authentification nécessaire

**Paramètres facultatifs**

`limit` donne le nombre de résultats maximums voulu. (Valeur par défault de 10)
Ex: `/restaurants?limit=20`.

`page` représente la page demandée. (Valeur par défault de 0)
Ex: `/restaurants?page=1`.

`q` est le paramètre de recherche dans l'URL.
Ex: `/restaurants?q=tao`.

`genres` permet de filtrer par genre de restaurants. Il s'agit d'une liste séparée par des virgules.
Ex: `/restaurants?q=asian,casual`.

`price_range` permet de filtrer par fourchette de prix. Il s'agit d'une liste séparée par des virgules.
Ex: `/restaurants?price_range=3,2`.

`lon`, `lat` permettent de chercher de manière géographique en spécifiant la position actuelle et le zoom désiré.


###### Sortie
Retourne la liste de tous les restaurants
```JSON
[
    "items": [
        {
            "name": "La Barberie",
            "id": "53ec122d27aafe77d8c37b8",
            "address": "310 Rue Saint-Roch, Québec, QC G1K 6S2",
            "tel": "(418) 522-4373",
            "location": {
               "type": "Point",
               "coordinates": [
                   -71.2180951, 46.8178912
               ]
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
        }
    ],
    "total": 1
]
```

#### [<code>GET</code> /restaurants/:id](#get-restaurantsid)

Permet d'afficher le restaurant correspondant à l'`id` demandé.

###### Entrée

>Token d'authentification nécessaire

**Aucun paramètres**


###### Sortie
Retourne le restaurant
```JSON
{
    "name": "La Barberie",
    "id": "53ec122d27aafe77d8c37b8",
    "address": "310 Rue Saint-Roch, Québec, QC G1K 6S2",
    "tel": "(418) 522-4373",
    "location": {
        "type": "Point",
        "coordinates": [
            -71.2180951, 46.8178912
        ]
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
}
```

#### [<code>GET</code> /restaurants/:id/visits](#get-restaurant-visits)

Permet d'afficher les visites du restaurant correspondant à l'`id` demandé.

###### Entrée

>Token d'authentification nécessaire

**Paramètres facultatifs**

`limit` donne le nombre de résultats maximums voulu. (Valeur par défault de 10)
Ex: `/restaurants?limit=20`.

`page` représente la page demandée. (Valeur par défault de 0)
Ex: `/restaurants?page=1`.

###### Sortie
Retourne le restaurant
```JSON
{
    "name": "La Barberie",
    "id": "53ec122d27aafe77d8c37b8",
    "address": "310 Rue Saint-Roch, Québec, QC G1K 6S2",
    "tel": "(418) 522-4373",
    "location": {
        "type": "Point",
        "coordinates": [
            -71.2180951, 46.8178912
        ]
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
}
```