# MVP Desktop Windows

**Statut** · Périmètre fonctionnel retenu dans le cadre de l’arbitrage délégué

**Références** · [Catalogue](FEATURES.md) · [PRD](PRD.md)

## 1. Résultat à livrer

Sur un poste Windows de référence, une personne peut créer et sauvegarder un projet, importer des clips, une image et de l’audio, monter et prévisualiser, ajouter un titre, fermer et reprendre le montage, puis exporter un fichier local lisible. Une fois installé, le flux est utilisable réseau coupé et sans compte. La première validation vise les formats 16:9 et 9:16 en 1080p à 30 i/s.

Tester le parcours auprès de profils aux niveaux d’expérience variés. Pour la création de formats courts, observer la prise en main et le premier export vertical. Pour le montage senior, vérifier la précision de coupe, la synchronisation audio-vidéo et la fidélité de l’export.

## 2. Périmètre MoSCoW

- **Indispensables (22)** · `PRJ-01`, `PRJ-02`, `MED-01`, `MED-02`, `EDT-01`, `EDT-02`, `TLN-01`, `TLN-02`, `PRV-01`, `AUD-01`, `VFX-01`, `TXT-01`, `EXP-01`, `EXP-02`, `KEY-01`, `ACC-01`, `I18-01`, `BAK-01`, `SEC-01`, `SEC-02`, `OFF-01`, `CRE-01`.
- **Secondaires souhaitables (7)** · Prioriser le magnétisme et le contrôle des pistes (`TLN-03`), les fondus audio (`AUD-02`) et la qualité d’aperçu réduite (`PRV-02)). Traiter ensuite le fondu enchaîné (`TRN-01`), le tri du chutier (`MED-03`), les thèmes (`UI-01`) et les réglages de vitesse (`EDT-03`). Intégrer ces fonctions selon la capacité, après validation du parcours indispensable.
- **Optionnelles (2)** · `PRJ-03`, `DIA-01`. Intégrer si les critères d’intégrité, d’accessibilité et d’export sont déjà tenus.
- **Reportées (38)** · les entrées W du catalogue. Elles couvrent notamment la coédition, le cloud, l’IA, les sous-titres, les extensions, la capture, la 4K/HDR, les proxys, l’accélération dédiée et le montage avancé. Les autres plateformes suivent la feuille de route.

## 3. Parcours et critères

| ID | Parcours | Validation observable |
|---|---|---|
| V-01 | Premier montage paysage | Importer trois plans, une image et deux fichiers audio, scinder et réordonner, ajouter un titre, régler les niveaux, enregistrer, rouvrir et lire le MP4 horizontal dans deux lecteurs de référence |
| V-02 | Déclinaison verticale | Créer en 9:16, repositionner un plan, vérifier le titre et exporter en 1080 × 1920 sans filigrane |
| V-03 | Reprise et média déplacé | Modifier un projet, interrompre l’application, restaurer un point valide, relier une source déplacée et exporter |
| V-04 | Incident d’export | Tester destination sans place ou inaccessible, annuler puis relancer. Le projet, les sources et un export antérieur restent exploitables |
| V-05 | Accessibilité et confidentialité | Refaire V-01 au clavier, avec focus visible, puis V-01 à V-04 sans réseau. Vérifier également le trafic applicatif sur un poste connecté |
| V-06 | Entrées atypiques | Charger fichiers tronqués et formats hors matrice. Afficher un motif et préserver le projet. Vérifier les chemins accentués et l’absence d’un fichier requis |

## 4. Dépendances et risques

La première qualification couvre Windows 11 x64 sur un PC équipé de 16 Go de RAM, d’un SSD et d’un GPU intégré, avec un profil SDR 1080p à 30 i/s. Ce poste sert à comparer les résultats. La configuration minimale sera déterminée après essais.

| Risque | Effet | Condition de maîtrise |
|---|---|---|
| Codecs et droits de distribution | Export standard indisponible ou installation complexe | Valider matrice et droits du profil proposé avant sélection du moteur |
| Médias à cadence variable et pilotes | Désynchronisation ou aperçu saccadé | Constituer un corpus de téléphones, mesurer et expliciter les limites |
| Coupure et disque plein | Perte de projet ou de la sortie précédente | Tester sauvegardes interrompues, annulation et échec de finalisation |
| Différences aperçu/export | Résultat livré inattendu | Comparer durées, audio, géométrie et titres sur des séquences étalons |
| Surcharge de périmètre | Retard du premier parcours utilisable | Protéger les Must Have et arbitrer individuellement les secondaires |

Le MVP dépend d’un corpus de médias redistribuables, d’une matrice Windows et matérielle, d’un profil d’encodage distribuable et de tests sur poste. Les limites, seuils et règles sont proposés dans le [PRD](PRD.md).

## 5. Après le MVP

Prioriser le durcissement des formats, l’accessibilité, l’archivage et les proxys. Évaluer ensuite sous-titrage, effets, montage avancé, portabilité et IA facultative selon la [feuille de route](../../ROADMAP.md).
