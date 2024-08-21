Nous allons développer une application mobile en utilisant le framework  « React Native » qui comprendra les fonctionnalités suivantes. 

### Création d’un compte utilisateur et login. 
- Utiliser l’outil d’authentification de Firebase pour mettre en place un moyen de connexion sur notre application.

### Ajout d’un voyage. 
- Date de départ.
- Date de retour.
- Lieu du voyage. 
- Permettre à l’utilisateur de sélectionner intuitivement sa destination. 

### Ajout de photos et de texte pour décrire le voyage.
- Possibilité de faire des albums journaliers

### Sauvegarder les voyages avec photo et texte dans une base de données.
- Uploader le contenu choisis par l’utilisateur sur la base de données Firebase. 

### Suppression de photo, de texte ou de voyage. 
- Supprimer le contenu choisis de la base de données.

### Possibilité d’ajouter des personnes au voyage pour ajouter du contenu.
- Création d’un album collaboratif permettant aux personnes ayant les droits d’ajouter des photos et des textes.

### Possibilité d’ajouter des personnes au voyage pour consulter le contenu.
- Permet aux personnes ayant les droits de consulter l’album du voyage sans le modifier

### Possibilité de noté sur une carte du monde les pays visités.  
- Les pays non visités en gris et les pays visités colorés. 

## Technologies
Nous allons utiliser React Native (en JavaScript) pour pouvoir proposer l'application sur Android et iOS avec la même base de code.
En ce qui concerne le stockage des données et la gestion des utilisateurs, nous allons utiliser Firebase, qui est un service de Google, pour des raisons de simplicité (l'outil propose un SDK pour React Native qui est abouti) et de sécurité. De plus, ce service est gratuit lors du développement de notre application.