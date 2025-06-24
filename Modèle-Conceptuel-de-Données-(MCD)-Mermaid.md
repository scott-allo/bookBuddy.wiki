```mermaid
erDiagram
    UTILISATEUR {
        int id
        string nom
        string email
        string mdp_hash
        date date_inscr
    }

    LIVRE {
        int id
        string titre
        string auteur
        string image_url
        int nb_pages
        string categorie
        int user_id
    }

    FAVORI {
        int id
        int user_id
        int livre_id
        date date_ajout
    }

    PROGRESSION_LECTURE {
        int id
        int livre_id
        string etat
        int derniere_page
        date date_maj
    }

    BADGE {
        int id
        string nom
        string description
        string icone_url
    }

    BADGE_UTILISATEUR {
        int id
        int user_id
        int badge_id
        date date_obtention
    }

    UTILISATEUR ||--o{ LIVRE : "possède"
    UTILISATEUR ||--o{ FAVORI : "ajoute"
    LIVRE ||--o{ FAVORI : "est favori"
    LIVRE ||--|| PROGRESSION_LECTURE : "a progression"
    UTILISATEUR ||--o{ BADGE_UTILISATEUR : "obtient"
    BADGE ||--o{ BADGE_UTILISATEUR : "est attribué"
```
