# Video EPS — Application d'analyse vidéo pour l'EPS

## Description
Application PWA d'analyse vidéo pour l'Éducation Physique et Sportive (gymnastique, athlétisme, acrosport, etc.).
Permet de filmer les élèves, revoir leurs mouvements au ralenti, et annoter les vidéos avec des outils de dessin (segments d'alignement, flèches d'impulsion, traits à main levée).

## Version et distribution

- **Version** : 1.2 (versionCode 4, versionName "1.2"), publiée le 2026-12-09 : correctif annotations invisibles sur Android, chronomètre d'enregistrement, menu de fin « Voir / Revoir », bouton « Terminer ». Annotations testées sur une Lenovo TB-X606F ; chronomètre, menu et bouton « Terminer » testés dans le navigateur du Mac et installés sur la tablette.
- **Version web (PWA) : 1.2.4**, publiée le 2026-12-09 (cache `sw.js` v13), **sans nouvelle APK** : l'APK reste en 1.2 (versionCode 4). Changements web depuis la 1.2 : fenêtre d'aide si caméra refusée, micro refusé toléré, taille d'image stable sur iOS (voir leçon ci-dessous). Le numéro affiché (`Version 1.2.4` dans `src/App.tsx`) n'est donc plus celui de l'APK ; le guide PDF lit ce numéro dans `App.tsx` : ne pas le régénérer sans décider de la version à afficher. À aligner (versionName/versionCode 5) à la prochaine APK.
- **Package Android** : `fr.eps.videoepsv2`
- **Release GitHub** : [v1.2](https://github.com/msjeps/VIDEO_EPS/releases/tag/v1.2) - publiée le 2026-12-09 (APK `VideoEPS.apk` + guide `video-eps.pdf`). Précédentes : [v1.1](https://github.com/msjeps/VIDEO_EPS/releases/tag/v1.1) (2026-11-24, migration Tailwind v4 → v3), [v1.0](https://github.com/msjeps/VIDEO_EPS/releases/tag/v1.0) (2026-10-28)
- **Lien de téléchargement permanent** : `https://github.com/msjeps/VIDEO_EPS/releases/latest/download/VideoEPS.apk`
- **Clone du dépôt public** : `~/Documents/APPLI EPS/APPLI EPS/video eps/`
- **Clé de signature** : `videoepsv2-release.keystore` (SHA-256 : `9b9b0644add5e236223c7192b40f714a5adfdc27f8252a8a5645ec7d0f33b32f`), protégée par `keystore.properties` (git-ignoré). Ne jamais la mettre dans le dépôt.
- **Web** : dépôt `msjeps/VIDEO_EPS` (GitHub Pages), adresse publique `apps.outils-eps.fr/VIDEO_EPS/` (`msjeps.github.io/VIDEO_EPS/` redirige vers cette adresse). Incrémenter `CACHE_NAME` de `sw.js` à chaque publication.
- **Guide PDF** : `python3 generer-guide-video-eps.py` produit `video-eps.pdf` (version lue dans `src/App.tsx`, lien de l'APK et nom de fichier de la Release `latest`). À relancer et à relire (rendu) à chaque version. Nom de fichier fixe pour que le lien `releases/latest/download/video-eps.pdf` de la Release GitHub ne change jamais (voir convention dans le CLAUDE.md racine, section « Guides PDF »). Créé le 2026-11-10 ; joint à la Release `v1.0` le 2026-11-10, régénéré et joint à `v1.2` le 2026-12-09. Lien permanent : `https://github.com/msjeps/VIDEO_EPS/releases/latest/download/video-eps.pdf`.
- **Lien APK dans l'aide intégrée** : ajouté le 2026-11-10 dans le panneau « Aide & Fonctionnalités » de `src/App.tsx` (bloc « Mise à jour de l'application », texte brut non cliquable, testé en dev server). Corrige un écart constaté ce même jour (le CLAUDE.md racine affirmait à tort que ce lien existait depuis la Release `v1.0` du 2026-10-28).

## Architecture

### Stack technique
- **React 19** + **TypeScript** — composants fonctionnels, hooks
- **Vite 6** — build & dev server
- **Tailwind CSS 3** — styles utilitaires via PostCSS (v4 incompatible avec le WebView figé des tablettes Lenovo)
- **Konva / React-Konva** — canvas d'annotations (dessin vectoriel)
- **Lucide React** — icônes
- **Motion (Framer Motion)** — animations & transitions
- **Capacitor 8** — wrapper Android (APK)

### Structure du projet
```
EPSetVIDEO/
├── index.html                  # Point d'entrée HTML + meta PWA + CSP
├── public/
│   ├── manifest.webmanifest    # Manifest PWA
│   ├── sw.js                   # Service Worker (cache offline)
│   ├── logo-outils-eps.png     # Logo pied de page outils-eps
│   ├── icon_192.png            # Icône PWA 192x192
│   └── icon_512.png            # Icône PWA 512x512
├── src/
│   ├── main.tsx                # Bootstrap React + enregistrement SW
│   ├── App.tsx                 # Composant racine, navigation, réglages, détection vidéos orphelines
│   ├── index.css               # Styles globaux Tailwind (polices système, pas de @import externe)
│   ├── types.ts                # Types TypeScript partagés
│   ├── constants.ts            # Constantes (vitesses, couleurs, réglages)
│   ├── db.ts                   # IndexedDB pour stockage vidéos local
│   └── components/
│       ├── VideoPlayer.tsx     # Lecteur vidéo (caméra, enregistrement, lecture, cleanup blob URLs)
│       └── AnnotationCanvas.tsx # Canvas d'annotations Konva
├── android/                    # Wrapper Capacitor Android
│   ├── app/build.gradle        # Signing via keystore.properties (git-ignoré)
│   └── app/src/main/AndroidManifest.xml  # allowBackup="false"
├── vite.config.ts              # Configuration Vite (pas de clé API exposée)
├── package.json                # Dépendances
├── tsconfig.json               # Configuration TypeScript
├── generer-guide-video-eps.py  # Génère video-eps.pdf (reportlab)
└── video-eps.pdf                # Guide d'utilisation, 2 pages
```

### Fichiers clés
| Fichier | Rôle |
|---------|------|
| `App.tsx` | Navigation (home/single/dual), panneau réglages, layout, détection vidéos orphelines au démarrage |
| `VideoPlayer.tsx` | Caméra, enregistrement, lecture, contrôles vitesse, upload galerie, nettoyage blob URLs |
| `AnnotationCanvas.tsx` | Dessin sur vidéo : stylo, ligne, flèche, cercle, rectangle, segment alignement |
| `db.ts` | Abstraction IndexedDB : sauvegarde/chargement/suppression vidéos locales |
| `types.ts` | Types : Tool, Annotation, ViewMode, AppSettings |
| `constants.ts` | PLAYBACK_SPEEDS, COLORS, DEFAULT_SETTINGS |

## Contraintes

### RGPD — Obligatoire
- **100% offline** : aucune donnée ne quitte la tablette
- **Aucun serveur distant** : pas d'envoi vidéo, pas de tracking, pas de cookies tiers
- **Stockage local uniquement** : IndexedDB pour les vidéos, localStorage pour les réglages
- **Pas de compte utilisateur** : aucune authentification
- **`allowBackup="false"`** : les données de l'app ne sont pas extractibles via ADB/backup

### PWA
- Installable sur Android (Chrome) et iPad (Safari)
- Service Worker pour fonctionnement hors-ligne complet
- Manifest avec icônes 192x192 et 512x512

### Tablette
- Interface optimisée tactile : boutons min 48px, zones de tap 60px+
- Layout adaptatif pour écrans 10-13 pouces
- Mode paysage privilégié
- `playsInline` obligatoire pour iOS

## Fonctionnalités

### Enregistrement vidéo
- Caméra arrière (`facingMode: 'environment'`)
- Retardateur configurable (0-15 secondes)
- **Chronomètre de durée** affiché en grand (m:ss, point rouge) pendant l'enregistrement (depuis la 1.2)
- Format WebM (MediaRecorder API)

### Lecture vidéo
- Vitesses : ×0.25, ×0.5, ×0.75, ×1, ×1.5, ×2
- **Menu de fin d'enregistrement (depuis la 1.2)** : à l'arrêt, la lecture ne démarre plus toute seule. Un menu propose dans l'ordre « Voir », « Supprimer », « Enregistrer et fermer », « Exporter / Partager ». Après une lecture complète, le menu revient avec « Revoir » en 1er choix (mêmes autres choix). Voir `hasWatched` / `watchStartedRef` dans `VideoPlayer.tsx` : le menu de fin ne s'ouvre que si la lecture a été lancée par l'utilisateur (un événement `ended` parasite pendant le calcul de durée des WebM l'ouvrait trop tôt).
- **Bouton « Terminer »** (en haut à droite pendant la lecture, depuis la 1.2) : met la vidéo en pause et ouvre le même menu à tout moment, pour sortir d'une longue vidéo sans la regarder jusqu'au bout. Il remplace l'ancienne icône corbeille, dont le rôle n'était pas clair. Dès que la lecture a été lancée (`hasStarted`), le menu affiche « Revoir » à la place de « Voir » et un bouton « Fermer » (reprendre la lecture, annoter une image figée). Le menu automatique juste après l'enregistrement n'a pas de « Fermer ».
- Le réglage « Lecture automatique » + délai a été **retiré du panneau Réglages** en 1.2 (il n'agissait plus sur l'enregistrement). `autoPlayback` / `playbackDelay` restent dans `types.ts` / `constants.ts` (réglages déjà enregistrés en localStorage), sans effet. L'aide intégrée et le guide PDF décrivent le nouveau menu de fin.
- Seek avant/arrière par pas de 5s
- Barre de progression interactive

### Annotations sur vidéo
- **Stylo** : trait à main levée
- **Ligne** : trait droit
- **Flèche** : pour impulsions/poussées
- **Segment d'alignement** : lignes horizontales/verticales avec guides (pour posture)
- **Cercle** et **Rectangle**
- **Gomme** : efface toutes les annotations
- 6 couleurs disponibles

### Gestion vidéos
- Suppression directe après visionnage
- Upload depuis la galerie de la tablette
- Stockage local IndexedDB (persistant entre sessions)
- **Détection des vidéos orphelines** : au démarrage, bandeau amber si des vidéos d'une session précédente interrompue sont détectées, avec bouton « Supprimer »

### Modes
- **Écran unique** : enregistrement + analyse sur un seul écran
- **Mode comparaison** : côte à côte (référence vs élève)

## Sécurité

### Audit (2026-10-28)
Rapport complet : `security-audit-reports/EPSetVIDEO/REPORT.md`

4 findings corrigés :
1. **High** : keystore + mots de passe en clair → `keystore.properties` git-ignoré, `.claude/settings.local.json` nettoyé et retiré du suivi
2. **Medium** : `allowBackup="true"` → passé à `false`
3. **Medium** : vidéos orphelines sans purge → détection au démarrage + bandeau de suppression
4. **Low** : Google Fonts `@import` externe → supprimé, polices système

Hardening supplémentaire : suppression `GEMINI_API_KEY` morte dans `vite.config.ts`, nettoyage blob URLs au démontage de `VideoPlayer`, `npm audit fix` (11 CVE résolues).

### Points positifs (audit)
- Aucun `dangerouslySetInnerHTML`/`eval`/`innerHTML` dans `src/`
- CSP strict : `script-src` sans `'unsafe-inline'`, `connect-src 'none'`
- Blob URLs correctement révoqués dans le flux principal
- `package-lock.json` pin exact, pas de scripts post-install

## Conformité charte outils-eps (2026-10-28)
- ✅ Version affichée sous le titre (`Version 1.2`)
- ✅ Pied de page outils-eps (logo + `https://outils-eps.fr par Nathalie Prenois`)
- ✅ Polices système (`'Segoe UI', Tahoma, Geneva, Verdana, sans-serif`)
- N/A : stepper +/-, accès prof, sections colorées, CSV (pas applicable à une app vidéo)

## Commandes

```bash
npm run dev       # Serveur de développement (port 3000)
npm run build     # Build de production → dist/
npm run preview   # Prévisualisation du build
npm run lint      # Vérification TypeScript
```

## Points de test critiques
- ✅ 100% offline (Service Worker, localStorage, IndexedDB)
- ✅ Wake Lock API (écran actif pendant enregistrement/lecture)
- ✅ Build Vite optimisé pour P22T lent
- ✅ Animations CSS simples (pas de JS heavy)
- ✅ Rotation écran preserve état
- ✅ Vidéos orphelines détectées et supprimables au redémarrage
- ✅ Blob URLs nettoyés au démontage (pas de fuite mémoire)
- ✅ `allowBackup="false"` (données élèves RGPD)
- ✅ Keystore protégé par `keystore.properties` (git-ignoré)
- ✅ Pas de clé API, pas de police externe, pas de dépendance réseau
- ✅ **Annotations visibles sur l'APK** (stylo, ligne, flèche, segment, cercle, rectangle) : à tester **sur la tablette**, pas seulement dans le navigateur du Mac
- ✅ **Caméra refusée / micro refusé** (web) : fenêtre d'aide adaptée à l'appareil ; micro refusé = on filme sans son avec un bandeau, sans blocage
- ✅ **iPhone/iPad** : taille de l'image identique avant, pendant l'enregistrement et au visionnage (à tester sur un vrai appareil, avec `#debug` si doute)

## Leçon : annotations invisibles sur Android (corrigée en 1.2, 2026-12-09)

- **Symptôme** : sur la tablette, aucun outil de dessin n'affichait de trait (quelle que soit la couleur), sans aucune erreur. Présent depuis la 1.0, pas lié à Tailwind.
- **Cause** : sur Android, `VideoPlayer.tsx` dessine les images de la vidéo sur un `<canvas>` en `zIndex: 1` (contournement du bug GPU PowerVR). Le canvas Konva des annotations n'avait pas de `zIndex` et passait **derrière**. Les annotations étaient bien créées en mémoire, mais cachées.
- **Correctif** : `AnnotationCanvas.tsx`, conteneur en `zIndex: 2` (+ `touch-action: none`). Toute nouvelle couche au-dessus de la vidéo doit avoir un `zIndex` supérieur à 1.
- **Piège de test** : ce canvas de rendu n'existe que si `isAndroid`. Le bug était **invisible dans le navigateur du Mac** (dev server) : seule la tablette le reproduit.
- **Méthode de diagnostic** (réutilisable) : l'APK release n'envoie pas `console.log` vers `adb logcat`. Pour déboguer sur la tablette, afficher un petit journal à l'écran (div fixe en `z-index` élevé, `pointer-events: none`), reconstruire, `adb install -r`, puis `adb exec-out screencap -p`. Retirer le code de diagnostic ensuite. Une tablette gérée (profil professionnel) peut refuser `monkey` : lancer l'appli à la main.

## Leçon : image de la caméra réduite pendant l'enregistrement sur iPhone/iPad (corrigée en 1.2.4, 2026-12-09)

- **Symptôme** : sur iPhone et iPad (Safari **et** Chrome iOS, même moteur WebKit), l'image de la caméra change de taille entre l'aperçu, l'enregistrement et le visionnage : pendant l'enregistrement elle était dessinée à ~57 % de sa taille. Absent sur Mac et Android. Antérieur à la 1.2.
- **Ce que ce n'était pas** : la mise en page. L'élément `<video>` (392x543), son conteneur, le flux (`getSettings()` 720x1280) et `videoWidth/Height` étaient **identiques** dans les trois états, alors que le rendu différait. Passer la vidéo en `absolute inset-0` (1.2.1), retirer `transform: translateZ(0)` (variante `nz`) ou imposer une taille en pixels (variante `px`, l'image était alors écrasée) n'ont rien réglé.
- **Correctif** : dans `VideoPlayer.tsx`, sur appareil Apple uniquement (`isApple`), le flux est **réattaché** à la vidéo (`srcObject = null` puis `srcObject = s`, puis `play()`) à chaque passage en `idle` ou `recording`. WebKit redessine alors à la bonne taille. Les Mac/Android ne sont pas concernés. Validé sur iPhone/iPad par Nathalie.
- **Méthode réutilisable** : (1) mode diagnostic `#debug` (voir ci-dessous) pour **mesurer** au lieu de deviner ; (2) variantes de test sélectionnables par l'adresse (`#debug,nz`, `#debug,px`, `#debug,re`), pour comparer plusieurs correctifs avec une seule publication ; (3) si les mesures sont identiques mais le rendu différent, le bug est dans le moteur de rendu, pas dans le CSS.
- **Mode diagnostic** : ajouter `#debug` à l'adresse affiche en haut à gauche de la zone vidéo, en vert, le mode, la taille du flux, `videoWidth/Height`, la taille de l'élément et du conteneur, la fenêtre et l'orientation. Invisible sans `#debug`. Ne pas le retirer, il a servi à trouver ce bug.
- **Observer l'iPad/iPhone depuis le Mac** : la recopie d'écran (iPad) ou l'app « Recopie de l'iPhone » donne les captures ; Safari Web Inspector n'est pas pilotable depuis Claude. Le simulateur Xcode (iPad mini) charge la vraie PWA mais **n'a pas de caméra** : il ne reproduit pas ce bug.
- **Piège de test** : après une publication, ouvrir/fermer l'app **deux fois** (service worker), et vérifier le numéro affiché avant de conclure que « rien n'a changé ». Un `CACHE_NAME` incrémenté sans changer le numéro de version rend cette vérification impossible : toujours incrémenter les deux.

## Leçon : caméra refusée ou micro refusé sur le web (corrigée en 1.2.2, 2026-12-09)

- **Symptôme 1** : message `alert("Impossible d'accéder à la caméra...")` sans aide ; sur iPad, l'utilisateur ne savait pas où autoriser la caméra.
- **Correctif 1** : `getCameraHelp()` dans `VideoPlayer.tsx` affiche une fenêtre adaptée à l'appareil et à l'erreur (`NotAllowedError`, `NotFoundError`, `NotReadableError`) : iPad/iPhone Safari (« aA » > Réglages du site web), iPad/iPhone Chrome ou Firefox (Réglages > Apps > navigateur > Caméra), Android navigateur (icône à gauche de l'adresse), APK, ordinateur, avec bouton « Réessayer ». **Une page web ne peut pas ouvrir les Réglages d'iOS ni d'Android** (`app-settings:` est ignoré) : on décrit le chemin, on ne fait pas de lien.
- **Symptôme 2** : si le micro est refusé alors que la caméra est autorisée, `getUserMedia({video, audio})` échoue en entier (iOS) et l'utilisateur reste bloqué sur « autorisez la caméra ».
- **Correctif 2** : `startCamera` retente en vidéo seule si l'appel avec audio échoue (`NotAllowedError`, `NotFoundError`, `NotReadableError`), affiche un bandeau orange « Micro non autorisé : la vidéo sera enregistrée sans son » (bouton OK) et ne redemande plus le micro à chaque enregistrement (`micRefusedRef`). Règle générale : **ne jamais lier le micro (facultatif) à la caméra (indispensable) dans un seul appel sans repli**.
- **Aide et guide** : l'aide intégrée et le guide PDF (page 1) expliquent le chemin pour autoriser la caméra. Le guide n'a pas été régénéré pour 1.2.4 (voir « Version web » plus haut).

## Déploiement
1. `npm run build`
2. `npx cap sync android`
3. Build APK avec Android Studio (ou `./gradlew assembleRelease` avec `JAVA_HOME` Android Studio)
4. Signer avec `apksigner` (clé dans `keystore.properties`)
5. Release GitHub : `gh release create vX.Y ./VideoEPS.apk --title "vX.Y" --notes "..."`
6. Lien permanent : `https://github.com/msjeps/VIDEO_EPS/releases/latest/download/VideoEPS.apk`
