'''mermaid


erDiagram

    UTILISATEUR {
        string _id
        string nom
        string email
        string mdp_hash
        date date_inscr
        Livre[] livres            "Livres créés/possédés"
        BadgeUtilisateur[] badges "Badges obtenus"
        string[] favoris          "IDs des livres mis en favori"
    }

    LIVRE {
        string _id
        string titre
        string auteur
        string image_url
        int nb_pages
        string categorie
        ProgressionLecture progression "Progression de lecture"
    }

    BADGE {
        string _id
        string nom
        string description
        string icone_url
    }
