_Note : Les jalons ci-dessous ont été ajoutés en tant que Milestones sur Github : https://github.com/JoffreyLGT/e-commerce-mlops/milestones_


# Étape 0/ Cadrage (Notre première réunion) : Deadline 30 Juin

- Rencontre et présentation de l'équipe
- Présentation du déroulement et des attendus du projet
- Planification des rencontres et des prochaines actions

# Étape 1/ Construction du cahier de charge et de l'API - Deadline 21 Juillet

La phase la plus importante de tout projet d'ingénierie logiciel (y compris les logiciels basés sur l'IA) est de comprendre la problématique commerciale et de créer des exigences. Ces exigences sont traduites en objectifs de modèle et en sorties de modèle. Les erreurs possibles et le succès minimum pour le lancement doivent être spécifiés. Pour le cadrer le besoin, vous devrez rédiger un cahier des charges en suivant ces [guidelines](https://docs.google.com/document/d/1KTyQ9Lg8_JQw5YB1L92owotYjsynblfX4JeipKPdJBQ/edit?usp=sharing).
Avant de foncer tête baissée chacun de cotre côté, n'hésitez pas à vous concerter pour discuter des points suivants :
- Définir le contexte dans lequel s'intègre votre projet
- Identifier le processus concret qui pourrait être alimenté par l'IA/ML
- Décomposez ce processus en une succession de tâches
- Identifier les tâches où les actions humaines peuvent être automatisées
Vous pouvez vous baser là dessus pour vous aider : https://docs.google.com/document/d/1MbIGVPfpu8y1DVvhnzCnkgwRmWArD4Wenz14g6r6AEk/edit?usp=sharing

## Rendu(s) :
* Un cahier des charges (5 pages environ) décrivant tous les points précédents
* Un repo Github avec structuration de dossiers et sous-dossiers adaptée à la solution finale (même si les fichiers sont vides)
* Une base de données identifiée et utilisable (accessible depuis le README.md)
* Un modèle entraîné et évalué
* Une première version de l'API faisant appel au modèle (les commandes nécessaires à son utilisation présentées dans le README.md)
* Tests unitaires intégrés dans les github Actions testant
    * le modèle en phase de test et de train
    * les différents endpoints de l'API
    * la base de données

# Etape 2/ Isolation & CI/CD: Maintenance du modèle et monitoring en continu - Deadline 1er Septembre
Une fois que le modèle ML est mis en production, il est essentiel de surveiller ses performances et de le maintenir. Lorsqu'un modèle ML fonctionne sur des données du monde réel, on peut observer une chute des performances. Par conséquent, la meilleure pratique pour éviter une baisse de performance du modèle est de réaliser la surveillance de ses performances en continu afin de décider s'il est nécessaire de réentraîner le modèle. La décision issue de la surveillance conduit à la mise à jour du modèle d'apprentissage automatique.

Les points à couvrir:
* La conteneurisation de l'API, des modèles et de la BDD
* Évaluation du modèle dans des conditions de production
* Surveiller l'efficacité et l'efficience de la prédiction du modèle en service
* Comparer aux critères de succès spécifiés précédemment (seuils)
* Ré entrainer le modèle si nécessaire
* Collecter de nouvelles données
* Effectuer l'étiquetage des nouveaux points de données
* Répéter les tâches des phases d'ingénierie et d'évaluation du modèle (de manière automatique)
* Intégration, entraînement et déploiement continus du modèle

## Rendus:
* Docker Compose
* Pipeline CI/CD de déploiement et de monitoring
* Effectuer des tests automatisés avant le déploiement du code en production pour s'assurer que le code fonctionne correctement.

# Étape 3/ Démo + Soutenances - Deadline: 29 Septembre
Pour votre démo, il faudra que votre application soit :
* Organisée et documentée sur GitHub avec la procédure d'installation.
* Fonctionne sans bugs.

La soutenance DataScientest se déroule et distanciel et en groupe de la manière suivante :
* 20 minutes de présentation contenant
    * Présentation du contexte et des objectifs
    * Présentation de l'architecture mise en place (modèle/BDD/API)
    * Démonstration de l'utilisation de l'API et des différents outils de monitoring (github/Airflow/MLFlow)
* 10 minutes de questions de la part des membres du jury