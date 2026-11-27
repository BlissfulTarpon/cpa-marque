# cpa-marque : actifs de marque du CPA Québec-Lévis

Ce dépôt contient tous les logos, couleurs, polices et gabarits officiels du Comité paritaire de l'industrie des services automobiles des régions de Québec et Lévis. Claude s'y réfère pour répondre aux demandes du genre « logo vertical bleu », « logo carré en couleur » ou « logo noir ».

Source d'autorité : `documents/guide-de-marque-CPA.pdf`. En cas de doute, le guide a préséance sur ce README.

## 1. Trouver un logo : la convention de nom

Chaque logo suit le modèle `<famille>_<disposition>_<couleur>`.

Exemple : `logos/comite-paritaire/svg/comite-paritaire_vertical-compact_couleur.svg`

Le fichier `catalogue.json` liste les 50 logos avec leurs chemins (svg, png, png-web, carré), leur ratio et le fichier original dont ils proviennent.

### Familles

| Famille | Contenu | Usage selon le guide |
|---|---|---|
| `comite-paritaire` | Logo principal complet « Comité paritaire, véhicules automobiles & lourds, Québec Lévis » | Logo principal, communications externes |
| `cpa` | Logo principal « cpa » avec la mention complète | Logo principal, communications externes |
| `cpa-quebec-levis` | « cpa Québec Lévis », version courte | Variation, de préférence à l'interne ou en contexte familier |
| `cpa-quebec-levis-inverse` | Même logo, lettres « cpa » en dégradé orange (« Renversé » dans les fichiers d'origine) | Variation, existe seulement en couleur et couleur fond foncé |
| `comite-paritaire-adresse` | Comité paritaire avec adresse et téléphone | Papeterie, signatures, documents officiels |
| `cpa-quebec-levis-adresse` | cpa Québec Lévis avec adresse et téléphone | Variation interne avec coordonnées |
| `icone` | Engrenage seul (le symbole) | Élément graphique, avatar, favicon, pastille sur photo |

### Dispositions

| Disposition | Description |
|---|---|
| `horizontal` | Tout sur une ligne, très large |
| `vertical-large` | Empilé, « & lourds Québec Lévis » sur la même ligne (plus large) |
| `vertical-compact` | Empilé, « Québec Lévis » sur sa propre ligne (plus étroit, presque carré pour comite-paritaire) |
| `vertical` | Version adresse empilée |
| `standard` | Seule disposition pour cpa-quebec-levis |
| `seule` | Icône |

Note : dans les fichiers d'origine, les suffixes « -1 » et « -2 » des logos verticaux Comité paritaire n'étaient pas cohérents d'une couleur à l'autre. Ici, le nom est attribué selon la forme réelle du logo.

### Couleurs de logo

| Code | Nom d'origine | Description | Fond |
|---|---|---|---|
| `couleur` | Bleu | Texte bleu CPA #080678, engrenage et sous-titre en dégradé orange. C'est LE logo couleur. | Blanc ou clair |
| `couleur-fond-fonce` | Blanc-couleur | Texte blanc, engrenage et sous-titre en dégradé orange | Bleu CPA ou foncé |
| `blanc` | Blanc | Tout blanc (version renversée monochrome) | Foncé, photo à bon contraste |
| `noir` | Noir | Tout noir (version monochrome) | Clair, photo à bon contraste |

### Formats offerts pour chaque logo

| Dossier | Format | Usage |
|---|---|---|
| `svg/` | SVG vectoriel nettoyé, fond transparent | Web, applications, documents, tout usage numérique |
| `png/` | PNG transparent, 2400 px sur le grand côté | Word, PowerPoint, impression maison |
| `png-web/` | PNG transparent, 600 px | Courriels, signatures, web léger |
| `sources-impression/pdf` et `eps` | Fichiers originaux du graphiste | Imprimeur, lettrage, broderie |

Les SVG sont identiques au pixel près aux originaux. Ils ont seulement été nettoyés : styles convertis en attributs, identifiants de dégradés rendus uniques, titre accessible ajouté. On peut donc en mettre plusieurs dans une même page HTML sans conflit.

### Logos carrés (`logos/carre/`)

Versions centrées dans un carré avec une marge de 12 %, pour avatars, réseaux sociaux, favicons et pastilles.

Logos offerts en carré : `icone_seule`, `comite-paritaire_vertical-compact`, `cpa_vertical-compact`, `cpa-quebec-levis_standard`, dans les 4 couleurs.

Pour chacun : un SVG, un PNG 1080 × 1080 transparent, et un PNG 1080 × 1080 sur fond permis (blanc pour couleur et noir, bleu #080678 pour couleur-fond-fonce et blanc).

## 2. Traduire une demande en fichier

| Demande | Fichier |
|---|---|
| « Le logo » ou « logo couleur » sans précision | `comite-paritaire_horizontal_couleur` (ou `vertical-compact` si l'espace est carré ou haut) |
| « Logo vertical bleu » | `comite-paritaire_vertical-compact_couleur` (« bleu » = la version couleur officielle sur fond blanc) |
| « Logo sur fond bleu / fond foncé » | `..._couleur-fond-fonce` |
| « Logo blanc » | `..._blanc` |
| « Logo noir » | `..._noir` |
| « Logo carré en couleur » | `logos/carre/svg/carre_comite-paritaire_vertical-compact_couleur.svg` ou l'icône si l'espace est petit |
| « Logo pour Facebook / LinkedIn / Teams » | `logos/carre/png/carre_icone_seule_couleur_fond-blanc_1080.png` ou la version comite-paritaire carrée |
| « Favicon » | `logos/carre/svg/carre_icone_seule_couleur.svg` |
| « Logo court / cpa » | famille `cpa` |
| « Logo avec l'adresse » | famille `comite-paritaire-adresse` |
| « Logo pour l'imprimeur » | `sources-impression/pdf` ou `eps`, nom d'origine dans `catalogue.json` (champ `source_originale`) |

Quand le fond n'est pas précisé : fond blanc ou clair, version `couleur`.

## 3. Règles du guide de marque (p. 10 à 14 et 24)

1. Le logo couleur est à prioriser. Le noir ou le blanc seulement quand la couleur est impossible.
2. Le logo couleur se place uniquement sur fond blanc ou bleu CPA. Jamais sur une autre couleur.
3. Jamais le logo couleur directement sur une photo. Sur photo : engrenage ou pastille ronde sous le logo, ou logo noir ou blanc si le contraste suffit.
4. Ne jamais réorganiser, changer les couleurs, déformer, démonter, incliner, couper le logo, ni lui ajouter un contour ou une ombre.
5. Marge de sécurité tout autour du logo : environ deux fois la largeur de l'engrenage, selon le schéma de la p. 13 du guide.
6. Impression : EPS ou PDF. Numérique : PNG ou SVG.

## 4. Couleurs (`couleurs/`)

Couleurs officielles de la marque (guide, p. 16) :

| Nom | Hex | RGB | CMYK | Pantone |
|---|---|---|---|---|
| Bleu CPA (principale, couleur du logo) | #080678 | 8, 6, 120 | 100, 98, 12, 17 | 2735 C |
| Blanc (principale) | #FFFFFF | 255, 255, 255 | 0, 0, 0, 0 | |
| Rouge orangé (secondaire) | #DE5535 | 222, 85, 53 | 0, 81, 80, 0 | 171 C |
| Orange (secondaire) | #E47C39 | 228, 124, 57 | 0, 61, 83, 0 | 1575 C |
| Jaune orangé (secondaire) | #EAA33C | 234, 163, 60 | 0, 39, 87, 0 | 1375 C |
| Bleu vif (secondaire) | #1C49C6 | 28, 73, 198 | 94, 71, 0, 0 | 2728 C |

Dégradé du logo : linéaire de #DE5535 vers #EAA33C.

`palette.json` contient aussi la palette du kit de documents 2026 (`documents/kit-de-marque-et-gabarits-CPA.pptx`, navy #1E2761, orange #E8871E, etc.). Cette palette sert à la mise en page des documents marketing. Elle ne s'applique jamais au logo, qui garde toujours ses couleurs officielles.

`palette.css` expose les mêmes valeurs en variables CSS et déclare la police Neulis Sans.

## 5. Typographie (`typographies/`)

Police de la marque selon le guide : Neulis Sans (Regular, Medium, SemiBold, Bold et italiques), fichiers OTF inclus.

| Usage | Graisse |
|---|---|
| Titres et textes à mettre de l'avant | SemiBold ou Bold |
| Sous-titres | Medium |
| Texte courant | Regular |

Approche à 0, interlignage 1 pour les titres, 1,3 à 1,6 pour le texte courant. Minuscules avec majuscule initiale, éviter les textes tout en majuscules.

Le kit de documents 2026 utilise plutôt Cambria (titres) et Arial (texte) pour les gabarits Office, parce que ces polices sont installées partout.

## 6. Autres dossiers

| Dossier | Contenu |
|---|---|
| `documents/` | Guide de marque (PDF), kit de marque et gabarits 2026 (PPTX), gabarit de présentation (PPTX), en-tête de papeterie (PDF) |
| `elements-graphiques/` | Dégradé et nuancier officiels (AI, PDF, PNG) |
| `_hors-guide/` | Versions monochromes navy #1E2761 faites le 2026-11-27. Elles ne respectent pas le guide (couleur du logo modifiée). À ne pas utiliser sans approbation. |
| `apercu.png` | Planche de tous les logos sur leur fond recommandé |
| `catalogue.json` | Index lisible par machine de tous les logos |
