# Requêtes
## Requêtes GET

**Requête pour lister et filtrer les utilisateurs**

GET ```coachingproject.herokuapp.com/api/users/?keywords=example&coach=true&sport=4```

**Requête pour lister les relations de l'utilisateur connecté**

GET ```coachingproject.herokuapp.com/api/relations/```

**Requête pour lister les messages d'une relation (exemple de la relation dont l'id est 3)**

GET ```coachingproject.herokuapp.com/api/relations/3/messages/```

**Requête pour lister tous les messages de l'utilisateur connecté (mais pas besoin a priori)**

GET ```coachingproject.herokuapp.com/api/messages/```

**Requête pour lister les sports**

GET ```coachingproject.herokuapp.com/api/sports/```

**Requête pour lister les niveaux**

GET ```coachingproject.herokuapp.com/api/levels/```

**Requête pour lister et filter les groupes publics**

GET ```coachingproject.herokuapp.com/api/groups/?keywords=example&city=Lyon&sport=4```

**Requête pour lister les groupes de l'utilisateur connecté (publics + privés)**

GET ```coachingproject.herokuapp.com/api/groups/my_groups```

**Requête pour récupérer tous les membres d'un groupe**

GET ```coachingproject.herokuapp.com/api/groups/X/members```

**Requête pour récupérer tous les membres en attente de joindre un groupe**

GET ```coachingproject.herokuapp.com/api/groups/X/pending_members```

**Requête pour récupérer tous les messages d'un groupe**

GET ```coachingproject.herokuapp.com/api/groups/X/messages```

## Requêtes POST
**Requête pour créer un utilisateur**

POST ```coachingproject.herokuapp.com/auth/register/```
```json
{
   "username":"sims_user32",
   "email":"oss117@oss.com",
   "password":"sims_project",
   "displayName":"Noel Flantier",
   "birthdate":"1993-03-11",
   "city":"Lyon",
   "isCoach":"true",
   "description":"Sinon, y'a aussi les boules",
   "levels":[ 1, 2 ]
}
```

**Requête pour obtenir un token d'authentification**

POST ```coachingproject.herokuapp.com/auth/login/```

```json
{
"username":"YourUsername",
"password":"YourPassword"
}
```

**Requête pour créer un message**

POST ```coachingproject.herokuapp.com/api/messages/```

```json
{
"content":"Ceci est mon message",
"to_relation":"1",
"is_pinned":"False"
}
```
**Requête pour créer une relation**

POST ```coachingproject.herokuapp.com/api/relations/```
```json
{
"coach":"1",
"trainee":"2",
"sport":"1",
"comment":"Veux-tu être mon coach ?"
}
```

**Requêtes pour créer un groupe**

POST ```coachingproject.herokuapp.com/api/groups/```
```json
{
"sport":"2",
"name": "Groupe Numéro 1",
"description": "Le groupe des plus forts"
}
```

**Requêtes pour demander à joindre un groupe**

POST ```coachingproject.herokuapp.com/api/groups/X/join```avec X l'ID du groupe
```json
Pas de body
```

**Requêtes pour accepter/refuser les demandes à joindre un groupe**

POST ```coachingproject.herokuapp.com/api/groups/X/accept_join```avec X l'ID du groupe
```json
{
"users":[12,25],
"accepted":true
}
```

**Requêtes pour accepter/refuser une invitation à un groupe (Fait côté non-membre du groupe)**

POST ```coachingproject.herokuapp.com/api/groups/X/accept_invite```avec X l'ID du groupe
```json
{
"accepted":true
}
```

**Requêtes pour inviter des users à un groupe (Fait côté admin du groupe)**

POST ```coachingproject.herokuapp.com/api/groups/X/invite```avec X l'ID du groupe
```json
{
"users":[25,35]
}
```

## Requêtes PUT

**Requête pour mettre à jour le profil d'un utilisateur**

PUT ```coachingproject.herokuapp.com/api/users/1 (pour l'utilisateur 1)```
```json
{
"infoAChanger":"nouvelleValeur"
}
```

**Requête pour mettre à jour une relation**

PUT ```coachingproject.herokuapp.com/api/relations/1 (pour la relation 1)```
```json
{
"requestStatus":"True"
"active":"True"
}
```

# Modèles (Totalement pas à jour)

## UserProfile

**user** = utilisateur Django servant à l'authentification (contient username, email, mot de passe)

**displayName** = nom de l'utilisateur à afficher, maximum 50 caractères (required)

**birthdate** = date de naissance (jour/mois/année) utile pour calculer l'âge de l'utilisateur (optional)

**isCoach** = booléen égal à True si l'utilisateur accepte d'être coach (required)

**city** = ville de l'utilisateur sous forme d'une chaîne de 50 caractères maximum (optional)

**description** = texte décrivant l'utilisateur de 400 caractères maximum (optional)

**levels** = niveaux de l'utilisateur (dans les sports qu'il pratique), on indique leurs id lors de la création de l'utilisateur (required)

## Sport

**name** = nom du sport, maximum 50 caractères (required)

## Level

**title** = Désignation du niveau (nom officiel ou petit texte descriptif), maximum 100 caractères (required)

**rank** = entier positif indiquant le rang du niveau dans l'ensemble des niveau. 1 pour le niveau le plus fort, nbNiveau pour le niveau le plus faible.

**sport** = lien vers le sport concerné par ce niveau (on utilise l'id) (required)

## Relation
Envoyer une demande de coaching, c'est créer une relation qui peut ensuite être activée (demande accepté) ou désactivée (demande refusée, relation arrêtée)

**coach** = lien vers l'utilisateur qui coach (on utilise l'id) (required)

**trainee** = lien vers l'utilisateur qui est coaché (on utilise l'id) (required)

**requestStatus** = booléen pouvant prendre 3 valeurs (True, False et Null). True signifie que la relation a été acceptée, False qu'elle a été refusée ou arrêtée, Null qu'elle est en cours d'acceptation (optional, null par défaut)

**sport** = lien vers le sport pour lequel l'apprenti veut être coaché (on utilise l'id) (required)

**comment** = chaîne de 200 caractères maximum correspondant à un commentaire allant avec la demande de coaching (optional)

**date** =  date de la demande de relation (optional, date de la création de la relation par défaut)

## Message
**content** = texte du message

**from_user** = lien vers l'utilisateur qui poste le message (automatiquement l'utilisateur connecté)

**to_relation** = lien vers la relation dans laquelle on poste le message (on utilise l'id) (required)

**time** = moment auquel le message est posté, automatiquement mis à lors de la création du message

**is_pinned** = booléen égal à True si le message a été épinglé dans les favoris, False sinon