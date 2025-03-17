<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🛠️ Dépannage et Résolution de Problèmes</h1>
<h2>🚨 Erreurs Courantes</h2>
<h3>1. Problèmes de Connexion Mapillary</h3>
<h4>Symptômes</h4>
<ul>
<li>Token API invalide</li>
<li>Aucune image récupérée</li>
<li>Erreurs de connexion</li>
</ul>
<h4>Solutions</h4>
<ol>
<li>Vérifiez votre token API</li>
<li>Assurez-vous d'avoir une connexion internet stable</li>
<li>Régénérez le token dans votre compte Mapillary</li>
</ol>
<pre><code class="language-bash"># Vérification du token
python -c "from src.services.api_service import APIService; print(APIService().verify_token())"
</code></pre>
<h3>2. Erreurs d'Installation</h3>
<h4>Problèmes de Dépendances</h4>
<ul>
<li>Incompatibilité de versions Python</li>
<li>Packages manquants</li>
</ul>
<h4>Étapes de Résolution</h4>
<ol>
<li>Vérifiez la version de Python</li>
</ol>
<pre><code class="language-bash">python --version
</code></pre>
<ol start="2">
<li>Réinstallez les dépendances</li>
</ol>
<pre><code class="language-bash">pip install -r requirements.txt --upgrade
</code></pre>
<h3>3. Problèmes d'Import de Dataset</h3>
<h4>Erreurs Courantes</h4>
<ul>
<li>Format de fichier non reconnu</li>
<li>Annotations invalides</li>
<li>Images corrompues</li>
</ul>
<h4>Guide de Diagnostic</h4>
<ol>
<li>Vérifiez la console pour les messages d'erreur</li>
<li>Validez le format de vos fichiers</li>
<li>Utilisez le mode débogage</li>
</ol>
<h3>4. Erreurs d'Export</h3>
<h4>Types de Problèmes</h4>
<ul>
<li>Exports incomplets</li>
<li>Perte de données</li>
<li>Problèmes de format</li>
</ul>
<h4>Procédure de Vérification</h4>
<ol>
<li>Validez le dataset avant export</li>
<li>Utilisez l'option de prévisualisation</li>
<li>Vérifiez les logs d'export</li>
</ol>
<h2>🔍 Diagnostics Avancés</h2>
<h3>Activation du Mode Débogage</h3>
<pre><code class="language-python"># Dans votre configuration
{
    "debug_mode": true,
    "log_level": "DEBUG"
}
</code></pre>
<h3>Collecte d'Informations de Débogage</h3>
<pre><code class="language-bash"># Générer un rapport de débogage
python debug_report.py
</code></pre>
<h2>📋 Tableaux de Résolution</h2>
<h3>Import Mapillary</h3>

Erreur | Cause Possible | Solution
-- | -- | --
Token Invalide | Expiration | Régénérer le token
Aucune Image | Filtre trop strict | Élargir la zone de recherche
Erreur de Connexion | Problème réseau | Vérifier la connexion


<h2>🆘 Support et Ressources</h2>
<h3>Canaux de Support</h3>
<ul>
<li>Issues GitHub</li>
<li>Forum de la communauté</li>
<li>Support technique</li>
</ul>
<h3>Informations à Fournir</h3>
<ul>
<li>Version de l'application</li>
<li>Système d'exploitation</li>
<li>Message d'erreur complet</li>
<li>Étapes pour reproduire</li>
</ul>
<h2>🛡️ Prévention des Erreurs</h2>
<h3>Bonnes Pratiques</h3>
<ul>
<li>Mettre à jour régulièrement</li>
<li>Sauvegarder fréquemment</li>
<li>Valider les datasets avant opérations</li>
</ul>
<h3>Outils de Validation</h3>
<pre><code class="language-python"># Exemple de validation de dataset
def validate_dataset(dataset):
    """
    Vérifie l'intégrité d'un dataset
    """
    errors = []
    
    # Vérifications multiples
    if not dataset.images:
        errors.append("Aucune image dans le dataset")
    
    # Validation des annotations
    for image in dataset.images:
        for annotation in image.annotations:
            # Vérifications spécifiques
            pass
    
    return errors
</code></pre>
<h2>📊 Logging et Suivi</h2>
<h3>Configuration des Logs</h3>
<ul>
<li>Niveau de log configurable</li>
<li>Journalisation détaillée</li>
<li>Rotation des fichiers de log</li>
</ul>
<h2>🔄 Mise à Jour et Maintenance</h2>
<h3>Processus de Mise à Jour</h3>
<ol>
<li>Sauvegarder la configuration</li>
<li>Mettre à jour le dépôt</li>
<li>Réinstaller les dépendances</li>
<li>Vérifier la compatibilité</li>
</ol></body></html><!--EndFragment-->
</body>
</html>