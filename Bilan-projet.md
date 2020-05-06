Afin de garantir que rien n’a été mis de côté, l’équipe a pris soin de rassembler l’ensemble des objectifs liés au périmètre qui lui a été confié. Ces objectifs sont aussi précis que faire se peut et permettent d’avoir un visuel global des différentes couches qui ont permis d’aboutir à la solution souhaitée par la DSI.

Nos objectifs : 
* Création du premier administrateur en base avec un email, pseudo et mdp spécifique
* Création d'un utilisateur de chaque type de rôle afin de faciliter le travail de certains groupes
* Création d’un compte utilisateur
* Connexion via identifiant et mot de passe utilisateur
* Renvoie d’un token JWT lors de la connexion
* Gestion de la demande d’élévation de privilège : “Story 3 : En tant que « nouveau », je peux demander une élévation de privilège afin de devenir « étudiant » ou « professeur »”
* Gestion de l’approbation ou non par un administrateur (sécurité) d’une demande d’élévation de privilège
* Route permettant d’accéder aux demandes d’élévation de privilège non traités 
* Route permettant de demander la validité d’un token utilisateur
* Le token est signé et expire à sa date d’émission + 3 jours
* Le secret JWT peut être partagé avec les backend le nécessitant tant qu’ils sont hébergé sur le même compte clever-cloud grâce à un add on « Configuration provider »
* Le token JWT doit être signé avec l’algorithme HS256
* Fournir un composant Reason React au projet Front-End pour la connexion / inscription
* Documentation relative à l’intégration du composant Reason React fourni au projet Front-End pour la connexion / inscription
* Envoyer un événement sur le channel RabbitMQ “account” lors de la création d’un utilisateur
* Envoyer un événement sur le channel RabbitMQ “account” lors de la demande d’élévation de privilège par un utilisateur
* Envoyer un événement sur le channel RabbitMQ “account” lors de l’approbation (uniquement) d’une demande d’élévation de privilège 
* Mettre en place une documentation de notre API avec des exemples d’utilisations
* Mise en place de la CI/CD
* Tests sur la CI/CD 
* Tests d’intégrations sur le Back-end
* Élaboration des tests d’acceptations
* Validation des tests d’acceptations

**L'ensemble des objectifs ont été atteints.**