```mermaid
erDiagram
    UTILISATEURS {
        ObjectId _id
        String nom
        String email
        String mdp_hash
        Date date_inscription
    }

    LIVRES {
        ObjectId _id
        String titre
        String auteur
        String image_url
        Number nb_pages
        String categorie
        ObjectId user_id
    }

    FAVORIS {
        ObjectId _id
        ObjectId user_id
        ObjectId livre_id
        Date date_ajout
    }

    PROGRESSION_LECTURE {
        ObjectId _id
        ObjectId livre_id
        String etat
        Number derniere_page
        Date date_maj
    }

    BADGES {
        ObjectId _id
        String nom
        String description
        String icone_url
        String condition
    }

    BADGES_UTILISATEURS {
        ObjectId _id
        ObjectId user_id
        ObjectId badge_id
        Date date_obtention
    }

    UTILISATEURS ||--o{ LIVRES : "possède"
    UTILISATEURS ||--o{ FAVORIS : "ajoute"
    LIVRES ||--o{ FAVORIS : "est favori"
    LIVRES ||--|| PROGRESSION_LECTURE : "a une progression"
    UTILISATEURS ||--o{ BADGES_UTILISATEURS : "obtient"
    BADGES ||--o{ BADGES_UTILISATEURS : "est attribué"
```
