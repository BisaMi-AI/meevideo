# Feuille de route fonctionnelle

**Statut** · Feuille de route fonctionnelle retenue comme base de travail. Chaque phase dépend de ses critères de sortie.

## 1. Phases

| Phase | Objectif | Principaux livrables | Critère de sortie |
|---|---|---|---|
| 0 | Cadrage fonctionnel terminé | Recherche, vision, catalogue, MVP et PRD | Périmètre retenu et hypothèses à mesurer consignées |
| 1 | MVP Desktop Windows | Projet local, média, timeline, aperçu, titres, audio, récupération et export | Scénarios MVP validés sur le poste de référence hors ligne |
| 2 | Première stable Windows | Robustesse des formats et pilotes, accessibilité renforcée, proxys, sous-titrage manuel, archivage | Corpus représentatif, conformité de distribution et reprise validés |
| 3 | Montage avancé | Couleur, animation, mixage, effets, interopérabilité et exports par lots | Chaque flux avancé dispose d’une validation adaptée et conserve les projets de référence |
| 4 | macOS et Linux | Portage bureau par plateforme et parité du noyau de montage | Ouvrir et rendre des projets étalons d’une plateforme à l’autre |
| 5 | IA avancée | Transcription locale, nettoyage audio, recadrage et recherche, étude des traitements génératifs | Qualité, ressources, droits et consentement validés pour chaque capacité |
| 6 | Mobile | Parcours tactiles Android et iOS, capture et montage court à étudier | Premier parcours autonome validé sur appareils et conditions de stockage cibles |
| 7 | Web | Faisabilité navigateur, stockage, performances et revue collaborative | Compatibilité et confidentialité validées sur les navigateurs cibles |
| 8 | Plugins et extensions | Contrat d’extension, permissions, provenance et catalogue | Versions, isolation, révocation et compatibilité vérifiées |

## 2. Dépendances de décision

La phase 1 commence par la [qualification de la stack](docs/architecture/adr/0001-windows-mvp-stack.md). La vérification des droits de distribution et de la matrice des codecs précède l’adoption du profil d’export. Le projet adopte la [licence MIT](LICENSE). L’ouverture publique reste soumise à l’autorisation de publication. Les versions ultérieures dépendent des résultats du MVP et des retours utilisateurs.

## 3. Traçabilité

Consulter le [catalogue](docs/product/FEATURES.md) pour les cibles par fonctionnalité et le [MVP](docs/product/MVP.md) pour les scénarios de validation.
