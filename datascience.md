[Création d'un jeu de données](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#cr%C3%A9ation-dun-jeu-de-donn%C3%A9es)

En partant du principe que toutes les données ont été stockées dans le dossier data/datasets/original avec la structure suivante :

original
├── X.csv
├── y.csv
└──── images
   ├── image_977803476_product_278535420.jpg
   ├── image_1174586892_product_2940638801.jpg
   └── [...]

* X.csv contient les features, à savoir les informations sur le produit dans les colonnes désignation, description, productid et imageid.

* y.csv contient la target, à savoir la catégorie du produit dans une colonne.

* images contient toutes les images des produits. Les images doivent respecter la convention image_[imageid]_[productid].jpg

Pour créer un dataset (jeu de données) pour l'entrainement, utiliser le script [create_datasets.py](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/datascience/scripts/create_datasets.py).

Pour créer un dataset (jeu de données) pour l'entrainement, utiliser le script [create_datasets.py](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/datascience/scripts/create_datasets.py).

 Depuis le dossier e-commerce-mlops/datascience
python -m scripts.create_datasets --train-size 0.8 --test-size 0.2 --input-dir "data/originals" --output-dir "data/datasets/example"

Le script va s'occuper de traiter les images pour retirer les bandes blanches inutiles, les redimentionner et va créer les jeux de données d'entrainement (80%) et de test (20%) au format .csv.

[Entrainement d'un modèle](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#entrainement-dun-mod%C3%A8le)

Le projet utilise 3 modèles (image, texte et fusion). De ce fait, 3 scripts sont mis à disposition pour l'entrainement :

* [train_image_model.py](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/datascience/scripts/train_image_model.py)
* [train_text_model.py](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/datascience/scripts/train_text_model.py)
* [train_fusion_model.py](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/datascience/scripts/train_fusion_model.py)

Ceux-ci utilisent [MLFlow](https://mlflow.org/) pour le suivi des metrics.

Chaque script est documenté. Pour afficher l'aide, utiliser la commande --help.
Exemple :

>  #Affiche l'aide du script train_image_model.py
> python -m scripts.train_image_model --help

Ce qui affiche :

> usage: train_image_model.py [-h] [--input-dir INPUT_DIR] [--output-dir OUTPUT_DIR] [--batch-size BATCH_SIZE]
>                             [--no-data-augmentation] [--train-patience TRAIN_PATIENCE] [--epochs EPOCHS] [--set-staging]
>                             [--registered-model REGISTERED_MODEL]

> Create and train a new image model using dataset provided with --input-dir, then save it to --output-dir with its performance
> statistics.

> required arguments:
>   --input-dir INPUT_DIR
>                         Directory containing the datasets to use.
>   --output-dir OUTPUT_DIR
>                         Directory to save trained model and stats.

> optional arguments:
>   --batch-size BATCH_SIZE
>                         Size of the batches to use for the training. Set as much as your machine allows. (default: 96)
>   --no-data-augmentation
>                         Add layers of data augmentation to avoid early overfitting. (default: True)
>   --train-patience TRAIN_PATIENCE
>                         Number of epoch to do without improvements before stopping the model training. (default: 10)
>   --epochs EPOCHS       Number of epochs to reach before stopping. Stops before if train-patience is reached. (default: 100)
>   --set-staging         Set new model version status as staging for 'fusion' model (default: False)
>   --registered-model REGISTERED_MODEL
>                         (default: image)

> help:
>   -h, --help            show this help message and exit


[Mise en ligne d'une nouvelle version du modèle](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#mise-en-ligne-dune-nouvelle-version-du-mod%C3%A8le)

1. Dans un terminal, lancer l'interface graphique de MLFlow avec la commande suivante :

   mlflow ui

1. Dans l'en-tête, cliquer sur Experiments.

1. Rechercher le run du modèle à mettre en production et cliquer dessus.

1. Dans la liste des artifacts, cliquer sur le modèle, puis sur Register Model.

1. Dans la popup qui s'ouvre, sélectionner le modèle en question, puis cliquer sur Register.

1. Dans l'en-tête, cliquer sur le modèle, puis sur la version.

1. Le champ Stage permet de changer le statut du modèle (Staging pour test, Production pour production.

1. Utiliser la commande ci-dessous pour lancer le modèle :
     Remplacer image par le nom du modèle, et Staging par Production pour une mise en production
     mlflow models serve -m "models:/fusion/Staging" --port 5002 --env-manager local

[Envoyer une requête sur le modèl](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#envoyer-une-requ%C3%AAte-sur-le-mod%C3%A8l)
   * Exemple de requête pour effectuer une prédiction sur le modèle Fusion :

> curl --location 'localhost:5002/invocations' \
> --header 'Content-Type: application/json' \
> --data '{
>     "dataframe_records": [
>         {
>             "product_id": "1",
>             "designation": "",
>             "description": "",
>             "image_path": "/Users/joffrey/workspace/e-commerce-mlops/datascience/data/datasets/subset_1/images/image_62350930_product_2242045.jpg"
>         },
>         {
>             "product_id": "2",
>             "designation": "Jeux Xbox",
>             "description": "",
>             "image_path": ""
>         },
>         {
>             "product_id": "3",
>             "designation": "",
>             "description": "Jeux Xbox Elder scrolls",
>             "image_path": ""
>         },
>         {
>             "product_id": "4",
>             "designation": "Jeux Xbox Elder scrolls",
>             "description": "UN RPG comme on les aimes !",
>             "image_path": "/Users/joffrey/workspace/e-commerce-mlops/datascience/data/datasets/subset_1/images/image_62350930_product_2242045.jpg"
>         },
>         {
>             "product_id": "5",
>             "designation": "",
>             "description": "",
>             "image_path": ""
>         }
>     ]
> }'

