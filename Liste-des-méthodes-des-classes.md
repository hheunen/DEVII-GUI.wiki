# Méthodes utilisées

***

## Spécification de la classe MainApp
###  build (self)
Nous permet d'initialiser et construire l'interface graphique.   
PRE: -   
POST: Permet d'ajouter de nouveaux écrans qui correspondes à des classes **Screen** spécifiques. Elle retourne l'objet contenant le _screen manager_ personnaliser et charger de controller les différents écrans.

## Spécification de la classe Animal
###  __ str__ (self)
Nous permet de surcharger les méthodes permettant de lire l'objet (ex. `print()`).
PRE: -   
POST: Renvoie un string personnaliser indiquant les données spécifique de l'objet 'Animal' concerner.

###  ajouter_soin (self, soin: **Soin**)
Elle sert à rajouter de nouveaux objets 'Soin' à l'attribut d'instance `self.soins`.
PRE: -   
POST: Ajoute de nouveaux objets 'Soin' à la variable d'instance concernant puis écrit en console l'objet.

###  **GETTER** pseudo (self)
Elles nous permet de récupérer le pseudo/nom de l'animal.  
PRE: -   
POST: Retourne un string comprenant le nom del animal stocker dans l'attribut d'instance concerné.

###  **SETTER** pseudo (self, new_nom)
Permet de modifier le pseudo où nom de l'animal.
PRE: -   
POST: Reçoit en paramètre un nouveau nom et l'attribue à la variable correspondante.