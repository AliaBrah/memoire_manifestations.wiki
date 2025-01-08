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

# Visualisation des données

Le script python qui regroupe la visualisation de données produites pour le travail de Master est à retrouver [ici](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Python/Analyse_%20reseaux_ev_org.ipynb). Tous les codes python ont été réalisé grâce à l'aide de l'IA, ici ChatGPT.

## Figure 1: Création d'un graphe biparti des évènements et des organisations
Ce graphe a pour but de démontrer les liens qui existent entre les organisations et les évènements. Pour cela nous avons fait un graphe où les noeuds sont divisé en deux catégories: les évènements et les organisations. Dans un graphe biparti les arêtes relient seulement des noeuds de catégorie différentes, donc ici chaque organisation est liée avec un évènements ou plusieurs et inversement.

Comme il y a 53 organisations et 33 évènements qui composent le graphe (notre cycle de manifestations), nous avons décidé de représenter seulement les organisations et les évènements qui possède un degré de liaison égal à 10 ou plus haut. Cela a comme but de faire ressortir les évènements où il y a eu le plus d'organisations présentes et les organisations les plus impliquées dans le cycle de manifestations.

### Script python
    import pandas as pd
    import networkx as nx
    import matplotlib.pyplot as plt

    # Charger le fichier CSV
    df = pd.read_csv('../CSV/analyse_reseaux_association_evenement.csv')

    # Création du graphe biparti
    G = nx.Graph()

    # les colonnes 'pk_evenement' pour les événements et 'nom' pour les organisations
    for _, row in df.iterrows():
        G.add_edge(row['pk_evenement'], row['nom'])

    # Calcul du degré des nœuds
    degrees = dict(G.degree())

    # Ajuster la taille des nœuds (proportionnelle au degré)
    # Calculer les tailles des nœuds pour les événements et les organisations
    node_sizes_evenements = [degrees[node] * 100 for node in G.nodes if isinstance(node, int)]  # Taille des événements
    node_sizes_organisations = [degrees[node] * 100 for node in G.nodes if isinstance(node, str)]  # Taille des organisations

    # Positionnement des nœuds
    pos = nx.spring_layout(G, k=1)

    # Récupérer les labels pour les nœuds avec un degré > 10
    labels = {i[0]: i[0] for i in G.nodes(data=True) if degrees[i[0]] > 10}

    # Séparer les nœuds en événements et organisations
    evenements = [node for node in G.nodes if isinstance(node, int)]  # Les événements sont des entiers
    organisations = [node for node in G.nodes if isinstance(node, str)]  # Les organisations sont des chaînes de caractères

    # Définir la couleur des nœuds (la même pour tous les nœuds)
    # Une couleur pour les événements et une autre pour les organisations
    node_color_evenements = ['skyblue' for _ in evenements]
    node_color_organisations = ['salmon' for _ in organisations]
    # Visualiser le réseau
    plt.figure(figsize=(25, 25))

    # Dessiner les événements (formes carrées) avec leurs tailles et couleurs
    nx.draw_networkx_nodes(G, pos, nodelist=evenements, node_size=node_sizes_evenements, 
                           node_color=node_color_evenements, node_shape='s', alpha=0.8)  # 's' pour carré

    # Dessiner les organisations (formes rondes) avec leurs tailles et couleurs
    nx.draw_networkx_nodes(G, pos, nodelist=organisations, node_size=node_sizes_organisations, 
                           node_color=node_color_organisations, node_shape='o', alpha=0.8)  # 'o' pour rond

    # Dessiner les arêtes
    nx.draw_networkx_edges(G, pos, alpha=0.2, edge_color='black')

    # Dessiner les labels
    nx.draw_networkx_labels(G, pos, labels=labels, alpha=0.9, font_size=13, font_weight='bold')

    # Ajouter le texte en haut à gauche du graphe, dans les limites du carré
    plt.text(-1.1, 1.05, f"Nombre d'événements : {len(evenements)}", fontsize=16, ha='left', va='bottom', color='black')
    plt.text(-1.1, 1.1, f"Nombre d'organisations : {len(organisations)}", fontsize=16, ha='left', va='bottom', color='black')

    # Ajouter du texte sous le nombre d'événements (par exemple, une brève description)
    plt.text(-1.1, -1.04, "évènement 16 : manifestation internationale, 23 juin 1973, La Chaux-de-Fonds",fontsize=16, ha='left', va='bottom', color='black')
    plt.text(-1.1, -1.09, "évènement 17 : meeting 23 juin 1973, La Chaux-de-Fonds", fontsize=16, ha='left', va='bottom', color='black')
    plt.text(-1.1, -1.14, "évènement 24 : manifestation en solidarité aux ouvrier-ère-s de Lip, 18 août 1973, Bienne", fontsize=16, ha='left', va='bottom', color='black')

    # Ajouter un titre
    plt.title("Graphe biparti: Réseau des Organisations et Événements",fontsize=16)
    plt.show()

### Résultat du code
Les évènements sont en bleus et les organisations en saumon. Nous pouvons souligner ici l'implication de la Ligue marxiste révolutionnaire dans le cycle de manifestations en solidarité à Lip. De plus, les évènements qui ont rassemblé le plus d'organisations sont des manifestations de rue.

![](https://github.com/AliaBrah/memoire_manifestations/blob/main/analyse_base_cycle/Visualisation/Analyse%20de%20reseaux/graphe_biparti_E_O.png)
