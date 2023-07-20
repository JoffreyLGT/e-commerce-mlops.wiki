### 2023-07-20 Point d'avancement sur l'API
👥 Landry, Arnaud, Joffrey

- Présentation de l'état actuel de l'API.
- Clone du repo sur la machine de Arnaud.
- Mise en place et explication du fonctionnement du conteneur de développement.
- Explication du fonctionnement du code, notamment de la librairie de migration de la BDD appelée alembic.
- Prochaine réunion le 21 juillet à 10h (à confirmer)

### 2023-07-17 Point de synthèse sur le template
👥 Landry, Arnaud, Joffrey

- Seul Joffrey a été en mesure de faire fonctionner le template grâce à un Fork.
- Présentation de la stack technique par Joffrey.
- La stack est de niveau avancé et nécessite des connaissances en développement Web (HTML, CSS et JS), Typescript, Vue.js, Celery et autre.
- Utiliser ce template pour le projet est risqué, car nous ne maîtrisons pas la stack et, de ce fait, allant construire des choses sur une base principalement inconnue. De ce fait, tout peut s’écrouler sans que long ai un contrôle suffisant pour une remise en ligne rapide.
- Création de l’architecture du projet.
- Démo d’un cycle de développement avec Github (clone, branch, commit, push, pull request, validation et merge).
- Prises de décision:
	- Nous n’utiliserons pas le template pour le projet car trop compliqué.
	- Nous allons partir d’un projet vide et ajouter nos briques techniques au fur et à mesure en fonction de nos besoins.
- Prochaine reunion à planifier.

### 2023-07-12 Point d'organisation sur la création de l'API
👥 Landry, Arnaud, Joffrey

- Passage en revue des fonctionnalités du boilerplate [Fast API / Docker / PostgreSQL](https://fastapi.tiangolo.com/project-generation/)
- L'objectif maintenant est de le faire fonctionner sur nos machines, puis de passer en revue les fonctionnalités et éventuellement retirer ce qui est inutile.
- Prochaine point le Lundi 17 Juillet à 10h pour faire la synthèse de ce qu'on a appris.

### 2023-07-11 Point d'avancement projet avec Vincent
👥 Landry, Arnaud, Joffrey, Vincent

- Introduction du parcours de Joffrey et de Vincent.
- Démo de notre Github et explication concernant notre gestion de projet et nos méthodes de travail en équipe.
- Présentation de notre Cahier des charges section par section.
- Vincent nous a indiqué que nous pouvons utiliser  [Cookiecutter](https://cookiecutter.readthedocs.io/en/stable/) pour déterminer notre architecture projet.
- La gestion des droits utilisateurs devra être fait via l'API.
- Nous devons partir du principe que le traffic sur notre API sera modeste dans un premier temps, puis nous testerons la monté en charge.
- Rédiger un paragraphe pour l'indiquer dans la section sur l'écriture des logs.
- Nous avons dépasser le créneau de 1h fixé de 15 minutes. De ce fait, notre prochain meeting durera 90 minutes pour nous permettre de rentrer dans les détails sans mettre Vincent en retard.
- Prochain point avec Vincent le lundi 24 juillet de 13:30 à 15:00.
- Liste des questions pour Vincent :
	- Dans la liste des livrables du jalon 1, il est indiqué "- Une base de données identifiée et utilisable (accessible depuis le README.md)". De quelle base de données parlons-nous ? Celle contenant les données d'entrainement ? Une base de données que nous mettons en place dans le cadre de notre projet ? Si celle-ci doit être accessible depuis le README.md, doit-on la mettre en ligne ?
	- Tests unitaires : il est demandé que les tests soient intégrés dans les Github actions. Comment intégrer des tests sur l'entrainement du modèle ? Que doit-on testé ? Nous sommes sur un modèle de Deep learning.
	- Cahier des charges
		- Est-ce que le niveau de détails du modèle présentés lors de notre réunion est suffisant ?

### 2023-07-10 Relecture de la première version du cahier des charges
👥 Landry, Arnaud, Joffrey

- Cahier des charges écrit en repartant de zéro pour se recentrer autour du modèle.
- Il ne reste plus que la partie Schéma d'implémentation à remplir (schéma à réaliser et rédaction des explications).
- Relecture et correction du cahier des charges.
- Ajout de nos questions à poser à Vincent lors du prochain point projet en commentaire dans le CDC. 
- Prochaine réunion : Point projet avec Vincent le 11 Juillet à 14:00.

### 2023-07-07 Conception de la base de donnée et du diagramme d'architecture
👥 Landry, Arnaud, Joffrey

- Modélisation d'une BDD.
- Création d'un diagramme d'architecture.
- Prochaine réunion : centralisation de nos questions en vu du meeting avec Vincent.

### 2023-07-06 Relecture des parties rédigées du Cahier Des Charges
👥 Landry, Arnaud, Joffrey

- Pour information, la réunion était initialement prévue le 5 Juillet à 14h.
- Mise en commun des idées sur la rédaction du cahier des charges.
- Alignement concernant la direction et la hauteur devant être prise vis-à-vis du projet, et donc définition du niveau de détails devant être intégré au CDC.
- Prochaine réunion : Relecture de la première version du CDC le 7 Juillet à 15:00.

### 2023-07-04 Redaction du Machine Learning Canvas
👥 Landry, Arnaud, Joffrey

- Rédaction du [Machine Learning Canvas](https://docs.google.com/document/d/1ecUo3atN3kLx4I9HZoi9i6jqFmZmnuGlIfHicnJx5ps/edit)
- Prochaine réunion : Rédaction du cahier des charges le 5 Juillet à 14h.

### 2023-07-03 Meeting d’organisation
👥 Landry, Arnaud, Joffrey

####  Organisation définie 
1. Utiliser le moins d'outils possibles, mais utiliser les bons outils !
2. Utilisation maximale de Github
	- Utiliser Github project pour le board Kanban
	- Github wiki pour stocker toutes les informations statiques et définitives (qui ne sont pas modifiées quotidiennement mais toujours gardées à jour).
	- Issues pour logger les tâches et Milestone pour définir les jalons contenant les livrables
3. Google Doc pour la rédaction du cahier des charges et des documents collaboratifs
4. Slack pour les échanges par écrit
5. Facetime pour les réunions

#### Notes
- Vincent nous a indiqué que nous pouvons lui envoyer des messages sur Slack en le notifiant avec nos questions. Il nous répondra dans la soirée.
- Passage en revue des différentes étapes permettant de cadrer le projet avant la rédaction du cahier des charges. Voir la section [Préparation du projet](https://docs.google.com/document/d/1Zq22f4v_pALEFD-n6f0JxPaLBFno-5ni0fQN4Lly47Q/edit#heading=h.ft3zfd3xzgmu).
- Prochaine réunion : Machine learning Kanvas et début de la rédaction du cahier des charges le Mardi 4 Juillet à 10h

#### Références
- [Guide de démarrage du Markdown sur Github](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/about-writing-and-formatting-on-github)
- [Lien vers le Github du projet](https://github.com/JoffreyLGT/e-commerce-mlops)
- [Lien vers le Kanban en cours](https://github.com/users/JoffreyLGT/projects/1)
- [Lien vers le Machine Learning Kanvas](https://docs.google.com/document/d/1MbIGVPfpu8y1DVvhnzCnkgwRmWArD4Wenz14g6r6AEk/edit)
- [Cahier des charges](https://docs.google.com/document/d/1Zq22f4v_pALEFD-n6f0JxPaLBFno-5ni0fQN4Lly47Q/edit#heading=h.ft3zfd3xzgmu)

### 2023-06-28 Presentation du projet Rakuten de la formation DataScientest
👥 Landry, Arnaud, Joffrey
- Présentation du projet Rakuten par Joffrey.
- Nous avons convenu que Arnaud et Landry devrait se concentrer sur la lecture des modules _FastAPI_, _Sécurisation des API_ et _Docker_.
- Prochaine réunion le Lundi 3 Juillet pour définir l'organisation.