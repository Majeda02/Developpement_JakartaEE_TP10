# "# Developpement_JakartaEE_TP10" 
### Objectif
Ce TP vise à remplacer l’authentification en mémoire utilisée dans les TP précédents par une authentification basée sur base de données.
Il permet de :
* créer une base MySQL contenant des utilisateurs et des rôles,
* configurer Spring Data JPA pour accéder à ces données,
* utiliser un UserDetailsService personnalisé pour charger les utilisateurs depuis la base,
* et sécuriser les mots de passe à l’aide de BCrypt, un algorithme de hachage robuste.
L’enjeu est de rendre le système d’authentification persistant, réaliste et sécurisé, comme dans une application de production.

### Création du projet 
<img width="959" height="482" alt="Creation du projet" src="https://github.com/user-attachments/assets/df704b0f-d668-4edf-bc89-9ce936ef08c8" />

### Création de DATABASE
<img width="959" height="478" alt="Creation d DB" src="https://github.com/user-attachments/assets/1b8b01aa-6827-42d9-9c62-4a8841483cbb" />
<img width="959" height="481" alt="Creation d DB2" src="https://github.com/user-attachments/assets/585cdcef-a690-448b-9677-deaa77e8d5ba" />

#### Exécution
<img width="959" height="500" alt="Execution 1" src="https://github.com/user-attachments/assets/be1c51c6-b593-43bd-bd40-1f4230ca7569" />

##### Table User
<img width="959" height="476" alt="TableUser" src="https://github.com/user-attachments/assets/4911f783-a457-4f2c-8471-940b1830483f" />

##### Table Role
<img width="959" height="478" alt="TableRole" src="https://github.com/user-attachments/assets/248e1ec4-5253-4409-a73d-c0de993f3329" />

##### Table RoleUser
<img width="959" height="473" alt="TableRoleUser" src="https://github.com/user-attachments/assets/0d866146-03b7-48be-be18-81e0ea51c83d" />

##### Admin dashboard
<img width="959" height="482" alt="Connecter tantqueAdmin" src="https://github.com/user-attachments/assets/7bbf811f-1f18-497f-a37e-f8fce070c92c" />
<img width="959" height="473" alt="adminDashboard" src="https://github.com/user-attachments/assets/1e41034b-80d0-4828-9932-1a6a7b9ef64d" />

##### User dashboard
<img width="959" height="475" alt="Connecter tantqueUser" src="https://github.com/user-attachments/assets/a906abb5-88a7-4aa4-a126-2be6bc9355ff" />
<img width="959" height="461" alt="UserDashboard" src="https://github.com/user-attachments/assets/4cad53d5-77ee-42be-900f-2124107c701a" />








