# Instructions aux agents

## 1. Périmètre et autorité

Respecter les spécifications fonctionnelles et techniques validées. En cas d’écart ou d’ambiguïté structurante, le consigner et demander validation avant de modifier le périmètre. Les documents préliminaires servent de propositions. À la phase de cadrage, limiter le travail aux livrables autorisés.

## 2. Langues et noms

Rédiger la documentation projet en français, au format Markdown, avec sections numérotées et liens relatifs. Utiliser l’anglais pour le code, les identifiants et les conventions techniques ainsi que pour les noms de fichiers et répertoires. Suivre les conventions de la future stack une fois validée. Préserver les identifiants des exigences et tracer leurs évolutions.

## 3. Qualité et maintenance

Préférer des modifications ciblées, des responsabilités claires et des comportements vérifiables. Respecter les données de projet existantes et documenter la compatibilité des formats, les migrations et les cas d’erreur. Ajouter et exécuter des tests adaptés aux changements d’implémentation, dont les régressions pertinentes et les parcours normaux et dégradés. Signaler les vérifications exécutées et leurs limites.

## 4. Sécurité et confidentialité

Traiter les médias, métadonnées, chemins, projets et extensions comme des entrées non fiables. Minimiser les permissions et les données collectées. Protéger l’intégrité des sources et du projet. Exclure secrets et données privées des commits, journaux et jeux de test. Examiner provenance, droits et licences avant toute dépendance ou ressource distribuée.

## 5. Compatibilité et décisions techniques

Cibler Windows d’abord et documenter les dépendances spécifiques à la plateforme. Évaluer l’incidence des changements sur macOS, Linux, Android, iOS et Web. Consigner les décisions techniques structurantes sous `docs/architecture/adr/`, avec contexte, alternatives, conséquences et statut. Obtenir une validation avant tout choix ou changement structurant concernant stack, moteur, format de projet, licence, IA ou données. Maintenir l’alignement entre exigences, comportement et tests.

## 6. Ressources

Placer les ressources propres à chaque application dans son dossier, par exemple sous `apps/desktop/assets/`. Y conserver les ressources nécessaires au logiciel. Garder les chartes de marque, supports de communication et documents de branding hors dépôt. Toute modification de l’identité requiert une validation.
