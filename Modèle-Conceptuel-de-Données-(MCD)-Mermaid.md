# Schéma MCD de BookBuddy avec Mermaid

```mermaid
erDiagram
    UTILISATEUR {
        id PK
        nom
        email
        mdp_hash
        date_inscr
    }

    LIVRE {
        id PK
        titre
        auteur
        image_url
        nb_pages
        categorie
        user_id FK
    }

    FAVORI {
        id PK
        user_id FK
        livre_id FK
        date_ajout
    }

    PROGRESSION_LECTURE {
        id PK
        livre_id FK
        etat
        derniere_page
        date_maj
    }

    BADGE {
        id PK
        nom
        description
        icone_url
    }

    BADGE_UTILISATEUR {
        id PK
        user_id FK
        badge_id FK
        date_obtention
    }

    UTILISATEUR ||--o{ LIVRE : "possède"
    UTILISATEUR ||--o{ FAVORI : "ajoute"
    LIVRE ||--o{ FAVORI : "est favori"
    LIVRE ||--|| PROGRESSION_LECTURE : "a une progression"
    UTILISATEUR ||--o{ BAD
