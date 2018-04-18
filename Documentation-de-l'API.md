# Environment

# Requêtes
Url de base :
`http://localhost:3000`
## Création d'un compte utilisateur 
`
POST: /user
`

Permet la création d'un nouveau compte utilisateur.

### Header de la requète :

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|Content-Type|application/json||

### Body de la requête

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|token|integer|Le token Facebook obtenu via la connection à l'API de Facebook|
|username|string|Le nom de l'utilisateur qui est aussi récupéré directement depuis l'API Facebook|

#### Example
```json
{
	"username": "Jean-Michel",
	"token": 123456789
}
```
#### Succès

```json
{
	"success": true,
	"message": "User has been registered"
}
```

## Connection 
`
GET: /user/:token
`

Permet à l'utilisateur de se connecter : renvoie les différentes informations du compte.

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|token|integer|Le token Facebook obtenu via la connection à l'API de Facebook|

#### Succès

```json
{
	"id":1,
	"username":"Jean-Michel",
	"token_facebook":123456789,
	"coins":50
}
```
#### Echec

```json
{
	"success":false,
	"message":"This user is not registered"
}
```
## Liste des pokémons
`
GET: /pokemon/list
`

Renvoie la liste de tout les pokémons.

#### Exemple :

```json
[{
	"id":1,
	"name":"bulbasaur",
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png"
},
{
	"id":2,
	"name":"ivysaur",
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/2.png"
},
{
	"id":3,
	"name":"venusaur",
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/3.png"
},
...
]
```
## Liste des pokémons de l'utilisateur 
`
GET: /pokemon/list/:token
`

Renvoie la liste de tout les pokémons de l'utilisateur.

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|token|integer|Le token Facebook obtenu via la connection à l'API de Facebook|

#### Exemple

```json
[
{
	"id":1,
	"name":"bulbasaur",
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png"
	}
]
```
## Détails d'un pokémon 
`
GET: /pokemon/details/:id
`

Renvoie les détails d'un pokémon ainsi que l'image de sa carte (grâce à l'API: https://pokemontcg.io).

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|id|integer|L'id d'un pokémon|

#### Exemple

```json
{
	"id":"1",
	"name":"bulbasaur",
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png",
	"card":"https://images.pokemontcg.io/ex6/55.png"
}
```
## Détails d'un pokémon de l'utilisateur 
`
GET: /pokemon/details/:id/:token
`

Renvoie les détails d'un pokémon de l'utilisateur ainsi que le nombre de fois que l'utilisateur possède ce pokémon.

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|id|integer|L'id d'un pokémon|
|token|integer|Le token Facebook obtenu via la connection à l'API de Facebook|

#### Exemple

```json
{
	"id":"1",
	"name":"bulbasaur",
	"iteration":1,
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png",
	"card":"https://images.pokemontcg.io/ex6/55.png"
}
```

## Acheter un booster 
`
GET: /pokemon/booster/:generation/:token
`

Permet à l'utilisateur d'acheter un booster de 5 cartes aléatoires d'une génération de Pokémon choisit.

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|generation|integer|Numéro de la génération Pokémon voulu|
|token|integer|Le token Facebook obtenu via la connection à l'API de Facebook|

#### Exemple

```json
[
	{"id":"82",
	"name":"magneton",
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/82.png"
},
{
	"id":"46",
	"name":"paras",
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/46.png"},
{
	"id":"79",
	"name":"slowpoke",
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/79.png"
},
{
	"id":"20",
	"name":"raticate",
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/20.png"
},
{
	"id":"146",
	"name":"moltres",
	"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/146.png"
}
]
```

## Création d'un échange
`
POST: /pokemon/exchange/new
`

Permet la création d'un nouvel échange.

### Header de la requète :

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|Content-Type|application/json||

### Body de la requête

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|token|integer|Le token Facebook obtenu via la connection à l'API de Facebook|
|pokemon_proposed|integer|Id d'un pokémon de l'utilisateur|
|pokemon_wanted|integer|Id d'un pokémon voulu|

#### Example
```json
{
	"token": 123456789,
	"pokemon_proposed": 4,
	"pokemon_wanted": 1
}
```

#### Succès

```json
{
	"Exchange has been created"
}
```
## Accepter un échange
`
POST: /pokemon/exchange
`

Permet d'accepter un échange. Vérifie le token de l'utilisateur, si l'échange existe, si l'utilisateur possède le pokémon mais aussi l'autre utilisateur possède toujours le pokémon. Dans le dernier cas un message d'erreur est renvoyé à l'utilisateur et l'échange est supprimé.

### Header de la requète :

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|Content-Type|application/json||

### Body de la requête

| Paramètre | Type | Description |
| ------------- | ------------- | ------------- |
|token|integer|Le token Facebook obtenu via la connection à l'API de Facebook|
|id_exchange|integer|Id d'un échange|

#### Example
```json
{
	"token": 123456789,
	"id_exchange": 1
}	
```

#### Succès

```json
{
	"Exchange has been created"
}
```
#### Echec

```json
{
	"You don't have the pokemon for the exchange"
}
```
## Liste des échanges
`
GET: /pokemon/exchange
`

Renvoie la liste de tout les échanges créé par les utilisateurs.

#### Example
```json
[
{
	"id":1,
	"username":"Jean-Michel",
	"pokemon_proposed":{
		"id":4,
		"name":"charmander",
		"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/4.png"
	},
	"pokemon_wanted":{
		"id":1,
		"name":"bulbasaur",
		"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png"
	}
},
{
	"id":2,
	"username":"Jean-Michel",
	"pokemon_proposed":{
		"id":9,
		"name":"blastoise",
		"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/9.png"
	},
	"pokemon_wanted":{
		"id":1,
		"name":"bulbasaur",
		"image":"https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/1.png"
	}
}
]
```


