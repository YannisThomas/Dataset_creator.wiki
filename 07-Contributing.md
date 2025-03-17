# 🤝 Guide de Contribution

## 🌟 Bienvenue dans la Communauté de Développement

### Objectif du Projet
YOLO Dataset Manager vise à simplifier la création et la gestion de datasets pour la détection d'objets.

## 📋 Comment Contribuer

### Types de Contributions
- Rapport de bugs
- Suggestions de fonctionnalités
- Développement de code
- Amélioration de la documentation
- Traductions

## 🐛 Rapport de Bugs

### Étapes de Signalement
1. Vérifiez les issues existantes
2. Utilisez le template de rapport de bug
3. Incluez :
   - Version de l'application
   - Système d'exploitation
   - Étapes pour reproduire
   - Logs d'erreur

### Exemple de Rapport de Bug
```markdown
## Description
[Description détaillée du bug]

## Étapes de Reproduction
1. 
2. 
3. 

## Comportement Attendu
[Ce qui devrait se passer]

## Comportement Actuel
[Ce qui se passe réellement]

## Environnement
- OS: 
- Python Version: 
- App Version: 
```

## 🚀 Développement

### Configuration de l'Environnement
```bash
# Cloner le dépôt
git clone https://github.com/Yannis/Dataset_creator.git

# Créer un environnement virtuel
python -m venv venv
source venv/bin/activate

# Installer les dépendances de développement
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

### Workflow de Développement
1. Forker le dépôt
2. Créer une branche de fonctionnalité
```bash
git checkout -b feature/ma-nouvelle-fonctionnalite
```

3. Développer et tester
```bash
# Lancer les tests
pytest

# Vérifier la couverture de code
pytest --cov=src
```

### Directives de Codage

#### Style
- Suivez PEP 8
- Utilisez des annotations de type
- Documentez le code

#### Exemple de Code de Qualité
```python
from typing import List, Dict

class DatasetManager:
    """
    Gère les opérations sur les datasets.
    
    :param config: Configuration du gestionnaire
    :type config: Dict[str, Any]
    """
    def importer_dataset(self, chemin: str) -> List[Image]:
        """
        Importe un dataset depuis un chemin.
        
        :param chemin: Chemin vers le dataset
        :return: Liste des images importées
        :raises ImportError: Si l'import échoue
        """
        pass
```

## 🧪 Tests

### Types de Tests
- Tests unitaires
- Tests d'intégration
- Tests de couverture

### Exécution des Tests
```bash
# Lancer tous les tests
pytest

# Tests spécifiques
pytest tests/test_import_service.py

# Couverture de code
pytest --cov=src --cov-report=html
```

## 📝 Documentation

### Principes
- Documentation claire et concise
- Exemples