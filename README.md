# Projet ETL Météo & Qualité de l'Air (Madagascar 2025)

Ce projet réalise un pipeline **ETL** (Extract, Transform, Load) complet en Python. Il récupère des données météorologiques et de qualité de l'air via une API pour les transformer en un système de tables organisées (Schéma en Étoile), prêtes pour l'analyse.

---

## 1. Quelle API est utilisée ?
J'ai utilisé l'API **[Open-Meteo](https://open-meteo.com/)**. C'est une plateforme de données météo "Open Source" parfaite pour apprendre car :
*   **Pas de clé API :** Contrairement à la plupart des services, tu n'as pas besoin de t'inscrire ou d'avoir un jeton secret.
*   **Archive Historique :** Elle permet de remonter dans le temps (ici, Janvier à Mars 2025).
*   **Qualité de l'air :** Elle possède un service dédié pour la pollution (PM2.5, PM10, etc.).
*   **5 villes de Madagascar suivies :** Antananarivo, Toamasina, Mahajanga, Antsiranana, et Fianarantsoa.

---

## 2. Comment fonctionne une API ? (Le concept)
Une API est comme un serveur dans un restaurant :
1.  **La Commande (Request) :** Le code Python envoie une URL avec des paramètres (Latitude, Longitude, Dates).
    *   *Exemple :* "Donne-moi la température pour Antananarivo du 01/01/2025 au 31/03/2025".
2.  **La Livraison (Response) :** L'API répond avec un format de texte structuré appelé **JSON**. C'est un format qui ressemble à un dictionnaire Python (clés et valeurs).

---

## 3. C'est quoi l'ETL ? (Le processus)

Ca se résume en trois grandes étapes :

###  E — Extract (Extraire)
On ne lit pas un fichier CSV déjà existant. On utilise la bibliothèque `requests` pour appeler l'API et récupérer les données brutes.
*   **Code clé :** `requests.get(url, params=params)`
*   **Résultat :** On obtient des données "sales" et imbriquées sous forme de listes.

###  T — Transform (Transformer)
C'est la partie la plus importante. On utilise **Pandas** pour :
1.  **Nettoyer :** On remplace les données aberrantes (ex: une température de 100°C) par des valeurs vides (`NaN`).
2.  **Enrichir :** On crée de nouvelles colonnes. Par exemple, à partir d'une date (`2025-01-15`), on extrait le mois (`Janvier`), la saison (`Saison des pluies`) et si c'est un `Weekend`.
3.  **Modéliser (Schéma en Étoile) :** On découpe nos données en deux types de tables :
    *   **Les Dimensions (dim_) :** Ce sont les tables de description. Elles contiennent les détails (Nom des villes, Descriptions météo, Mois, Années).
    *   **La Table de Faits (fait_) :** C'est la table centrale. Elle ne contient que des chiffres (Température, Humidité) et des **Clés** (IDs) pour faire le lien avec les dimensions.

###  L — Load (Charger)
On enregistre les données propres dans leur destination finale.
*   **CSV :** Pour une utilisation simple sur Excel.
*   **Base de données (SQLite) :** Pour pouvoir faire des requêtes **SQL** (ex: `SELECT AVG(temperature) FROM fait_meteo`).

---

## 4. Structure du Dossier de Sortie
Une fois le notebook lancé sur Colab, tu trouveras ces fichiers dans `/content/weather_etl/` :
*   `dim_localisation.csv` : Liste des villes géolocalisées.
*   `dim_temps.csv` : Calendrier avec saisons et tranches horaires.
*   `dim_condition.csv` : Liste des types de météo (Pluie, Soleil).
*   `fait_meteo.csv` : Toutes les mesures chiffrées heure par heure.
*   `weather_2025.db` : Un seul fichier qui contient toutes les tables ci-dessus au format SQL.

---

## 5. Comment apprendre davantage ?
Regarde bien les cellules du Notebook :
1.  **Pandas (`pd.DataFrame`)** est l'outil qui transforme les listes de l'API en tableaux.
2.  **`pd.merge`** est l'outil qui permet de coller deux tableaux ensemble (comme une rechercheV sur Excel).
3.  **`np.where`** permet de dire "Si la température est folle, mets du vide".
