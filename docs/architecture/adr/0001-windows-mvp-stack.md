# 0001. Stack du MVP Windows

**Statut** · Piste privilégiée pour la qualification technique

**Date** · 8 décembre 2026

## 1. Contexte

Le [PRD](../../product/PRD.md) exige un éditeur desktop hors ligne, capable de monter plusieurs pistes, chercher à l’image près, produire un aperçu synchronisé et rendre en 1080p. MeeVideo est sous licence MIT. Le poste de qualification initial est Windows 11 x64. macOS et Linux suivent dans la feuille de route, puis les plateformes mobiles et le Web.

## 2. Proposition

| Couche | Choix proposé | Rôle |
|---|---|---|
| Frontend | React et TypeScript | Timeline, chutier, commandes, raccourcis et état présenté à l’utilisateur |
| Application desktop | Tauri 2 et WebView2 sur Windows | Fenêtre, intégration système et échanges de commandes avec Rust |
| Backend local | Rust | Modèle de projet, commandes de montage, annulation, sauvegarde et pilotage du moteur |
| Moteur vidéo | GStreamer et GStreamer Editing Services (GES) | Composition multipiste, mixage, aperçu et rendu |
| Construction Windows | Cargo et MSVC x64, avec la chaîne frontend | Construction et assemblage du binaire Windows |
| Persistance | Fichier `.meevideo` en JSON versionné | Pistes, clips, réglages et références aux médias sur disque |

Le modèle de projet reste dans le noyau MeeVideo. Un adaptateur le traduit en composition GES pour l’aperçu et l’export. L’interface échange des commandes et des états avec Rust. L’aperçu suit un chemin de rendu natif à qualifier sous Windows. Le MVP fonctionne hors ligne, avec un backend embarqué.

Le fichier de projet utilise des positions entières et une base de temps explicite. La sauvegarde est validée avant remplacement et le point de récupération reste séparé de la sauvegarde manuelle. SQLite pourra servir à un index média local si le besoin de recherche ou d’indexation le justifie. Chaque portage devra qualifier son interface et sa chaîne média.

## 3. Alternatives examinées

- **Qt/QML avec CXX-Qt, Rust et GES** · Interface de repli si le rendu natif intégré à Tauri pose problème. Le noyau et le moteur vidéo restent réutilisables.
- **C++20 avec Qt Widgets et MLT** · Option de repli pour la stack desktop et média si GES échoue sur le corpus de référence. Elle s’appuie sur l’intégration directe de l’API C++ de MLT.

## 4. Validation avant adoption

1. Construire une séquence étalon 1080p/30 avec deux pistes vidéo, deux audio, une coupe, un titre et du gain.
2. Intégrer l’aperçu natif sous Windows et vérifier la fluidité lors du déplacement rapide de la tête de lecture et du redimensionnement de la fenêtre. Vérifier le focus clavier et les raccourcis.
3. Chercher à l’image près, comparer aperçu et export dans les deux orientations, mesurer le décalage audio-vidéo, puis tester un média à cadence variable, l’annulation du rendu et la lecture dans deux lecteurs.
4. Tester la réouverture, la reliaison et la récupération après interruption, ainsi que le temps de sauvegarde d’un projet long comportant de nombreuses coupes.
5. Vérifier le démarrage et l’export hors ligne sur un poste propre. Inventorier les binaires, plugins et licences du paquet distribué. Qualifier séparément les obligations de redistribution et les droits liés aux codecs. MP4/H.264/AAC reste candidat.

L’adoption de la stack dépend des résultats de ces essais. Un défaut d’intégration de l’aperçu oriente l’essai vers Qt/QML. Un défaut du moteur oriente la comparaison vers MLT sur le même corpus.

## 5. Sources

- [Documentation du moteur MLT](https://www.mltframework.org/) et [dépôt MLT](https://github.com/mltframework/mlt).
- [Documentation GStreamer Editing Services](https://gstreamer.freedesktop.org/documentation/gst-editing-services/).
- [Licences des modules Qt](https://doc.qt.io/QT-6/licensing.html) et [obligations Qt LGPL](https://www.qt.io/development/open-source-lgpl-obligations).
- [Considérations de redistribution FFmpeg](https://ffmpeg.org/legal.html).
- [Architecture Tauri](https://v2.tauri.app/concept/architecture/) et [WebView2](https://v2.tauri.app/reference/webview-versions/).
- [Bindings Rust de GES](https://gstreamer.freedesktop.org/documentation/rust/stable/latest/docs/gstreamer_editing_services/) et [rendu Direct3D](https://gstreamer.freedesktop.org/documentation/d3d11/d3d11videosink.html).
- [Intégration Rust et Qt](https://kdab.github.io/cxx-qt/book/getting-started/index.html).
