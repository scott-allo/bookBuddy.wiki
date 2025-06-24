# 🧩 MLD MongoDB (Technique)

```json
{
  "_id": "ObjectId",
  "nom": "String",
  "email": {
    "type": "String",
    "unique": true,
    "required": true
  },
  "mdp_hash": "String",
  "date_inscription": "Date",
  "favoris_ids": ["ObjectId"],
  "badges_obtenus": [
    {
      "badge_id": "ObjectId",
      "date_obtention": "Date"
    }
  ]
}
