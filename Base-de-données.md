## Schéma de la base de données

![Schéma de la base de données](https://gyazo.com/eece3c0789e63d52f83ebbce44eee23f)

[Image de la BDD](https://gyazo.com/eece3c0789e63d52f83ebbce44eee23f)

## Explication

### Table User
Notre application Pokécards possède un système d'authentification unique via facebook mais notre schéma a été prévu aussi pour ajouter d'autres types de connection comme Google juste par l'ajout d'une nouvelle colonne (et une petite modification du code). Elle possède un id unique, un username et les coins permettant d'acheter les boosters de cartes.

### Table User_cards
Cette table permet de stocker les différentes cartes de l'utilisateur ainsi que la date ou il la obtenu et sa source (échange ou gagné dans un booster). Il était aussi prévu d'ajouter la possibilité de pouvoir faire évoluer ses pokémon ce qui aurait ajouté une nouvelle source d'obtention.

### Table Exchange
Elle contient tout simplement les échanges postés par les utilisateurs avec le pokémon de l'utilisateur à échanger et le pokémon voulu.