**Adresse du serveur : https://coachingproject.herokuapp.com/api/**

# Utilisateurs
**https://coachingproject.herokuapp.com/api/users**

* _user :_ lien vers l'utilisateur Django contenant les infos confidentielles (adresse mail, mot de passe, nom d'utilisateur pour la connexion...) (required)

* _displayName :_ nom d'affichage, maximum 50 caractères (required)

* _birthdate :_ date de naissance (peut être nulle)

* _isCoach :_ booléen égal à True si l'utilisateur accepte d'être coach, False sinon (required)

* _city :_ chaîne de 50 caractères max indiquant la ville de l'utilisateur (peut être nul)

* _description :_ texte de maximum 400 caractères décrivant l'utilisateur (peut être nul)

* _levels :_ lien  vers les niveaux de l'utilisateur (un niveau par sport)





