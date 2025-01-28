Cette page a comme but de détailler les étapes de nettoyage des données et de la création des visualisations de données utilisées pour analyser et représenter spatialement les évènements qui composent le cycle de manifestations.

# Nettoyage des données

Le nettoyage des données s'est fait grâce à la [base de données](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Base_donnees/cycle_manifestation.db) créée pour cette recherche. Nous avons tout d'abord sélectionné les informations pertinentes pour la visualisation grâce à des requêtes SQL sur DBeaver.

## Création d'une View comprenant les données géographiques de chaque évènement

Nous avons commencé par créer une View comprenant les données géographiques de chaque évènement.
Les variables sélectionnées sont les suivantes: clé primaire des évènements, nom de l'évènement, nombre de personnes à l'évènement, date, le type d'évènement, nom du lieu, la ville, le pays, la latitude, la longitude.

### Requête SQL pour créer la View "analyse_spatiale"

    CREATE VIEW analyse_spatiale
    AS
    SELECT e.pk_evenement, e.nom as nom_evenement, nombre_personnes, e.'type', e.date, l.nom as nom_lieu, l.ville, l.pays, l.latitude ,l.longitude 
    From evenement e 
    JOIN lieu l 
    ON l.pk_lieu = e.fk_lieu_debut
    WHERE 
        e.pk_evenement NOT IN (9, 19, 31)
    ORDER BY e.pk_evenement;

Nous avons supprimé certains évènements qui sont certes des jalons importants qui expliquent le cycle de manifestations, mais qui ne sont pas des évènements de contestation. Les évènements supprimés sont les suivants:

* pk_evenement: 9, nom: début de l'occupation de l'usine
* pk_evenement: 19, nom: intervention de la police et évacuation de l'usine
* pk_evenement: 31, nom: refus du plan Giraud par les ouvrier-ère-s de Lip

Après avoir créé cette View, nous l'avons exportée en [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/CSV/analyse_spatiale.csv) qui sera utilisé pour effectuer la visualisation de données.


# Visualisation des données

Le script python qui regroupe les visualisations de données produites pour le travail de Master est à retrouver [ici](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Python/Analyse_spatiale.ipynb). Tous les codes python ont été réalisé grâce à l'aide de l'IA, ici ChatGPT.

## Figure 1: Création d'une carte interactive statique représentant tous les évènements du cycle de manifestations

Cette carte a comme but de représenter spatialement les évènements du cycle de manifestations. Elle permet entre autres de démontrer que le cycle de manifestations est concentré en Suisse dans l'arc jurassien. De plus, elle permet d'avoir des informations sur le lieu exact lorsqu'il est renseigné, la date et le nom de la manifestation.
### Script python
    import pandas as pd
    import folium
    from folium.plugins import MarkerCluster
    import pydeck as pdk
    # Charger le fichier CSV
    df = pd.read_csv('../CSV/analyse_spatiale.csv')
    # Convertir les colonnes de date
    df['date'] = pd.to_datetime(df['date'])
    # Créer une carte centrée sur l'Arc jurassien et la Suisse
    m = folium.Map(location=[46.8, 7.5], zoom_start=8)  # Coordonnées approximatives pour la Suisse
    # Créer un cluster de marqueurs
    marker_cluster = MarkerCluster().add_to(m)
    # Ajouter des marqueurs pour chaque événement 
    for idx, row in df.iterrows():
        folium.Marker(
            location=[row['latitude'], row['longitude']],
            popup=f"{row['nom_evenement']}<br>Date: {row['date']}",
            icon=folium.Icon(color='blue')
        ).add_to(marker_cluster)

    # Enregistrer la carte dans un fichier HTML
    m.save('carte_evenements.html')

### Résultat du code
Comme cette carte est animée, nous l'avons sauvegardée en [Fichier HTML](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Distribution%20spatiale/carte_evenements_interactive_statique.html).

## Figure 2: Création d'une carte interactive et dynamique représentant tous les évènements du cycle de manifestations
Cette carte animée représente dans le temps le cycle de manifestation. Nous pouvons grâce à cette visualisation de données montrer les deux phases de zénith du cycle de manifestations.

### Script python
    import pandas as pd
    import folium
    from folium.plugins import MarkerCluster
    from folium.plugins import TimestampedGeoJson
    import pydeck as pdk    
    #Créer une carte centrée sur l'Arc jurassien et la Suisse
    m = folium.Map(location=[46.8, 7.5], zoom_start=8)

    # Préparer les données GeoJSON pour TimeDimension
    features = []
    for _, row in df.iterrows():
        # Formater le nombre de personnes (si défini)
        nombre_personnes = f"<br>Nombre de personnes: {row['nombre_personnes']}" if pd.notna(row['nombre_personnes']) else ""
    
        feature = {
            "type": "Feature",
            "geometry": {
                "type": "Point",
                "coordinates": [row["longitude"], row["latitude"]]
            },
            "properties": {
                "time": row["date"].isoformat(),
                "popup": f"{row['nom_evenement']}<br>Date: {row['date'].strftime('%Y-%m-%d')}{nombre_personnes}",
                "style": {
                    "color": "blue",  # Utiliser une couleur par défaut pour tous les points
                    "radius": 6
                }
            }
        }
        features.append(feature)

    geojson = {
        "type": "FeatureCollection",
        "features": features
    }

    # Ajouter les données GeoJSON animées avec TimestampedGeoJson
    TimestampedGeoJson(
        data=geojson,
        period="P1D",  # Intervalle entre les étapes (1 jour ici)
        add_last_point=True,
        auto_play=True,
        loop=False,
        max_speed=1,
        loop_button=True,
        date_options="YYYY-MM-DD",
        time_slider_drag_update=True
    ).add_to(m)
    # Enregistrer la carte dans un fichier HTML
    m.save('carte_evenements_animée_sans_legende.html')

### Résultat du code
Comme cette carte est animée, nous l'avons sauvegardée en [fichier HTML](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Distribution%20spatiale/carte_evenements_interactive_statique.html).