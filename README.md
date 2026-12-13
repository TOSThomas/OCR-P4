<div align="center">
  <a href="https://openclassrooms.com">
    <img src="https://upload.wikimedia.org/wikipedia/fr/0/0d/Logo_OpenClassrooms.png?utm_source=fr.wikipedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled" alt="Logo" width="80" height="80">
  </a>
  <h3 align="center">OCR Projet 4 - TechNova Partners</h3>
  <p align="center">
    Prédiction du risque de départ d'un employé
    <br />
    <a href="./"><strong>Explore »</strong></a>
  </p>
</div>

## Présentation
L'entreprise TechNova Partners fait face à un pic de démissions. Les RHs requirent un outil pour prédire la probabilité qu'un employé quitte ou reste dans l'entreprise.
Le projet consiste en l'entraînement d'un modèle ML sur base des csv annexes.

**Objectifs :**
- Analyse exploratoire des fichiers
- Préparation des données
- Test de plusieurs modèles de classification
- Amélioration de l'approche de classification
- Optimisation et interprétation des résultats

## Technologies & dépendances
**Technologies :**
* [![Python][Python]][Python-url]
* [![uv][uv]][uv-url]

**Bibliothèques principales :**
* **Machine Learning & Explicabilité :** Scikit-learn, SHAP
* **Manipulation de données :** Pandas, NumPy
* **Visualisation :** Matplotlib, Seaborn
* **Base de données & Configuration :** SQLAlchemy, python-dotenv

## Entraînement
**Modèles testés :** 
* Dummy
* Régression Logistique
* Random Forest

**Modèle retenu :** Régression logistique

**Choix des hyperparamètres :**
* C : 0.01
* class_weight : balanced
* l1_ratio : 0

## Installation

Installer les dépendances via uv :
```
uv sync --locked
```
Ouvrir le fichier `.ipynb` et sélectionner l'environnement virtuel `.venv` comme Kernel.

## Ressources
| Fichiers | Lignes |
|----------|--------|
|`sirh.csv`| 1471 lignes |
|`eval.csv`| 1471 lignes |
|`sondage.csv`| 1471 lignes | 

<br />**Auteur :** Thomas TOUFFIC - [@TOSThomas](https://github.com/TOSThomas)

[uv]: https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white
[uv-url]: https://docs.astral.sh/uv/

[Python]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/