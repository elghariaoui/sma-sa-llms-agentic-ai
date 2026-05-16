# SMA-SA-LLMS

## Résumé du projet

Ce projet analyse les sentiments des critiques de films en utilisant des modèles de langage (LLM). Il compare plusieurs stratégies de prompting pour classer chaque critique comme "positive" ou "negative".

## Objectifs

- Évaluer des stratégies de classification de sentiments : zero-shot, few-shot et chain-of-thought.
- Comparer les performances de modèles OpenAI et Ollama.
- Utiliser le dataset IMDB pour un cas d’étude réel.

## Contenu principal

### Chargement des données
- Le dataset IMDB est chargé via la bibliothèque `datasets` de Hugging Face.
- Les critiques sont transformées en labels de sentiment (`positive`/`negative`).
- Les données sont séparées en ensembles d’entraînement et d’évaluation (80/20).

### Construction des prompts
- Un prompt système est créé pour guider le modèle de langage.
- Des exemples few-shot sont générés à partir du jeu de données pour améliorer la prédiction.
- Une version CoT ajoute un raisonnement étape par étape avant la classification.

### Évaluation
- Les prompts sont envoyés aux modèles LLM.
- Les réponses sont comparées aux annotations d’origine.
- Le score F1 est calculé pour mesurer la qualité des prédictions.

## Modèles utilisés

- `ChatOpenAI` avec le modèle **gpt-4o**
- `ChatOllama` avec le modèle **llama3.2**

## Installation

1. Créez un environnement virtuel et activez-le :
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

2. Installez les dépendances :
   ```bash
   pip install -r pyproject.toml
   ```

3. Si nécessaire, installez également :
   ```bash
   pip install datasets
   ```

4. Configurez la clé OpenAI dans un fichier `.env` :
   ```text
   OPENAI_API_KEY=your_openai_api_key_here
   ```

## Utilisation

- Ouvrez `sa.ipynb` dans Jupyter ou VS Code.
- Exécutez les cellules dans l’ordre pour :
  - charger les données,
  - préparer les exemples,
  - construire les prompts,
  - évaluer les modèles.

## Structure du projet

- `sa.ipynb` : notebook principal d’analyse
- `main.py` : point d’entrée
- `pyproject.toml` : dépendances du projet
- `README.md` : documentation du projet

## Dépendances clés

- `datasets`
- `langchain`
- `langchain-openai`
- `langchain-ollama`
- `scikit-learn`
- `pandas`
- `python-dotenv`
- `tqdm`
- `ipykernel`

## Remarques

- Le modèle OpenAI nécessite une clé API valide.
- Ollama doit être installé localement pour utiliser `ChatOllama`.
- Les résultats peuvent varier selon les paramètres du modèle.

