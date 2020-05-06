## Gestion des erreurs : 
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
