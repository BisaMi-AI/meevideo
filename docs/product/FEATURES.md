# Catalogue fonctionnel MeeVideo

**Statut** · Catalogue de référence du cadrage fonctionnel

**Références** · [Vision](VISION.md) · [MVP](MVP.md) · [PRD](PRD.md) · [Analyse concurrentielle](../research/COMPETITIVE_ANALYSIS.md)

## 1. Méthode

La priorité MoSCoW porte sur le MVP Windows. Must Have (M) conditionne la validation, Should Have (S) est souhaitable et se reporte sur décision explicite, Could Have (C) est optionnel et Won’t Have (W) est hors périmètre MVP. La cible suit les phases de la [roadmap](../../ROADMAP.md). Complexité relative : F faible, M moyenne, H haute. Les dépendances indiquent les prérequis directs. Les exemples d’acceptation seront complétés lors de la spécification.

## 2. Répartition

| Domaine | Must | Should | Could | Won’t |
|---|---:|---:|---:|---:|
| Gestion des projets | 2 | 0 | 1 | 0 |
| Gestion et importation des médias | 2 | 1 | 0 | 1 |
| Montage vidéo | 2 | 1 | 0 | 1 |
| Timeline multipiste | 2 | 1 | 0 | 1 |
| Prévisualisation vidéo | 1 | 1 | 0 | 1 |
| Montage et traitement audio | 1 | 1 | 0 | 1 |
| Effets visuels | 1 | 0 | 0 | 1 |
| Transitions | 0 | 1 | 0 | 1 |
| Filtres et correction colorimétrique | 0 | 0 | 0 | 2 |
| Texte et typographie | 1 | 0 | 0 | 1 |
| Titres et animations | 0 | 0 | 0 | 1 |
| Sous-titrage | 0 | 0 | 0 | 2 |
| Masques et incrustations | 0 | 0 | 0 | 2 |
| Images clés | 0 | 0 | 0 | 1 |
| Animation et motion graphics | 0 | 0 | 0 | 1 |
| Enregistrement audio, vidéo et écran | 0 | 0 | 0 | 2 |
| Intelligence artificielle | 0 | 0 | 0 | 4 |
| Modèles et presets | 0 | 0 | 0 | 1 |
| Exportation et encodage | 2 | 0 | 0 | 1 |
| Accélération matérielle | 0 | 0 | 0 | 1 |
| Personnalisation de l’interface | 0 | 1 | 0 | 1 |
| Raccourcis clavier | 1 | 0 | 0 | 1 |
| Accessibilité | 1 | 0 | 0 | 1 |
| Internationalisation | 1 | 0 | 0 | 1 |
| Extensions et plugins | 0 | 0 | 0 | 2 |
| Collaboration | 0 | 0 | 0 | 2 |
| Sauvegarde et récupération | 1 | 0 | 0 | 1 |
| Confidentialité et sécurité | 2 | 0 | 0 | 0 |
| Fonctionnement hors ligne | 1 | 0 | 0 | 0 |
| Créateurs de contenu | 1 | 0 | 0 | 1 |
| Interopérabilité | 0 | 0 | 0 | 1 |
| Qualité et diagnostic | 0 | 0 | 1 | 1 |
| **Total (69)** | 22 | 7 | 2 | 38 |

## 3. Fonctionnalités

### 3.1. Gestion des projets

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| PRJ-01 | Cycle de vie du projet | Créer, nommer, enregistrer, fermer et rouvrir une composition | Reprendre un montage | Continuité du travail | M | M | — | Fichier local, versionné | MVP | Un projet rouvert restitue ordre, positions et réglages |
| PRJ-02 | Profil du projet | Fixer format horizontal ou vertical et cadence | Préparer un format de diffusion | Cadrage cohérent | M | M | PRJ-01 | 1080p, 30 i/s proposés | MVP | Le profil est conservé à la réouverture |
| PRJ-03 | Duplication et projets récents | Dupliquer un projet et retrouver les derniers ouverts | Créer des variantes | Réutilisation rapide | C | F | PRJ-01 | Ignorer proprement les chemins disparus | MVP | Modifier une copie laisse l’original intact |

### 3.2. Gestion et importation des médias

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| MED-01 | Import vidéo, audio et image | Importer des fichiers multiples et afficher leurs propriétés | Assembler des sources variées | Démarrage rapide | M | H | PRJ-01 | Matrice de formats limitée | MVP | Les fichiers de référence sont listés et prévisualisables |
| MED-02 | Reliaison de média | Associer un fichier déplacé à sa référence | Ouvrir un projet après déplacement | Évite les reconstructions | M | M | MED-01 | Validation du remplacement | MVP | Relier un média conserve les coupes existantes |
| MED-03 | Tri, dossiers et recherche | Organiser le chutier par dossiers et critères | Retrouver les sources | Réduit le temps de recherche | S | M | MED-01 | Recherche locale | MVP | Un filtre trouve des fichiers par nom et type |
| MED-04 | Transcodage intermédiaire | Créer un intermédiaire pour des sources difficiles | Monter des rushes atypiques | Lecture plus prévisible | W | H | MED-01 | Espace disque et provenance | Phase 2 | Après conversion, les références gardent leur durée attendue |

### 3.3. Montage vidéo

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| EDT-01 | Coupe et déplacement | Scinder, rogner, déplacer et supprimer des segments | Construire un récit | Montage non destructif | M | H | TLN-01 | Précision à l’image | MVP | Une coupe à l’image 90 produit deux segments contigus |
| EDT-02 | Annulation et rétablissement | Annuler puis rétablir les opérations essentielles | Corriger une erreur | Encourage l’exploration | M | H | EDT-01 | Historique de session | MVP | Annuler puis rétablir dix opérations restitue le même état |
| EDT-03 | Vitesse et arrêt sur image | Appliquer une vitesse constante ou figer une image | Ajuster le rythme | Plus de liberté narrative | S | H | EDT-01 | Règles audio à valider | MVP | Un clip de 10 s à 2× dure 5 s |
| EDT-04 | Montage de précision | Ajouter coulissement, glissement et doublures multicaméra synchronisées | Monter des prises longues ou multiples | Accélère les retouches | W | H | EDT-01,TLN-01 | Règles de synchronisation | Phase 3 | Un changement d’angle conserve la position de la piste maîtresse |

### 3.4. Timeline multipiste

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| TLN-01 | Pistes audio et vidéo | Superposer vidéo, image et audio sur plusieurs pistes | Mélanger dialogue, musique et habillage | Composition en couches | M | H | MED-01,PRJ-02 | Ordre visuel déterministe | MVP | Deux pistes vidéo et deux audio sont lisibles ensemble |
| TLN-02 | Navigation temporelle | Agrandir, défiler et positionner la tête de lecture | Trouver le point de coupe | Précision d’édition | M | M | TLN-01 | Repères à l’image | MVP | À zoom élevé la tête avance d’une image par commande |
| TLN-03 | Magnétisme et contrôle des pistes | Aligner sur les bords et verrouiller ou isoler une piste | Éviter les décalages accidentels | Montage plus rapide | S | M | TLN-01 | Magnétisme désactivable | MVP | Une piste verrouillée refuse une suppression |
| TLN-04 | Séquences imbriquées | Réutiliser une séquence dans une autre | Structurer un projet long | Montage modulaire | W | H | TLN-01 | Cycles interdits | Phase 3 | Une séquence imbriquée suit ses modifications sources |

### 3.5. Prévisualisation vidéo

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| PRV-01 | Lecture du montage | Lire, mettre en pause et parcourir la composition | Vérifier image et son avant export | Retour immédiat | M | H | TLN-01,TLN-02 | Synchronisation A/V | MVP | Lire depuis un point choisi reprend les couches actives |
| PRV-02 | Qualité d’aperçu réduite | Réduire la résolution de lecture sans toucher au projet | Monter sur une machine modeste | Meilleure fluidité | S | H | PRV-01 | Paramètre indépendant de l’export | MVP | Changer la qualité conserve les dimensions du fichier exporté |
| PRV-03 | Proxys et cache | Créer des copies allégées et gérer le cache | Monter des médias lourds | Lecture plus fluide | W | H | MED-01,PRV-02 | Rendu final sur les originaux | Phase 2 | Avec proxy actif, l’export utilise la source originale |

### 3.6. Montage et traitement audio

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| AUD-01 | Niveau, silence et indicateur | Régler le gain par clip, couper le son et afficher les crêtes | Équilibrer voix et musique | Audio exploitable | M | M | TLN-01,PRV-01 | Indicateur de saturation | MVP | Un clip en sourdine ne contribue pas au mix |
| AUD-02 | Fondus audio | Appliquer un fondu d’entrée et de sortie | Éviter les ruptures de niveau | Transitions propres | S | M | AUD-01 | Durée bornée au clip | MVP | Le gain varie progressivement sur la durée choisie |
| AUD-03 | Mixage, égalisation et loudness | Égaliser, compresser et mesurer une cible sonore | Uniformiser les dialogues | Rendu cohérent | W | H | AUD-01 | Unité et cible explicites | Phase 3 | Le relevé LUFS est reproductible sur un fichier étalon |

### 3.7. Effets visuels

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| VFX-01 | Transformation et opacité | Modifier position, échelle, rotation et opacité | Recadrer et superposer | Permet les compositions simples | M | M | TLN-01,PRV-01 | Coordonnées liées au projet | MVP | La même position est visible à l’aperçu et à l’export |
| VFX-02 | Bibliothèque d’effets | Empiler flou, netteté et stabilisation réglables | Corriger ou styliser une prise | Souplesse de traitement | W | H | VFX-01 | Stabilisation selon corpus | Phase 3 | Réordonner deux effets change le résultat sans altérer la source |

### 3.8. Transitions

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| TRN-01 | Fondu enchaîné | Insérer une transition à durée réglable | Adoucir une coupe | Rythme visuel | S | M | EDT-01,PRV-01 | Sources disponibles aux bords | MVP | Les deux sources sont visibles au milieu du fondu |
| TRN-02 | Transitions paramétrées | Ajouter volets et transitions directionnelles | Varier les raccords | Styles réutilisables | W | M | TRN-01 | Paramètres explicites | Phase 3 | Inverser la direction inverse le mouvement rendu |

### 3.9. Filtres et correction colorimétrique

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| COL-01 | Correction primaire | Ajuster exposition, contraste, saturation et balance | Harmoniser les plans | Rendu visuel cohérent | W | M | PRV-01 | SDR en première étape | Phase 3 | Une mire donne le même résultat à l’aperçu et à l’export |
| COL-02 | LUT, scopes et HDR | Analyser le signal et gérer des flux étendus | Étalonner avec précision | Maîtrise des couleurs | W | H | COL-01 | Formats et écrans à qualifier | Phase 3 | Une mire connue se lit dans les scopes aux niveaux attendus |

### 3.10. Texte et typographie

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| TXT-01 | Texte statique | Ajouter du texte éditable avec position, taille et couleur | Identifier un sujet ou un lieu | Habillage de base | M | M | VFX-01 | Police de repli et caractères accentués | MVP | Un titre accentué exporté correspond à l’aperçu |
| TXT-02 | Styles typographiques | Gérer alignement, interlignage et styles réutilisables | Harmoniser une série | Évite les réglages répétitifs | W | M | TXT-01 | Polices redistribuables | Phase 3 | Réappliquer un style restitue ses propriétés |

### 3.11. Titres et animations

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| TTL-01 | Titres animés | Animer entrée et sortie d’un titre | Présenter un contenu avec rythme | Habillage rapide | W | M | TXT-01,KFR-01 | Modèles locaux | Phase 3 | Le titre revient à son état final au temps prévu |

### 3.12. Sous-titrage

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| SUB-01 | Sous-titrage manuel et SRT | Créer, importer, corriger et exporter des sous-titres | Publier une vidéo compréhensible sans son | Accessibilité et diffusion | W | M | TLN-01 | UTF-8 et erreurs localisées | Phase 2 | Un aller-retour SRT conserve texte et temps à la milliseconde |
| SUB-02 | Sous-titres incrustés | Styliser et incruster les sous-titres dans la vidéo | Diffuser sur un lecteur sans piste texte | Lisibilité sur plateformes | W | M | SUB-01,TXT-01 | Zone de sécurité | Phase 2 | Le texte apparaît aux intervalles configurés |

### 3.13. Masques et incrustations

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| MSK-01 | Masques et chrominance | Limiter une zone ou retirer une couleur de fond | Composer plusieurs plans | Incrustations créatives | W | H | VFX-01 | Adoucissement des contours | Phase 3 | Un fond vert étalon devient transparent selon le seuil |
| MSK-02 | Suivi de masque | Attacher un masque au mouvement d’un objet | Suivre un sujet en déplacement | Réduit la retouche manuelle | W | H | MSK-01,KFR-01 | Correction manuelle disponible | Phase 3 | L’utilisateur ajuste une erreur de suivi à une image |

### 3.14. Images clés

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| KFR-01 | Images clés et interpolation | Animer des paramètres dans le temps | Créer un déplacement précis | Contrôle du mouvement | W | H | VFX-01,TLN-02 | Interpolation linéaire puis courbes | Phase 3 | À mi-chemin de deux clés linéaires la valeur est médiane |

### 3.15. Animation et motion graphics

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| MOT-01 | Compositions graphiques | Combiner formes et animations réutilisables | Créer un habillage cohérent | Production récurrente plus rapide | W | H | KFR-01,TXT-02 | Contraintes de ressources | Phase 3 | Un élément réutilisé conserve ses paramètres configurables |

### 3.16. Enregistrement audio, vidéo et écran

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| REC-01 | Voix hors champ | Enregistrer depuis un micro choisi et importer la prise | Commenter un montage | Enregistrement dans le flux de travail | W | M | AUD-01,MED-01 | Autorisation explicite | Phase 3 | La prise rejoint le chutier et le refus est expliqué |
| REC-02 | Écran et webcam | Capturer une fenêtre ou un écran avec audio et caméra optionnels | Créer une démonstration | Réduit les outils intermédiaires | W | H | REC-01 | Sélection de surface et indicateur | Phase 3 | Seule la surface autorisée est capturée |

### 3.17. Intelligence artificielle

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| AI-01 | Transcription locale | Transformer une piste voix en sous-titres corrigibles | Réduire la saisie manuelle | Gain de temps avec contrôle éditorial | W | H | SUB-01,OFF-01 | Modèle facultatif et droits audités | Phase 5 | Le modèle installé produit un brouillon réseau coupé |
| AI-02 | Nettoyage de voix | Proposer une version débruitée avec comparaison | Améliorer un dialogue bruité | Audio plus intelligible | W | H | AUD-03 | Original conservé | Phase 5 | Annuler le traitement restitue la piste source |
| AI-03 | Recadrage et recherche assistés | Proposer un cadrage du sujet et rechercher via transcription ou contenu | Adapter et retrouver vite un passage | Accélère les déclinaisons | W | H | AI-01,CRE-01,MED-03 | Résultats modifiables | Phase 5 | Un cadrage proposé peut être corrigé puis exporté |
| AI-04 | Génération et traduction assistées | Étudier traduction, synthèse et génération avec provenance | Adapter le contenu à plusieurs usages | Réutilisation des projets | W | H | AI-01,SEC-02 | Consentement et droits à valider | Phase 5 | Toute requête externe attend une confirmation explicite |

### 3.18. Modèles et presets

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| TPL-01 | Préréglages locaux réutilisables | Enregistrer des configurations de projet ou d’effets | Reproduire un montage type | Réduction du temps de préparation | W | M | PRJ-02,TXT-02 | Portabilité et versionnement | Phase 3 | Le même préréglage s’applique à un second projet |

### 3.19. Exportation et encodage

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| EXP-01 | Export vidéo standard | Rendre la composition en MP4 avec image et son | Livrer une vidéo lisible | Parcours complet | M | H | PRV-01,AUD-01 | H.264 et AAC candidats sous réserve de distribution | MVP | Le lecteur de référence lit le fichier sans filigrane |
| EXP-02 | Progression, annulation et échecs | Afficher l’état du rendu et permettre son arrêt | Garder la main pendant l’export | Préserve les travaux et fichiers | M | H | EXP-01 | Prévenir avant remplacement | MVP | Annuler conserve un éventuel fichier cible préexistant intact |
| EXP-03 | Export par lots et plages | Planifier plusieurs variantes et limiter le rendu à une plage | Livrer plusieurs versions | Moins d’opérations répétitives | W | H | EXP-02 | Ordre et échecs individuels | Phase 3 | Un échec laisse les autres tâches exécutables |

### 3.20. Accélération matérielle

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| GPU-01 | Détection et repli logiciel | Activer décodage, rendu ou encodage accélérés selon disponibilité | Gagner du temps sans perte de compatibilité | Performances adaptatives | W | H | EXP-01,PRV-01 | Matrice pilotes et matériel | Phase 2 | Un accélérateur indisponible déclenche un repli explicite |

### 3.21. Personnalisation de l’interface

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| UI-01 | Thèmes clair et sombre | Choisir thème manuel ou système | Travailler dans un environnement lisible | Confort visuel | S | M | ACC-01 | Vérifier contrastes dans les deux thèmes | MVP | Le choix persiste au redémarrage |
| UI-02 | Espaces de travail | Réorganiser panneaux et sauvegarder une disposition | Adapter l’éditeur à la tâche | Plus de place pour le montage | W | M | UI-01 | Réinitialisation disponible | Phase 2 | Une disposition enregistrée se restaure après redémarrage |

### 3.22. Raccourcis clavier

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| KEY-01 | Commandes clavier essentielles | Piloter lecture, coupe, sauvegarde et annulation au clavier | Monter rapidement et sans souris | Productivité et accessibilité | M | M | EDT-02,PRV-01 | Éviter les conflits de saisie | MVP | Une touche de montage ne coupe pas lors de la saisie d’un titre |
| KEY-02 | Raccourcis reconfigurables | Remapper les commandes et signaler les collisions | Adapter le montage aux habitudes | Réduit la friction de migration | W | M | KEY-01 | Claviers AZERTY et QWERTY | Phase 2 | Une collision est signalée avant la validation |

### 3.23. Accessibilité

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| ACC-01 | Navigation et focus visibles | Naviguer dans les commandes essentielles avec libellés et focus visibles | Monter avec clavier ou assistance | Parcours plus inclusif | M | M | KEY-01 | Ordre de focus et contraste vérifiables | MVP | Le parcours étalon passe au clavier sans piège de focus |
| ACC-02 | Lecteur d’écran et adaptation | Renforcer l’annonce de la timeline et adapter la densité | Exploiter l’éditeur avec besoins visuels variés | Autonomie accrue | W | H | ACC-01 | Validation avec utilisateurs | Phase 2 | Le lecteur d’écran annonce piste, segment et position |

### 3.24. Internationalisation

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| I18-01 | Interface et chemins francophones | Présenter les commandes en français et gérer les caractères Unicode | Travailler dans sa langue et ouvrir ses dossiers | Moins d’erreurs locales | M | M | PRJ-01,MED-01 | Chaînes externalisables | MVP | Un projet avec chemins accentués rouvre correctement |
| I18-02 | Anglais et langues additionnelles | Permettre de changer de langue et préparer le pluriel | Utiliser le produit dans plusieurs régions | Diffusion internationale | W | M | I18-01 | Corpus RTL à étudier | Phase 2 | Passer en anglais conserve les réglages et le projet |

### 3.25. Extensions et plugins

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| PLG-01 | API d’extensions | Étendre les fonctions par une API versionnée | Ajouter des capacités spécialisées | Contribution distribuée | W | H | SEC-01 | Permissions et compatibilité | Phase 8 | Une extension incompatible est refusée avec motif |
| PLG-02 | Catalogue d’extensions | Découvrir, installer, désactiver et retirer les extensions | Gérer ses outils additionnels | Adoption simplifiée | W | H | PLG-01 | Provenance et révocation | Phase 8 | Retirer une extension avertit des effets indisponibles |

### 3.26. Collaboration

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| CLB-01 | Revue asynchrone | Associer des commentaires à un timecode | Recueillir des retours contextualisés | Réduit les allers-retours | W | H | EXP-01 | Identités et permissions à valider | Phase 7 | Un commentaire mène au point temporel visé |
| CLB-02 | Coédition | Coordonner les modifications multiutilisateur | Monter en équipe | Travail simultané | W | H | CLB-01,SEC-02 | Conflits et fonctionnement hors ligne | Phase 7 | Deux éditions concurrentes sont fusionnées ou signalées |

### 3.27. Sauvegarde et récupération

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| BAK-01 | Sauvegarde automatique et reprise | Écrire des points de reprise locaux et proposer une restauration | Limiter la perte après interruption | Confiance dans l’éditeur | M | H | PRJ-01 | Séparer état restauré et fichier sauvegardé | MVP | Un arrêt forcé permet de rouvrir un point récent valide |
| BAK-02 | Versions et archivage | Conserver des versions et empaqueter les sources choisies | Revenir en arrière et transférer un montage | Pérennité des projets | W | H | BAK-01,MED-02 | Estimation d’espace et consentement | Phase 2 | Une archive recopiée rouvre avec ses médias inclus |

### 3.28. Confidentialité et sécurité

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| SEC-01 | Traitement sûr des entrées | Valider les fichiers et chemins, borner les ressources et gérer les échecs | Importer sereinement | Protège sessions et données locales | M | H | MED-01,PRJ-01 | Corpus invalide et limites explicites | MVP | Une entrée tronquée est rejetée sans écraser le projet |
| SEC-02 | Contrôle des données | Garder médias et diagnostics locaux par défaut | Maîtriser la diffusion de ses données | Confidentialité vérifiable | M | M | PRJ-01 | Aucun compte ni envoi automatique MVP | MVP | Une capture réseau du parcours ne montre aucun envoi par l’application |

### 3.29. Fonctionnement hors ligne

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| OFF-01 | Parcours autonome | Exécuter le parcours principal sans réseau après installation | Monter avec une connexion intermittente | Constance de service | M | H | EXP-02,BAK-01,SEC-02 | Ressources de base embarquées | MVP | Créer, monter, récupérer et exporter réseau coupé |

### 3.30. Créateurs de contenu

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| CRE-01 | Format vertical et cadrage manuel | Composer en 9:16 et ajuster manuellement les plans | Publier des formats courts | Un second parcours fréquent | M | M | PRJ-02,VFX-01,EXP-01 | Zones sûres automatisées ultérieures | MVP | Un projet vertical produit 1080 × 1920 |
| CRE-02 | Zones sûres et déclinaisons | Afficher des repères de recouvrement et préparer plusieurs ratios | Adapter une vidéo à différents canaux | Évite les retouches après publication | W | M | CRE-01,EXP-03 | Repères indicatifs et datés | Phase 3 | Les repères ne sont jamais rendus dans le fichier |

### 3.31. Interopérabilité

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| INT-01 | Échange de séquences | Importer et exporter des décisions de montage dans un format d’échange | Changer d’outil ou collaborer | Réduit la dépendance au produit | W | H | PRJ-01,TLN-01 | Définir le sous-ensemble transférable | Phase 3 | Les éléments ignorés sont listés et les coupes prises en charge conservées |

### 3.32. Qualité et diagnostic

| ID | Nom | Description | Besoin | Valeur | Priorité | Complexité | Dépendances | Contraintes | Cible | Acceptation préliminaire |
|---|---|---|---|---|:---:|:---:|---|---|---|---|
| DIA-01 | Diagnostic d’export local | Expliquer les erreurs et produire un rapport expurgé sur demande | Résoudre un échec | Support reproductible | C | M | EXP-02,SEC-02 | Chemins et identifiants masqués | MVP | Le rapport diagnostic contient le code d’erreur sans chemins personnels |
| DIA-02 | Vérification avant livraison | Lister médias manquants, saturation et incohérences avant rendu | Éviter une livraison inutilisable | Détection anticipée | W | M | MED-02,AUD-01,EXP-02 | Distinguer avertisseur et blocage | Phase 2 | Un média manquant empêche le rendu et indique où relier |
