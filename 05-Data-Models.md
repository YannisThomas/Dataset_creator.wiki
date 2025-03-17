# 📊 Modèles de Données

## 🏗️ Structure Principale

### Classe Dataset
```python
class Dataset:
    """Représente un jeu de données complet"""
    def __init__(
        self, 
        name: str, 
        version: str,
        path: Path,
        classes: Dict[int, str]
    ):
        self.name = name
        self.version = version
        self.path = path
        self.classes = classes
        self.images: List[Image] = []
```

### Classe Image
```python
class Image:
    """Représente une image dans un dataset"""
    def __init__(
        self, 
        id: str, 
        path: Path,
        width: int,
        height: int,
        source: ImageSource
    ):
        self.id = id
        self.path = path
        self.width = width
        self.height = height
        self.source = source
        self.annotations: List[Annotation] = []
```

### Classe Annotation
```python
class Annotation:
    """Représente une annotation sur une image"""
    def __init__(
        self, 
        class_id: int,
        bbox: BoundingBox,
        type: AnnotationType = AnnotationType.BBOX
    ):
        self.class_id = class_id
        self.bbox = bbox
        self.type = type
```

## 📝 Types d'Annotations

### Types Supportés
- Bounding Box (BBOX)
- Segmentation (en développement)
- Points clés (en développement)

## 🌍 Sources d'Images

### Types de Sources
- Local
- Mapillary
- URL distante
- Importation personnalisée

## 🏷️ Gestion des Classes

### Mapping des Classes
- ID unique
- Nom lisible
- Catégorie (optionnel)

### Exemple de Mapping
```python
classes = {
    0: "Panneau Stop",
    1: "Limite de Vitesse",
    2: "Passage Piéton"
}
```

## 📏 Bounding Box

### Format Normalisé
- Coordonnées entre 0 et 1
- (x, y, width, height)

### Validation
- Vérification des limites
- Ajustement automatique

## 🔍 Métadonnées

### Informations Supplémentaires
- Date de création
- Source originale
- Propriétés personnalisées

## 🧩 Enums et Types

### ImageSource
```python
class ImageSource(Enum):
    LOCAL = "local"
    MAPILLARY = "mapillary"
    REMOTE = "remote"
```

### AnnotationType
```python
class AnnotationType(Enum):
    BBOX = "bbox"
    SEGMENTATION = "segmentation"
    KEYPOINT = "keypoint"
```

## 💾 Sérialisation

### Formats Supportés
- JSON
- Pickle (pour le cache)
- Format spécifique aux datasets (YOLO, COCO)

## 🚀 Extensibilité

### Personnalisation
- Ajout de nouveaux types d'annotations
- Extension des métadonnées
- Création de plugins de mapping

## 🔒 Validation

### Vérifications Automatiques
- Cohérence des données
- Complétude des annotations
- Conformité aux formats

## 📈 Statistiques

### Métriques Calculées
- Nombre total d'images
- Nombre d'annotations
- Distribution des classes