# Application interactive en ligne de commande - Août

## lien vidéo : 

https://ephec-my.sharepoint.com/:v:/g/personal/he201899_students_ephec_be/EXi4Mlzc1sZElfIZZM4d1ToBdU1KNw4Czrt59UUgx-Kslw

## Cahier des Charges

### 1. Présentation du client

M. Smithee travaille pour une entreprise de comptabilité en tant que gestionnaire informatique.
Le travail de M. Smithee  permet à ses client de déposer leurs factures justificatis sur un système de fichier en ligne.

### 2. Présentation du projet

M. Smithee aimerait automatiser son système afin simplifier la vie de ses employeurs. il souhaiterait qu'il y ai une application qui permettrait de monitorer/surveiller les différents fichiers de facturation afin de pouvoir en extraire plus facilement les différentes données. Ainsi ses employeurs pourront être notifiés des modifications et ajout sur ce système de fichier..


### 3. Objectif du client  
  
L'objectif est donc d'automatiser la lecture des fichiers, et de surveiller le contenu du répertoire où se situe les dits fichier.  Que ce soit la suppression, l'ajout, ou la modification de ses fichiers.

### 4. Intervenants  
Client et le préstataire est M. Smithee

### 5. Cible / Utilisateurs
Le logiciel est destiné à M. Smithee. Il sera le seul usager de cette application. 

### 6. Demandes fonctionnelles
* Extraction et stockage des métadonnées : Le script doit parcourir un répertoire et extraire les métadonnées de chaque fichier.  
* Surveillance des évènements : Surveiller le répertoire en question.  
* Interface utilisateur: interface en ligne de commande.  

### 7. Contraintes
* Langage de Développement : Le développement doit être réalisé en Python 3 pour garantir la compatibilité avec les préférences du client et faciliter la maintenance future.
* Code Source : Le code doit être conforme aux bonnes pratiques de développement, avec une documentation complète incluant des commentaires descriptifs, des spécifications des méthodes (pré/post conditions), et un guide de l'utilisateur.


### 8. Charte graphique / ergonomie

* Charte graphique : Aucune exigence spécifique en matière de design n’est requise.  
* Ergonomie : Une attention particulière doit être accordée à la simplicité et à l’efficacité de l’interface en ligne de commande. L’interface doit permettre une utilisation intuitive et une gestion facile des options et des arguments.


### 9. Planification
Le projet durera 1 semaine avec une démonstration de l'avancement tous les jours.


### 10. Prototype / MVP    
Première Itération (MVP): La première itération se concentrera sur le développement d'un script de base qui :   

* Parcourt un répertoire spécifié pour extraire et afficher les métadonnées des fichiers.  
* Surveille les événements de création, suppression et modification des fichiers dans ce répertoire.  
* Enregistre les événements dans un fichier de log.


***


