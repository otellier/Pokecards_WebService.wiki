# Environment
Url de base :
`http://localhost:3000`
# Requêtes
## Utilisateur 
### Création de compte

Permet la création d'un nouveau compte utilisateur.

### Prerequisites

One of the following scopes are required to execute this request:

### Route de la requète

`
POST: /user
`
### Header de la requète :

| Paramètre | Type | Description |
|Content-Type|application/json||

### Body de la requête
```json
{
	"username": string,
	"token": int
}
```
### Description des paramètres de la requête 
| Paramètre | Type | Description |
|token|integer|Le token Facebook obtenu via la connection à l'API de Facebook|
|username|string|Le nom de l'utilisateur qui est aussi récupéré directement depuis l'API Facebook|
### Example
```json
{
	"username": "Jean-Michel",
	"token": 1234567890
}
```
##### Succès

```json
{
	"success": true,
	"message": "User has been registered"
}
```

 app.route('/pokemon/list').get(pokemonController.getAll);
    app.route('/pokemon/list/:token').get(pokemonController.getCardsOfUser);
    app.route('/pokemon/details/:id').get(pokemonController.getCardsOfPokemon);
    app.route('/pokemon/details/:id/:token').get(pokemonController.getCardsPokemonOfUser);
    app.route('/pokemon/booster/:generation/:token').get(pokemonController.getBooster);
    app.route('/pokemon/exchange').get(pokemonController.getExchange);
    app.route('/pokemon/exchange/new').post(pokemonController.postExchange);
    app.route('/pokemon/exchange').post(pokemonController.postExchangeAccept);

    app.route('/user').post(userController.newUser);
    app.route('/user/:token').get(userController.connectUser);