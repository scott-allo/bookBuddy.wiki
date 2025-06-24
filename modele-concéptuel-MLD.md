erDiagram
    UTILISATEUR ||--o{ LIVRE : possède
    UTILISATEUR ||--o{ BADGE_UTILISATEUR : obtient

    UTILISATEUR {
        string id
        string nom
        string email
        string mdp_hash
        date date_inscription
        array favoris_ids
        array badges_obtenus
    }

    LIVRE {
        string id
        string user_id
        string titre
        string auteur
        string image_url
        int nb_pages
        string categorie
        string progression_etat
        int progression_derniere_page
        date progression_date_maj
    }

    BADGE {
        string id
        string nom
        string description
        string icone_url
        string condition
    }

    BADGE_UTILISATEUR {
        string id
        string user_id
        string badge_id
        date date_obtention
    }
