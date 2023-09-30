Cette section concerne les outils en général. Chaque sous-projet a sa propre section :

* [root](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#root-q&a)
* [backend](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#backend-q&a)
* [datascience](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#datascience-q&a)

# [Docker m'indique que je le disque de la VM est plein](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#docker-mindique-que-je-le-disque-de-la-vm-est-plein)

Docker stocke les images, containers et volumes dans un disque virtuel. Celui-ci a une taille définie dans les paramêtres de Docker Desktop.

Pour solutionner cette erreur, deux solutions :

1. Augmenter la taille du disque via Docker Desktop, rubrique Settings.
1. Vider tout le contenu du disque et repartir de zéro avec la commande ci-dessous :

docker system prune -a --volumes

# [Mon ordinateur surchauffe pendant le développement / utilisation intensive du CPU](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#mon-ordinateur-surchauffe-pendant-le-d%C3%A9veloppement--utilisation-intensive-du-cpu)

   * Ouvrir le moniteur d'activité pour repérer le processus utilisant le CPU.

   * S'il s'agit de code helper (plugin), noter le PID.

   * Quitter complètement VSCode (Cmd + Q sur MacOS)

   Si le processus disparait, relancer VSCode et attendre quelques minutes. Si le processus ne revient pas, tout est de 
   nouveau en ordre. Sinon, continuer les étapes ci-dessous.

   * Ouvrir un terminal et saisir la commande suivante en replaçant 67377 par le PID noté précédemment :

      ps aux | grep 67377

   * Le résultat de la commande à le format suivant :

      joffrey 67377 110.4  8.1 1587151776 1351248   ??  R     4:35PM  29:40.37 [...] /Users/joffrey/.vscode/extensions/ms-python.vscode-pylance-2023.8.30/dist [...]

    Note : [...] indique que le contenu a été tronqué.

    En analysant la ligne, nous constatons la mention /.vscode/extensions/ms-python.vscode-pylance-2023.8.30/ : [Pylance]. 
    (https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#language-server--pylance) est donc le coupable.

# [Comment renseigner le schéma d'un fichier TOML pour bénéficier de l'auto-completion ?](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#comment-renseigner-le-sch%C3%A9ma-dun-fichier-toml-pour-b%C3%A9n%C3%A9ficier-de-lauto-completion-)

* Ouvrir le site [Schemastore.org](https://www.schemastore.org/json/) et rechercher le schéma correspondant à votre fichier.

* Ouvrir votre fichier TOML.

* Insérer la valeur ci-dessous en première ligne du fichier :

#:schema https://json.schemastore.org/ruff.json

 Add your values after

### [Comment tester le projet sur d'autres architectures](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/README.md#comment-tester-le-projet-sur-dautres-architectures)

Nous utilisons principalement des machines ARM (Apple Silicon) pour le développement du projet. Afin de pouvoir tester sur des machines de type AMD64, nous utilisons le conteneur de développement.

Pour cela, il faut :

* Ouvrir le fichier [.devcontainer/Dockerfile](https://github.com/JoffreyLGT/e-commerce-mlops/blob/main/.devcontainer/Dockerfile)

* Modifier la première ligne pour y ajouter --platform=linux/amd64 comme ceci :

FROM --platform=linux/amd64 mcr.microsoft.com/devcontainers/python:1-3.11-bullseye