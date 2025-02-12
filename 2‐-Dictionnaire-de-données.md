# Accident de vélo

| Nom  | Signification | Commentaire sur les Données |
| :--------------- |:---------------| :-----|
Identifiant_Accident | L’identifiant de l’accident dans le BAAS | 2*10^11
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

# Population des villes
| Nom  | Signification | Commentaire sur les Données |
|-----|-----|----|
|Métropole|   
|Année|
|Population|


# Aménagement cyclable des villes
## Grenoble
| Nom  | Signification | Commentaire sur les Données |
|---|---|-----|
id|
coord|
annee_maj|
categorie|
geometrie|
longitude|
latitude|
code_postal|

## Strasbourg
| Nom  | Signification | Commentaire sur les Données |
|---|---|-----|
id
vitesse_trafic
date_mise_a_jour
code_commune_droite
amenagement_droite
statut_droite
regime_droite
sens_droite
largeur_droite
code_commune_gauche
amenagement_gauche
statut_gauche
source_donnee
projet
reference_geo
forme_geometrique
coordonnees
longitude
latitude
code_postal     
     
# Déplacement à vélo
## Grenoble

| Nom  | Signification | Commentaire sur les Données |
-- | -- | --
DEP |   |  
Annee |   |  
Nombre de deplacements en velo |   |  

## Strasbourg
| Nom  | Signification | Commentaire sur les Données |
-- | -- | --
DEP |   |  
Annee |   |  
Moyenne par jour |   |  
Estimation annuelle (365 jours) |   |  