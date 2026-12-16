# KPlayer

**Un lecteur vidéo gratuit pour Windows et macOS, épuré et sans publicité.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · Français

> Ce document est une traduction. En cas de divergence, la [version coréenne](README.ko.md) fait foi.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64%20%7C%20macOS%2011%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/kplayer?lang=fr)

![Capture d'écran de KPlayer](images/kplayer-en.webp)

## Présentation

KPlayer est un lecteur vidéo et audio sans publicité ni superflu. Il repose sur le moteur multimédia open source **libmpv** : il lit donc d'emblée 38 formats — 23 formats vidéo, 12 formats audio et 3 formats de liste de lecture — sans installer le moindre codec.

La fenêtre n'affiche que la vidéo ; les commandes n'apparaissent en bas que lorsque vous bougez la souris. Déposez un fichier sur la fenêtre et la lecture commence, et quand vous ouvrez un épisode d'une série, les épisodes suivants du même dossier s'ajoutent à la liste dans l'ordre.

Tous les raccourcis clavier et toutes les actions de la souris sont modifiables, et les sous-titres se personnalisent en détail, jusqu'à la police, la couleur, le contour et la position.

## Fonctionnalités

- **38 formats** — 23 formats vidéo, dont MP4, MKV, AVI, MOV, WMV, WebM, TS, M2TS, VOB et RM/RMVB ; 12 formats audio, dont MP3, FLAC, AAC, M4A, WAV, OGG, Opus, WMA, APE et DSF ; et 3 formats de liste de lecture (M3U, M3U8, PLS).
- **Aucun codec à installer** — tout ce qu'il faut pour la lecture est inclus.
- **Accélération matérielle** — les vidéos haute résolution restent fluides.
- **Glisser-déposer** — déposez sur la fenêtre principale pour remplacer la liste et lancer la lecture aussitôt, ou sur la fenêtre de la liste de lecture pour ajouter à la liste. Déposez un dossier et seuls ses fichiers multimédias sont ajoutés.
- **Épisodes suivants ajoutés automatiquement** — ouvrir un fichier ajoute dans l'ordre les fichiers qui lui font suite dans le même dossier (Épisode 1, Épisode 2…).
- **Liste de lecture** — réorganisation par glisser, répétition (tout ou un seul), lecture aléatoire, et la liste est conservée après la fermeture du programme.
- **Sous-titres** — lit les sous-titres SMI, SRT, ASS, SSA, VTT, SUB/IDX et SUP, et charge automatiquement les fichiers de sous-titres dont le nom contient celui de la vidéo. Affichage/masquage, changement de piste, réglage de la police, de la taille, de la couleur, du gras, du contour, de l'ombre, de la position et de l'alignement, et choix automatique de la langue des sous-titres selon la langue de l'interface. Déposez un fichier de sous-titres sur la fenêtre pour l'ajouter aussitôt à la vidéo en cours.
- **Sous-titres automatiques** — transcrit les paroles des vidéos et de la musique sans sous-titres et les enregistre dans un fichier de sous-titres (SRT). En vous connectant avec un compte ChatGPT, vous pouvez aussi les traduire dans la langue de votre choix.
- **Contrôle de la lecture** — saut de chapitre, avance image par image, vitesse (0.25×–4.0×, pas réglable, peut être conservée pour le fichier suivant), rotation de la vidéo, captures d'écran (JPG/PNG).
- **Reprise de la lecture** — mémorise la position dans chaque fichier : en le rouvrant, vous reprenez là où vous en étiez. Quand vous relancez KPlayer, le dernier fichier regardé est aussi sélectionné.
- **Répétition A-B** — appuyez sur `[` au début et sur `]` à la fin pour ne boucler que ce passage. Le passage est marqué sur la barre de progression, et vous pouvez déplacer son début et sa fin image par image.
- **Lecture inversée** — activez-la depuis le menu du clic droit et la vidéo défile à l'envers.
- **Touches multimédias du clavier** — les touches lecture/pause, arrêt, suivant et précédent fonctionnent même quand vous utilisez un autre programme.
- **Panneau d'informations** — appuyez sur `TAB` pour voir d'un coup d'œil les informations sur le fichier, le codec, la résolution, les images et l'audio.
- **Normalisation du volume** — réduit l'écart entre les sons faibles et forts (intensité réglable). Vous pouvez aussi choisir le périphérique de sortie audio.
- **Lecture de musique** — la musique sans pochette s'affiche sous forme de disque qui tourne, avec le titre du morceau.
- **Super-résolution (VSR)** — avec une carte graphique NVIDIA RTX ou Intel, agrandit nettement les petites vidéos à la taille de la fenêtre.
- **Raccourcis et souris personnalisables** — attribuez les touches de 36 actions, ajoutez vos propres raccourcis pour avancer ou modifier le volume ou la vitesse de la valeur voulue, et choisissez ce que font le clic, le double-clic, le bouton du milieu, la molette et les boutons Précédent/Suivant.
- **Associations de fichiers** — enregistrez chaque extension dans les Paramètres et ouvrez directement le sélecteur d'applications par défaut de Windows.
- **Interface épurée** — fenêtre sombre sans bordure, toujours au premier plan, position et taille de la fenêtre mémorisées. Vous pouvez choisir le délai avant que la barre du haut et la barre de contrôle disparaissent, les garder toujours visibles ou les masquer complètement.
- **23 langues** — disponible en 23 langues, dont le coréen, l'anglais, le japonais et le chinois (simplifié et traditionnel) ; en arabe, l'interface passe de droite à gauche.

## Téléchargement / Installation

| Paquet | Lien |
|---|---|
| Installateur | [Télécharger](https://down.kilho.net/kplayer?lang=fr) |
| Portable (ZIP) | [Télécharger](https://down.kilho.net/kplayer?lang=fr&nosetup) |
| macOS (dmg) | [Télécharger](https://down.kilho.net/kplayer?lang=fr&mac) |

Pour la version portable, décompressez le ZIP où vous voulez et lancez `KPlayer.exe`. Sous macOS, ouvrez le dmg et faites glisser KPlayer dans le dossier Applications. Les écrans et les menus de ce document sont ceux de la version Windows.

À la fin de l'installation, l'installateur associe à KPlayer les fichiers courants comme MP4, MKV, AVI, MOV, WMV, WebM, TS, MP3, FLAC, M4A et WAV. La version portable ne touche pas aux associations ; si besoin, enregistrez-les vous-même dans Paramètres → **Associations**.

## Utilisation

### Premiers pas

1. Au lancement de KPlayer, l'écran d'accueil affiche le **logo KPlayer** au centre.
2. Faites glisser un fichier vidéo ou audio sur la fenêtre. Vous pouvez aussi cliquer sur le logo ou appuyer sur `Ctrl+O` pour choisir un fichier.
3. La lecture démarre aussitôt. Bougez la souris et les commandes apparaissent en bas ; laissez-la immobile un instant et elles disparaissent.
4. `Space` met en pause, `←` `→` avancent ou reculent de 5 secondes, `↑` `↓` règlent le volume. `Enter` ou un double-clic passe en plein écran, et `ESC` permet d'en sortir.
5. Le bouton de liste de lecture en bas à droite ouvre la fenêtre de la liste, et le bouton en forme d'engrenage à côté ouvre les Paramètres.

### La fenêtre

**Fenêtre de lecture**

| Élément | Rôle |
|---|---|
| Barre du haut | Le fichier en cours de lecture, sous la forme `nom du dossier > nom du fichier [position/total]`. À droite : punaise (toujours au premier plan) · réduire · plein écran · fermer |
| Barre de progression | Cliquez ou faites glisser pour vous déplacer. Survolez-la pour voir un aperçu de la scène et le temps à cet endroit dans une info-bulle ; des repères de chapitre apparaissent si le fichier en contient |
| ⏮ ▶ ⏭ | Fichier précédent / lecture-pause / fichier suivant |
| Haut-parleur | Cliquez pour couper le son. Survolez-le pour faire apparaître la barre de volume |
| Temps | Position actuelle / durée totale |
| Sous-titres | Afficher/masquer les sous-titres. Estompé pour les fichiers sans sous-titres ; un clic et KPlayer demande s'il faut les générer |
| Engrenage | Paramètres |
| Liste | Ouvrir/fermer la fenêtre de la liste de lecture |

Faites glisser la fenêtre depuis n'importe quel point pour la déplacer, et tirez un bord pour la redimensionner. Maintenez `Shift` en tirant un bord pour redimensionner en gardant les proportions de la vidéo. Quand vous changez le volume ou la vitesse, la nouvelle valeur s'affiche brièvement au centre de l'écran.

**Menu du clic droit**

| Menu | Rôle |
|---|---|
| Ouvrir un fichier / Ouvrir un dossier | Choisir un fichier ou un dossier, l'ajouter à la liste et le lire |
| Taille de l'écran | 50% · 100% · 150% · 200% de la taille de la vidéo, Plein écran, Plein écran (étiré) |
| Répétition A-B | Définir le début A-B · Définir la fin A-B · Annuler la répétition A-B |
| Faire pivoter la vidéo | Pivote la vidéo de 90° dans le sens des aiguilles d'une montre |
| Lecture inversée (expérimental) | Lit le fichier en cours à l'envers (choisissez-le à nouveau pour revenir à la normale) |
| Liste de lecture / Paramètres | Ouvre la fenêtre de la liste de lecture ou celle des Paramètres |
| Créé par Kilho | Ouvre le site web |
| Quitter | Ferme le programme |

**Fenêtre de la liste de lecture**

| Bouton | Rôle |
|---|---|
| Répétition | À chaque clic : Pas de répétition → Répéter tout → Répéter un |
| Aléatoire | Active/désactive la lecture aléatoire |
| + | Ajouter — Fichier / Dossier |
| − | Supprimer — Fichiers sélectionnés / Fichiers non sélectionnés / Tout / Fichiers manquants |
| Loupe | Rechercher dans la playlist — n'affiche que les éléments qui contiennent le texte saisi |

Double-cliquez sur un élément pour le lire ; la touche `Delete` retire les éléments sélectionnés de la liste (les fichiers eux-mêmes ne sont pas supprimés). L'élément en cours de lecture s'affiche dans une autre couleur. Dès l'ouverture de la fenêtre de la liste, vous pouvez choisir un élément avec les flèches et le lire avec `Enter`.

### Comment…

**Regarder une série dans l'ordre à partir de l'épisode 1**
Il suffit d'ouvrir un épisode. KPlayer cherche dans le même dossier les fichiers dont le nom se poursuit par un numéro (`Épisode 1`·`Épisode 2`, `S01E01`·`S01E02`, etc.) et les ajoute à la liste dans l'ordre numérique — `2` passe avant `10`. Si vous ouvrez l'épisode 3, la liste commence à l'épisode 1, mais la lecture démarre à l'épisode 3.
- Même sans numéro, les fichiers dont le nom commence de la même façon, comme `Film` et `Film 2`, sont ajoutés ensemble.
- Ouvrir une vidéo n'ajoute pas les fichiers audio du même dossier, et ouvrir de la musique n'ajoute pas les vidéos.
- Pour ajouter tous les fichiers du même type présents dans le dossier, réglez Paramètres → **Général → Ajouter les fichiers du dossier** sur **Tous les fichiers** ; pour n'ajouter que le fichier ouvert, réglez-le sur **Désactivé**.

**Repartir d'une nouvelle liste / ajouter à la fin de la liste**
Déposez des fichiers sur la **fenêtre principale** : la liste actuelle est vidée et remplacée par les fichiers déposés, dont la lecture démarre aussitôt. Déposez-les sur la **fenêtre de la liste de lecture** : ils s'ajoutent à la fin de la liste pendant que la vidéo en cours continue. Si rien n'est ouvert, la lecture commence par le premier fichier ajouté. Un fichier déjà présent dans la liste n'est jamais ajouté deux fois.

**Ajouter un dossier entier**
Faites glisser un dossier sur la fenêtre, ou faites un clic droit → **Ouvrir un dossier**. KPlayer parcourt aussi les sous-dossiers et n'ajoute que les fichiers qu'il peut lire ; les images, documents et autres fichiers sont écartés automatiquement.

**Ouvrir plusieurs fichiers depuis l'Explorateur**
Sélectionnez plusieurs fichiers dans l'Explorateur et appuyez sur Entrée : ils sont tous regroupés dans une seule fenêtre KPlayer déjà ouverte, le premier fichier est lu et les autres sont ajoutés à la liste. Le comportement lorsque KPlayer est déjà ouvert se règle dans Paramètres → **Général → Si déjà en cours**.
- **Lire dans l'instance ouverte** (par défaut) — le fichier nouvellement ouvert est lu aussitôt dans la fenêtre déjà ouverte.
- **Ajouter à la liste ouverte** — la vidéo en cours continue et les fichiers sont seulement ajoutés à la liste. Pratique pour rassembler des morceaux pendant l'écoute.
- **Autoriser plusieurs** — ouvre une nouvelle fenêtre pour chaque fichier. Utile pour comparer deux vidéos côte à côte.

**Ouvrir des fichiers de liste de lecture M3U ou PLS**
Ouvrez ou déposez un fichier de liste de lecture : les morceaux qu'il contient sont ajoutés à la liste et la lecture commence par le premier. Les chemins relatifs à l'emplacement du fichier de liste sont pris en charge, tout comme les listes enregistrées dans le Bloc-notes avec des noms accentués ou non latins.

**Écouter de la musique dans le désordre**
Activez le bouton **Aléatoire** de la fenêtre de la liste de lecture. Aucun morceau ne revient tant que toute la liste n'a pas été lue ; après un tour complet, la liste est remélangée et la lecture continue. Le bouton précédent (⏮) revient en arrière dans l'ordre réellement écouté. Survolez le bouton pour voir la description du mode actuel.

**Répéter un morceau / lire la liste en boucle**
Cliquez sur le bouton **Répétition** de la fenêtre de la liste de lecture pour passer à **Répéter un** ou **Répéter tout**. Répéter un a la priorité même si la lecture aléatoire est activée. Avec Pas de répétition, la lecture s'arrête à la fin de la liste en laissant la dernière image à l'écran.

**Faire le tri dans les fichiers déjà regardés**
Clic droit sur un élément dans la fenêtre de la liste → **Supprimer**. **Retirer la sélection de la liste**, **Vider la liste** et **Retirer les fichiers manquants de la liste** ne font que retirer les éléments de la liste, tandis que **Supprimer le fichier** envoie le fichier lui-même à la Corbeille. **Supprimer le fichier (avec sous-titres)** envoie aussi les fichiers de sous-titres du même nom. Une confirmation s'affiche d'abord.
Pour écarter le fichier que vous regardez, appuyez sur `Delete` dans la fenêtre de lecture. Après confirmation, il est envoyé à la Corbeille et le fichier suivant est lu. Ses sous-titres restent en place.

**Changer l'ordre de la liste**
Saisissez un élément et faites-le glisser vers le haut ou le bas. Sélectionnez plusieurs éléments avec `Ctrl` ou `Shift` pour les déplacer ensemble. Faites glisser jusqu'au bord de la liste et elle défile toute seule.

**Garder dans la liste des fichiers d'une clé USB ou d'un lecteur réseau**
Débrancher le lecteur ne retire pas ses fichiers de la liste ; ces éléments s'affichent alors avec leur chemin complet. Quand vient leur tour, une brève notification « Fichier introuvable » s'affiche à l'écran et KPlayer passe au fichier suivant. Rebranchez le lecteur et l'affichage redevient normal tout seul. Pour retirer les fichiers qui ont vraiment disparu, utilisez **− → Fichiers manquants** dans la fenêtre de la liste de lecture.

**Retrouver la liste au prochain lancement**
Si Paramètres → **Général → Enregistrer la liste** est réglé sur **Liste + dernier fichier** (par défaut), la liste présente à la fermeture revient au lancement suivant, avec le fichier que vous regardiez sélectionné. Même si vous lancez KPlayer en double-cliquant sur un fichier dans l'Explorateur, c'est ce fichier qui est lu, et non le premier morceau de l'ancienne liste. Pour ne garder que la liste, choisissez **Liste seule** ; pour commencer chaque fois avec une liste vide, réglez-le sur **Désactivé**.

**Reprendre une vidéo là où vous en étiez**
Il suffit de rouvrir le fichier. KPlayer mémorise la position dans chaque fichier, reprend la lecture à cet endroit et affiche un bref message comme « Reprise à 12:34 ». Vous pouvez passer d'une vidéo à l'autre, chacune reprend à sa propre position. Un fichier regardé jusqu'au bout repart du début, et les fichiers de moins de 3 minutes ne sont pas mémorisés. Pour toujours partir du début, réglez Paramètres → **Général → Reprendre là où vous en étiez** sur **Désactivé**.

**Activer et désactiver les sous-titres**
Quand un fichier a des sous-titres, ils s'affichent dès le départ. Cliquez sur le **bouton de sous-titres** en bas ou appuyez sur `V` pour les désactiver et les réactiver. Les fichiers de sous-titres du même dossier dont le nom contient celui de la vidéo (`film.srt`, `film.fr.srt`, etc.) sont chargés automatiquement.
- Pour commencer avec les sous-titres désactivés, réglez Paramètres → **Sous-titres → Afficher les sous-titres par défaut** sur **Désactivé**.
- Choisissez les sous-titres chargés automatiquement dans **Chargement auto des sous-titres externes** — **Même nom uniquement** · **Contenant le nom de la vidéo** (par défaut) · **Tous les sous-titres du dossier** · **Désactivé**.
- Pour utiliser un fichier de sous-titres portant un autre nom, déposez-le sur la fenêtre du lecteur ou sur celle de la liste : il est aussitôt ajouté à la vidéo en cours.
- S'il y a plusieurs pistes de sous-titres, changez-en avec `J` / `Shift+J`.
- Pour les fichiers MKV à plusieurs pistes, KPlayer choisit d'abord les sous-titres dans la langue de l'interface, sinon en anglais. Si vous préférez d'autres langues, indiquez-les dans l'ordre voulu dans **Langues de sous-titres préférées**, par exemple `ja,jpn,en,eng`.

**Créer des sous-titres pour une vidéo qui n'en a pas (sous-titres automatiques)**
Quand vous lisez un fichier sans sous-titres, le bouton des sous-titres en bas est estompé. Cliquez dessus et choisissez **Oui** : KPlayer transcrit les paroles et crée les sous-titres. Ils s'affichent au fur et à mesure, sans attendre la fin, et sont enregistrés à côté de la vidéo sous le nom `nom-de-la-vidéo.srt`, prêts pour la prochaine fois.
- La première fois, des fichiers de données (2,4 Go) sont téléchargés. Pour les récupérer à l'avance, réglez Paramètres → **Sous-titres → Sous-titres automatiques** sur **Activé**.
- Pour traduire dans une autre langue, réglez **Sous-titres automatiques** sur **Activé**, cliquez sur l'engrenage à côté pour ouvrir **Paramètres des sous-titres**, choisissez une langue dans **Traduire en**, puis **Se connecter** avec votre compte ChatGPT. Sans traduction, aucune connexion à un compte n'est nécessaire.
- Cela fonctionne aussi avec les fichiers audio, comme la musique ou les enregistrements de cours.
- Cliquez sur l'indicateur de progression pour annuler en cours de route.

**Rendre les sous-titres plus lisibles, ou changer leur taille et leur position**
Dans Paramètres → **Sous-titres**, modifiez la taille, la police, le gras, la couleur du texte, l'épaisseur et la couleur du contour, l'ombre, la position et l'alignement. Saisissez une partie du nom dans la case de police pour n'afficher que les polices installées correspondantes. Les changements s'appliquent immédiatement à l'écran de lecture : vous pouvez donc ajuster en regardant. Pour descendre les sous-titres dans la bande noire sous la vidéo, réglez la **Position**.
Pour les sous-titres avec effets et styles (ASS), comme les sous-titres de karaoké, réglez **Préférer le style du fichier de sous-titres** sur **Activé** pour qu'ils s'affichent comme prévu par le fichier de sous-titres.

**Regarder plus vite des cours ou des réunions**
`C` accélère, `X` ralentit, et `Z` revient à 1.0×. La plage va de 0.25× à 4×, et la vitesse actuelle s'affiche brièvement au centre de l'écran à chaque changement.
- Choisissez l'écart à chaque appui dans Paramètres → **Général → Pas de vitesse** : 0.1x (par défaut), 0.25x ou 0.5x.
- Pour regarder plusieurs cours à la suite, réglez **Conserver la vitesse de lecture** sur **Activé** : le fichier suivant est lu à la même vitesse.

**Trouver précisément la scène voulue**
`←` / `→` se déplacent de 5 secondes, et `,` / `.` reculent ou avancent d'une image. Dans les vidéos à chapitres, `Ctrl+←` / `Ctrl+→` passent d'un chapitre à l'autre, et les chapitres sont repérés sur la barre de progression. Pour d'autres intervalles, comme 1 ou 30 secondes, ajoutez votre propre raccourci (voir « Créer des raccourcis qui avancent de la valeur voulue » ci-dessous).

**Revoir une scène ou un passage en boucle (répétition A-B)**
Appuyez sur `[` au début du passage et sur `]` à la fin : seul ce passage tourne en boucle. Le passage apparaît en couleur sur la barre de progression, et `\` annule la boucle. Si vous ne marquez que la fin, la boucle va du début jusqu'à ce point. Le menu clic droit → **Répétition A-B** fait la même chose, et la boucle s'annule d'elle-même quand vous passez à un autre fichier.
Pour placer les points plus précisément, `Ctrl+[` / `Ctrl+]` avancent le début ou la fin d'une image, et `Alt+[` / `Alt+]` les reculent d'une image. En pause, l'image du point déplacé s'affiche, ce qui permet d'ajuster en regardant.
Pratique pour réécouter une phrase plusieurs fois en apprenant une langue, ou pour boucler un passage en travaillant un instrument.

**Regarder une vidéo à l'envers**
Clic droit → **Lecture inversée (expérimental)** : la vidéo défile à l'envers depuis la position actuelle. Choisissez-le à nouveau pour revenir au sens normal ; le fichier suivant démarre toujours dans le bon sens.

**Enregistrer une scène en image**
Appuyez sur `S` et l'image actuelle est enregistrée sur le **Bureau** avec un numéro ajouté au nom du fichier, par exemple `film.mp4-0001.jpg`. Changez le dossier et le format (JPG/PNG) dans Paramètres → **Général → Capture d'écran**. Le bouton de droite alterne entre JPG et PNG à chaque clic. Choisissez PNG pour des images sans perte.

**Regarder dans une petite fenêtre en travaillant**
Cliquez sur le bouton **punaise** de la barre du haut : la fenêtre reste au-dessus des autres (la fenêtre de la liste de lecture aussi). Réduisez-la à la taille voulue et placez-la dans un coin de l'écran. Clic droit → **Taille de l'écran → 50%** la ramène d'un coup à la moitié de la taille de la vidéo.

Appuyez sur `1` · `2` · `3` · `4` pour passer la fenêtre directement à 50 % · 100 % · 150 % · 200 % de la taille de la vidéo. Pour les vidéos filmées à la verticale, chaque appui sur `R` fait pivoter l'image de 90 degrés dans le sens des aiguilles d'une montre, et la forme de la fenêtre suit. Vous pouvez aussi utiliser le clic droit → **Faire pivoter la vidéo**.

**Choisir la taille de la fenêtre à l'ouverture d'une vidéo**
Faites votre choix dans Paramètres → **Général → Taille de la fenêtre à la lecture**.
- **Conserver la dernière taille** (par défaut) — la taille que vous utilisez toujours.
- **Ajuster à la vidéo** — adapte la fenêtre à la taille d'origine de chaque vidéo. Si elle dépasse l'écran, elle est réduite pour tenir à l'écran en gardant ses proportions.
- **Plein écran** — démarre directement en plein écran dès qu'une vidéo s'ouvre.

La position et la taille de la fenêtre sont mémorisées après la fermeture, et si l'écran concerné a été débranché, la fenêtre s'ouvre sur un écran visible.

**Remplir l'écran avec une vidéo d'un autre format d'image**
Clic droit → **Taille de l'écran → Plein écran (étiré)** étire la vidéo sur tout le moniteur, sans bandes noires. En quittant le plein écran, les proportions d'origine reviennent. Si vous l'utilisez souvent, réglez le double-clic sur **Plein écran étiré / restaurer** dans Paramètres → **Souris**.

**Garder la barre du haut et la barre de contrôle toujours visibles, ou les masquer complètement**
Dans Paramètres → **Général**, réglez **Barre de titre** (la barre du haut) et **Barre de contrôle** chacune sur **Masquer automatiquement** (2, 1, 0,5 ou 0,3 seconde ; 2 par défaut), **Ne jamais afficher** ou **Toujours afficher**. Les barres restent affichées tant que la souris est dessus. Choisissez **Toujours afficher** pour garder sous les yeux le nom du dossier et le temps de lecture, ou **Ne jamais afficher** pour ne voir que la vidéo même en bougeant la souris. Les indications comme le volume et la vitesse s'affichent toujours avec Ne jamais afficher.
En Masquer automatiquement, quand vous vous déplacez avec des touches comme `←` `→`, les deux barres apparaissent brièvement avec la position actuelle, sans avoir à bouger la souris.

**Piloter la lecture avec les touches multimédias du clavier**
Les touches lecture/pause, arrêt, piste suivante et piste précédente de votre clavier fonctionnent directement, même quand vous regardez la fenêtre d'un autre programme. Arrêt stoppe la lecture et revient au début. La fenêtre du volume affiche le nom du fichier en cours de lecture.

**Égaliser un volume qui varie d'une vidéo à l'autre**
La **normalisation du volume** est activée par défaut : elle renforce les dialogues faibles et atténue les effets sonores forts. Pour réduire encore l'écart, réglez Paramètres → **Audio → Intensité de normalisation** sur **Forte** ; pour entendre le son d'origine, réglez **Utiliser la normalisation du volume** sur **Désactivé**. Le volume au démarrage se règle avec **Volume par défaut**.
Monter le volume alors que le son est coupé réactive automatiquement le son.

**Envoyer le son vers d'autres haut-parleurs ou un casque**
Choisissez un périphérique dans Paramètres → **Audio → Périphérique de sortie** et le son bascule aussitôt. Par défaut, c'est **Automatique**, qui suit le périphérique par défaut de Windows.

**Se déplacer avec la molette au lieu de changer le volume (modifier les actions de la souris)**
Dans Paramètres → **Souris**, choisissez une fonction pour Simple clic bouton gauche, Double clic bouton gauche, Clic bouton du milieu, Molette vers le haut, Molette vers le bas, Bouton Précédent et Bouton Suivant. Par exemple, réglez la molette sur **Avancer / Reculer**, le simple clic sur **Lecture/Pause** et le bouton du milieu sur **Lire le fichier suivant**.

**Utiliser les touches auxquelles vous êtes habitué**
Dans Paramètres → **Raccourcis**, cliquez sur la case de touche à côté de l'action à modifier et appuyez sur la touche (ou la combinaison de touches) voulue. `Esc` annule, et `Backspace` rétablit la touche par défaut de cette action. Si une autre action utilise déjà la touche, KPlayer vous le signale et ne change rien. Vous pouvez aussi attribuer des touches à **Liste de lecture**, **Paramètres** et **Toujours au premier plan**, qui n'en ont pas par défaut. La touche à maintenir pour redimensionner la fenêtre en gardant les proportions (`Shift` · `Ctrl` · `Alt`) se choisit aussi sur cette carte, dans **Redimensionner en gardant les proportions**. Les raccourcis par défaut sont les suivants :

| Touche | Action |
|---|---|
| `Space` | Lecture/Pause |
| `Enter` | Plein écran (`ESC` pour quitter) |
| `←` / `→` | Reculer / Avancer de 5 s |
| `Ctrl+←` / `Ctrl+→` | Chapitre précédent / suivant |
| `,` / `.` | Image précédente / suivante |
| `↑` / `↓` | Volume +5 / −5 |
| `M` | Muet |
| `Page Up` / `Page Down` | Fichier précédent / suivant |
| `V` | Afficher/masquer les sous-titres |
| `J` / `Shift+J` | Piste de sous-titres suivante / précédente |
| `S` | Capture d'écran |
| `X` / `C` | Diminuer / Augmenter la vitesse (du pas de vitesse) |
| `Z` | Vitesse 1.0x |
| `[` / `]` / `\` | Définir le début / la fin A-B / Annuler la répétition A-B |
| `Ctrl+[` / `Ctrl+]` | Début / Fin A-B −1 image |
| `Alt+[` / `Alt+]` | Début / Fin A-B +1 image |
| `1` / `2` / `3` / `4` | Taille de l'écran 50 % / 100 % / 150 % / 200 % |
| `R` | Faire pivoter la vidéo |
| `Ctrl+O` | Ouvrir un fichier |
| `Delete` | Envoyer le fichier en cours à la Corbeille (fixe) |
| `TAB` | Panneau d'informations (fixe) |
| Touches multimédias | Lecture/pause · arrêt · suivant · précédent (fixes) |

**Créer des raccourcis qui avancent de la valeur voulue**
Dans Paramètres → **Raccourcis**, passez la souris sur les lignes **Reculer de 5 s** · **Avancer de 5 s** · **Volume -5** · **Volume +5** · **Diminuer la vitesse** · **Augmenter la vitesse** : un **+** apparaît. Cliquez pour ajouter une ligne, puis définissez la valeur et la touche. Par exemple, vous pouvez attribuer l'avance de 30 secondes à `Shift+→` et le volume +2 à `0`. Les lignes ajoutées se suppriment avec **×**.

**Voir les informations d'un fichier (codec, résolution, débit)**
Pendant la lecture, appuyez sur `TAB` pour afficher sur un seul écran le nom, le format et la taille du fichier, le codec vidéo, la résolution et la fréquence d'images, l'utilisation ou non du décodage matériel, le codec audio, les canaux et la fréquence d'échantillonnage, la piste de sous-titres et le volume. L'affichage se met à jour chaque seconde ; appuyez de nouveau sur `TAB` pour le fermer.

**Ouvrir les fichiers vidéo avec KPlayer par double-clic**
Dans Paramètres → **Associations**, cochez les extensions voulues. **Types courants** coche les formats les plus utilisés et **Tout sélectionner** coche les 38 ; chaque extension est enregistrée dès que vous la cochez. Les fichiers enregistrés par KPlayer reçoivent une icône propre à leur extension.
Sous Windows 10 et 11, c'est à vous de choisir l'application par défaut : les extensions dont l'application par défaut est un autre programme affichent donc la mention **[Non appliqué]**. Cliquez sur cette mention pour ouvrir directement le sélecteur d'applications par défaut de Windows et choisissez KPlayer. **Ouvrir les paramètres des applications par défaut de Windows** ouvre les Paramètres de Windows pour tout changer d'un coup.
- Si vous déplacez le dossier portable ailleurs, les associations suivent le nouvel emplacement au lancement suivant.
- La désinstallation de la version installée rétablit toutes les associations enregistrées par KPlayer dans leur état d'origine.

**Rétablir les réglages d'origine**
Cliquez sur **Réinitialiser** en bas à gauche de la fenêtre Paramètres pour ramener tous les réglages, raccourcis et actions de la souris à leurs valeurs par défaut. La langue de l'interface et les associations de fichiers ne sont pas modifiées.

**Adapter la sortie vidéo à votre carte graphique**
Dans Paramètres → **Vidéo**, choisissez **Décodage matériel** (Automatique (sûr) / Automatique / Désactivé (aucun)), **Pilote de sortie**, **API graphique** (Automatique / Direct3D 11 / OpenGL / Vulkan), **Synchronisation d'affichage**, **Rééchantillonneur** et **Désentrelacement**. Dans la plupart des cas, les valeurs par défaut sont les meilleures. Les réglages de cette carte s'appliquent au prochain lancement de KPlayer (la super-résolution s'applique tout de suite).

**Regarder nettement de petites vidéos dans une grande fenêtre (super-résolution)**
Avec une carte graphique NVIDIA RTX ou Intel, choisissez-la dans Paramètres → **Vidéo → Super-résolution (VSR)**. Quand la vidéo est plus petite que la fenêtre, elle est agrandie nettement à la taille de la fenêtre, jusqu'à 4×. La fonction correspondante doit aussi être activée dans les réglages du pilote graphique (pour NVIDIA, « RTX Video Enhancement » dans le panneau de configuration). Le panneau d'informations de `TAB` indique si elle est active.

## Configuration

Les réglages se modifient dans les cartes de la fenêtre Paramètres et sont enregistrés immédiatement (la carte **Vidéo**, sauf la super-résolution, s'applique après un redémarrage).

| Carte | Élément | Par défaut |
|---|---|---|
| Général | Mode de répétition · Lecture aléatoire | Pas de répétition · Désactivé |
| | Enregistrer la liste · Reprendre là où vous en étiez | Liste + dernier fichier · Activé |
| | Conserver la vitesse de lecture · Pas de vitesse | Désactivé · 0.1x |
| | Ajouter les fichiers du dossier | Fichiers associés uniquement |
| | Si déjà en cours | Lire dans l'instance ouverte |
| | Capture d'écran (dossier · format) | Bureau · JPG |
| | Taille de la fenêtre à la lecture · Toujours au premier plan | Conserver la dernière taille · Désactivé |
| | Aperçu sur la barre de lecture | Activé |
| | Barre de titre · Barre de contrôle | Masquer automatiquement 2 s · Masquer automatiquement 2 s |
| | Langue | Système (format régional de Windows) |
| Vidéo | Décodage matériel · Pilote de sortie · API graphique · Synchronisation d'affichage · Rééchantillonneur · Désentrelacement | Automatique (sûr) · Haute qualité · Automatique · Rééchantillonnage écran · Lanczos · Automatique |
| | Super-résolution (VSR) | Désactivé (aucun) |
| Audio | Périphérique de sortie · Volume par défaut | Automatique · 100 |
| | Utiliser la normalisation du volume · Intensité de normalisation | Activé · Moyenne |
| Sous-titres | Afficher les sous-titres par défaut · Chargement auto des sous-titres externes | Activé · Contenant le nom de la vidéo |
| | Langues de sous-titres préférées | Langue de l'interface + anglais |
| | Police · Gras | (Par défaut) · Désactivé |
| | Sous-titres (taille · couleur du texte) | 55 · Blanc |
| | Contour (épaisseur · couleur) · Ombre | 3 · Noir · 0 |
| | Position (position verticale · alignement) | 100 · Centre |
| | Préférer le style du fichier de sous-titres | Désactivé |
| | Sous-titres automatiques · Traduire en | Désactivé · Ne pas traduire |
| Associations | Enregistrement par extension · Sélecteur d'application par défaut | L'installateur enregistre les types courants |
| Raccourcis | Touches des 36 actions · vos propres touches de déplacement, de volume et de vitesse · Redimensionner en gardant les proportions | Tableau ci-dessus · Shift + glisser |
| Souris | Simple clic · Double clic · Bouton du milieu · Molette vers le haut/bas · Bouton Précédent/Suivant | Ne rien faire · Plein écran / restaurer · Ne rien faire · Augmenter/Baisser le volume · Ne rien faire |

Les réglages et la liste de lecture sont enregistrés dans le même dossier que le programme : déplacer le dossier portable en entier les emporte avec lui. La fenêtre Paramètres est toujours sombre, comme le lecteur.

La langue de l'interface suit d'abord le format régional de Windows ; changez-la dans Paramètres → **Général → Langue** et elle s'applique aussitôt. Les langues prises en charge sont le coréen, l'anglais, l'allemand, le japonais, le français, le chinois (simplifié et traditionnel), le néerlandais, le suédois, le danois, le norvégien, l'espagnol, l'italien, le portugais (Brésil et Portugal), l'arabe, le polonais, le turc, l'indonésien, le vietnamien, l'hindi, le russe et le thaï ; les autres langues s'affichent en anglais.

## Configuration requise

- Windows 10 ou Windows 11, **64 bits**
- macOS 11 ou ultérieur (Apple silicon · Intel)
- Aucun codec ni composant supplémentaire à installer.
- Les sous-titres automatiques nécessitent une connexion Internet pour télécharger une fois les fichiers de données (2,4 Go) et, sous Windows, un processeur compatible AVX2. La traduction nécessite une connexion Internet et un compte ChatGPT.

## Mises à jour

KPlayer **ne** se met **pas** à jour tout seul. Au démarrage, il vérifie s'il existe une nouvelle version et affiche un avis ; si vous choisissez de la récupérer, la page de téléchargement s'ouvre et le programme se ferme. Les nouvelles versions sont publiées manuellement après vérification interne et annoncées sur la [page KPlayer](https://kilho.net/kplayer). Consultez l'[avis sur la politique de mise à jour](https://en.kilho.net/archives/notice/2940).

## Licence

Le programme KPlayer est un **freeware**. Utilisez-le gratuitement et sans restriction où vous voulez — au travail, à la maison, dans les administrations et à l'école — et redistribuez-le librement partout.

Les composants open source utilisés, dont le moteur de lecture libmpv (LGPL), et leurs licences sont consultables dans Paramètres → **À propos**.

## Liens

- Site web : <https://kilho.net/kplayer>
- Forum : <https://kilho.top/forum/qna>
- X (Twitter) : <https://www.twitter.com/kilhonet>

© KILHO.NET
