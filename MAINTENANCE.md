# Maintenir ce profil

Ce dépôt public `AdrienAvalon/AdrienAvalon` fournit le README affiché sur le profil GitHub.
Le texte principal est en français. `README.en.md` est sa version anglaise, accessible par un lien
réciproque ; modifier les deux ensemble, y compris les limites des projets et les textes alternatifs.
Les noms et liens des projets restent ceux de leurs dépôts.

## Parcours de lecture

La version portfolio met en avant Avash, puis les outils prouvés d'AVALON-NETWORK et l'outillage
Linux, puis les explorations FPS et IA.
Conserver une introduction courte, les badges après les projets et un lien vers les preuves de
qualité plutôt que des chiffres recopiés. Ne pas remettre les quatre projets au même niveau de
maturité : le FPS reste un prototype et la recherche reste exploratoire. Les outils prouvés
disent toujours ce qui est prouvé et ce qui ne l'est pas : ne pas écrire « sans bogue ».

## Sources de vérité

- Bio et identité : champs publics existants du compte et choix du propriétaire.
- Avash : [README](https://github.com/AdrienAvalon/avash), documentation et releases du projet.
- Outils Linux : [SysAdmin-Tools](https://github.com/AdrienAvalon/SysAdmin-Tools).
- Outils prouvés : [profil de l'organisation](https://github.com/AVALON-NETWORK/.github/blob/main/profile/README.md),
  [verifconf](https://github.com/AVALON-NETWORK/verifconf) (section « Ce qui est prouvé ») et
  [terminal](https://github.com/AVALON-NETWORK/terminal).
- FPS : [guide de reprise](https://github.com/AdrienAvalon/destructible-fps/blob/main/REPRISE.md) ; ne pas présenter l'objectif photoréaliste comme atteint.
- Recherche : [avalon-research](https://github.com/AdrienAvalon/avalon-research) ; travaux exploratoires indépendants, pas de validation scientifique ou d'évaluation par les pairs supposée.
- Activité et contact : [site public](https://avalon-network.com).

Les contenus publics de ces sources ont été consultés le 6 septembre 2026. Les descriptions sont
volontairement courtes et sans compteurs de stars, téléchargements, tests ou performances qui
vieilliraient. Ne pas inventer diplôme, certification, employeur, clientèle ou niveau d'expertise.
Ne pas publier d'inventaire privé, endpoint interne, adresse de messagerie non publique ou secret.

## Identité visuelle

`assets/banner.svg` est un dessin vectoriel original du dépôt : pas d'image générée prétendant
montrer un produit réel, pas de ressource externe, script, animation, police téléchargée ou tracker.
Les informations restent lisibles dans le README sans l'image. La bannière est identique en thème
clair/sombre et s'adapte à la largeur disponible. Garder l'image légère et un texte alternatif.
Elle ne contient que deux grands titres et le motif Avalon : les informations personnelles et
professionnelles restent dans le texte Markdown, lisible sur téléphone et sans l'image.
Le paramètre `v` de son URL est le préfixe de son SHA-256 : le mettre à jour dans les deux README
après chaque modification du SVG. GitHub peut sinon afficher la nouvelle page avec une ancienne
image encore en cache. Ce paramètre ne change pas le chemin du fichier local.

### Capture Avash

`assets/avash-terminal.png` est une copie **sans retouche** de la capture déjà publiée par le
propriétaire dans son dépôt Avash :

- Source : [`docs/captures/terminal-ssh.png`](https://github.com/AdrienAvalon/avash/blob/09297fdec3112a2b17b1218bf09575fda8322354/docs/captures/terminal-ssh.png).
- Commit source : `09297fdec3112a2b17b1218bf09575fda8322354`.
- Dimensions : 1280 × 800 ; taille : 112 361 octets.
- SHA-256 : `b776797abd6d4d9033d4fd6e91b08d7ebe73b5ae7297cc90c9b06c8d605f83b8`.
- Lien de démonstration : le README Avash, qui contient déjà son animation SSH/RDP.

Le profil affiche une image statique pour éviter une animation automatique sans contrôle de pause.
Il renvoie vers le projet pour voir la démo. La capture illustre une version de l'interface, pas une
preuve de performances ou de compatibilité sur tous les OS. Le badge reste la source de version
courante ; une capture historique peut afficher un numéro plus ancien.

Avant remplacement, inspecter le visuel entier et les métadonnées, vérifier sa provenance publique,
refuser les secrets et les données d'infrastructure privée. Conserver le fichier original, sa source
épinglée et la même capture dans les deux langues. Cette réutilisation ne change pas la licence du
projet Avash, [AGPL-3.0-or-later](https://github.com/AdrienAvalon/avash/blob/09297fdec3112a2b17b1218bf09575fda8322354/LICENSE).

Prévisualisation optionnelle, avec librsvg déjà installé :

```bash
mkdir -p .preview
rsvg-convert assets/banner.svg -o .preview/banner.png
```

À la demande du propriétaire, six badges de technologies et un badge de release Avash utilisent
[Shields.io](https://shields.io/). Les six badges sont descriptifs et statiques, pas des certifications
ou des scores de maîtrise. Le badge de version interroge la dernière release publique d'Avash ;
aucun numéro n'est recopié à la main. Si Shields.io est indisponible, le texte et les liens ordinaires
restent utilisables. Aucun compte, jeton ou générateur de statistiques n'est nécessaire.

Les images de badges impliquent une ressource externe ; ne pas prétendre que toute la page est
autonome. La bannière et la capture restent locales au dépôt. Pas de compteur de visiteurs, trophées, streaks,
workflow planifié ou serveur tiers nécessitant un jeton d'accès aux dépôts.

## Références de présentation

Profils consultés le 6 septembre 2026, à titre d'inspiration de structure, sans copie de leur
biographie, de leurs images ou de leurs réalisations :

- [Jeff Geerling](https://github.com/geerlingguy) : présentation courte, site personnel comme point
  de contact, projets d'infrastructure visibles dans les épingles.
- [Sindre Sorhus](https://github.com/sindresorhus) : proposition claire et lien direct vers un
  produit ; le travail mis en avant prime sur une longue liste de technologies.
- [Abhishek Naidu](https://github.com/abhisheknaiidu) et sa
  [galerie de profils](https://github.com/abhisheknaiidu/awesome-github-profile-readme) : exemples de
  personnalisation et de modules dynamiques. Ici, ne retenir que les modules utiles au lecteur,
  sans reprendre les statistiques de productivité, les dons ou les compteurs personnels.
- Documentation [badges statiques](https://shields.io/badges/static-badge) et
  [release GitHub](https://shields.io/badges/git-hub-release) de Shields.io.

Le choix final garde une bannière originale, une palette sombre/menthe, des sections courtes et des
liens directs. Pas de classement prétendant désigner objectivement les « meilleurs profils ».

## Bio du profil

```text
Linux & automation · Rust/Ansible tools · Avash creator · AI and Unreal Engine experiments · Avalon Network
```

Bio relue par l'API du profil public le 27 novembre 2026. Celle du 6 septembre 2026, remplacée
depuis par le propriétaire : `Administrateur systèmes Linux | Automatisation, outils Rust &
self-hosting | Avash · SysAdmin-Tools · Recherche IA | Avalon Network`.

La bio du compte n'est pas synchronisée automatiquement depuis Git. La modification de README ne
change pas la bio latérale. Pour la mettre à jour, utiliser « Edit profile » ou l'API avec le droit
de modification de profil ; ne pas élargir silencieusement les permissions d'un jeton. La bio
précédente lors de cette intervention était `SysAdmin Linux`.

Cette bio a été appliquée le 6 septembre 2026, après validation explicite du propriétaire de
l'autorisation GitHub, puis relue via l'API du profil public. Seul le champ `bio` a été écrit ; les
autres champs de présentation ont été recoupés avant/après et conservés.

Les quatre épingles existantes sont conservées : Avash, SysAdmin-Tools, Avalon Research et
Destructible FPS. Le nom, la société, la localisation, l'avatar, les liens sociaux, les réglages de
confidentialité et la disponibilité professionnelle du compte ne sont pas modifiés par le README.

## Validation et retour arrière

Vérifier liens publics, Markdown rendu, banner SVG et lisibilité sur une largeur mobile avant push.
Après push, vérifier le SHA distant et l'apparition du README sur la page du profil. Préserver les
modifications du propriétaire ; le rollback du contenu passe par un nouveau commit qui restaure
la version voulue, jamais une réécriture forcée de l'historique.

Validation initiale : les dix liens publics et les sept images Shields répondaient en HTTP 200 ;
le badge Avash correspondait à sa release publique. Le Markdown a été rendu par l'API GitHub,
le SVG inspecté et rasterisé à deux largeurs. Après publication, la page réelle du profil a été
inspectée dans un navigateur isolé du profil personnel, en thème clair à 1440 px et à 390 px :
bannière chargée, badges visibles avec retour à la ligne mobile, contenu correctement affiché.
Le SHA du README relu via l'API correspond au blob local. Ces observations sont ponctuelles, pas
une garantie permanente de disponibilité des liens ou des services de badges.

### Version portfolio — 6 septembre 2026

Avant publication : les 29 URL distinctes des trois documents répondaient HTTP 200, dont les
sept badges. Les versions FR/EN partagent les mêmes 18 URL publiques et les chemins relatifs
existent. L'ancre de démonstration et la présence du WebP animé ont été recoupées dans Avash.
La capture est identique à sa source épinglée ; le PNG ne contient que les chunks IHDR, IDAT et
IEND. Les quatre sources textuelles ont été relues et contrôlées contre des motifs de secrets.

Les deux README ont été rendus avec l'API Markdown GitHub puis prévisualisés dans le cadre et les
styles natifs du profil, avec Firefox isolé piloté par Playwright : thèmes clair/sombre, largeurs
1440, 390 et 320 px, soit 12 cas. Les neuf images chargent et le README ne déborde pas
horizontalement. Les thèmes sont sélectionnés uniquement dans le navigateur de test, sans
écriture de réglage de compte. Les prévisualisations locales substituent les fichiers candidats ;
elles ne constituent pas à elles seules une preuve de publication.

Outils de cette vérification : Git/GitHub CLI, librsvg, contrôle de chunks PNG, Playwright 1.58.0
dans un environnement Python isolé via uv et son Firefox dédié. Aucun outil de statistiques,
workflow, jeton supplémentaire ni modification du navigateur personnel. Les artefacts de test
restent sous `.preview/`, ignoré par Git.

Une relecture indépendante a confirmé les liens, la parité FR/EN, la provenance et les descriptions.
La revue complémentaire `claude-pair`, limitée à un résumé anonymisé, a échoué avant de produire un
avis exploitable : aucune approbation Claude n'est revendiquée.

Après publication : les douze cas ont été rejoués sur les pages publiques réelles (profil FR et
fichier anglais), sans substitution des contenus ni des images. Les chemins de changement de langue,
les neuf images et l'absence de débordement du README sont confirmés. Les octets servis pour les
deux assets correspondent aux SHA-256 locaux ; l'inspection visuelle confirme la nouvelle bannière.
Un ancien cache de page puis de bannière a été observé et traité par rafraîchissement de page et
version d'URL d'asset. Les blobs distants des deux README et des deux images correspondent à Git.
Ces contrôles sont ponctuels, en navigateur isolé sur Linux, et non un test sur téléphone physique.

### Badges dynamiques — 27 novembre 2026

Le badge CI d'Avash pouvait disparaître : Shields.io gardait en cache une erreur 408 pour son URL
exacte, alors que la même requête sous une autre forme répondait `passing`. Le proxy d'images de
GitHub masque l'erreur tant que sa propre copie vit, puis la sert à son tour. L'URL porte désormais
`event=push`, qui borne aussi le badge aux poussées sur `main` (les exécutions de pull request ne le
font plus varier). Le libellé français du badge de téléchargements contenait un `é` non encodé,
refusé (HTTP 400) par Shields.io appelé directement : il est encodé (`t%C3%A9l%C3%A9chargements`).
Après correction, les sept badges dynamiques répondaient HTTP 200 en direct, comme les six
badges statiques. Si un badge disparaît de nouveau alors que son service répond, tester l'URL exacte
en direct, puis une variante (ordre ou paramètre neutre) : une erreur mise en cache se reconnaît
ainsi.

### Mise à jour du contenu — 27 novembre 2026

À la demande du propriétaire : une ligne de preuves sous Avash (winget et paquets directs,
attestation de provenance Sigstore, plus de 2 000 tests, fuzzing, audits), vérifiée contre le
README d'Avash ; AUR et Homebrew ne sont pas cités tant qu'ils ne sont pas publiés. Nouvelle
section « Contributions » (paquet winget, correctifs IronRDP et vnc-rs documentés dans Avash).
Le paragraphe Ava ne renvoie plus au fork OpenJarvis, devenu obsolète : son code est privé.
Destructible FPS passe en vignette de 480 px sous le texte ; une image flottante cassait la
lecture à 390 px. Sept dépôts archivés (Shell-Linux-update, secu, VSCode-chatgpt et les forks
VSCode-Anywhere, debian-cis, PLFM_RADAR, seerr), après vérification qu'aucune issue ni pull
request n'y était ouverte. Rendu contrôlé avec l'API Markdown de GitHub (mode `markdown`, pas
`gfm`, qui force les retours à la ligne) à 1000 et 390 px.

### Exemple Ansible public — 27 novembre 2026

Le tableau « Du terrain au code » renvoie à `ansible-role-xrdp`, extrait nettoyé du rôle xrdp
d'un dépôt privé (aucun hôte, adresse, domaine ni référence d'annuaire ; contrôlé par gitleaks et
recherche des noms de la source), publié sous licence MIT avec l'adresse e-mail masquée de GitHub.
Sa CI (ansible-lint profil production, yamllint, Molecule sur openSUSE Leap 15.6 avec idempotence)
était verte au moment de l'ajout du lien.

### Outils prouvés — 20 décembre 2026

Nouvelle section « Avalon Network · des outils prouvés » (verifconf, terminal, extracteur tar
annoncé comme prévu) placée après Avash, et verifconf ajouté au tableau d'entrée, devenu « Cinq
projets ». AVALON-terminal est présenté comme remplacé par `AVALON-NETWORK/terminal`. Les
descriptions reprennent les README des dépôts sans chiffre de version. Bio proposée, à appliquer
par le propriétaire (le jeton n'a pas la portée `user`) :

```text
Linux & automation · Rust/Ansible tools · formally verified system tools · Avash creator · AI and Unreal Engine experiments · Avalon Network
```

Épingles relues le même jour : SysAdmin-Tools, avalon-research et destructible-fps ; Avash n'y
figurait plus. Les épingles ne se changent que dans l'interface.

Retirer ou vider le README désactive son affichage sur le profil ; ne pas supprimer le dépôt ou
changer sa visibilité sans demande du propriétaire. Les [conditions du README de profil](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme)
et les [réglages d'épingles](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/pinning-items-to-your-profile)
restent documentés par GitHub.
