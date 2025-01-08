Cette page a comme but de détailler les étapes de nettoyage des données et de la création des visualisations de données utilisées pour représenter la distribution des évènements qui composent le cycle de manifestations dans le temps.

# Nettoyage des données

Le nettoyage des données s'est fait grâce à la [base de données](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Base_donnees/cycle_manifestation.db) créée pour cette recherche. Nous avons tout d'abord sélectionné les informations pertinentes pour la visualisation grâce à des requêtes SQL sur DBeaver.

## Création d'une View comprenant tous les évènements du cycle

Nous avons commencé par créer une View qui regroupe tous les évènements du cycle de manifestations, leur date et le pays dans lequel l'évènement s'est déroulé.

### Requête SQL pour créer la View "distribution_temps_evenements"
    CREATE VIEW distribution_temps_evenements
    AS
    SELECT e.pk_evenement, e.nom, e.date as date_debut, e.date as date_fin, l.pays 
    FROM evenement e 
    JOIN lieu l 
    ON e.fk_lieu_debut = l.pk_lieu;
Cette View a été exportée en [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_75_2011/CSV/analyse_75_2011_forme.csv) qui sera utilisé pour effectuer la visualisation de données.
# Visualisation des données