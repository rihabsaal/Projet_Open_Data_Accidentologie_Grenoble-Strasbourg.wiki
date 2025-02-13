# [Accidents à vélo](https://github.com/rihabsaal/Projet_Open_Data_Accidentologie_Grenoble-Strasbourg/wiki/0_Fiche-de-maintenance#accidents-%C3%A0-v%C3%A9lo)  
**Source:** [Accident de vélo Koumoul](https://www.data.gouv.fr/fr/datasets/accidents-de-velo/)  
Traitement appliqué : 
*  Filtrage sur les données du département de l'Isère et du Bas-Rhin.
* Supprimer les colonnes qui nous sont inutiles: 'col','lum', 'atm', 'nbv','prof','lartpc','larrout','plan','grav','surf','secuexist','equipement','sexe','age','obs','obsm','choc','manv','vehiculeid','typevehicules','manoeuvehicules','numVehicules','trajet'
* Supprimer les identifiants doublons car nous nous intéressons aux accidents et pas aux nombres de blessés
* Supprimer les valeurs manquantes
* Modifier les types des colonnes restantes : 
  * categorie pour les colonnes : 'an', 'mois', 'jour', 'dep', 'com', 'agg', 'int', 'catr', 'circ', 'infra', 'situ'
  * datetime pour les colonnes :  'date' et 'hrmn'
  * string pour la colonne : 'Num_Acc'
*  Créer un dictionnaire de correspondance   
"agg": {
        1: "Hors agglomération",
        2: "En agglomération"
    },  
    "int": {
        1: "Hors intersection",
        2: "Intersection en X",
        3: "Intersection en T",
        4: "Intersection en Y",
        5: "Intersection à plus de 4 branches",
        6: "Giratoire",
        7: "Place",
        8: "Passage à niveau",
        9: "Autre intersection"
    },  
    "catr": {
        1: "Autoroute",
        2: "Route nationale",
        3: "Route Départementale",
        4: "Voie Communales",
        5: "Hors réseau public",
        6: "Parc de stationnement",
        7: "Routes de métropole urbaine",
        9: "Autre"
    },  
    "circ": {
        -1: "Non renseigné",
        1: "A sens unique",
        2: "Bidirectionnelle",
        3: "A chaussées séparées",
        4: "Voies d’affectation variable"
    },  
    "infra": {
        -1: "Non renseigné",
        0: "Aucun",
        1: "Souterrain - tunnel",
        2: "Pont - autopont",
        3: "Bretelle d’échangeur",
        4: "Voie ferrée",
        5: "Carrefour aménagé",
        6: "Zone piétonne",
        7: "Zone de péage",
        8: "Chantier",
        9: "Autres"
    },  
    "situ": {
        -1: "Non renseigné",
        0: "Aucun",
        1: "Sur chaussée",
        2: "Sur bande d’arrêt d’urgence",
        3: "Sur accotement",
        4: "Sur trottoir",
        5: "Sur piste cyclable",
        6: "Sur autre voie spéciale",
        8: "Autres"
    }  

* Modifier les noms des colonnes pour les rendre plus lisible  
 'Num_Acc': 'Identifiant_Accident',  
    'jour': 'Jour_Accident',  
    'mois': 'Mois_Accident',  
    'an': 'Annee_Accident',  
    'hrmn': 'Heure_Minutes_Accident',  
    'dep': 'Departement',  
    'com': 'Commune',  
    'agg': 'Localisation',  
    'int': 'Intersection',  
    'lat': 'Latitude',  
    'long': 'Longitude',  
    'catr': 'Categorie_Route',  
    'circ': 'Régime_Circulation',  
    'infra': 'Amenagement_Infrastructure',  
    'situ': 'Situation_Accident',  
* Créer la colonne 'coord' en combinant latitude et longitude
* Créer la colonne 'Métropole' en y précisant les villes des métropoles de Grenoble et Strasbourg
codes_insee_grenoble_metropole = [
    38057, 38059, 38071, 38068, 38111, 38126, 38150, 38151, 38158, 38169,
    38170, 38179, 38185, 38188, 38200, 38400, 38187, 38320, 38471, 38229,
    38236, 38254, 38255, 38270, 38278, 38279, 38281, 38304, 38328, 38327,
    38362, 38382, 38389, 38421, 38423, 38436, 38441, 38472, 38474, 38475,
    38485, 38486, 38524, 38529, 38530, 38533, 38538, 38545, 38562
]  
codes_insee_eurometropole_strasbourg = [
    67001, 67043, 67049, 67065, 67118, 67119, 67124, 67131, 67137, 67152,
    67180, 67204, 67210, 67218, 67267, 67268, 67290, 67300, 67348, 67365,
    67372, 67447, 67462, 67482, 67519, 67550, 67551, 67563, 67574, 67585,
    67605, 67606, 67613
]

* Calcul du nombre d'accidents par métropole
* Calcul du nombre d'accidents par métropole par types d'infrastructure
* Calcul du nombre d'accidents par métropole par situations lors de l'accident

# [Population des métropoles](https://github.com/rihabsaal/Projet_Open_Data_Accidentologie_Grenoble-Strasbourg/wiki/0_Fiche-de-maintenance#population-des-m%C3%A9tropoles)  
**Source:** [INSEE](https://www.data.gouv.fr/fr/datasets/accidents-de-velo/)  
Traitement appliqué : 
* 


# [Aménagement cyclable des métropoles](https://github.com/rihabsaal/Projet_Open_Data_Accidentologie_Grenoble-Strasbourg/wiki/0_Fiche-de-maintenance#am%C3%A9nagement-cyclable-des-m%C3%A9tropoles)  
**Source:** [Aménagement à Grenoble : site métropole grenoble Alpes](https://data.metropolegrenoble.fr/visualisation/table/?id=pistes_cyclables_de_la_metropole_de_grenoble)
Traitement appliqué : 
* 

 [Aménagement à Strasbourg: site métropole Strasbourg](https://data.strasbourg.eu/explore/dataset/amg_cycl_bnac/export/)   
Traitement appliqué : 
* Suppression des colonnes vides : 'id_osm','reseau_loc', 'nom_loc','num_iti', 'acces_ame', 'lumiere' ,'comm','regime_g','sens_g', 'largeur_g', 'local_g','local_d','d_service'
* Remplacer les valeurs null par le médian pour les colonnes : 'trafic_vit','largeur_d' ou par "Inconnu" pour les colonnes : 'regime_d','sens_d'
* Remplacer le nom des colonnes par des noms plus lisibles :   
'id_local': 'id',  
    'trafic_vit': 'vitesse_trafic',  
    'date_maj': 'date_mise_a_jour',  
    'code_com_d': 'code_commune_droite',  
    'ame_d': 'amenagement_droite',  
    'statut_d': 'statut_droite',  
    'regime_d': 'regime_droite',  
    'sens_d': 'sens_droite',  
    'largeur_d': 'largeur_droite',  
    'code_com_g': 'code_commune_gauche',  
    'ame_g': 'amenagement_gauche',  
    'statut_g': 'statut_gauche',  
    'source': 'source_donnee',  
    'project_c': 'projet',  
    'ref_geo': 'reference_geo',  
    'Geo Shape': 'forme_geometrique',  
    'geo_point_2d': 'coordonnees'  
*Changement du type de la colonne 'date_mise_a_jour' en datetime

# [Déplacement à vélo dans les métropoles](https://github.com/rihabsaal/Projet_Open_Data_Accidentologie_Grenoble-Strasbourg/wiki/0_Fiche-de-maintenance#d%C3%A9placement-%C3%A0-v%C3%A9lo-dans-les-m%C3%A9tropoles)  
**Source:** Ce fichier a été créé manuellement à partir des données disponibles sur le rapport[ CEREMA](https://www.cerema.fr/system/files/documents/2020/10/2020-10-13_grenoble-mple_obsmma.pdf) : https://www.cerema.fr/system/files/documents/2020/10/2020-10-13_grenoble-mple_obsmma.pdf
Ce fichier a été créé manuellement à partir des données disponibles sur le rapport[ ADEUS](https://www.adeus.org/wp-content/uploads/Rapport-ODM_2023.pdf) : https://www.adeus.org/wp-content/uploads/Rapport-ODM_2023.pdf
Traitement appliqué : 
-
-
-