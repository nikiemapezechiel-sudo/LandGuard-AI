# LandGuard Neuro-Symbolic AI

Projet de Master : détection de fraude foncière (accaparement, spéculation,
conflits d'intérêts, prête-noms).
## Fonctionnalités
- Raisonnement Symbolique : Détection déterministe d'accaparement, de conflits d'intérêts et de prête-noms (18 règles).
- Inférence Probabiliste : Modélisation de l'incertitude sur les réseaux de fraude complexes.
- Réseau Neuronal PyTorch: Classification comportementale de 50 dossiers en 4 catégories.
- Explicabilité (XAI): Génération automatique de traces logiques lisibles justifiant chaque alerte.

## Composants
- `knowledge/` : modélisation en Logique de Description
- `prolog/` : règles symboliques et explications
- `problog/` : raisonnement probabiliste
- `deepproblog/` : classifieur PyTorch (intégration DeepProbLog à terminer)
- `data/` : données synthétiques
- `tests/` : tests

## Installation
Python 3.9+ et SWI-Prolog.

    pip install -r requirements.txt

## Exécution

    python main.py
    pytest tests/
## 🖥️ Interface de Démonstration
une interface Streamlit permet de charger le dataset, lancer le pipeline complet et tester un dossier inconnu en direct :

```bash
streamlit run streamlit_app.py
```
L'interface ouvre un tableau de bord local avec :
- la vue du dataset et de ses statistiques,
- l'analyse complète Prolog / ProbLog / PyTorch,
- une zone d'injection pour un dossier inconnu,
- les alertes symboliques et scores de risque,
- les rapports à télécharger depuis `reports/`.

## Limites
Les données sont synthétiques. Si une bibliothèque manque, certains
résultats sont remplacés par des valeurs de secours.