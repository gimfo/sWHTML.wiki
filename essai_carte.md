 Fiabilité Expérimentale

# Labview

## Mode Opératoire

### Créer un tableau de constante

### 
 **6001** .Initialiser un tableau de taille n
avec une même valeur constante

### Construire un graphe XY

## Sous-Vi

### Calcul des limites d'intervalle à partir des centres

### Générer un tableau à partir d'une valeur initiale et d'un pas constant (Série arithmétique)

## Analyse

### Boucle For : pour une itération i, traitement (valeur de rang i, valeur de rang i-1) --> Registre à décalage

### Boucle For : Traitements utilisant la rétroaction

# Collecte des données.

Sur quoi Les observations portent-elles ?

## Composant non réparable

## Equipement réparable

# Mise en Forme des données

## N petit

### Ordonner les ttf ou tbf en ordre croissant.

### Ajouter une ligne pour t=0

### Tableau t=Ttf ou tbf

### Créer un tableau dN initialisé à 1 sauf dN(t=0)=0

## N Grand (>50)

### Regrouper les Ttf en classes

#### Nombre de classes (nc)

#### Chaque classe est identifiée par son centre tc et ses bornes Tmin-TMax

#### On recense le nombre de ttf ou tbf (dN) inclus dans chaque classe

### Classes de longueurs fixes

#### Oui

##### Le pas constant est dt

##### Générer les tableaux avec un pas dt

###### Labview

####### Tableau tc de taille Nc

####### Tableau t de taille Nc+1

###### Tableur

####### On a 3 colonnes Tc, Tmin et Tmax avec Nc lignes de données

#### Non

##### Saisir les Tc Manuellement en ajoutant 0 en premier

##### Calculer les limites Tmin et Tmax

### Tableau DN couplé à Tc

# Densité de proba f (t)

## Graphe

### Avec Classes :Graphe XY : Couples (Tc,f)

# Survivants N(t)

# Fct de répartition des déf. F --> R(t)

## Graphe XY : Couples (t,R)

# Taux de défaillance l(t)

## Graphe XY

### Avec Classes : Couples (tc, La(tc))

### Sinon Graphe XY : Couples (t,La(t))

# Tableur

## Série de données arithmétique

## Formule simple

## Graphe XY

