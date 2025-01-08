Cette page a comme but de détailler les étapes de nettoyage des données et de la création des visualisations de données utilisées pour analyser les réseaux qui se sont tissés lors du cycle de manifestations.

# Nettoyage des données

Le nettoyage des données s'est fait grâce à la [base de données](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Base_donnees/cycle_manifestation.db) créée pour cette recherche. Nous avons tout d'abord sélectionné les informations pertinentes pour la visualisation grâce à des requêtes SQL sur DBeaver.

## Création d'une View comprenant toutes les organisations présentes à chaque évènement

Nous avons commencé par créer une View comprenant toutes les organisations ou associations présentes à chaque évènement du cycle de manifestations. Les variables sélectionnées sont les suivantes: nom de l'organisation, la clé primaire de l'évènement, le nom de l'évènement, la date de l'évènement, le lieu où il s'est déroulé, la ville et le pays.

### Requête SQL pour créer la View "analyse_resaux_asso_evenement"
    CREATE VIEW analyse_resaux_asso_evenement
    AS
    SELECT 
        oa.nom ,
        e.pk_evenement, 
        e.nom AS nom_evenement, 
        e.date, 
        l.nom AS nom_lieu, 
        l.ville, 
        l.pays
    FROM 
        organisation_association oa 
    JOIN 
        liaison_pres_organisation_evenement lpoe ON lpoe.fk_organisation = oa.pk_organisation 
    JOIN 
        evenement e ON e.pk_evenement = lpoe.fk_evenement
    JOIN 
        lieu l ON l.pk_lieu = e.fk_lieu_debut
    WHERE 
        e.pk_evenement NOT IN (9, 19, 31)
    GROUP BY 
        oa.nom, 
        e.nom, 
        e.date, 
        l.nom, 
        l.ville, 
        l.pays
    ORDER BY 
        e.date;

Nous avons supprimé certains évènements qui sont certes des jalons importants qui expliquent le cycle de manifestations, mais qui ne sont pas des évènements de contestation. Les évènements supprimés sont les suivants:

pk_evenement: 9, nom: début de l'occupation de l'usine
pk_evenement: 19, nom: intervention de la police et évacuation de l'usine
pk_evenement: 31, nom: refus du plan Giraud par les ouvrier-ère-s de Lip
Après avoir créé cette View, nous l'avons exportée en [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/CSV/analyse_temps_evenements.csv) qui sera utilisé pour effectuer les visualisations de données.