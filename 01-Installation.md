# 📦 Installation et Configuration

## 🖥️ Prérequis Système

### Configuration Minimale
- Python 3.8 ou supérieur
- Système d'exploitation : 
  * Windows 10/11
  * macOS 10.15+
  * Linux (Ubuntu 20.04 ou équivalent)
- 4 Go de RAM minimum
- 2 Go d'espace disque

### Dépendances Principales
- PyQt6
- SQLite
- Requests
- Pillow
- Pandas

## 🚀 Étapes d'Installation

### 1. Clonage du Dépôt

```bash
# Clonez le dépôt GitHub
git clone https://github.com/Yannis/Dataset_creator.git
cd votre/emplacement/Dataset_creator
```

### 2. Configuration de l'Environnement Virtuel

```bash
# Créer un environnement virtuel
python -m venv venv

# Activer l'environnement virtuel
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 3. Installation des Dépendances

```bash
# Installer les dépendances
pip install -r requirements.txt
```

## 🔧 Configuration Mapillary

### Génération du Token API

1. Créez un compte sur [Mapillary](https://www.mapillary.com/)
2. Accédez aux paramètres de développeur
3. Générez un nouveau token API

### Configuration du Fichier

Créez ou éditez `src/config/mapillary_config.json` :

```json
{
  "api": {
    "mapillary_token": "VOTRE_TOKEN_ICI",
    "mapillary_url": "https://graph.mapillary.com"
  }
}
```

## 🖱️ Première Utilisation

```bash
# Se mettre dans le dossier contenant le coeur du projet : client_lourd
cd client_lourd
# Lancer l'application
python main.py
```

## ⚠️ Résolution de Problèmes Courants

### Erreurs de Dépendances
- Assurez-vous d'utiliser pip avec l'environnement virtuel activé
- Vérifiez la compatibilité des versions de Python

### Problèmes de Connexion Mapillary
- Validez votre token API
- Vérifiez votre connexion internet
- Contactez le support Mapillary si nécessaire

## 🔒 Sécurité

- Ne partagez jamais votre token API
- Utilisez un environnement virtuel
- Gardez vos dépendances à jour

## 📋 Prochaines Étapes

- Configurer vos préférences
- Importer votre premier dataset
- Explorer l'interface utilisateur
