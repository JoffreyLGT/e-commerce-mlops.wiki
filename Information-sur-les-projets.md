Un workspace VSCode est mis à disposition à la racine du projet sous le nom [e-commerce-mlops.code-workspace](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/e-commerce-mlops.code-workspace). Il est fortement recommandé de l'utiliser.

Il s'agit d'un multi-root workspace configuré pour permettre un fonctionnement optimal des sous-projets. Chaque sous-projet contient des tâches VSCode permettant d'exécuter les fonctions principales.

[root (racine du projet)](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#root-racine-du-projet)

Contient les fichiers commun à tout le projet, les sous-projets ainsi que des fichiers utilisés dans les sous-projets.

[Continuous integration et Continuous delivery (CI/CD)](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#continuous-integration-et-continuous-delivery-cicd)

<!-- # TODO @landry-G01: Trouver le bon theme pour que le schema s'affiche -->

sequenceDiagram
    box Local
    participant A as Developer
    participant B as Git hooks
    end
    box Server
    participant C as Git repository<br/>Github
    participant D as CI/CD<br/>Github Actions
    end
    A->>+B: Commit
    alt Pre-commit
    B-->>+B: Is formating good?
    B-->>-A: No, auto-format some files
    else Commit-msg
    B-->>+B: Message respects<br/>convention?
    B-->>-A: No, give reason<br/>Stop commit
    end
    B->>+A: Commit created
    A->>-B: Push
    alt Pre-push
    B-->>+B: Run formatters
    B-->>B: Run linters
    B-->>B: Run type checkers
    B-->>-A: Fail!
    end
    B->>C: Push
    A->>+C: Create pull request
    alt On pull-request
    C->>-D: Trigger actions
    D-->>+D: Run formatters
    D-->>D: Run linters
    D-->>D: Run type checkers
    D-->>D: Run unit tests
    D-->>-C: Send results
    end


[Symlinks](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#symlinks)

Attention, certains fichiers sont référencés comme symlinks dans les sous-projets:



File | Sub-projects
-- | --
.env | backend, datascience
mypy.ini | backend, datascience
ruff.toml | backend, datascience

<br class="Apple-interchange-newline">

[VSCode Tasks (root)](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#vscode-tasks-root)

Les tâches ci-dessous sont disponibles :



Nom | Description
-- | --
Run all Git hooks | Permet de lancer tous les hook Git sans faire d'action Git.
Run Git pre-commit hooks | Permet de lancer les hook git de pre-commit sans avoir à faire de commit.
Run Git pre-push hooks | Permet de lancer les hook Git de pre-push sans avoir à faire de commit.




