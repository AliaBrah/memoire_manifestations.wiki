Cette page a comme but de détailler les étapes de nettoyage des données et de la création des visualisations de données utilisées pour représenter l'évolution des moyens d'actions collective lors du cycle de manifestations.

# Nettoyage des données

Le nettoyage des données s'est fait grâce à la [base de données](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Base_donnees/cycle_manifestation.db) créée pour cette recherche. Nous avons tout d'abord sélectionné les informations pertinentes pour la visualisation grâce à des requêtes SQL sur DBeaver.

## Création d'une View comprenant tous les moyens d'action utilisés lors de chaque évènement

Nous avons commencé par créer une View comprenant tous les moyens d'action collective utilisés à chaque évènement du cycle de manifestations en Suisse. Les variables sélectionnées sont les suivantes: clé primaire des évènements, nom de l'évènement, type de l'évènement, date, pays, clé primaire du moyen d'action, nom du moyen d'action.

### Requête SQL pour créer la View "distribution_temps_moyens"
    CREATE VIEW distribution_temps_moyens
    AS
    SELECT e.pk_evenement, e.nom as nom_evenement, e."type", e.date, l.pays, ma.pk_moyen_action,     ma.nom as nom_moyen
    From moyen_action ma 
    JOIN liaison_moyen_evenement lme 
     ON ma.pk_moyen_action = lme.fk_moyen_action 
    JOIN evenement e 
     ON e.pk_evenement = lme.fk_evenement
    JOIN lieu l 
     ON l.pk_lieu = e.fk_lieu_debut
    WHERE l.pays = 'Suisse'
    ORDER BY e.pk_evenement;
Après avoir créé cette View, nous l'avons exportée en [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/CSV/analyse_temps_evenements.csv) qui sera utilisé pour effectuer les visualisations de données.

# Visualisation des données

Le script python qui regroupe la visualisation de données produites pour le travail de Master est à retrouver [ici](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Python/Distribution_temporelle.ipynb). Tous les codes python ont été réalisé grâce à l'aide de l'IA, ici ChatGPT.

## Figure 1: Création d'un diagramme à barres de la distribution des moyens d'action par évènement (cycle entier en Suisse)

Ce diagramme à barres à comme but de représenter les moyens d'action utilisés lors des évènements qui du cycle de manifestations qui se sont passés en Suisse. Cela a comme but de démontrer l'évolution des moyens d'actions entre mai et octobre 1973.
### Script python

### Résultat du code

![](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Moyen%20action/moyens_action_cycle.png)

## Figure 2: Création d'un diagramme à barres de la distribution des moyens d'action par évènement (mai à juin 1973)
Cette deuxième visualisation a comme but représenter la première partie du cycle de manifestations, qui comprend la phase ascendante et la première phase de zénith du cycle.
### Script python
### Résultat du code

![](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Moyen%20action/moyens_actions_mai_juin.png)

## Figure 3: Création d'un diagramme à barres de la distribution des moyens d'action par évènement (août à octobre 1973)
Cette troisième visualisation a comme but de représenter la deuxième phase du cycle de manifestations, qui comprend la deuxième phase de zénith et la phase descendante du cycle.
### Script python
### Résultat du code

![](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Moyen%20action/moyens_actions_aout_oct.png)

