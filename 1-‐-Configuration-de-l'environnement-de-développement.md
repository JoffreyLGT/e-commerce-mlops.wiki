### Local

Utilisation de la machine locale pour le développement permettant l'utilisation du **GPU pour les tâches Tensorflow**.
*Actuellement configuré pour les utilisateurs de MacOS.*

Prérequis :

- Système UNIX-like (Linux, MacOS). Les utilisateurs de Windows peuvent soit utiliser le [conteneur de développement](#dev-container) mis à disposition, soit installer un système Linux sur [WSL2](https://learn.microsoft.com/fr-fr/windows/wsl/install).
- [Visual Studio Code](https://code.visualstudio.com)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Python 3.11](https://www.python.org/downloads/)
- [Poetry](https://python-poetry.org/docs/#installing-with-pipx) (installation via [pipx](https://pypa.github.io/pipx/) recommandée)
- [Pre-commit](https://pre-commit.com) pour la gestion des hook Git.

Mise en place :

1. Cloner le repo :

    ```shell
    git clone https://github.com/JoffreyLGT/e-commerce-mlops.git
    ```

2. Ouvrir VSCode
3. Cliquer sur `File`, `Open Workspace from File...`
4. Sélectionner le fichier [e-commerce-mlops.code-workspace](e-commerce-mlops.code-workspace)
5. Ouvrir le fichier [.env](.env) et vérifier que les variables d'environnement ci-dessous sont configurées avec ces valeurs :

    ```env
    USE_DB_CONTAINER=true
    POSTGRES_SERVER=localhost
    ```

6. Une fois le projet ouvert, ouvrir un terminal dans le dossier `root`, et saisir la commande ci-dessous :

    ```shell
    ./scripts/environment-setup.sh
    ```

7. Installer les [extensions recommandées dans le workspace.](#extensions)

<a id="dev-container" />

### Conteneur de développement

Utilisation d'un conteneur Docker possédant tous les outils de développement.

Voici les prérequis :

- [Visual Studio Code](https://code.visualstudio.com)
- Extension VSCode [Dev Container](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

Une fois les prérequis installées, veuillez-suivre les étapes suivantes :

1. Cloner le repo :

    ```shell
    git clone https://github.com/JoffreyLGT/e-commerce-mlops.git
    ```

2. Ouvrir le projet dans VSCode.
3. Ouvrir la palette des commandes (`Cmd+Shift+p`).
4. Saisir `dev open workspace` et sélectionner l'option `Dev Containers: Open Workspace in Container...`.
5. Sélectionner le fichier `e-commerce-mlops.code-workspace`.

La fenêtre de VSCode va se recharger et le conteneur de développement va se mettre en place.

Les [extensions recommandées dans le workspace](#extensions) sont installées automatiquement. Cependant, VSCode peut afficher des notifications lors de leur installation, notamment Pylance indiquant que l'extension Python n'est pas détectée. Il faut simplement les fermer sans les prendre en compte.

### Extensions

Le workspace contient une liste d'extensions recommandées. Pour les installer, ouvrir la Command Palette (`CMD + Shift + p` ou via le menu `View > Command Palette...`) et rechercher `Extensions: Show Recommended Extensions`.

Sur la ligne `WORKSPACE RECOMMENDATION`, cliquer sur `Install workspace Recommended Extensions`.
