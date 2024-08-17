# Explication du code

Notre code a pour objectif de lire un répertoire et d'en stocker les métadonnées des fichiers dans un fichier csv. De plus il conserve un historique des changements sur les fichier effectué dans le dit répertoire dans un fichier log.

Notre code a 2 commandes possible : 
* --reboot "pathname"
* --dir "pathname"

## reboot

Cette commande permet de lire le répertoire en pathname et de stocker toutes les datas actuelles dans le fichier csv.
Le code va instancier un objet CSVManager avec le chemin du fichier CSV. Si le fichier CSV existe, il est supprimé. Puis un nouveau fichier CSV est créé.
Le code parcours ensuite le répertoire et pour chaque fichier trouvé dans le répertoire celui-ci en extrait les metadonnées en utilisant la classe Metadata. 
Une fois ces Metadonnées extraites, celles-ci sont ajoutés au fichier CSV.

## Dir

Cette commande permet de surveiller le répertoire en pathname et de stocker tout changement effectués dans les fichiers CSV et Log.
Pour ce faire le code utilise un objet WatchdogHandler qui va surveiller tout modification dans le répertoire. 
S'il y a une suppression, un ajout ou une modification d'un fichier le code va traiter ces évenements et appeler la méthode correspondante de traitement de données de la classe CSVManger.
Ainsi cela modifiera correctement le fichier CSV. 

## Autres informations 

### Logging

Le logging est gérer par les méthodes de CSVManager.
Lorsqu'une de ses modes est appelée en plus du traitement CSV, il y a un message de log qui est généré.

### Repetory

Cette classe avait été utilisée au début du code afin de pouvoir stocker la liste des fichiers d'un dossier précis. 
Elle est désormais obsolète car nous avons procédé autrement. Nous l'avons conservé dans le code dans un dossier 'Classe obselète'. 
Car elle pourrait peut-être utilisée dans l'idée d'améliorer l'application.


