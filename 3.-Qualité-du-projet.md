# Gestion de projet
## Pilotage
L’équipe a mis en place une organisation structurée. Thomas et Christopher se sont occupés de la mise en place du back-end. Nicolas s’est chargé de la partie hébergement. Arthur s’est occupé de la mise en place des composants front de connexion/inscription. Afin de rester coordonnée tout au long du projet, l’équipe a mis en place un weekly meeting afin de suivre l'avancement du projet et les différents points de blocages qui ont pu se présenter. Concernant la communication, notre équipe a utilisé Messenger car nous y sommes habitués et cet outil permet une meilleure réactivité car nous sommes notifiés rapidement sur notre téléphone si un membre de l’équipe a une question et est dans le besoin.

## Gestion des risques
Afin de gérer au mieux les risques en termes de sécurité des données des utilisateurs de la solution, l’équipe a fait le choix d’utiliser des méthodes à la pointe de la sécurité d’aujourd’hui comme celles décrites ci-dessous : 
* Mise en place d’un cryptage du mot de passe avec l’algorithme BCRYPT en base de données (ce mot de passe n’est jamais communiqué via notre API)
* Utilisation d’un JWT pour l'autorisation et l’accès à des routes selon des rôles spécifiques
* Emploi de l’algorithme HS256 pour la signature du token avec une clé secrète
élaboration de middlewares permettant de sécuriser les routes suivantes : 
** Modification ou suppression d’un utilisateur uniquement pour les administrateurs
** Demande d'élévation de droit uniquement pour l’utilisateur authentifié afin d’éviter qu’une demande soit faite pour un utilisateur alors qu’il ne le souhaite pas
** Approbation ou non d’une demande d'élévation de droit uniquement par un administrateur

# Réalisation logicielle
## Typage
L’utilisation de ReasonML a permis un typage fort de nos variables permettant ainsi une sécurité et une qualité accrue du code et donc de l’application. Pour notre partie, gestion des utilisateurs et élévation des droits, c’est un plus énorme pour la qualité du SI qui pourrait aller jusqu’à répondre à des exigences du domaine bancaire.  

## Tests d’acceptations
Afin de mettre en place les test d’acceptations, l’équipe a analysé ce qui allait être utilisé par les autres équipes. De cette façon, une liste de tests d’acceptations a pu être mis en place et envoyé à chacune des équipes qui a validé ou non si notre service répondait à leur besoin.  
  
Voici une liste regroupant l’ensemble des tests d’acceptations :
* Inscription d’un utilisateur en utilisant le composant front fourni : 2
* Inscription d’un utilisateur en utilisant l’API fournie : 2,4
* Connexion d’un utilisateur en utilisant le composant front fourni : 2
* Connexion d’un utilisateur en utilisant l’API fournie et récupération d’un token valide pour une durée de 3 jours : 2,4
* Prise en compte d’une demande d'élévation de droits d’un utilisateur suite à la vérification de son token via l’API fournie : 2
* Approbation ou non d’une demande d’un utilisateur concernant une élévation de droits suite à la vérification que ce soit bien un administrateur, toujours via l’API fournie : 2
* Récupération des demandes d'élévation de droits non traités pour un administrateur via l’API fournie : 2
* Réception du message RabbitMQ concernant la création d’un utilisateur : 5
* Réception du message RabbitMQ concernant la demande d’élévation de privilège : 5
* Réception du message RabbitMQ concernant l’approbation d’une élévation de privilège par un administrateur : 5
* Vérification de la validité du token en utilisant une route fournie par notre API : 2  
  
_à la fin de chaque ligne, le ou les numéros correspondent aux équipes concernées par le test d'acceptation_

## La gestion des erreurs dans notre API 
1/ La création d’un utilisateur :  
Si l’email est déjà utilisé, renvoie une erreur.  
Si le pseudo est déjà utilisé, renvoie une erreur.  
Le rôle nouveau est par défaut attribué à nouvel utilisateur.
  
2/ La route pour se connecter et qui renvoie le user:  
RAS  
  
3/ La création d’une demande d'élévation de droit :  
L’utilisateur faisant la demande sera automatiquement la personne concerné par la demande.  
La demande ne peut concerner qu’une demande pour être Étudiant ou Professeur. Si un autre rôle est renseigné, une erreur est renvoyée.
  
4/ L’approbation ou non d’une demande d’élévation de droit :  
Si ce n’est pas un administrateur qui veut approuver la demande, une erreur est renvoyée.  
  
5/ La validité d’un token :  
Pas de cas d’erreur à déplorer car renvoie simplement oui ou non.  

6/ La récupération des demandes d'élévation de droits non traités (en tant qu’admin) :  
Pas de cas d’erreur à déplorer car fait seulement un read en base de données.  
  
7/ La récupération des demandes d'élévation de droits traités (en tant qu’admin) :  
Pas de cas d’erreur à déplorer car fait seulement un read en base de données.  
  

# Intégration
## Tests d'intégration
Les tests d’intégration ont eu une importance capitale dans l’élaboration de notre service afin de valider sa mise en production. En effet, il est primordial d’avoir un système qui est était testé sur une base simulée de donnée. En ayant procéder à ces tests, nous avons pu vérifier et prouver que notre API répondait convenablement aux exigences fixées par la DSI. Ces tests ont été élaboré via Postman et la collection est disponible dans le projet.

## Documentations d'API
Une documentation concernant l’API a été écrite dans le document en lien ci-dessous :  https://docs.google.com/document/d/1RtXP-iGbC9m0RPIqnh8qYKQEo2ZkFY4743cshe6VAck/edit  

## Documentation d'intégration de composants
### Présentation et intégration du composant
Un composant ReasonReact a été développé dans le but d’être fourni à l’équipe Front-End pour qu’ils puissent l’intégrer au reste de la solution de façon simple.

Dans un souci de simplicité nous avons opté pour une intégration basique en donnant accès au code source directement depuis notre dépôt github (https://github.com/ArthurOlivierPerso/form_authent) afin que l’équipe Front-End puisse récupérer le code ReasonReact et l’insérer directement dans leur projet.

Toujours dans cette optique de rendre la tâche plus simple pour l’intégration de notre composant nous avons fait le choix de centraliser toute la logique de notre composant dans un unique fichier “.re”.

Pour intégrer le composant dans un projet ReasonReact il faut toutefois faire attention d’avoir installer préalablement en dépendance bs-fetch et bs-json qui permettent de réaliser des appels API et de décoder les réponses de notre API.
package.json:
IMAGE
bsconfig.json:
IMAGE
### Documentation fonctionnelle
Notre composant présente donc une double fonctionnalité, premièrement il permet l’authentification d’un utilisateur préalablement inscrit :
IMAGE
Et il permet également l'inscription d’un nouveau profil : 
IMAGE
Pour cette inscription nous avons choisi de ne  pas préciser le rôle de l’utilisateur et d’attribuer par défaut un rôle “Nouveau” à sa création. Nous avons également choisi de rediriger l’utilisateur vers le formulaire de connexion quand sa création de compte est terminée.  

Ces deux formulaires nécessitent d’avoir tous leurs champs remplis afin de pouvoir valider et une gestion d’erreur est présente affichant un message quand le serveur retourne un code d’erreur.  

Lors de la connexion d’un utilisateur, si celle ci est validée par l’utilisateur alors son token est stocké dans le localstorage de cette forme : 
IMAGE

### Documentation technique
Comme expliqué dans la partie précédente notre composant est chargé de remplir deux fonctionnalité, c’est pourquoi nous avons choisi de créer deux formulaires directement dans le code et par le biais d’un booléen dans  notre state nous pouvons changer le formulaire qu’on souhaite afficher à l’utilisateur.
IMAGE  
Chacun des champs du formulaire est directement bindé à un champ dans le state afin d’avoir en permanence accès à ceux que l’utilisateur renseigne.
IMAGE  
Comme vous pouvez le remarquer dans ce state un gestion d’erreur est disponible.

En effet lors de notre appel vers l’API nous venons set le state si la Promise passe dans le catch et un message  vient s’afficher à l’utilisateur pour lui expliquer qu’il y a eu un problème.
IMAGE 
IMAGE  
Enfin, pour la partie “design” nous avons opté pour l’ajout de Bootstrap afin de rendre un composant propre sans investir trop de ressources sur cet aspect qui n’était pas prioritaire selon nous. Pour récupérer le même rendu visuel lors de l’intégration du composant dans une application ReasonReact il faudra donc ajouter les balises Bootstrap au fichier index.html.

# Exploitation
## CI/CD
en cours.
## PaaS
en cours.
## Environnement immuable
en cours.
## Tests
en cours.



