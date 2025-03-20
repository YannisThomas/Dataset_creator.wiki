# 📘 Guide Utilisateur Complet

## 🎬 Workflow Principal

### 1. Lancement de l'Application

- Ouvrez un terminal
- Activez votre environnement virtuel
- Lancez `python votre/emplacement/Dataset_creator/client_lourd/main.py`

### 2. Fonctionnalités Disponibles
Une fois l'application lancée, voici les principales fonctionnalités disponible et comment les utiliser : 

#### Import de Données depuis Mapillary
- Accédez au menu déroulant Fichier > Import > Depuis Mapillary
- Sélectionnez une zone géographique dans la liste (avec un rayon de scan modifiable)
- FAIRE ATTENTION au nombre d'images voulues (ceci pouvant impacter la durée de l'import)
- Lancez la prévisualisation
- Validez l'import en cliquant sur "importer", la création d'un dataset vous sera proposée, sélectionnez oui
- Après l'importation, un résumé affiche le nombre d'images et d'annotations
- Retour automatique à la fenêtre principale

#### Annotation des Images
- Sélectionnez une image à annoter dans la liste des images sur la gauche afin qu'elle s'affiche, ainsi que ses annotations, dans la fenêtre de visualisation au centre
- Pour zoomer et dézoomer, utilisez la molette de la souris
- Dans la partie droite de l'interface, la liste des annotations propre à l'image sélectionnée apparait, cliquez sur une pour modifier les classes ou la précision et ajouter/supprimer des annotations en cliquant sur le bouton éditer dans la partie droite
- Dans la partie centrale, vous pouvez modifier la bounding box d'une annotation sélectionner dans la partie de droite en cliquant sur éditer dans la partie centrale, et glisser les arrêtes ou angles de l'annotation


#### Export du Dataset
- Accédez au menu d'export via le bouton Exporter en haut puis sélectionnez le format d'export du dataset (Seulement YOLO de fonctionnel pour l'instant)
- Sélectionnez l'emplacement d'export du dataset
- Une fenetre de confirmation d'export s'ouvrira
- Vous pouvez quitter l'application, une sauvegarde vous sera proposée au préalable

#### Ouverture d'un dataset pré-enregistrer via l'export
- Accédez au menu déroulant Fichier > Ouvrir Dataset
- Parcourez vos fichiers vers l'emplacement de l'export
- Selectionner le fichier en .json portant le nom de l'import (Zone géographique et Rayon)

### 3. Import de Données depuis Mapillary

#### Étape 1 : Sélection de la Zone

Utilisez l'interface de sélection géographique

Spécifiez une bounding box

Latitude minimale/maximale

Longitude minimale/maximale

#### Étape 2 : Paramètres d'Import

Nombre maximal d'images

Filtres optionnels

Type de panneaux

Période de capture

#### Étape 3 : Prévisualisation

Vérifiez les images importées

Examinez les annotations automatiques

Filtrez manuellement si nécessaire
### 4. Annotation des Images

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
