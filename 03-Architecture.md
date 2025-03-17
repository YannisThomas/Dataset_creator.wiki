# 🏗️ Architecture du Projet

## 📐 Structure du Projet

### Arborescence Principale

```
client_lourd/
│
├── src/
│   ├── controllers/    # Logique de contrôle
│   ├── models/         # Modèles de données
│   ├── services/       # Services métier
│   ├── views/          # Interfaces utilisateur
│   └── utils/          # Utilitaires
│
├── data/               # Données persistantes
└── requirements.txt    # Dépendances
```

## 🧩 Composants Principaux

### 1. Contrôleurs (`controllers/`)
- `dataset_controller.py`: Gestion globale des datasets
- `import_controller.py`: Logique d'importation
- `export_controller.py`: Logique d'exportation
- `api_controller.py`: Interactions avec l'API Mapillary

#### Responsabilités
- Coordonner les services
- Gérer les flux de données
- Appliquer la logique métier

### 2. Modèles (`models/`)
- `dataset.py`: Représentation d'un dataset
- `image.py`: Modèle d'image
- `annotation.py`: Modèle d'annotation
- `enums.py`: Énumérations du système

#### Caractéristiques
- Validation des données
- Transformations
- Métadonnées

### 3. Services (`services/`)
- `database_service.py`: Interactions base de données
- `import_service.py`: Logique d'import
- `export_service.py`: Logique d'export
- `api_service.py`: Communication avec Mapillary

#### Fonctionnalités
- Abstraction des opérations complexes
- Gestion des interactions externes
- Transformation de données

### 4. Vues (`views/`)
- `main_window.py`: Fenêtre principale
- Interfaces d'annotation
- Dialogues de configuration

#### Éléments
- Interface utilisateur PyQt6
- Gestion des interactions
- Rendu des données

### 5. Utilitaires (`utils/`)
- `config.py`: Gestion de la configuration
- `logger.py`: Système de journalisation
- Fonctions auxiliaires

## 🔄 Flux de Données

### Import
1. API Controller reçoit la requête
2. Import Service contacte Mapillary
3. Images et annotations sont transformées
4. Dataset Service sauvegarde

### Export
1. Export Controller initie l'export
2. Export Service transforme les données
3. Fichiers générés selon le format
4. Métadonnées sauvegardées

## 💾 Gestion des Données

### Base de Données
- SQLite comme système de stockage
- ORM léger personnalisé
- Migrations de schéma supportées

### Modèle de Données
- Dataset comme entité principale
- Images comme sous-entités
- Annotations liées aux images

## 🔒 Principes d'Architecture

### Séparation des Préoccupations
- Chaque composant a une responsabilité unique
- Faible couplage entre les modules
- Interfaces bien définies

### Extensibilité
- Ajout facile de nouveaux formats
- Plugins potentiels
- Architecture modulaire

## 🚀 Performances et Optimisation

### Caching
- Cache des requêtes API
- Optimisation des imports/exports
- Gestion efficace de la mémoire

### Asynchronisme
- Opérations non bloquantes
- Gestion des grandes quantités de données

## 🔍 Points d'Extension

- Nouveaux formats d'export
- Intégration d'autres APIs
- Plugins d'annotation personnalisés
