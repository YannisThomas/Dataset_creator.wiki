# 📘 Guide Utilisateur Complet

## 🎬 Workflow Principal

### 1. Lancement de l'Application

- Ouvrez un terminal
- Activez votre environnement virtuel
- Lancez `python votre/emplacement/Dataset_creator/client_lourd/main.py`

### 2. Import de Données depuis Mapillary

#### Étape 1 : Sélection de la Zone
- Utilisez l'interface de sélection géographique
- Spécifiez une bounding box
  * Latitude minimale/maximale
  * Longitude minimale/maximale

#### Étape 2 : Paramètres d'Import
- Nombre maximal d'images
- Filtres optionnels
  * Type de panneaux
  * Période de capture

#### Étape 3 : Prévisualisation
- Vérifiez les images importées
- Examinez les annotations automatiques
- Filtrez manuellement si nécessaire

### 3. Annotation des Images

#### Outils d'Annotation
- Redimensionner les bounding boxes
- Modifier les classes
- Ajouter/Supprimer des annotations
- Ajuster la confiance des annotations

### 4. Export du Dataset

#### Formats Supportés
- [x] YOLO (Recommandé)
- [ ] COCO (En développement)
- [ ] VOC (En développement)

#### Étapes d'Export
1. Sélectionnez le format
2. Choisissez le répertoire de destination
3. Configurer les options d'export
   - Ratio train/validation/test
   - Inclusion des images
   - Compression

## 🛠️ Fonctionnalités Avancées

### Gestion des Datasets
- Ouvrir un dataset existant
- Fusionner des datasets
- Générer des statistiques

### Configuration
- Personnalisation des paramètres
- Gestion des préférences utilisateur

## 💡 Conseils et Meilleures Pratiques

### Import
- Utilisez des zones géographiques restreintes
- Filtrez rigoureusement vos images
- Vérifiez toujours les annotations automatiques

### Annotation
- Soyez précis avec les bounding boxes
- Vérifiez la cohérence des classes
- Utilisez la prévisualisation

### Export
- Exportez régulièrement
- Conservez plusieurs versions
- Documentez vos modifications

## 🚨 Erreurs Courantes et Solutions

### Import
- Aucune image trouvée : Vérifiez la zone géographique
- Token Mapillary invalide : Régénérez le token

### Annotation
- Annotations imprécises : Ajustez manuellement
- Classes incorrectes : Corrigez dans l'éditeur

### Export
- Erreurs de format : Vérifiez les paramètres
- Datasets incomplets : Réimportez ou corrigez

## 🔍 Fonctionnalités Expertes

### Mode Débogage
- Activer les logs détaillés
- Exporter les logs pour support technique

### Automatisation
- Scripts d'import/export personnalisés
- Intégration avec d'autres outils

## 📊 Statistiques et Rapports

- Générateur de rapports de dataset
- Analyse de distribution des classes
- Visualisation des annotations
