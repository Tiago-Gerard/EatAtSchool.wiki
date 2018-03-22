# lien 10.134.98.158/rest/

# restaurants/
## index.php (pas besoin de le mettre) (method GET)
### input
* no inputs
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
## index.php (pas besoin de le mettre) (method GET)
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
## index.php (pas besoin de le mettre) (method GET)
### input
* no inputs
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
## index.php (pas besoin de le mettre) (method GET)
### input
* id (id du Restaurant) : int
### output
* livraisonRestaurant : boolean

# avis/
## create.php (pas besoin de le mettre)
### input
* commentaireAvis : string
* noteQualiteAvis : double
* noteRapiditeAvis : double
* idRestaurant : int

### output
* no output

# site/
## index.php (pas besoin de le mettre) (method GET)
### input
* id (id du Restaurant) : int
### output
* siteWebRestaurant : string