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

# Depuis le dossier e-commerce-mlops/datascience
python -m scripts.create_datasets --train-size 0.8 --test-size 0.2 --input-dir "data/originals" --output-dir "data/datasets/example"

Le script va s'occuper de traiter les images pour retirer les bandes blanches inutiles, les redimentionner et va créer les jeux de données d'entrainement (80%) et de test (20%) au format .csv.

