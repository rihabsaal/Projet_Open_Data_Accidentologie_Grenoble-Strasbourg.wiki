# Accident de vélo

| Nom  | Signification | Commentaire sur les Données |
| :--------------- |:---------------| :-----|
Identifiant_Accident|L’identifiant de l’accident dans le BAAS|2*10^11
date | la date de l’accident | Entre le 04/01/2005 et 28/12/2021
Annee_Accident | l’année de l’accident | Entre 2005 et 2021
Mois_Accident | le mois de l’accident | de 1 à 12
Jour_Accident | le jour de l’accident | de 1 à 31
Heure_Minutes_Accident | l’heure de l’accident |  
Departement | Le Code INSEE du département dans lequel s’est déroulé l’accident. |  
Commune | Le Code INSEE de la ville dans laquel s’est déroulé l’accident. |  
Latitude | La latitude de l’accident |  
Longitude | La Longitude  de l’accident |  
Localisation | Si l’accident s’est déroulé en agglomération ou hors agglomération | ‘En agglomération’, ‘Hors agglomération’
Intersection | Si l’accident s’est déroulé Hors intersection, ou dans une intersection | 'Hors intersection', 'Intersection en T', 'Intersection en X',       'Intersection à plus de 4 branches', 'Giratoire',       'Autre intersection', 'Place', 'Intersection en Y',       'Passage à niveau'
Categorie_Route | Le type de route sur lequel l’accident, s’est déroulé : | 'Route Départementale', 'Voie Communales', 'Route nationale','Autre', 'Parc de stationnement', 'Autoroute','Hors réseau public', 'Routes de métropole urbaine'
Régime_Circulation | Le type de circulation de la route sur lequel l’accident, s’est déroulé | 'Bidirectionnelle', 'A chaussées séparées', 'A sens unique','Voies d’affectation variable', nan
Amenagement_Infrastructure |   | 'Aucun', 'Carrefour aménagé', 'Zone piétonne', 'Pont - autopont','Voie ferrée', 'Souterrain - tunnel', 'Bretelle d’échangeur', nan,'Autres', 'Chantier'
Situation_Accident |   | 'Sur chaussée', 'Sur piste cyclable', 'Sur trottoir', 'Aucun','Sur bande d’arrêt d’urgence', 'Sur accotement', nan, 'Autres','Sur autre voie spéciale'
coord | Les coordonnées de l’accident | concaténation des colonnes Longitude-Latitude Sous la forme
Métropole | à quel métropole appartient la ville | 'Grenoble', 'Autre', 'Strasbourg'



# Aménagement cyclable des villes
## Grenoble
| Nom  | Signification | Commentaire sur les Données |
|---|---|-----|
id| identifiant de l'aménagement| 
coord| coordonées de l'aménagement |
annee_maj| Année de mise à jour|
categorie| Type de voies |'chronovelo', 'voieverte', 'veloamenage', 'velononamenage','velodifficile'
geometrie| forme géométrique de l'aménagement | exemple : ligne
longitude| longitudinales de l'aménagement |
latitude|latitudes de l'aménagement |
code_postal| numéro du département où se trouve l'aménagement |38

## Strasbourg
| Nom  | Signification | Commentaire sur les Données |
|---|---|-----|
id | identifiant de l'aménagement
vitesse_trafic | vitesse sur cet aménagement
date_mise_a_jour | date de mise à jour 
code_commune_droite | code de la ville où se trouve l'aménagement
amenagement_droite | type d'aménagement 
statut_droite | L'utilisation de la voie ou non| 'EN SERVICE'
regime_droite | Zone spéciale | 'Inconnu', 'ZONE 30', 'ZONE DE RENCONTRE', 'ZONE PIETONNE','AIRE PIETONNE'
sens_droite|sens de l'aménagement|'UNIDIRECTIONNEL', 'BIDIRECTIONNEL', 'Inconnu'
largeur_droite|Largeur de la voie (en m)
code_commune_gauche|code de la ville où se trouve l'aménagement
amenagement_gauche|type d'aménagement
statut_gauche|L'utilisation de la voie ou non| 'EN SERVICE'
source_donnee|la source de la donnée
projet|projet à l'origine de l'aménagement
reference_geo|la référence géométrique utilisée
forme_geometrique |les coordonnées des formes gémétriques
coordonnees|coordonnées de l'aménagement
longitude |longitudes de l'aménagement|
latitude|latitudes de l'aménagement|
code_postal|numéro du département où se trouve l'aménagement| 67
     
# Déplacement à vélo
## Grenoble

| Nom  | Signification | Commentaire sur les Données |
-- | -- | --
DEP | Numéro de département  | 38  
Annee |  Année  |  
Nombre de deplacements en velo | Nombre de déplacements à vélo à l'année t  |  

## Strasbourg
| Nom  | Signification | Commentaire sur les Données |
-- | -- | --
DEP | Le département  |  67
Annee | Année  |  
Moyenne par jour |  Moyenne quotidienne |  
Estimation annuelle (365 jours) | Une estimation du Nombre de déplacements à vélo à l'année t  |  = Moyenne par jour * 365