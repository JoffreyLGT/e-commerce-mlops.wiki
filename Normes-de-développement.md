[Git](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#git)

[Pull Request](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#pull-request)

Les PR doivent obligatoirement être liées à une issue et avoir une description permettant d'aider le validateur dans ses tests.

[Messages de commit](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#messages-de-commit)

Nous utilisons la convention [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

Une extension VSCode est recommandée dans le workspace permettant de rédiger les messages façilement. Pour l'utiliser :

1. Ouvrir la palette des commandes (Cmd+Shift+p).
1. Cliquer sur Conventional Commits.
1. Suivre les indication.

Le message de commit sera alors automatiquement ajouté dans la vue [Source control](https://code.visualstudio.com/docs/sourcecontrol/overview).

[Python](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#python)

Le dev container est configuré pour installer et configurer automatiquement les extensions VSCode.

[Commentaires](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#commentaires)

Doivent être rédigés en anglais.

[Language server : Pylance](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#language-server--pylance)

Parfois, Pylance indique des erreurs de type à cause de décorateurs des librairies. C'est le cas notamment de la propriété __tablename__ de SQLAchemy.

Pour ignorer ces erreurs, ajouter le commentaire suivant en bout de ligne :

> __tablename__ = "prediction_feedback" # pyright: ignore

[Docstring : Google](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#docstring--google)

Nous utilisons la convention de [Google expliquée ici](https://google.github.io/styleguide/pyguide.html#s3.8-comments-and-docstrings).

L'extension autoDocstring, intégrée au dev container, permet de générer les templates de docstring via la commande (Cmd + Shift + p) Generate Docstring.

[Analyseur de code statique : Ruff](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#analyseur-de-code-statique--ruff)

[Ruff](https://beta.ruff.rs/docs/) effectue l'analyse de code statique du fichier en direct et fait des recommandations. Il combine des règles provenant de plusieurs autres linter du marché et réorganise les imports en utillisant les règles [iSort](https://beta.ruff.rs/docs/faq/#how-does-ruffs-import-sorting-compare-to-isort).

Les configurations, incluant les règles activées, se trouvent dans le fichier des configuration Ruff : [ruff.toml](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/ruff.toml).

Certaines recommandations peuvent être érronées. Pour les désactiver, consulter la page [Ruff error suppression](https://beta.ruff.rs/docs/configuration/#error-suppression).

Il est recommandé d'ajouter un message pour expliquer pourquoi la règle est désactivée.

[Formateur Python: Black](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#formateur-python-black)
[Black](https://black.readthedocs.io/en/stable/) formate automatiquement le code lors de l'enregistrement du fichier.

Les configurations se trouvent dans les fichier pyproject.toml de chaque sous-projet.

[Vérificateur de type : Mypy](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#v%C3%A9rificateur-de-type--mypy)
[Mypy](https://mypy.readthedocs.io/en/stable/) s'occupe de mettre en avant les potentiels problèmes liés aux types.

Il s'exécute à l'enregistrement du fichier.

Les configurations se trouvent dans le fichier [mypy.ini](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/mypy.ini).