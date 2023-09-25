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
- Démo
  - Déploiement sur Docker
  - API : requête via CURL + présentation docs
  - API : lancement tests unitaires (intégration) + affichage code coverage pour prouver qu'on test bien les endpoints
  - Démo MLFlow

# Objectifs

- Solution permettant la catégorisation de produits
- A partir de données textuelles et d'images
- S'intégrant à une architecture existante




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