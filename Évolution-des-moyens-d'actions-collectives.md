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
Après avoir créé cette View, nous l'avons exportée en [fichier CSV](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/CSV/analyse_moyen_action.csv) qui sera utilisé pour effectuer les visualisations de données.

# Visualisation des données

Le script python qui regroupe la visualisation de données produites pour le travail de Master est à retrouver [ici](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Python/Analyse_moyens_action.ipynb). Tous les codes python ont été réalisé grâce à l'aide de l'IA, ici ChatGPT.

## Figure 1: Création d'un diagramme à barres de la distribution des moyens d'action par évènement (cycle entier en Suisse)

Ce diagramme à barres à comme but de représenter les moyens d'action utilisés lors des évènements qui du cycle de manifestations qui se sont passés en Suisse. Cela a comme but de démontrer l'évolution des moyens d'actions entre mai et octobre 1973.
### Script python
    # Filtrer les événements entre mai et juin 1973
    df_filtered = df[(df['date'] >= pd.to_datetime('1973-05-01')) & (df['date'] <= pd.to_datetime('1973-11-30'))]

    # Trier les événements par date (assurer l'ordre chronologique)
    df_sorted = df_filtered.sort_values(by='date')

    # Créer une nouvelle colonne avec seulement le mois et le jour (format MM-DD)
    df_sorted['mois_jour'] = df_sorted['date'].dt.strftime('%m-%d')  # Format "MM-DD" (ex: 05-18)

    # Créer un tableau pivot avec 'mois_jour' pour l'affichage et les moyens d'action
    df_pivot = df_sorted.pivot_table(index=["mois_jour", "pk_evenement", "nom_evenement"], 
                                     columns="nom_moyen", 
                                     aggfunc="size", 
                                     fill_value=0)

    # Renommer les colonnes ici pour que le nom des moyens d'action soit plus clair
    df_pivot.columns.name = "Moyens d'action"

    # Assurer un ordre chronologique en utilisant 'mois_jour' pour l'affichage des dates
    df_pivot = df_pivot.sort_index(level="mois_jour")

    # Supprimer 'pk_evenement' de l'affichage final (on garde la structure pour le calcul)
    df_pivot = df_pivot.reset_index(level="pk_evenement", drop=True)

    # Générer une palette de couleurs unique pour chaque nom_moyen avec tab20
    unique_nom_moyen = df_sorted['nom_moyen'].unique()
    num_colors = len(unique_nom_moyen)

    # Utiliser la colormap tab20
    colormap = plt.colormaps['tab20']
    colors = [colormap(i / 20) for i in range(num_colors)]

    # Associer chaque nom_moyen à une couleur
    color_dict = dict(zip(unique_nom_moyen, colors))

    # Créer un graphique à barres empilées
    fig, ax = plt.subplots(figsize=(16, 8))  # Augmenter la largeur du graphique

    # Tracer les barres avec les couleurs personnalisées
    df_pivot.plot(
        kind="bar",
        stacked=True,
        ax=ax,
        width=0.6,
        color=[color_dict[col] for col in df_pivot.columns],
    )

    # Ajouter les labels et le titre
    plt.title("Moyens d'action utilisés lors du cycle de manifestation en Suisse (mai-octobre 1973)",fontsize=14)
    plt.xlabel("Nom des évènements",fontsize=12)
    plt.ylabel("Nombre de moyens d'action",fontsize=12)

    # Rotation des labels de l'axe X pour améliorer la lisibilité
    plt.xticks(rotation=45, ha='right')

    # Ajuster l'espacement des marges pour donner de l'espace à la légende
    plt.subplots_adjust(bottom=0.25, top=0.85, left=0.1, right=0.75)

    # Afficher la date (mois-jour) au-dessus des barres (en utilisant 'mois_jour')
    for i, (mois_jour, event) in enumerate(df_pivot.index):
        ax.text(i, df_pivot.iloc[i].sum() + 0.5, str(mois_jour), ha='center', va='bottom', fontsize=10)

    # Afficher les noms des événements en dessous des barres (sur l'axe X)
    plt.xticks(ticks=range(len(df_pivot.index)), labels=[f"{event}" for _, event in df_pivot.index], rotation=45, ha='right')

    # Forcer l'axe Y à avoir un maximum de 5, même si les données sont plus petites
    ax.set_ylim(0, 10)

    # Placer la légende en haut à droite
    plt.legend(title="Moyens d'action", bbox_to_anchor=(1.0, 1), loc='upper left', fontsize=10)

    # Afficher le graphique
    plt.tight_layout()
    plt.show()

### Résultat du code

![](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Moyen%20action/moyens_action_cycle.png)

## Figure 2: Création d'un diagramme à barres de la distribution des moyens d'action par évènement (mai à juin 1973)
Cette deuxième visualisation a comme but représenter la première partie du cycle de manifestations, qui comprend la phase ascendante et la première phase de zénith du cycle.
### Script python
Nous avons repris le script de la figure 1. Nous avons seulement changé les bornes chronologiques, fixées de mai à fin juin:

    # Filtrer les événements entre mai et juin 1973
    df_filtered = df[(df['date'] >= pd.to_datetime('1973-05-01')) & (df['date'] <= pd.to_datetime('1973-06-30'))]

### Résultat du code

![](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Moyen%20action/moyens_actions_mai_juin.png)

## Figure 3: Création d'un diagramme à barres de la distribution des moyens d'action par évènement (août à octobre 1973)
Cette troisième visualisation a comme but de représenter la deuxième phase du cycle de manifestations, qui comprend la deuxième phase de zénith et la phase descendante du cycle.
### Script python
Nous avons repris le script de la figure 1. Nous avons seulement changé les bornes chronologiques, fixées de début juillet à fin octobre:

    df_filtered = df[(df['date'] >= pd.to_datetime('1973-07-01')) & (df['date'] <= pd.to_datetime('1973-11-30'))]

### Résultat du code

![](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Moyen%20action/moyens_actions_aout_oct.png)

