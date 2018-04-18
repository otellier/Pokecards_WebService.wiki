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

### SQL pour générer le schéma + des datas de base pour la BDD

```sql
create table exchange
(
	id int auto_increment
		primary key,
	id_user int null,
	id_pokemon1 int null,
	id_pokemon2 int null
)
engine=InnoDB
;

create table user
(
	id int auto_increment
		primary key,
	username varchar(50) null,
	token_facebook int null,
	coins int null
)
engine=InnoDB
;

create table user_cards
(
	id_user int null,
	id_pokemon int null,
	date_obtention date null,
	source_obtention varchar(25) null,
	constraint user_cards_id_user_id_pokemon_pk_2
		unique (id_user, id_pokemon)
)
engine=InnoDB
;

INSERT INTO pokecards.user (id, username, token_facebook, coins) VALUES (1, 'Jean-Michel', 123456789, 47);
INSERT INTO pokecards.user (id, username, token_facebook, coins) VALUES (2, 'Jeam Marc Moule', 123, 50);

INSERT INTO pokecards.user_cards (id_user, id_pokemon, date_obtention, source_obtention) VALUES (1, 1, '2018-04-02', null);
INSERT INTO pokecards.user_cards (id_user, id_pokemon, date_obtention, source_obtention) VALUES (2, 4, '2018-04-02', null);
INSERT INTO pokecards.user_cards (id_user, id_pokemon, date_obtention, source_obtention) VALUES (1, 82, '2018-04-18', 'BOOSTER');
INSERT INTO pokecards.user_cards (id_user, id_pokemon, date_obtention, source_obtention) VALUES (1, 46, '2018-04-18', 'BOOSTER');
INSERT INTO pokecards.user_cards (id_user, id_pokemon, date_obtention, source_obtention) VALUES (1, 79, '2018-04-18', 'BOOSTER');
INSERT INTO pokecards.user_cards (id_user, id_pokemon, date_obtention, source_obtention) VALUES (1, 20, '2018-04-18', 'BOOSTER');
INSERT INTO pokecards.user_cards (id_user, id_pokemon, date_obtention, source_obtention) VALUES (1, 146, '2018-04-18', 'BOOSTER');

INSERT INTO pokecards.exchange (id, id_user, id_pokemon1, id_pokemon2) VALUES (1, 1, 4, 1);
INSERT INTO pokecards.exchange (id, id_user, id_pokemon1, id_pokemon2) VALUES (2, 1, 9, 1);


```
