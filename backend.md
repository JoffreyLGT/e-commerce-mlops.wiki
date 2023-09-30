Permet de lancer l'API de catégorisation des produits.

[Démarrage en mode développement](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#d%C3%A9marrage-en-mode-d%C3%A9veloppement)

Le lancement de l'API en mode développement sur le conteneur se fait avec le script start-reload.sh :

> ./scripts/start-reload.sh

VSCode s'occupe automatiquement de la redirection du port 8000. Ouvrir l’adresse ci-dessous dans un navigateur Web sur la machine hôte pour afficher la documentation :

http://localhost:8000/docs

Une tâche portant le nom Start API in reload mode permet de lancer l'API en mode développement.

[Monitoring et démarrage en mode staging / production](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#monitoring-et-d%C3%A9marrage-en-mode-staging--production)

Le monitoring est mise en place avec la librairie [OpenTelemetry](https://opentelemetry.io/) permettant l'envoi des évènements sur plusieurs solutions du marché. Dans ce projet, nous utilisons la version Open Source de [SigNoz](https://signoz.io/).

Pour démarrer l'application avec la télémétrie, il faut exécuter le script start-with-telemetry.sh :

> ./scripts/start-with-telemetry.sh

A noter que Signoz doit être installé sur votre machine et connecté sur le même réseau que le devcontainer.

[Tests automatisés](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#tests-automatis%C3%A9s)

Les tests sont exécutés par [Pytest](https://docs.pytest.org/en/7.4.x/). Ils se lancent soit via la fonction [Testing de VSCode](https://code.visualstudio.com/docs/python/testing#_run-tests), soit en exécutant la commande suivante:

> poetry run ./scripts/start-tests.sh

[Git hook](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#git-hook)

Les hook sont générés automatiquement dans le dossier [.git/hooks](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/.git/hooks) par l'utilitaire [pre-commit](https://pre-commit.com/) lors de l'exécution de [scripts/environment-setup.sh](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/scripts/environment-setup.sh). Ceux-ci ont été sélectionnés pour être rapides et le moins intrusifs possible pour ne pas géner le workflow des développeurs.

Le projet en utilise trois types :

* pre-commit : principalement le formatage des fichiers et des vérifications statiques.
* pre-push : analyse de code statique.
* commit-msg : vérifie le message de commit pour s'assurer que celui-ci correspond à nos [standards.](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#messages-de-commit)

[VSCode Tasks (backend)](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#vscode-tasks-backend)

Les tâches ci-dessous sont disponibles :



Nom | Description
-- | --
Start API in reload mode | Lance l'API en mode reload, permettant de recharger automatiquement le code lorsqu'il est modifié.
Check Tensorflow GPU support | Affiche un message pour indiquer si Tensorflow supporte des GPU dans l'environnement.
Start PostgreSQL DB container | Démarre le conteneur db depuis le fichier docker-compose.yaml.
Stop PostgreSQL DB container | Stop le conteneur db démarré depuis la tâche Start PostgreSQL DB container.

Nom	Description
Start API in reload mode	Lance l'API en mode reload, permettant de recharger automatiquement le code lorsqu'il est modifié.
Check Tensorflow GPU support	Affiche un message pour indiquer si Tensorflow supporte des GPU dans l'environnement.
Start PostgreSQL DB container	Démarre le conteneur db depuis le fichier [docker-compose.yaml](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/docker-compose.yaml).
Stop PostgreSQL DB container	Stop le conteneur db démarré depuis la tâche Start PostgreSQL DB container.

[Questions et réponses (backend)](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#questions-et-r%C3%A9ponses-backend)

[Comment ajouter ou modifier une table en BDD ?](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#comment-ajouter-ou-modifier-une-table-en-bdd-)

> TLDR : Ajouter ou modifier les modèles SQLAlchemy dans /app/models/, les schemas Pydantic dans /app/schemas/ et les outils CRUD d'interaction avec la BDD dans /app/crud/. Attention à bien mettre à jour les fichier __init__.py de ces modules ! Pour terminer, générer la migration alembic. Utiliser prediction_feedback comme exemple.

1. Création du modèle SQLAlchemy

Créer un nouveau fichier {{tableobjet}}.py dans le dossier/app/models. Définir la classe en utilisant SQLAlchemy et en la faisant hériter de la classeapp.database.base_class.Base.

Importer la classe dans le fichier /app/models/__init__.py. Cela permet d'avoir une meilleure syntaxe d'import dans les autres fichiers.

Importer la classe dans le fichier /app/database/base.py. L'objectif ici est que la classe soit disponible lors de l'import de la classe Base dans la configuration alembic.

1. Création du schéma Pydantic

Créer un nouveau fichier {{tableobjet}}.py dans le dossier /app/schemas. Ouvrir le fichier /app/schemas/prediction_feedback.py et copier son contenu dans le nouveau fichier créé. Changer les classes pour qu'elles correspondent aux données du nouvel objet.

Importer la classe dans le fichier /app/schemas/__init__.py. Cela permet d'avoir une meilleure syntaxe d'import dans les autres fichiers.

1. Création du CRUD

Ce fichier va contenir les fonctions permettant d'interagir avec BDD.

Créer un nouveau fichier crud_{{tableobjet}}.py dans le dossier /app/crud. Ouvrir le fichier /app/crud/crud_prediction_feedback.py et copier son contenu dans le nouveau fichier créé. Changer les types pour renseigner ceux précédemment créés.

Ne pas oublier de terminer le fichier par l'instanciation de la classe dans une variable.

Importer la variable dans le fichier /app/crud/__init__.py. Cela permet d'avoir une meilleure syntaxe d'import dans les autres fichiers.

1. Génération de la migration alembic

Ouvrir un nouveau terminal et saisir la commande suivante :

> alembic revision --autogenerate -m "{{description of what you did}}"

La migration s'appliquera automatiquement lors du prochain redémarrage du dev container. Pour l'appliquer directement et, donc, mettre à jour la BDD, saisir la commande suivante :

> alembic upgrade head

Si besoin, il est possible de revenir en arrière sur les migrations en utilisant la commande :

> alembic downgrade {{identifiant_révision}}

Ou de revenir en arrière sur toutes les migrations via la commande :

> alembic downgrade base