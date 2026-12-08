# Product Requirements Document · MeeVideo

**Statut** · Cadrage fonctionnel clôturé, exigences de référence du MVP Windows

**Produit** · MeeVideo, BisaMi AI

**Références** · [Vision](VISION.md) · [Catalogue](FEATURES.md) · [MVP](MVP.md) · [Analyse concurrentielle](../research/COMPETITIVE_ANALYSIS.md)

## 1. Résumé exécutif

Le MVP est un éditeur vidéo de bureau Windows où un créateur peut produire un montage court, reprendre son travail et exporter localement. La validation porte sur le parcours complet, la fidélité du rendu, l’intégrité des sources et la disponibilité hors ligne.

## 2. Contexte et justification

Les outils grand public documentent des parcours rapides et des formats sociaux. Les suites professionnelles illustrent la profondeur d’édition. Plusieurs outils libres couvrent déjà le montage et certains proposent la transcription. MeeVideo doit vérifier que simplicité, contrôle des fichiers et reprise fiable forment ensemble une proposition pertinente pour ses publics.

## 3. Vision produit

Maîtriser sa vidéo, des sources jusqu’au fichier partagé. Développer progressivement un éditeur libre et multiplateforme qui donne un résultat prévisible dans les opérations courantes.

## 4. Objectifs et non-objectifs

Livrer un flux Windows mono-utilisateur, local et non destructif avec une sortie 1080p. Le MVP exclut la coédition, la synchronisation de comptes, l’IA, la capture intégrée, les extensions, le HDR, le multicaméra et le portage. La 4K et les proxys sont reportés. Les essais techniques qualifieront la [stack privilégiée](../architecture/adr/0001-windows-mvp-stack.md) et la faisabilité de l’export.

## 5. Utilisateurs et personas

Le public couvre tous les niveaux, du premier montage pour TikTok au montage vidéo professionnel senior. P-01 est une créatrice de formats courts, P-02 un formateur alternant postes et conditions de connexion, P-03 une monteuse associative qui échange et déplace des sources, et P-04 un monteur senior qui recherche précision à l’image et fidélité du rendu. Ces personas sont hypothétiques. Leurs tâches sont décrites dans la [vision](VISION.md).

## 6. Cas d’utilisation

| ID | Acteur | Cas | Résultat | Validation |
|---|---|---|---|---|
| CU-01 | P-02 | Assembler un montage horizontal et ajuster le son | Fichier projet et vidéo lisible | V-01 |
| CU-02 | P-01 | Recadrer un plan pour un format vertical | Composition et sortie aux dimensions choisies | V-02 |
| CU-03 | P-03 | Restaurer après incident et retrouver un média déplacé | Montage reprenable et source reliée | V-03 |
| CU-04 | Tous | Gérer une destination inaccessible ou un arrêt | Rendu annulé ou en erreur, nouvelle tentative possible | V-04 |
| CU-05 | Tous | Monter sans compte, sans réseau ou au clavier | Commandes essentielles disponibles | V-05 |
| CU-06 | P-03 | Ouvrir un projet avec des chemins Unicode et traiter un fichier invalide | Diagnostic exploitable et montage préservé | V-06 |
| CU-07 | P-04 | Vérifier une coupe à l’image près, la synchronisation et la reprise d’un projet | Décisions de montage préservées et résultat fidèle à l’aperçu | V-01, V-03, PERF-01 |

## 7. Parcours utilisateurs

1. Créer un projet, choisir un profil et l’emplacement de sauvegarde.
2. Importer les sources. Afficher un résultat individuel et conserver les imports acceptés si un fichier échoue.
3. Disposer les médias sur les pistes, faire des coupes, équilibrer l’audio et ajouter un titre. Prévisualiser avant sauvegarde.
4. Retrouver le projet par ouverture locale. En cas d’incident, comparer le point de reprise à la dernière sauvegarde. Relier les fichiers nécessaires si leur emplacement a changé.
5. Choisir la destination. Valider le profil, observer progression ou erreur, puis ouvrir le fichier produit dans un lecteur externe.

## 8. Périmètre fonctionnel

Le projet rassemble références médias, profil, timeline et paramètres d’édition. Le chutier et la timeline servent des tâches distinctes. L’aperçu et le rendu utilisent les mêmes décisions de montage. Les opérations sur pistes, les droits sur les fichiers, les erreurs d’import et la restitution après incident font partie du périmètre.

## 9. Exigences fonctionnelles

Le catalogue fixe descriptions, dépendances et critères élémentaires. Les identifiants RF reprennent les identifiants catalogue. Les exigences ci-dessous sont obligatoires. Chaque Must Have dispose d’une vérification élémentaire dans le catalogue et d’un scénario d’intégration ci-dessous.

| Exigence | Fonction source | Comportement requis | Scénario |
|---|---|---|---|
| RF-PRJ-01 | PRJ-01 | Créer, nommer, enregistrer, fermer et rouvrir une composition. Un projet rouvert restitue ordre, positions et réglages. | V-01 |
| RF-PRJ-02 | PRJ-02 | Fixer format horizontal ou vertical et cadence. Le profil est conservé à la réouverture. | V-01, V-02 |
| RF-MED-01 | MED-01 | Importer des fichiers multiples et afficher leurs propriétés. Les fichiers de référence sont listés et prévisualisables. | V-01, V-06 |
| RF-MED-02 | MED-02 | Associer un fichier déplacé à sa référence. Relier un média conserve les coupes existantes. | V-03 |
| RF-EDT-01 | EDT-01 | Scinder, rogner, déplacer et supprimer des segments. Une coupe à l’image 90 produit deux segments contigus. | V-01 |
| RF-EDT-02 | EDT-02 | Annuler puis rétablir les opérations essentielles. Annuler puis rétablir dix opérations restitue le même état. | V-01 |
| RF-TLN-01 | TLN-01 | Superposer vidéo, image et audio sur plusieurs pistes. Deux pistes vidéo et deux audio sont lisibles ensemble. | V-01 |
| RF-TLN-02 | TLN-02 | Agrandir, défiler et positionner la tête de lecture. À zoom élevé la tête avance d’une image par commande. | V-01 |
| RF-PRV-01 | PRV-01 | Lire, mettre en pause et parcourir la composition. Lire depuis un point choisi reprend les couches actives. | V-01 |
| RF-AUD-01 | AUD-01 | Régler le gain par clip, couper le son et afficher les crêtes. Un clip en sourdine ne contribue pas au mix. | V-01 |
| RF-VFX-01 | VFX-01 | Modifier position, échelle, rotation et opacité. La même position est visible à l’aperçu et à l’export. | V-02 |
| RF-TXT-01 | TXT-01 | Ajouter du texte éditable avec position, taille et couleur. Un titre accentué exporté correspond à l’aperçu. | V-01 |
| RF-EXP-01 | EXP-01 | Rendre la composition en MP4 avec image et son. Le lecteur de référence lit le fichier sans filigrane. | V-01 |
| RF-EXP-02 | EXP-02 | Afficher l’état du rendu et permettre son arrêt. Annuler conserve un éventuel fichier cible préexistant intact. | V-04 |
| RF-KEY-01 | KEY-01 | Piloter lecture, coupe, sauvegarde et annulation au clavier. Une touche de montage ne coupe pas lors de la saisie d’un titre. | V-05 |
| RF-ACC-01 | ACC-01 | Naviguer dans les commandes essentielles avec libellés et focus visibles. Le parcours étalon passe au clavier sans piège de focus. | V-05 |
| RF-I18-01 | I18-01 | Présenter les commandes en français et gérer les caractères Unicode. Un projet avec chemins accentués rouvre correctement. | V-06 |
| RF-BAK-01 | BAK-01 | Écrire des points de reprise locaux et proposer une restauration. Un arrêt forcé permet de rouvrir un point récent valide. | V-03 |
| RF-SEC-01 | SEC-01 | Valider les fichiers et chemins, borner les ressources et gérer les échecs. Une entrée tronquée est rejetée sans écraser le projet. | V-06 |
| RF-SEC-02 | SEC-02 | Garder médias et diagnostics locaux par défaut. Une capture réseau du parcours ne montre aucun envoi par l’application. | V-05 |
| RF-OFF-01 | OFF-01 | Exécuter le parcours principal sans réseau après installation. Créer, monter, récupérer et exporter réseau coupé. | V-05 |
| RF-CRE-01 | CRE-01 | Composer en 9:16 et ajuster manuellement les plans. Un projet vertical produit 1080 × 1920. | V-02 |

## 10. Exigences non fonctionnelles

| ID | Exigence | Validation |
|---|---|---|
| RNF-01 | La sauvegarde conserve une version réouvrable si l’écriture échoue ou est interrompue. | Arrêts à plusieurs étapes d’écriture, lecture du dernier état valide |
| RNF-02 | L’échec d’une commande revient à un état cohérent et indique l’action concernée. | Tests disque plein, chemin inaccessible et lecture d’une entrée tronquée |
| RNF-03 | Le projet est versionné. Une version inconnue ou incompatible est signalée sans réécrire le fichier. | Jeux de fichiers valides, anciens pris en charge et issus d’une version inconnue |
| RNF-04 | Les erreurs média sont compréhensibles en français et identifient l’élément à corriger. | Vérification des messages V-03, V-04 et V-06 |
| RNF-05 | Le même projet et le même profil produisent une durée et une composition identiques à réglages constants. | Deux exports et inspection des images et du mixage, sans imposer l’identité binaire |

## 11. Règles de gestion

- **RG-01** · Les références d’entrée sont lues. Toute édition s’applique à la composition et laisse les originaux intacts.
- **RG-02** · L’instant de début est inclus et la fin exclue. La coupe se place sur une frontière d’image du projet. Les pistes se composent selon leur ordre et les pistes audio actives alimentent le mix.
- **RG-03** · Une reliaison conserve les positions et points de coupe. Une source trop courte ou incompatible produit un avertissement et demande une décision avant le rendu.
- **RG-04** · Un média nécessaire manquant bloque l’export. Un remplacement de sortie requiert un choix explicite et la sortie existante reste disponible en cas d’échec avant finalisation. Une destination déjà utilisée par un rendu actif est refusée.
- **RG-05** · La restauration conserve le dernier fichier explicitement sauvegardé et permet à l’utilisateur d’enregistrer l’état rétabli sous un autre nom.
- **RG-06** · Le texte accentué et le cadrage sont vérifiés à l’aperçu et à l’export. Les réglages d’aperçu éventuels restent indépendants du rendu final.

## 12. Exigences de performance

Seuils provisoires, à qualifier sur un scénario de 60 secondes, deux pistes vidéo 1080p et deux pistes audio, avec une image fixe et un titre. Poste candidat Windows 11 x64, 16 Go de RAM, SSD local, processeur milieu de gamme à préciser et GPU intégré. Tester trois exécutions avec paramètres et pilotes consignés.

| ID | Cible proposée | Mesure |
|---|---|---|
| PERF-01 | Aperçu 30 i/s avec ≤ 5 % d’images manquées et un décalage A/V ≤ 80 ms | Lecture continue sur les 60 secondes du corpus étalon |
| PERF-02 | Actions de coupe et de déplacement au 95e centile ≤ 200 ms | Mesurer de la commande au retour visuel sur au moins 30 opérations |
| PERF-03 | Export 1080p en ≤ 120 s sur le poste étalon | Temps entre lancement et finalisation du fichier |
| PERF-04 | Point de reprise âgé de ≤ 60 s en régime nominal | Arrêts forcés après modifications successives, hors indisponibilité disque |

## 13. Sécurité et confidentialité

- **SEC-R01** · Importer sans exécuter le contenu embarqué. Contrôler les entrées invalides, limites de taille et chemins, puis vérifier avec le corpus V-06.
- **SEC-R02** · Garder les médias, projets et diagnostics locaux au MVP. Vérifier l’absence d’envoi applicatif et de compte obligatoire avec V-05.
- **SEC-R03** · Protéger les originaux et les exports précédents lors d’échecs ou d’annulations. Vérifier par comparaison d’empreintes avant et après V-04 et V-06.

## 14. Accessibilité

- **A11Y-01** · Réaliser V-01 au clavier. Le focus demeure visible, traverse les commandes dans un ordre cohérent et sort de chaque composant.
- **A11Y-02** · Donner un nom accessible aux actions essentielles et communiquer erreurs et états par texte en plus de la couleur. Vérifier les commandes avec les outils d’accessibilité du poste et des utilisateurs pilotes.
- **A11Y-03** · Viser un contraste minimal de 4,5:1 pour le texte courant et 3:1 pour les composants actifs essentiels, à mesurer pour chaque thème livré. Les extensions d’usage lecteur d’écran pour la timeline détaillée suivent ACC-02.
- **DES-01** · Pour les futures propositions, prendre pour références Creative Purple `#7C3AED`, Deep Black `#0F1117`, Pure White `#FFFFFF`, Space Grotesk pour les titres et Inter pour l’interface. Vérifier cohérence, lisibilité et compatibilité claire et sombre. Conserver l’identité et le logo existants. Les chartes et supports de communication sont gérés hors dépôt.

## 15. Compatibilité

**COMP-01** · Qualifier d’abord Windows 11 x64, sur volumes locaux, en SDR 1080p à 30 i/s. Tester 1920 × 1080 et 1080 × 1920. Déterminer la configuration minimale après essais.

**COMP-02** · Corpus proposé : MP4/H.264, WAV PCM, MP3, PNG et JPEG, avec un MP4 à cadence variable comme cas à qualifier. MP4/H.264/AAC constitue le profil d’export candidat. Tester lecture de la sortie dans deux lecteurs retenus à la validation et documenter les variantes reconnues, les limites et les motifs de refus. La décision de distribution dépend des droits et de la faisabilité.

## 16. Fonctionnement hors ligne

**OFF-R01** · Après installation, création, import local, édition, reprise et export restent utilisables sans connexion et sans téléchargement additionnel pour le profil de base. Refaire V-01 à V-04 selon V-05.

## 17. Intelligence artificielle

**IA-R01** · L’IA est reportée. Toute future capacité doit indiquer traitement local ou distant, données utilisées, caractère facultatif, correction et annulation possibles. Pour une option distante, vérifier que la tâche attend une action et un consentement explicites. Pour AI-01, mesurer le taux d’erreur et l’effort de correction sur des corpus autorisés et représentatifs, dont des accents francophones variés. Établir avant diffusion les droits des modèles et médias, les ressources consommées et un seuil de qualité.

## 18. Contraintes open source

**OS-R01** · MeeVideo est sous [licence MIT](../../LICENSE). Inventorier droits et provenance des futures dépendances, polices, modèles et ressources redistribuées. L’acceptation de distribution exige un inventaire vérifié et la résolution des restrictions sur les composants utilisés.

## 19. Périmètre du MVP

Les 22 exigences Must Have conditionnent la sortie. Les sept Should Have sont candidates après vérification du noyau et les deux Could Have restent optionnelles. Le report des W et les correspondances d’identifiants figurent dans le [MVP](MVP.md).

## 20. Critères d’acceptation

Exécuter V-01 à V-06 sur le corpus et le matériel retenus. Vérifier les critères de chaque Must Have, les exigences non fonctionnelles et les mesures PERF. Inspecter résolution, durée, absence de filigrane, audibilité des pistes, cadrage et titres dans les deux lecteurs sélectionnés. Enregistrer résultats, versions, écarts, décisions et preuves. Toute dérogation à un critère de sortie exige une validation explicite.

## 21. Indicateurs de succès

Relever la part de premières sessions aboutissant à un export sans assistance, le temps médian jusqu’à la première lecture externe, le taux de scénarios hors ligne réussis et la fenêtre effective de reprise. Propositions formatives : 4 sessions abouties sur 5, médiane ≤ 15 min, tous les parcours essentiels disponibles hors ligne, perte nominale ≤ 60 s. Utiliser observations de tests et résultats volontaires.

## 22. Risques et contraintes

Le profil matériel et les formats courants doivent être qualifiés. Les risques majeurs concernent les droits de distribution, décalages A/V, incohérences d’aperçu, pertes lors d’écritures interrompues et glissement du périmètre. Voir la matrice du [MVP](MVP.md), notamment les mesures pour médias à cadence variable et espaces disque insuffisants.

## 23. Hypothèses

Un parcours local limité à quelques formats peut couvrir un premier montage utile chez les personnes débutantes comme chez les professionnels sur le périmètre Windows. Le profil 1080p/30 et la cible matérielle restent des hypothèses de qualification du MVP. L’interface française et la simplicité de récupération pourraient créer une préférence mesurable. La première cible est individuelle. Confirmer ces hypothèses par des entretiens et sessions observées avec plusieurs niveaux d’expérience, dont des créateurs de formats courts et des monteurs seniors.

## 24. Points à instruire après le cadrage

1. Recruter des testeurs aux deux extrémités du public cible et constituer un corpus redistribuable. Fixer modèles, versions de Windows, pilotes, lecteurs de contrôle et conditions d’essai.
2. Qualifier la cadence variable sur des rushes de téléphone. Un média hors matrice doit produire un motif exploitable et préserver la session.
3. Vérifier la faisabilité et les droits de distribution de MP4/H.264/AAC avant l’adoption du profil d’export.
4. Mesurer les objectifs de réactivité, d’export et de reprise avant de fixer la configuration minimale et de confirmer les seuils de sortie.
5. Qualifier la [stack et le format de projet proposés](../architecture/adr/0001-windows-mvp-stack.md) avant de lancer l’implémentation. Appliquer la [configuration GitHub](../development/GITHUB_SETUP.md) après autorisation de publication.

## 25. Perspectives d’évolution

Consolider d’abord stabilité, durabilité et compatibilité. Étendre ensuite le montage avancé, le bureau multiplateforme, les assistances IA, le mobile, le Web et enfin l’écosystème d’extensions selon les validations de la [feuille de route](../../ROADMAP.md).
