# Analyse exploratoire du cinéma 2010-2019 avec SQL

Projet de synthèse SQL : exploration d'une base de données de films (IMDB) pour comprendre ce qui influence la note et la popularité d'un film, puis formuler une question métier à approfondir.

## Question métier

> Existe-t-il des genres qui allient bonne note et large audience, ou faut-il choisir entre qualité perçue et popularité ?

Cette question vient de la découverte principale de l'exploration : les genres les mieux notés (Documentary, Biography, History) sont ceux qui ont le moins de votes, alors que les genres les plus votés (Action, Crime, Thriller) sont moins bien notés.

## Contenu du projet

| Fichier | Description |
|---------|-------------|
| `SQLSummativeLab_FR.ipynb` | Notebook du projet : partie 1 (requêtes SQL sur `data.sqlite`) et partie 2 (exploration de la base `im.db`) |
| `movie_data_erd.jpeg` | Schéma des tables de la base de films (ERD) |
| `im.db.zip` | Base de données SQLite des films (à placer dans le même dossier que le notebook) |
| Slides | Présentation de 5 slides : résumé de l'exploration, graphique clé, question métier, nettoyage |

## Données

La base `im.db` contient 8 tables reliées par `movie_id` ou `person_id` :

- `movie_basics` : titre, année, durée, genres (146 144 films)
- `movie_ratings` : note moyenne et nombre de votes (73 856 films)
- `movie_akas` : titres alternatifs par région et langue
- `persons`, `principals`, `directors`, `writers`, `known_for` : personnes et leur rôle dans les films

Téléchargement : [im.db.zip](https://github.com/learn-co-curriculum/dsc-sql-summative-lab/blob/main/im.db.zip)

## Méthode (partie 2)

1. Compter les lignes de chaque table.
2. Vérifier les années et garder les films de 2010 à 2019.
3. Compter les valeurs nulles (durée, genre, titre original).
4. Joindre `movie_basics` et `movie_ratings` avec un `INNER JOIN`.
5. Séparer les genres, puis comparer note moyenne, nombre de votes et nombre de films par genre.
6. Comparer la note selon la durée du film.
7. Formuler la question métier et lister les tâches de nettoyage.

## Principaux résultats

- La base compte 145 081 films entre 2010 et 2019, mais seulement la moitié a une note.
- La note moyenne est stable dans le temps (environ 6,3), mais varie beaucoup selon le genre : de 4,93 (Horror) à 7,32 (Documentary).
- Aucun genre ne combine une note élevée et un grand nombre de votes.
- Les films très courts (60 min ou moins) et très longs (plus de 180 min) ont les meilleures notes, mais ces groupes sont petits.
- L'année 2019 est incomplète (environ deux fois moins de films que les autres années).

## Nettoyage à prévoir

- **Valeurs manquantes** : 30 765 films sans durée, 5 359 sans genre, un film sur deux sans note.
- **Valeurs incorrectes** : 1 063 films après 2019 (jusqu'à 2115), durées aberrantes (jusqu'à 51 420 minutes), 12 146 films avec moins de 10 votes.
- **Format** : plusieurs genres dans une même case, genres très rares, colonnes décimales à convertir, 1 870 titres en double à vérifier.

## Comment lancer le projet

1. Placer `SQLSummativeLab_FR.ipynb` et `im.db.zip` dans le même dossier.
2. Installer les bibliothèques nécessaires :
   ```
   pip install pandas matplotlib seaborn jupyter
   ```
3. Ouvrir le notebook avec Jupyter et exécuter les cellules dans l'ordre. La cellule d'extraction décompresse automatiquement `im.db.zip`.

## Outils utilisés

- Python 3 (`sqlite3`, `zipfile`)
- pandas
- matplotlib et seaborn
- SQL (SQLite)
- Jupyter Notebook

## Auteur

**Mackenson JOSEPH**
