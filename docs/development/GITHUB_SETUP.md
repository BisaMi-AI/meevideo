# Configuration GitHub envisagée

## 1. Paramètres à appliquer après autorisation

| Champ | Valeur |
|---|---|
| Propriétaire | BisaMi AI, identifiant technique de l’organisation à confirmer |
| Dépôt | `meevideo` |
| Visibilité | Publique |
| Branche par défaut | `main` |
| Description | Free and open-source cross-platform video editor. |
| Licence | [MIT](../../LICENSE) |

Topics à appliquer : `video-editor`, `video-editing`, `open-source`, `multimedia`, `cross-platform`, `desktop-application`, `meevideo`.

## 2. Préparation locale

Les modèles de contribution et le workflow `Repository checks` se trouvent sous `.github/`. Le contrôle `Repository hygiene` vérifie les fichiers indispensables et les défauts d’espacement dans les fichiers suivis. Il s’exécute sur les pull requests vers `main` et sur les pushs à `main` lorsque GitHub Actions est actif.

## 3. Activation sur GitHub après autorisation

1. Confirmer l’identifiant de l’organisation et les identités Git qui pourront apparaître dans l’historique public, puis appliquer les paramètres du dépôt.
2. Activer GitHub Actions et vérifier un premier résultat pour `Repository hygiene`.
3. Appliquer un jeu de règles à `main` : passer par une pull request, exiger le contrôle `Repository hygiene`, résoudre les conversations et bloquer la suppression et les pushs forcés. Exiger une approbation quand une seconde personne habilitée peut assurer la revue. Activer la fusion par squash et la suppression automatique des branches fusionnées.
4. Avant l’ouverture des contributions, vérifier l’activation et la réception des signalements privés de vulnérabilités. Mettre à jour la politique de sécurité lorsque ce canal est utilisable. Renseigner `CODEOWNERS` lorsque les identifiants habilités sont confirmés.

La création distante, la publication et le push sont soumis à autorisation explicite. Voir les [règles de dépôt GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets).
