# Analyse et classification de textes arabes (Flask)

Application web Flask qui permet de :

- importer des livres (`.epub` ou `.txt`) classés dans **8 thèmes** ;
- prétraiter les textes arabes (normalisation, mots vides, tokenisation) ;
- afficher des statistiques, une analyse lexicale, des histogrammes et des nuages de mots ;
- classifier les livres avec **4 représentations** (Comptage de mots, TF-IDF, Word2Vec, FastText + TF-IDF) et **5 classifieurs** (SVM, Arbre de décision, Forêt aléatoire, KNN, Régression logistique).

---

## 1. Corpus

Le corpus de livres se télécharge ici :

 **https://drive.google.com/drive/folders/1o5Pe6866xYHK3n3-2u1OY1JRBJApmhlj?usp=sharing**

Les 8 thèmes attendus par l'application :

| Clé interne         | Dossier arabe   | Nom affiché             |
|---------------------|-----------------|-------------------------|
| `psychologie`       | علم_النفس       | Psychologie             |
| `economie`          | اقتصاد          | Économie                |
| `science`           | علوم            | Science                 |
| `politique`         | سياسة           | Politique               |
| `histoire`          | تاريخ           | Histoire                |
| `travel_literature` | أدب_الرحلات     | Littérature de voyage   |
| `kids_stories`      | قصص_الأطفال     | Histoires pour enfants  |
| `arts`              | فنون            | Arts                    |

> Il faut **au moins 1 livre par thème** pour afficher les statistiques, et **au moins 5 livres par thème** pour lancer la classification.

---

## 2. Bibliothèques à installer et Données NLTK
## Install

This project needs Python 3.12 (gensim does not install on Python 3.13 or 3.14).

    python -m venv .venv
    source .venv/bin/activate        # Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    python -c "import nltk; nltk.download('stopwords')"

If your default Python is not 3.12, use `uv` to get it:

    pip install uv
    uv venv --python 3.12
    source .venv/bin/activate
    uv pip install -r requirements.txt
    python -c "import nltk; nltk.download('stopwords')"

### Bibliothèques externes utilisees

| Nom d'import dans le code | Paquet à installer (`pip`) | Rôle dans le projet |
|---------------------------|----------------------------|---------------------|
| `flask`                   | `flask`                    | Serveur web, routes, templates HTML |
| `bs4`                     | `beautifulsoup4`           | Extraction du texte des fichiers EPUB (HTML) |
| `nltk`                    | `nltk`                     | Tokenisation, mots vides arabes, bigrammes, fréquences |
| `arabic_reshaper`         | `arabic-reshaper`          | Reformatage des lettres arabes pour l'affichage |
| `bidi`                    | `python-bidi`              | Affichage de droite à gauche (RTL) |
| `matplotlib`              | `matplotlib`               | Histogrammes, heatmaps, matrices de confusion |
| `wordcloud`               | `wordcloud`                | Nuages de mots |
| `PIL`                     | `Pillow`                   | Détection du support `raqm` pour le texte arabe |
| `numpy`                   | `numpy`                    | Calcul matriciel et vecteurs |
| `sklearn`                 | `scikit-learn`             | Classifieurs, découpage train/test, métriques |
| `gensim`                  | `gensim`                   | Modèles Word2Vec et FastText |



### Bibliothèques standard de Python (rien à installer)

`os`, `re`, `json`, `zipfile`, `posixpath`, `xml.etree.ElementTree`, `collections`, `functools`, `math`, `textwrap`

---

## 4. Structure du projet

```
projet/
├── app.py
├── requirements.txt
├── templates/
│   ├── index.html
│   ├── analysis.html
│   ├── lexical.html
│   ├── classification.html
│   ├── histogramme.html
│   └── message.html
├── static/
│   └── plots/            # créé automatiquement (images générées)
└── uploads/              # créé automatiquement
    ├── psychologie/
    ├── economie/
    ├── science/
    ├── politique/
    ├── histoire/
    ├── travel_literature/
    ├── kids_stories/
    └── arts/
```

Le dossier `templates/` doit contenir les 6 fichiers HTML listés ci-dessus : l'application en a besoin pour s'afficher. Les dossiers `uploads/` et `static/plots/` sont créés automatiquement au démarrage.

---

## 5. Lancer l'application

```bash
python app.py
```

Puis ouvrir dans le navigateur : **http://127.0.0.1:5000**

### Utilisation

1. Télécharger le corpus (lien de la section 1).
2. Sur la page d'accueil, importer les livres (`.epub` ou `.txt`) dans chacun des 8 thèmes.
3. Consulter les pages **Statistiques**, **Lexical**, **Histogrammes** et **Classification**.

---

## 6. Remarques

- **Premier calcul long** : l'entraînement de Word2Vec et FastText peut prendre du temps. Les résultats sont ensuite mis en cache (`classification_cache.json` et `static/plots/histogramme_cache.json`). Supprimer ces fichiers pour forcer un nouveau calcul.
- **Compatibilité NumPy / gensim** : si une erreur apparaît au lancement avec `gensim`, installer des versions compatibles, par exemple `pip install "numpy<2" "scipy<1.14" gensim`.
- **Affichage de l'arabe** : si les lettres s'affichent mal dans les graphiques, vérifier que `arabic-reshaper` et `python-bidi` sont bien installés.
- **Erreur d'import `bidi.algorithm`** : selon la version de `python-bidi`, essayer `pip install python-bidi==0.4.2`.
