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

* Le résultat contient l'objet JSON suivant :


> {
>     "predictions": [
>         {
>             "product_id": "2",
>             "10": "3.64",
>             "1140": "3.62",
>             "1160": "3.68",
>             "1180": "3.59",
>             "1280": "3.77",
>             "1281": "3.76",
>             "1300": "3.76",
>             "1301": "3.62",
>             "1302": "3.71",
>             "1320": "3.72",
>             "1560": "3.81",
>             "1920": "3.68",
>             "1940": "3.65",
>             "2060": "3.72",
>             "2220": "3.56",
>             "2280": "3.77",
>             "2403": "3.78",
>             "2462": "3.72",
>             "2522": "3.74",
>             "2582": "3.7",
>             "2583": "3.81",
>             "2585": "3.72",
>             "2705": "3.66",
>             "2905": "3.68",
>             "40": "3.78",
>             "50": "3.69",
>             "60": "3.63"
>         },
>         {
>             "product_id": "3",
>             "10": "3.64",
>             "1140": "3.62",
>             "1160": "3.68",
>             "1180": "3.59",
>             "1280": "3.77",
>             "1281": "3.76",
>             "1300": "3.76",
>             "1301": "3.62",
>             "1302": "3.71",
>             "1320": "3.72",
>             "1560": "3.81",
>             "1920": "3.68",
>             "1940": "3.65",
>             "2060": "3.72",
>             "2220": "3.56",
>             "2280": "3.77",
>             "2403": "3.78",
>             "2462": "3.72",
>             "2522": "3.74",
>             "2582": "3.7",
>             "2583": "3.81",
>             "2585": "3.72",
>             "2705": "3.66",
>             "2905": "3.68",
>             "40": "3.78",
>             "50": "3.69",
>             "60": "3.63"
>         },
>         {
>             "product_id": "1",
>             "10": "3.73",
>             "1140": "5.61",
>             "1160": "4.71",
>             "1180": "1.12",
>             "1280": "3.51",
>             "1281": "3.32",
>             "1300": "3.67",
>             "1301": "1.86",
>             "1302": "2.99",
>             "1320": "3.01",
>             "1560": "2.44",
>             "1920": "3.8",
>             "1940": "1.8",
>             "2060": "4.0",
>             "2220": "1.58",
>             "2280": "4.18",
>             "2403": "7.22",
>             "2462": "2.65",
>             "2522": "10.68",
>             "2582": "2.85",
>             "2583": "8.72",
>             "2585": "3.77",
>             "2705": "2.87",
>             "2905": "2.93",
>             "40": "3.28",
>             "50": "1.47",
>             "60": "2.22"
>         },
>         {
>             "product_id": "4",
>             "10": "5.84",
>             "1140": "3.09",
>             "1160": "4.33",
>             "1180": "1.84",
>             "1280": "4.01",
>             "1281": "3.33",
>             "1300": "4.7",
>             "1301": "1.03",
>             "1302": "0.7",
>             "1320": "4.26",
>             "1560": "2.84",
>             "1920": "7.49",
>             "1940": "1.08",
>             "2060": "8.53",
>             "2220": "1.53",
>             "2280": "4.61",
>             "2403": "6.52",
>             "2462": "1.38",
>             "2522": "5.42",
>             "2582": "5.24",
>             "2583": "8.53",
>             "2585": "1.88",
>             "2705": "3.86",
>             "2905": "1.41",
>             "40": "2.53",
>             "50": "2.7",
>             "60": "1.33"
>         },
>         {
>             "product_id": "2",
>             "10": "",
>             "1140": "",
>             "1160": "",
>             "1180": "",
>             "1280": "",
>             "1281": "",
>             "1300": "",
>             "1301": "",
>             "1302": "",
>             "1320": "",
>             "1560": "",
>             "1920": "",
>             "1940": "",
>             "2060": "",
>             "2220": "",
>             "2280": "",
>             "2403": "",
>             "2462": "",
>             "2522": "",
>             "2582": "",
>             "2583": "",
>             "2585": "",
>             "2705": "",
>             "2905": "",
>             "40": "",
>             "50": "",
>             "60": ""
>         },
>         {
>             "product_id": "3",
>             "10": "",
>             "1140": "",
>             "1160": "",
>             "1180": "",
>             "1280": "",
>             "1281": "",
>             "1300": "",
>             "1301": "",
>             "1302": "",
>             "1320": "",
>             "1560": "",
>             "1920": "",
>             "1940": "",
>             "2060": "",
>             "2220": "",
>             "2280": "",
>             "2403": "",
>             "2462": "",
>             "2522": "",
>             "2582": "",
>             "2583": "",
>             "2585": "",
>             "2705": "",
>             "2905": "",
>             "40": "",
>             "50": "",
>             "60": ""
>         },
>         {
>             "product_id": "5",
>             "10": "",
>             "1140": "",
>             "1160": "",
>             "1180": "",
>             "1280": "",
>             "1281": "",
>             "1300": "",
>             "1301": "",
>             "1302": "",
>             "1320": "",
>             "1560": "",
>             "1920": "",
>             "1940": "",
>             "2060": "",
>             "2220": "",
>             "2280": "",
>             "2403": "",
>             "2462": "",
>             "2522": "",
>             "2582": "",
>             "2583": "",
>             "2585": "",
>             "2705": "",
>             "2905": "",
>             "40": "",
>             "50": "",
>             "60": ""
>         }
>     ]
> }