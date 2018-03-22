
***
# lien 10.134.98.158/rest/

# restaurants/
## index.php (method GET)
### input
* no input
### output
* idRestaurant : int
* nomRestaurant : string
* longitudeRestaurant : double
* latitudeRestaurant : double
* siteWebRestaurant : string
* livraisonRestaurant : boolean
* conditionLivraisonRestaurant : string

## create.php (method POST)
### input
* nom : string
* lon (longitude) : float
* lat (latitude) : float
* livraison : boolean
* condition : string
### output
* message : string

# ecoles/
## index.php (method GET)
### input
* no inputs
### output
* idEcole : int
* nomEcole : string
* longitudeEcole : double
* latitudeEcole : double

## create.php (method POST)
### input
* nom : string
* lon (longitude) : float
* lat (latitude) : float
### output
* message : string

# menus/
## index.php (method GET)
### input
* no inputs
* (/?idRestaurant va retrouner les menus du restaurant. ex: /?2 va retourner les menus du restaurant avec l'id 2)
### output
* idMenu : int
* nomMenu : string
* prixMenu : double
* boissonCompriseMenu : boolean
* CompositionMenu : string
* idRestaurant : int

## create.php (method POST)
### input
* nom : string
* prix : int
* boisson : boolean
* composition : string
* idRestaurant : int

### output
* message : string

# livraison/
## index.php (method GET)
### input
* id (id du Restaurant) : int
### output
* livraisonRestaurant : boolean

# avis/
## create.php (method POST)
### input
* commentaireAvis : string
* noteQualiteAvis : double
* noteRapiditeAvis : double
* idRestaurant : int

### output
* no output

# site/
## index.php (method GET)
### input
* id (id du Restaurant) : int
### output
* siteWebRestaurant : string
***
