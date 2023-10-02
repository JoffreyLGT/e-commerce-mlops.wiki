# TODO :
- [ ] Intégration d'une partie CI/CD

# Sommaire

- Objectifs
- Solution
  - Diagramme d'architecture
  - Forces et interconnexions
- Datascience
  - Liste des modèles
  - Source des données + catégorie + répartition
  - Résultats des modèles
- API
  - Choix de la solution
  - Liste des endpoints
  - Documentation + adresses
  - Tests automatisés
- Démo
  - Déploiement sur Docker
  - API : requête via CURL + présentation docs
  - API : lancement tests unitaires (intégration) + affichage code coverage pour prouver qu'on test bien les endpoints
  - Démo MLFlow

# Objectifs

- Solution permettant la catégorisation de produits
- A partir de données textuelles et d'images
- S'intégrant à une architecture existante

# Datascience
  - Description du dataset utilisé

Base de données Rakuten de près de 85K images de produits labelisés
o	Données d’entrainement : 68K images (80% du jeu de données
o	Données de test : 17K images (20% du jeu de données

![Picture 1](https://github.com/JoffreyLGT/e-commerce-mlops/assets/128144604/cc3d9324-863f-4ad4-bd89-0e30cc443813)

 
Constat : Jeu de données déséquilibré, la catégorie 2060 étant sur-représentée 

  - Liste des modèles

Entrainement du modèle :
Nous avons en date 3 modèles fonctionnels :
•	Modèle texte (MLP) : Ne prend en entée que des données textuelles
•	Modèle image (CNN) : Ne prend en entrée que des images
•	Modèle fusion : Prend en entée des données textuelles et des images


  - Résultats des modèles
	Évaluation sur la métrique ‘Accuracy ‘
MLP : score de 0.813
CNN : score de 0.60
FUSION : score de 0.83

- [ ] Matrice de confusion du modèle fusion


- API
  - Choix de la solution

Nous avons fait le choix d’utiliser Fast API en raison de sa rapidité d’exécution face à ses concurrents

  - Liste des endpoints

L’authentification : Donne les droits d’accès à notre API

La prédiction : Renvoi les probabilités d’appartenance des produits à des catégories, la probabilité la plus élevé renvoyant à la classe de prédiction

Le feedback : stocke dans la BDD les feedback des utilisateurs, données qui serviront à re-entrainer le modèle plu tard pour améliorer les métriques

  - Documentation + adresses

 - Tests automatisés

•	login.py                                                                                                 
•	prediction.py                                                                                          
•	feedback.py                                                                                    
•	public.py                                                                                                  
•	users.py 


------
Brouillon

# Git hook et actions CI/CD

```mermaid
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
```

```mermaid
sequenceDiagram
    actor A as Developer
    box Github
    participant C as Git repository
    participant D as Github Actions
    end
    participant E as Docker Hub
    activate A
    A->>C: Release new version
    deactivate A
    activate C
    C->>D: Trigger publish action
    deactivate C
    activate D
    D->>D: Generate changelog
    D->>D: Calculate new version number
    D->>D: Generate package
    D->>C: Publish package
    D->>D: Compile container images
    deactivate D
    D->>E: Public container images
    activate E
    deactivate E

   
```