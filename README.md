# Galerie hors-ligne — Pascal Delfosse

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 958_Genres_Divers_Gif »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/958_Genres_Divers_Gif/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 1 · sous-dossiers (non versionnés) : 9 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site statique HTML/CSS/JS pur, navigable depuis le système de fichiers local (`file://`),
sans serveur ni framework. Le site fonctionne intégralement hors-ligne ; les ressources
externes (CSS/JS distants, favicon) sont chargées en bonus lorsque la connexion est disponible
et échouent silencieusement sinon.

## Ouverture

Double-cliquez sur `index.html` à la racine. Toute la galerie devient navigable.

## Arborescence

```
958_Genres_Divers_Gif/
├── index.html                            ← accueil racine (point d'entrée)
├── README.md
├── image/
│   ├── index.html                        ← hub des 9 collections
│   ├── Genres_Divers_Gif (1)/
│   │   ├── index.html                    ← page 1 (50 médias)
│   │   ├── page-2.html                   ← page 2 (50 médias)
│   │   └── *.gif
│   ├── Genres_Divers_Gif (2)/
│   │   ├── index.html
│   │   ├── page-2.html
│   │   └── *.gif
│   ├── ... ( jusqu'à (9) )
└── musique/
    ├── index.html                        ← lecteur audio
    └── *.mp3
```

## Statistiques

- 10 collections indexées (9 dossiers d'images animées + 1 dossier musique).
- 865 médias au total (858 GIF + 7 MP3).
- 21 pages HTML générées.
- Pagination : strictement plus de 50 médias par dossier → tranches de 50.

## Fonctionnalités

### Trois menus centrés
1. **Menu principal** (`nav.main-menu`) — 11 entrées vers le site Pascal Delfosse en ligne.
2. **Menu social** (`nav.social-menu`) — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** (`header.toolbar`) — 4 boutons : Musique, Police, Accueil, Mode clair/sombre.

Le centrage horizontal est garanti par triple-verrouillage : règles CSS `!important`,
attributs `style=""` inline, et application JS via `setProperty(..., 'important')` au
`DOMContentLoaded`.

### Bouton Musique
Ouvre `musique/index.html` dans une fenêtre séparée (`window.open` avec nom fixe
`lecteurMusique`). La fenêtre est réutilisée entre les navigations, la lecture audio
persiste.

### Bouton Police
Cycle 5 typographies : Calligraphique (Special Elite) → Courier → Georgia → Trebuchet →
Verdana. Le choix est persisté dans `localStorage["font-idx"]` et le bouton affiche le
nom de la police courante.

### Bouton Mode clair/sombre
Bascule l'attribut `data-theme` sur `<html>`. Le choix est persisté dans
`localStorage["theme"]`.

### Visionneuse plein écran (lightbox)
Clic sur une image → ouverture plein écran. Échap → fermeture. Flèches gauche/droite
→ navigation. Boutons à l'écran également cliquables.

### Pagination
Navigation explicite « Précédent · 1 · 2 · … · Suivant ». La page courante est en style
distinct et non cliquable.

## Ressources externes

Toutes les ressources distantes (`filedn.eu/...`) sont chargées avec `onerror="this.remove()"`
sur les balises qui le supportent. En cas d'absence de réseau, elles disparaissent
silencieusement, le CSS et le JavaScript intégrés (inline) prennent intégralement le relais.

Le script distant `menu.js` est **délibérément exclu** : son code écrase
`header.innerHTML`, ce qui détruirait la barre d'outils. La barre est donc générée en
HTML inline sur chaque page.

## Curseurs (.cur, .ani)

Si une collection contient des fichiers de curseurs, la consigne d'installation Windows
est affichée en tête de page :

1. Clic droit sur le lien → « Enregistrer la cible sous ».
2. Paramètres → Périphériques → Souris → Options de souris supplémentaires → Pointeurs → Parcourir.

Aucun curseur n'est présent dans la version actuelle de la galerie ; le bloc n'apparaît
qu'à la demande.

## Compatibilité

- Chrome, Firefox, Edge récents (≥ 2 ans).
- Fonctionne via `file://` ; aucun serveur HTTP requis.
- Encodage UTF-8 sans BOM, langue déclarée `fr`.

## Idempotence

La régénération du site sur la même arborescence produit un résultat strictement
identique (vérifié par hash SHA-256 de tous les fichiers HTML).
