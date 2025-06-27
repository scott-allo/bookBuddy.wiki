```mermaid
erDiagram
    UTILISATEUR {
        int id
        string nom
        string email
        string mdp_hash
        date date_inscr
        string badges
        string favoris
    }

    LIVRE {
        int id
        string titre
        string auteur
        string image_url
        int nb_pages
        string categorie
        int user_id
        string progression
    }
