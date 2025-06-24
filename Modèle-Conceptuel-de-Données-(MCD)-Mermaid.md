# 📘 Schéma MCD de BookBuddy avec Mermaid

```mermaid
erDiagram
    %% ENTITÉS PRINCIPALES
    UTILISATEUR ||--o{ LIVRE : possède
    UTILISATEUR ||--o{ BADGE_UTILISATEUR : obtient

    %% ATTRIBUTS UTILISATEUR
    UTILISATEUR {
        string id
        string nom
        string email
        string mdp_hash
        date date_inscription
        array favoris_ids
        array badges_obtenus
    }

    %% ATTRIBUTS LIVRE
    LIVRE {
        string id
        string titre
        string auteur
        string image_url
        int nb_pages
        string categorie
        string user_id
        object progression
    }

    %% ATTRIBUTS BADGE
    BADGE {
        string id
        string nom
        string description
        string icone_url
        string condition
    }

    %% RELATION BADGE UTILISATEUR (embedded dans utilisateur)
    BADGE_UTILISATEUR {
        string id
        string user_id
        string badge_id
        date date_obtention
    }
