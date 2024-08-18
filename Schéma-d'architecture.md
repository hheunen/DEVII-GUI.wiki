# Schéma d'architecture

![image](https://github.com/user-attachments/assets/5ac63f77-0600-4f51-b03b-9f7714cb1efd)

Ce schéma visualise le réseau privée qui pourra être implémenter dans le projet. Une base de donnée sera utiliser pour conserver et stocker les données enregistrées. Elle permettra de rendre le système de fichier et de données indépendant de la machine utilisateur.

Nous avons donc deux représentation ci-dessus:
* la machine utilisateur (ordinateur ou laptop)
* la base de donnée (qui n'est accessible qu'à partir du réseau privée)

L'application installée envoie des requêtes à la base de données pour y mettre et y retirer des informations.