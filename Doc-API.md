# lien 10.134.98.158/rest/

# restaurants/
## create.php (method POST)
### input
* nom : string
* lon (longitude) : float
* lat (latitude) : float
* livraison : boolean
* condition : string

### output
* message: string

# ecoles/
## create.php (method POST)
### input
* nom : string
* lon (longitude) : float
* lat (latitude) : float

### output
* message: string

# menus/
## create.php (method POST)
### input
* nom : string
* prix : int
* boisson : boolean
* composition : string
* idRestaurant : int

### output
* message: string