Les choses mises en place :

Une architecture en 3 couches :
- REST : partie exposé a l'exterieur, elle porte les objets de type ContactV1 et ContactRequestV1, des règles simples peuvent y être appliqué. (Ex : des attributs mandatory, ou des Regex sur des attributs …)
- SERVICE : partie applicative, la ou les différentes règles metier complexes sont misent en place.
- DATA : partie dédié a l’échange avec la base de donnée. (Aucune complexité dans cette couche)

Chaque objet possède une structure différente en fonction de son besoin et en fonction de la couche architecturale qui l’utilise. 
Ex, un contact a :
-  ContactV1 qui est le type de retour de l’api en V1, soit l’objet complet exposé aux applications qui viendront potentiellement consommer l’API.
- CreateContactRequestV1 qui est un objet d’entrée de l’API, il est simplifié afin de ne pas donner aux applis externes qui viennent consommer l’API la main sur l’ID de l’objet et ses Skills.
- Contact (on l’appel souvent ContactEntity) qui est l’objet stocké en BDD, il n’est pas forcement identique a l’objet exposé dans la couche REST, pour illustrer l’exemple, j’ai choisi de ne pas stocker le « fullname » en BDD, mais de concaténer le champs fullname lors du mapping qui retourne vers la couche REST. 

Les Objets ContactV1 et CreateContactRequestV1, sont mis dans un projet a part, et devraient être idéalement mis dans un package Nuget versioné, afin que n’importe quelle Application de l’entreprise puisse facilement récupérer sa structure. L’objet Contact lui n’est pas exposé car des règles métiers peuvent l’affecter lors du passage des couches REST aux couches DATA.

Les Objets comme CreateContactRequest servent a propager plus facilement de la couche REST a la couche SERVICE

Utilisation d’un automapper pour éviter a passer les attributs 1 a 1.

Methodes du swagger documentés (la génération se fait automatiquement en fonction des commentaires mis dans les méthodes).

Une base de donnée UseInMemoryDatabase, donc vidé a chaque démarrage de l’application.

Ajout de Règles de validation sur les Classes portés par les contrôleurs (RegexMail, Mandatory values, range …)

Un système d’authentification Basic, il est possible de s’authentifier avec n’importe quel Login et Mdp  pour simplifier les tests, cependant il est obligatoire d’être authentifié pour appeler les différentes méthodes.
/!\ Ne pas utiliser l’authentification proposé en Alert par Chrome /!\  elle a tendance a sauvegarder les logs en session, et plus toujours possible de se Logout. (Bien passer par le petit cadenas) 

Gestion de retours d’erreurs multiple (400 / 401 , avec message explicite en retour, voir PUT, ou message générique pour le reste)

Mise en Place de Tests unitaires de la partie REST, utilisation de mock avec la librairie « fakeItEasy », qui simplifie grandement l’utilisation des mocks. La seule partie réellement interessante des TU, est pour la partie « PUT » du contact, car il y a une vraie règle de gestion sur l’ID, le reste est mock de bout en bout, met permet de voir le principe de base. Je me suis dit qu’il ne servait a rien de rajouter des TU mocké de partout, un exemple sur 2 point d’entrés suffit.