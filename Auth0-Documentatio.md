![url](https://lh3.googleusercontent.com/Je0zY-Q3QMLPdI4dK2VzWixyzv3nH93Yl0gs09A_9xdIGBbLeD0-rjbmNpjnY786Xp6gIsejoSTsBpv44QAtSx-mS8_GbNdxHzqKem1fIO5ug92Uz6rBb7lw4KwZl-h_3q0JrdIx)
#  Documentation du service d’authentification Auth0

![url](https://lh6.googleusercontent.com/Re0T8_TADiieoQxxMQln_Z5FPV3aDseryqyqdRlSDQGruydqkf_B1drKLgw3FiPDmVONF5mjWaCSdHRXYg8174PGHDvxXk0nDLHOCTjZo0kuA6D7UxraGWAnjVykkew51HIWw2nK)


1.  *Objectifs du document*

Ce document a pour but de décrire l’implémentation du service Auth0 effectuée
dans le cadre du projet Formaviz afin de permettre une utilisation simple et
rapide de ce dernier.

Il présente entre autres les grandes lignes de ce dernier, mais également
l’implémentation mise en place par l’équipe Front du projet afin que chaque
utilisateur puisse manipuler le service de manière optimale.

2.  *Présentation du service Auth0*

Auth0 est une API qui procure un système d’authentification et de gestion
d’autorisations de manière universelle pour toutes sortes de plateformes (web,
mobile…).

Concrètement cela vous permet l’accès aux applicatifs Formaviz de manière
sécurisée, auth0 fourni un service SAAS d’authentification fonctionnant avec des
tokens.

3.  *Paramétrage*

Copier-coller dans le fichier **.env** cette configuration  :
```
AUTH0_CLIENT_ID     = <https://formavizz.eu.auth0.com/>

AUTH0_DOMAIN        = 4Ch1ywiJmZ42syAIdzjWyPwRkxhlqOs2

AUTH0_CLIENT_SECRET =  ?YOUR_CLIENT_SECRET?
```
*Les étapes de fonctionnement d’un processus classique Auth0 sont :*

-   Nous vous attribuons un **Client ID** :

    -   <https://formavizz.eu.auth0.com/>

-   Une **API Key** qui vous servira pour utiliser le service :

    -   4Ch1ywiJmZ42syAIdzjWyPwRkxhlqOs2   

-   Vous dialoguez avec l’API grâce au **Token** d’accès et les services décrits
    dans la suivante

4.  *Les services disponibles*

La méthode **Login** :

-   *function login (email, password, callback)*

    -   En entrée :

        -   Un email

        -   Un password

    -   Retourne un jeton d’authentification JWT

La méthode **Create** :

-   *      function  create (email, password, callback)  *

    -   En entrée un user à créer avec les champs :

        -   Un email (obligatoire)

        -   Un password (obligatoire)

    -   Retourne un jeton d’authentification

La méthode **Verify** :

-         * function verify (email, callback)  *

    -   En entrée :

        -   Un email

    -   Retourne un boolean

La méthode **Change Password** :

-          * function changePassword (email, newPassword, callback)*

    -   En entrée :

        -   Un email   

        -   Un mot de passe

    -   Retourne le profil de l’utilisateur     

La méthode **GetUser** :

-   *function getByEmail ( email, callback)*

    -   En entrée :

        -   Un email  

    -   Retourne le profil de l’utilisateur     

La méthode **Delete** :

-   *function remove (id, callback)*

    -   En entrée :

        -    Un identifiant d’utilisateur

    -   Retourne null en cas de succès

5.  *Rappel des rôles utilisateurs*

On identifie 4 rôles possibles à définir pour un utilisateur de la plateforme
Formaviz :

-   Évaluateur : étudiants ou anciens étudiants pouvant réaliser une évaluation

-   Prospect : futurs étudiants, en recherche de sa formation

-   Personnel : personnels des établissements supérieurs, dans le MVP ce sont
    des personnes physiques, en version cible ils pourront également être des
    personnes morales (un compte par établissement).

-   Administrateur : personnel de formaviz.io

Ces rôles sont à transmettre à l’API en format JSON :

![https://lh5.googleusercontent.com/gJj1KP-BkKUlRjsjyywO7S44HWiXkvNzr1KBhgB13L_DgjV-WU25ND8iyIY3Gu9aTy4cNItqeFu02vytKuVClz3MGvBk83QwkLWhGk6Emev-CQNlB03LDPCZuAbISzFuxpB54mUY](media/0fe2c106c03f593c5c17ddfc2fa604b6.png)

6.  *Les niveaux de sécurité adoptés*

Dans le cadre des gestions des mots de passe, trois niveaux de sécurité ont été
mis en place  :

![https://lh6.googleusercontent.com/7iRv1YKM0Vp5BvtL9Z33tikdR3x7lVZ0fa3WFpicNl7GkoYuy46DZZD5gw6KCoYwXZQSejNIRINi_7eVuOrGp3h5Vt9Hue-s2czPPs4C0JxQslBsYHU-rgSPdqGg7xN1dznUgxEE](media/c37ccfb16974650c2a1259b7eef8c610.png)

Nous avons également limité le nombre des mots de passe réutilisable en
historisant les 5 derniers mots de passe renseignés par utilisateur.

*Exemple de mot de passe valide (ne pas réutiliser) :*           \*8ctOGone\#

![](media/57770d8e683ef439a853501d25ac919c.png)

7.  *Liens utiles*

*Exemple d’implémentation :*

<https://auth0.com/docs/api/management/v2/get-access-tokens-for-production>

*Création/suppression de user :*

<https://auth0.com/docs/api/management/v2/changes>

*Documentation selon la technologie que vous utilisez :*

*https://auth0.com/docs/quickstart/webapp*
