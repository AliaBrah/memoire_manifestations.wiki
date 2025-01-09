Cette page a comme but de détailler les étapes de nettoyage des données et de la création des visualisations de données utilisées pour analyser et représenter spatialement les évènements qui composent le cycle de manifestations.

# Nettoyage des données

Le nettoyage des données s'est fait grâce à la [base de données](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Base_donnees/cycle_manifestation.db) créée pour cette recherche. Nous avons tout d'abord sélectionné les informations pertinentes pour la visualisation grâce à des requêtes SQL sur DBeaver.

## Création d'une View comprenant les données géographique de chaque évènement

Nous avons commencé par créer une View comprenant les données géographique de chaque évènement.
Les variables sélectionnées sont les suivantes: clé primaire des évènements, nom de l'évènement, nombre de personnes à l'évènement, date, nom du lieu, la ville, le pays, la latitude, la longitude.

### Requête SQL pour créer la View "analyse_spatiale"

    CREATE VIEW analyse_spatiale
    AS
    SELECT e.pk_evenement, e.nom as nom_evenement, nombre_personnes, e.date, l.nom as nom_lieu, l.ville, l.pays,     l.latitude ,l.longitude 
    From evenement e 
    JOIN lieu l 
    ON l.pk_lieu = e.fk_lieu_debut
    WHERE 
        e.pk_evenement NOT IN (9, 19, 31)
    ORDER BY e.pk_evenement;

Nous avons supprimé certains évènements qui sont certes des jalons importants qui expliquent le cycle de manifestations, mais qui ne sont pas des évènements de contestation. Les évènements supprimés sont les suivants:

pk_evenement: 9, nom: début de l'occupation de l'usine
pk_evenement: 19, nom: intervention de la police et évacuation de l'usine
pk_evenement: 31, nom: refus du plan Giraud par les ouvrier-ère-s de Lip
Après avoir créé cette View, nous l'avons exportée en [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/CSV/analyse_temps_evenements.csv) qui sera utilisé pour effectuer la visualisation de données.