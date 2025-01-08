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
    ON e.fk_lieu_debut = l.pk_lieu
    WHERE 
    e.pk_evenement NOT IN (9, 19, 31);
Nous avons supprimé certains évènements qui sont certes des jalons importants qui expliquent le cycle de manifestations, mais qui ne sont pas des évènements de contestation. Les évènements supprimés sont les suivants:
* pk_evenement: 9, nom: début de l'occupation de l'usine
* pk_evenement: 19, nom: intervention de la police et évacuation de l'usine
* pk_evenement: 31, nom: refus du plan Giraud par les ouvrier-ère-s de Lip

Après avoir créé cette View, nous l'avons exportée en [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/CSV/analyse_temps_evenements.csv) qui sera utilisé pour effectuer la visualisation de données.
# Visualisation des données
Le script python qui regroupe la visualisation de données produites pour le travail de Master est à retrouver [ici](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Python/Distribution_temporelle.ipynb). Tous les codes python ont été réalisé grâce à l'aide de l'IA, ici ChatGPT.

## Figure 1: Création d'un diagramme à barre de distribution temporelle des évènements

Ce diagramme à barres à comme but de représenter la distribution des évènements du cycle de manifestations en solidarité au personnel de Lip entre mai 1973 et octobre 1973. Ces deux bornes chronologiques sont le début du cycle de solidarité en Suisse avec la première manifestation de rue en Suisse le 18 mai 1973 et l'autre borne est le dernier évènement en solidarité que nous avons trouvé en Suisse, c'est-à-dire un film-meeting organisé le 25 octobre 1973.

### Script python
    import pandas as pd
    import matplotlib.pyplot as plt
    import numpy as np
    import scipy.stats as stats
    import seaborn as sns
    from fanalysis.ca import CA 
    from fanalysis.mca import MCA
    import plotly.express as px
    # Importation du fichier csv qui se trouve dans le même dossier que le notebook
    data = pd.read_csv('../CSV/analyse_temps_evenements.CSV')

    # Regrouper les événements par date et pays, et compter le nombre d'événements
    events_per_day = data.groupby(['date_debut', 'pays']).size().reset_index(name='count')

    # Créer un diagramme à barres avec une seule couleur par pays
    fig = px.bar(events_per_day, 
                 x='date_debut', 
                 y='count', 
                 color='pays',  # Utiliser le pays pour colorier les événements
                 title="Distribution des évènements par jour et pays du cycle de manifestations mai à octobre 1973",  # Titre du graphique
                 labels={"date_debut": "Date", "count": "Nombre d'événements", "pays": "Pays"},  # Étiquettes
                 height=400,  # Hauteur du graphique
                 color_discrete_map={'Suisse': 'red', 'France': 'blue'})  # Définir les couleurs

    # Personnalisation du graphique
    fig.update_layout(
        xaxis_title="Date",
        yaxis_title="Nombre d'événements",
        barmode='stack',  # Empiler les événements qui ont lieu le même jour
        xaxis=dict(tickformat='%Y-%m-%d', tickangle=45),  # Format des dates
        legend_title="Pays"
    )
### Résultat du code
Chaque barre représente un évènement du cycle de manifestations. Lorsque plusieurs barres sont empilées, cela signifie qu'il y a eu plusieurs évènements le même jour, par exemple le 18 mai 1973. Nous avons représenté les évènements qui se passent en France, car ils influencent la dynamique du cycle de solidarité en Suisse.
 
![dist](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Distribution%20temporelle/distribution_evenements_jour_pays.png)

Nous avons aussi créé un [Format HTML](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Distribution%20temporelle/distribution_evenements_jour_pays.html) interactif, sur lequel nous pouvons voir s'afficher les dates de chaque évènement.

## Figure 2: Visualisation avec des points (ou bulles) par pays et date
Cette visualisation de données a été créée par Francesco Beretta, qui propose une autre manière de visualiser la distribution des évènements dans le temps et par pays. Le script python peut être consulté [ici](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Python/fb_propositions/Analyse_moyens_action.ipynb).

Cette visualisation visent à mettre en évidence la chronologie des événements et la dynamique du cycle de manifestations.
### Résultat du code
![](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Python/fb_propositions/pictures/evenements_par_pays_et_date.jpg)

### Figure 3: Visualisation avec des points (ou bulles) par pays, type et date
Cette visualisation de données a été créée par Francesco Beretta, qui propose une autre manière de visualiser la distribution des évènements dans le temps et par pays. Le script python peut être consulté [ici](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Python/fb_propositions/Analyse_moyens_action.ipynb).

Cette visualisation visent à mettre en la distribution des types d'évènements pendant le cycle de manifestations par pays. Nous avons un peu changé la catégorisation des évènements et les manifestations statique, c'est-à-dire les regroupements de personnes dans la rue ont été mis dans la même catégorie que les manifestations de rue.
### Résultat du code
Nous pouvons souligner grâce à cette visualisation de données que les évènements qui composent en majorité le cycle de solidarité en Suisse sont des meetings.

![](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Python/fb_propositions/pictures/evenements_par_pays_type_et_date.jpg)

