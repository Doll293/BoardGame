# Chatbot des règles de jeux de société — ESGI

Le projet se trouve dans `Jeux_de_Societe.ipynb`. Le code et les vérifications sont dans ce notebook.

Les sept règles PDF se trouvent dans `data/files/` : Dragomino, Échecs, Just One, Kingdomino, Les Loups-Garous – Le Village, Morpion et 7 Wonders Duel. Le fichier `data/sources.csv` indique leurs sources.

## Installation avec Conda

Ouvrir le dossier `BoardGame` dans VS Code, puis entrer :

```bash
conda create -n rag-jeux-esgi python=3.11 pip -y
conda activate rag-jeux-esgi
python -m pip install -r requirements.txt
```

Ouvrir ensuite `Jeux_de_Societe.ipynb`, choisir le noyau `rag-jeux-esgi` et exécuter les cellules dans l'ordre.

## Ce que fait le notebook

1. Lire les PDF avec `pypdf`.
2. Découper les pages en petits passages.
3. Rechercher avec **TF-IDF**.
4. Afficher les extraits trouvés et les pages des PDF.
5. Vérifier la recherche sur un dataset de 21 questions.
6. Poser ses propres questions sur les règles.
