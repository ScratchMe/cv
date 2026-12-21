# CV Antoine Berthaud — Contexte pour Claude Code

Lu automatiquement par Claude Code au démarrage d'une session dans ce dossier.
**Document vivant** : complète-le au fil du projet plutôt que de repartir de zéro à chaque fois.

## Ce que c'est

**Dernier grand chantier** : la mission SEO du 24 sept. 2026 (audit de la
production), livrée en cinq PR (#71 à #75, dont un correctif du lien FR/EN) :
pages anglaises statiques sous `/en/`, pages projet statiques
sous `/projets/` et `/en/projects/`, données structurées complètes par page et
par langue, `lastmod` et `dateModified` tenus par le générateur, titres et
descriptions raccourcis, `favicon.ico`. `scripts/check-seo.mjs` vérifie le
tout et sert de test de non-régression ; les arbitrages sont dans « Décisions
déjà prises » ci-dessous. Avant elle, la quatrième revue externe (7 sept.
2026). `docs/` reste exclu du domaine dans `_config.yml` pour le prochain
document de travail.

Site CV statique bilingue (FR/EN), HTML/CSS/JS vanilla, hébergé sur GitHub
Pages avec domaine personnalisé `cv.antoine.berthaud.me`. Piloté par la
donnée : tout le contenu vit dans `js/data.js`, le rendu dans `js/app.js`.

## Architecture

- `js/i18n.js` : dictionnaire `UI_STRINGS` + fonctions `t()`/`tc()`.
  `tc()` accepte un champ `{fr, en}` OU une chaîne simple (proper noun,
  pas besoin de traduction) — les deux formats coexistent dans `data.js`.
- `js/data.js` : **seul fichier à éditer pour le contenu.** PROFILE,
  EXPERIENCES, SKILLS, HERO_STATS, RESULT_DETAILS, TESTIMONIALS,
  SIDE_PROJECTS, PROJECT_DETAILS, EDUCATION, LANGUAGES, CERTIFICATIONS.
  `PROFILE.seo` porte le `<title>` et la meta description de l'accueil par
  langue.
- **Pages pré-rendues, en deux langues** (sept. 2026 ; versions anglaises
  statiques depuis la mission SEO du 24/09/2026) : les HTML portent la page
  rendue entre des marqueurs `<!-- static:ID -->` … `<!-- /static:ID -->`
  (une vingtaine de zones sur `index.html`, tout le `<main>` sur
  `results.html` et les pages projet) plus `<title>`, description et
  titres/descriptions `og:`/`twitter:` — c'est ce que lisent les robots sans
  JavaScript (moteurs IA, aperçus, outils de tri de candidatures ; 258 →
  ~1 800 mots sur l'accueil). **Tout ce qui est entre deux marqueurs est
  GÉNÉRÉ par `scripts/generate-static.js` (CI, même workflow que les PDF) :
  ne jamais l'éditer à la main**, ni y voir une « copie à resynchroniser » —
  modifier `data.js`/`i18n.js`, la CI régénère et recommit. `index.html` et
  `results.html` sont les **gabarits** (français, racine) ; le script en tire
  `en/index.html` et `en/results.html`, **entièrement générés** (même
  gabarit, `lang="en"`, rendus à leur adresse `/en/…`). Il écrit aussi, dans
  les deux langues : zones `langLinks` (canonical, hreflang, og:url,
  og:locale), `jsonLd` (`scripts/lib/structured-data.js`), `langToggle` (le
  lien FR/EN, un vrai `<a>`), et les textes du gabarit marqués `data-i18n`,
  `-placeholder`, `-aria`, `-alt` (menu, titres, `<noscript>`), repris
  d'`i18n.js`. Les JS re-rendent par-dessus au chargement (idempotent) et
  avertissent en console (`[cv] …`) si un texte statique diverge des sources :
  page pas encore régénérée. **Side projects** : une page par langue et par
  entrée de `PROJECT_DETAILS`, `projets/<slug>.html` et
  `en/projects/<slug>.html`, entièrement générées depuis
  `scripts/templates/project.html` (le gabarit, `<body data-slug>` posé par
  le générateur) ; un projet retiré de `data.js` voit ses pages supprimées.
  Les liens vers un projet s'écrivent `data-project-href="<slug>"` dans les
  gabarits (le générateur pose l'adresse de la langue) ou
  `i18n.projectUrl(slug)` en JS. `scripts/check-seo.mjs`
  (`npm run check-seo`, serveur sur le port 8080) vérifie le tout, HTML brut
  et rendu avec JS.
- **Tout fichier du dépôt qui n'est pas dans la liste `exclude` de `_config.yml`
  est servi tel quel sur cv.antoine.berthaud.me** (GitHub Pages) : ce fichier
  en fait partie, comme README, scripts, supabase et .github. Ne jamais y
  écrire quelque chose qui n'aurait pas sa place en public.
- `js/app.js` : rendu, scroll-spy, durées
  dynamiques, `richText()` (syntaxe `**gras**` → `<strong>`), et le
  **rail chronologique** (`setupExperienceRail`, sept. 2026) : sur
  ordinateur, un rail fixe dans la marge gauche pendant la lecture des
  expériences — ligne proportionnelle aux durées (24 px par an), logos,
  noms (`shortName` dans `data.js` quand le nom complet ne tient pas),
  années, point qui suit la position de lecture (40 % de la hauteur de
  l'écran), clic = défilement vers l'entreprise (déplie les débuts si
  besoin). Construit hors des zones pré-rendues (`aria-hidden`, doublon de
  navigation), absent du PDF. Trois paliers de largeur pour ne jamais
  empiéter sur les blocs (règle d'Antoine) : rien sous 1 300 px, logos
  seuls de 1 300 à 1 479 px, noms et années à partir de 1 480 px ; caché
  sous 620 px de haut. Seuils et largeurs dans `.xp-rail` (`style.css`) :
  la largeur explicite du rail est nécessaire, sinon ses entrées en
  position absolue n'ont aucune largeur disponible et chaque mot passe à
  la ligne.
- `js/gemini.js` : logique du Fit-Checker (appelle une fonction Supabase,
  jamais Gemini directement depuis le navigateur). Accessibilité : les
  messages tournants de `#fitLoadingStatus` sont décoratifs (`aria-hidden`),
  une seule annonce passe par `#fitAnnounce` (`role=status`) au départ et à
  l'arrivée, `#fitError` est un `role=alert`, et le focus est posé sur
  `#fitResult` (`tabindex=-1`) après le rendu.
- `js/project-detail.js` + `scripts/templates/project.html` : rendu et
  gabarit des pages de détail ("étude de cas") des side projects,
  `/projets/<slug>.html` et `/en/projects/<slug>.html` (depuis la mission SEO
  de sept. 2026 ; slug lu dans `<body data-slug>`, langue dans le chemin).
  Ajouter un nouveau side project avec sa page de détail ne touche que
  `data.js` (nouvelle entrée `SIDE_PROJECTS` + `PROJECT_DETAILS` liées par
  `detailSlug`, avec `metaDescription`) et `sitemap.xml` — jamais ces deux
  fichiers. `project-detail.html` n'est plus que l'ancienne adresse
  (`?slug=`, `?lang=en`) : un script en tête du `<head>` redirige les slugs
  connus (table générée), sinon « Projet introuvable » en noindex posé par
  JS ; ni canonical, ni noindex, ni GoatCounter dans son HTML.
- `js/results.js` + `results.html` : page "Résultats", le détail (format
  STAR : Contexte/Défi/Action/Résultat optionnel/Leçon) derrière les
  chiffres cliquables du hero. Contrairement à `project-detail.js` (une
  entrée = une page via `?slug=`), affiche TOUTES les entrées de
  `RESULT_DETAILS` à la suite (étude `featured` d'abord, puis l'ordre de
  `HERO_STATS`). Un chiffre du
  hero devient cliquable dès qu'on lui ajoute `resultId` (référence une
  clé de `RESULT_DETAILS`) ; sans `resultId` il reste un texte simple.
  Un clic amène directement au bon bloc via une ancre (`#resultId`).
- `richParagraphs()` / `richList()` (dupliquées dans `project-detail.js`
  ET `results.js`, comme `richText()`/`escapeHtml()`) : aèrent les blocs
  de texte denses — `richParagraphs()` découpe un champ sur les doubles
  sauts de ligne (`"\n\n"` dans `data.js`) en plusieurs `<p>` ; `richList()`
  rend un tableau de champs traduisibles en `<ul class="detail-list"><li>`.
  À utiliser quand un texte a un vrai découpage naturel (ex: plusieurs
  points parallèles) — jamais pour forcer un découpage artificiel.
- `scripts/generate-static.js` (pré-rendu, voir ci-dessus ; `--check` pour
  savoir si les pages sont à jour sans écrire) et `scripts/generate-pdf.js`
  (PDF FR/EN via Playwright à partir du site lui-même, pas un simple
  `window.print()` ; deux par langue depuis sept. 2026 : le complet, 5
  pages, et le court, 2 pages, imprimé avec `?pdf=court` → `body.cv-court`
  dans le `@media print`, le générateur refusant un court de plus de 2
  pages ; les courts sont hors sitemap, voulu), avec
  `scripts/lib/site-server.js` en commun. Le
  workflow `.github/workflows/generate-pdf.yml` enchaîne les deux et
  recommit pages, sitemap et PDF ; il tourne aussi une fois
  par mois (1er, 4h UTC) indépendamment de tout push, pour rafraîchir les
  durées d'expérience affichées (calculées jusqu'à "aujourd'hui") — et
  ouvre une issue GitHub (label `pdf-generation-failure`) s'il échoue.
  `pr-checks.yml` rejoue les deux sur chaque PR sans commit.
- `.github/workflows/surveiller-fit-checker.yml` : sonde quotidienne de
  bout en bout de la fonction Supabase (vrai POST, OK si 200 avec `score`
  ou 429, second essai à 60 s, issue `fit-checker-down` sinon, assignée à
  Antoine pour que GitHub lui écrive, et fermée automatiquement à la première
  analyse réussie ; depuis déc. 2026, après une panne de deux jours passée
  inaperçue). Le projet
  Supabase est en **plan Free** : mis en pause après 7 jours sans requête
  API — et les appels à la fonction ne comptent pas, seules les lectures
  de la base comptent, d'où `keepalive.yml` + la table `public.keepalive`
  (`supabase/migrations/`) et un moniteur externe (README §12). GitHub
  désactive les crons d'un dépôt public après 60 jours sans commit
  (réactivation : « Enable workflow », ou un commit qui modifie la ligne
  `cron`). La clé Gemini est sur un compte **Prepay** (Tier 1, 5 $ chargés
  le 06/09/2026, plafond mensuel sur la page « Spend » d'AI Studio) : à
  solde zéro, la fonction s'arrête — recharger, ne pas chercher un bug.
- `supabase/functions/gemini-fit/index.ts` : fonction serveur du
  Fit-Checker — **ne jamais confondre avec `js/gemini.js`** (l'un tourne
  dans le navigateur, l'autre sur Supabase/Deno). Le code déployé sur
  Supabase peut diverger du repo si quelqu'un le modifie directement dans
  le dashboard (vécu : rate limit changé à 3/min en prod, resté à 5/min
  dans `index.ts` — divergence résorbée le 03/09/2026, repo et prod à
  3/min depuis) — avant de redéployer depuis le repo, comparer avec
  `mcp__Supabase__get_edge_function` pour ne pas écraser un réglage prod.

## Design

Direction "Moderne & Colorée" : violet `#6C3CE9`, corail `#FF6B57`, menthe
`#0FB88A`, fond `#F5F2FB`. Typo : Space Grotesk (titres) + Work Sans
(corps). Signature : blobs dégradés en fond, photo en anneau
conic-gradient, piliers colorés par thème.

Pour un effet "flou diffus" (halo discret autour d'un élément interactif,
par ex. le survol des chiffres cliquables du hero) : reprendre la
technique des blobs déco (`filter:blur()` sur un élément dédié), jamais
un `box-shadow`, même flouté — un `box-shadow` garde toujours une arête
nette qui lit comme une carte, pas comme un halo. Rester très léger en
opacité (~0.09 validé) : un `box-shadow` flouté et un aplat de couleur
plein ont tous les deux été essayés et jugés trop nets avant ça.

## Décisions déjà prises (ne pas rouvrir sans raison)

- **Repli multi-modèles Gemini** partout où l'IA est appelée :
  `gemini-3.8-flash → 3.6 → gemini-flash-latest` (ce dernier est un alias
  maintenu par Google, toujours à jour — le filet de sécurité qui ne casse
  jamais). Jamais un seul modèle codé en dur. 3.7 et 3.5 sont sortis de la
  liste le 12 oct. 2026 : décommissionnés par Google, qui redirige leurs appels
  vers 3.8 et 3.6 mais demande de ne plus les appeler. Un modèle annoncé
  décommissionné sort de la liste, même s'il répond encore. Appel par l'**API
  Interactions** (`/v1beta/interactions`, depuis le 7 oct. 2026 ;
  `generateContent` est l'API legacy), avec `store: false` (sinon Google garde
  l'offre collée par le recruteur 55 jours) ; le texte est dans les étapes
  `model_output` de `steps`, pas de champ `output_text` en REST (il n'existe
  que dans les SDK). Jamais de `temperature`/`top_p`/`top_k` ni de
  `thinking_budget` (avis Google d'oct. 2026 : erreur 400 sur les prochains
  modèles) ; `thinking_level` reste omis pour garder le défaut de chaque
  modèle. Les modèles de la liste ont été testés un par un avec ce format
  de requête : un modèle qui le refuserait renverrait un 400, qui arrête toute
  la liste de repli. Chaque modèle a 28 s au plus (`MODEL_TIMEOUT_MS`, déc.
  2026) : sans délai, un modèle muet bloquait le repli. 3 × 28 s doit rester
  sous les 90 s du navigateur et de la sonde : allonger la liste oblige à
  baisser ce délai.
- **Contenu jamais "IA-sonnant"** : pas de superposition de noms abstraits
  ("Coordination transverse de X avec délégation de Y"), pas de
  construction répétitive "X n'est pas Y, c'est Z". Antoine relit chaque
  texte et corrige systématiquement ce qui sonne artificiel — mieux vaut
  écrire simple et concret dès le départ.
- **Bilingue dès la conception**, jamais une couche ajoutée après coup.
- **Side projects** : `CONFIG.showSideProjects = true`, Tour de Growth en
  place avec sa page de détail. Le champ `metrics` de `PROJECT_DETAILS`
  reste vide (`[]`, avec `metricsFallback` affiché à la place) tant qu'il
  n'y a pas de vrais chiffres d'usage significatifs.
- **Quatre cartes « Ce qui me définit »** (sept. 2026, second retour
  d'expert : le leadership n'était lisible que dans les puces des rôles) :
  les trois pratiques (titres en français, bilingues via `tc()`) plus une
  carte **Leadership** qui ne reprend que des faits déjà sur le site (deux
  PM animés, communauté PM de 100 personnes, business case et roadmap
  devant la direction, squads jusqu'à 15 développeurs). Pas de quatrième
  couleur dans la palette : sa barre reprend le dégradé violet → corail
  (bordure transparente + fond en deux couches dans `style.css`). Grille
  4 colonnes au-delà de 1 080 px, 2 × 2 sur tablette et dans le PDF
  complet, où les cartes sont un cran plus denses que le reste pour que
  les deux rangées tiennent en page 1 sous le hero (PDF complets toujours
  à 5 pages, courts à 2 — le court n'affiche pas les cartes). Depuis le
  10 nov. 2026 (choix d'Antoine) : ordre Leadership, Growth, « Le problème
  d'abord », « Les données tranchent ». La carte **Growth** (`id: "growth"`,
  couleur corail reprise de l'ancienne carte) remplace « Petit d'abord, grand
  ensuite », jugée générique ; elle ne cite que des faits du site (modèle
  hybride, activation 22 → 25 %).
- **Puces des rôles au format RAC** (Result, Action, Contexte ; sept. 2026,
  principe nommé par Antoine) : chaque puce ouvre sur ce qui a été obtenu
  (chiffre ou livrable, en gras), puis l'action ; la ligne de contexte de
  chaque rôle commence par « Mission : ». Appliqué aux rôles 2020-2026
  (AB Tasty ×2, Everysens, SNCF 2021-2022), les rôles plus anciens gardent
  leurs puces courtes. Jamais de chiffre inventé pour compléter le
  format : quand un rôle n'en a pas (boutiques en ligne SNCF), la puce
  ouvre sur le livrable. Une puce qui ne faisait que donner le résultat
  d'une autre fusionne avec elle (Everysens) ; ce qui est déjà dit dans un
  autre bloc n'est pas répété.
- **Compétences en cinq groupes par ordre d'importance** (sept. 2026,
  second retour d'expert) : Growth & stratégie, Discovery & data,
  Leadership, Delivery, Outils & technique (clés `growth`, `discovery`,
  `leadership`, `delivery`, `tools` dans `data.js`, libellés dans
  `i18n.js`). Rien n'est supprimé, les mots-clés servent aux outils de tri.
  Sur le site le libellé est toujours au-dessus des chips ; dans les PDF il
  passe en colonne à gauche (108 px complet, 96 px court). Depuis le 7 sept.
  2026 le cinquième groupe s'appelle « Technique » (clé `tech`) et les outils
  ont leur ligne à part (voir la décision suivante).
- **Débuts SNCF condensés** (sept. 2026, choix d'Antoine sur le second
  retour d'expert : « l'expérience SNCF est énorme alors que ce n'est pas
  celle qui a le plus d'importance, AB Tasty reste la plus intéressante »)
  : Product Manager Junior 2016-2020 et QA 2015-2016 tiennent en une
  mission et une puce chacun, ligne Équipe conservée (15 développeurs,
  2 PM). Revient sur l'item 18 de l'audit qui les avait étoffés.
- **Bloc « Animateur de la communauté » supprimé, la puce reste** (7 sept.
  2026, choix d'Antoine sur la quatrième revue) : dix mois d'animation en
  parallèle d'un poste junior ne valaient pas un bloc de rôle sur un CV
  senior. Le fait vit désormais dans une puce du poste Junior (verbe, chiffre,
  durée) et surtout dans la carte « Leadership » du haut de page, que le
  recruteur voit avant les expériences. **Le titre exact est « responsable »**,
  pas « animateur » : Antoine a été élu par ses pairs à la création du cercle,
  premier titulaire, puis reconduit pour un second mandat (2 × 5 mois) alors
  qu'un seul était prévu. C'est le signal de leadership le plus fort du CV, et
  il a manqué jusqu'au 7 sept. 2026 parce qu'une session précédente avait
  traduit « responsable du cercle » en « animateur de la communauté » pour
  éviter le jargon SNCF : garder « communauté de pratiques » (lisible de
  l'extérieur), jamais « animateur ». Vérifier un titre auprès d'Antoine
  plutôt que de l'adoucir.
- **Ordre des sections = parcours du recruteur** (7 sept. 2026, quatrième
  revue) : profil, ce qui me définit, expériences, **études de cas**,
  compétences, formation, side projects, recommandation, Fit-Checker. Les
  compétences sont passées SOUS les expériences (d'où la disparition des
  filtres), le bandeau Fit-Checker du hero est retiré, la recommandation
  descend sous les side projects. Les cartes d'études de cas (zone
  `static:caseGrid`, champs `cardTitle`/`problem`/`approach` de
  `RESULT_DETAILS`) sont **masquées dans les PDF** : sans lien à suivre elles
  répètent les chiffres du hero et coûtaient une page.
- **Le PDF court est le téléchargement par défaut** (7 sept. 2026) : bouton
  « PDF » = 2 pages, segment « complet » = 5 pages. Les deux fichiers et le
  sitemap ne changent pas.
- **Formations continues retirées** (`TRAININGS = []`, 7 sept. 2026, choix
  d'Antoine) : deux stages de deux jours n'apportaient rien à un profil
  senior. Le sous-titre disparaît avec la liste (masqué par `app.js`, pas par
  `:empty` : le titre est un frère de la liste).
- **Le menu tient sur une ligne, et c'est fragile** (mesuré deux fois, sept.
  2026) : la barre est plafonnée à `--maxw` (1 100 px), donc élargir l'écran ne
  donne aucune place, et le `<nav>` est un flex item qui se rétrécit avant de
  laisser le menu passer sur deux lignes. Avec huit entrées il faut 678 px pour
  678 px disponibles : la marge est nulle. Toute entrée ajoutée, tout libellé
  rallongé, tout bouton ajouté dans `.navactions` casse la ligne — mesurer la
  hauteur de `header.top` (76 px = une ligne, 100 px et plus = deux) à 1 280,
  1 100 et 1 090 px avant de conclure. Sous 1 040 px le menu passe sous le logo,
  comme sur téléphone. Ne pas compter sur un calcul de largeurs : le `gap` de
  `.navrow` et le rétrécissement du nav faussent le résultat.
- **Section Formation en trois colonnes sur le site, deux à l'impression**
  (7 sept. 2026) : depuis le retrait des formations continues, la colonne de
  gauche n'a plus qu'une carte et laissait un grand vide. `.formation-side`
  passe en `display:contents` pour que langues et certifications deviennent
  deux colonnes. En print, trois colonnes cassaient les libellés sur cinq
  lignes : le `@media print` rétablit deux colonnes et le flex.
- **Une étude de cas peut n'avoir aucun chiffre** (7 sept. 2026) : l'entrée
  `RESULT_DETAILS` omet alors `value` et porte un champ `status` (ce que le
  chantier est devenu), affiché en bandeau en tête de l'étude et à la place du
  chiffre sur la carte de l'accueil. C'est le cas du passage Sales-Led →
  hybride chez AB Tasty : livré derrière un feature flag, lancement suspendu
  après la fusion avec VWO. Ne jamais combler ce vide par un chiffre inventé.
  L'ordre d'affichage met les études marquées `featured: true` en tête
  (l'étude hybride, choix d'Antoine du 10 nov. 2026 : la plus growth du CV),
  puis celles reliées à un chiffre du hero, puis les autres dans l'ordre de
  `RESULT_DETAILS` ; même ordre sur l'accueil et sur `results.html`.
- **Chiffres internes d'AB Tasty : demander avant de publier** (7 sept. 2026).
  L'ARR, le nombre d'organisations clientes et d'utilisateurs actifs sont
  publics (ligne de scope du bloc AB Tasty). Le délai d'amortissement du coût
  d'acquisition en vente accompagnée ne l'est pas : Antoine l'a donné pour
  expliquer le raisonnement de l'étude « modèle hybride », pas pour le
  publier. L'étude dit « plus d'un an » sans le chiffre exact. Même réflexe
  pour toute donnée business obtenue en conversation. Le taux d'activation,
  lui, est publié avec son accord (10 nov. 2026) : **de 22 à 25 %, mesuré en
  avant/après, stable sur 3 mois, soit +14 % en relatif**. Le CV affichait
  +15 % jusque-là, arrondi trop généreux : ne pas le remettre.
- **Pas de ligne de scope pour Everysens** (7 sept. 2026, réponse d'Antoine) :
  trop de clients et de cas d'usage différents sur une faible volumétrie, un
  ordre de grandeur n'y aurait aucun sens. Ne pas reposer la question.
- **Compétences sans filtres, trente et une pratiques** (7 sept. 2026, quatrième
  revue, choix d'Antoine : les filtres étaient « plus gadget qu'autre chose »
  et n'ont plus de sens une fois la section passée sous les expériences) : les
  pastilles sont des `<span>`, `applyFilters` et le statut de filtre ont
  disparu. Les douze outils purs (Jira, Figma, Miro, Postman…) sortent des
  pastilles pour une ligne de texte « Outils du quotidien » (`EVERYDAY_TOOLS`
  dans `data.js`), qui garde leur valeur de mots-clés. Quatre pratiques
  entrent, chacune portée par un fait du site : Stratégie produit,
  Priorisation, Rétention, Product Analytics. Jamais de mot-clé sans un rôle
  qui le décrit (ni « Technical Discovery », ni « Opportunity Assessment »).
  Chaque rôle porte au plus six compétences, affichées sur ordinateur et dans
  le PDF complet, masquées sur téléphone et dans le court. « A/B testing &
  expérimentation » est sorti le 10 nov. 2026 : aucun test A/B mené chez AB
  Tasty (5 000 MAU, pas assez de volume), raison donnée dans l'étude de cas
  activation, qui explique la mesure avant/après. Ne pas le remettre sans un
  test réellement mené. Entrées le même jour, portées par l'étude « modèle
  hybride » : « Pricing & packaging », « PQL (Product-Qualified Leads) » (le
  terme employé chez AB Tasty, confirmé par Antoine), et le freemium dans le
  libellé « Monétisation self-serve & freemium ». Roadmapping et Stakeholder
  Management sortent du poste actuel, portés par trois autres rôles.
- **Page plus courte sur téléphone** (sept. 2026, validé par Antoine) : les
  rôles terminés au plus tard à `CONFIG.collapseRolesEndingBefore`
  (`"2016-08"` : QA et ESN) sont repliés derrière « Voir mes débuts
  (2011 – 2016) → » (`body.early-collapsed`, bouton inséré après le dernier
  rôle récent, disparaît une fois déplié). Les tags par rôle
  (`.role-skills`) sont masqués ≤ 800 px. Le PDF montre toujours tout. 23 → 19 écrans à 375 px.
- **Domaine** : `cv.antoine.berthaud.me`, déjà configuré partout
  (canonical, OG, JSON-LD `Person`, `robots.txt`, `sitemap.xml`, `CNAME`).
- **Rail chronologique en direction « échelle du temps »** (sept. 2026,
  choisi par Antoine parmi trois maquettes : rail à points, échelle du
  temps, logos seuls) : ce qu'il voulait voir d'un coup d'œil, c'est
  l'ensemble du parcours et où l'on se trouve ; la proportionnalité aux
  durées fait lire les 7 ans de SNCF sans un mot. Contrainte posée par
  lui : les noms ne doivent jamais empiéter sur les blocs d'expérience,
  quitte à exiger un écran plus large — d'où les paliers 1 300 / 1 480 px.
- **Chiffres du hero (`HERO_STATS`)** : un chiffre peut pointer vers une
  étude de cas détaillée (`resultId` → `RESULT_DETAILS`) sur `results.html`.
  Le champ `result` d'une entrée `RESULT_DETAILS` (section "Résultat" du
  format STAR) reste **absent** tant qu'il n'y a pas un vrai chiffre
  d'impact *en plus* de celui déjà affiché dans le hero — ne pas le
  remplir juste pour compléter le format.
- **Français à la racine, anglais sous `/en/`, pas de détection de la langue
  du navigateur** (décision SEO de sept. 2026 ; `/en/` depuis la mission SEO
  du 24/09/2026, qui remplace `?lang=en`) : Googlebot rend la page avec un
  navigateur en anglais et indexait la version anglaise à l'URL canonique.
  La langue d'une page se lit dans son chemin (`i18n.pathLang()`). `/` et
  `/en/`, `/results.html` et `/en/results.html` sont des pages statiques
  complètes, chacune avec son canonical et les hreflang fr/en/x-default
  (x-default = français), dans le `<head>` et dans `sitemap.xml`. **Les
  études de cas ont donc désormais une version anglaise indexable** (avant :
  « seule la page d'accueil », revu par la mission SEO). Les anciennes URL `?lang=en`
  redirigent vers `/en/…` par un script en tête du `<head>` des pages
  françaises (`<script id="lang-redirect">`, `location.replace()`, ancre et
  autres paramètres conservés) : GitHub Pages n'a pas de redirection serveur.
  Le lien FR/EN emporte l'ancre courante au clic. Liens entre pages relatifs
  (`results.html`, `./`) : ils restent dans la langue de la page sans rien
  calculer ; assets et scripts depuis la racine (`/assets/…`, `/js/…`). Ne
  pas remettre de détection navigateur "pour les recruteurs anglophones" :
  on leur partage `/en/`. Jamais de `<base href>` (casserait les ancres).
  Les pages projet suivent la même règle (`/projets/…` ↔ `/en/projects/…`,
  liens `../` relatifs) ; `langSuffix()`, `syncUrl()` et `lang-pending` ont
  disparu avec leur passage en URL statique. **Seule exception à « pas de
  détection navigateur » : `404.html`** (sept. 2026, décision d'Antoine).
  GitHub Pages la sert pour toute URL inconnue ; un script inline garde le
  bloc FR ou EN d'après l'URL cassée (chemin sous `/en/`, ancien `?lang=`),
  sinon d'après `navigator.language` (français → FR, tout le reste → EN),
  les deux blocs restant dans le HTML pour les visiteurs sans JavaScript.
  Acceptable parce qu'une 404 n'est pas indexée (aucun enjeu Googlebot) ;
  ne pas s'en servir comme précédent pour les autres pages.
- **Polices de secours calibrées contre le CLS** (13 sept. 2026, rapport
  Lighthouse) : le seul défaut réel du site était un CLS de 0,112, causé
  uniquement par l'arrivée de Space Grotesk et Work Sans (les autres décalages
  mesurés valaient 0). Deux `@font-face` `'... Fallback'` en tête de
  `style.css` reproduisent l'encombrement des vraies polices à partir d'Arial
  (`size-adjust`, `ascent`/`descent-override`), et chaque pile de polices les
  cite entre la vraie police et `sans-serif`. Mesuré en local avec les woff2
  retardés de 1,2 s : 0,112 → 0,001. Si une des deux polices change, recalculer
  (méthode dans le commentaire du fichier et piège n° 14). Les autres points du
  rapport ne sont pas des défauts du site : erreurs console = GoatCounter bloqué
  par l'uBlock d'Antoine, « unused JavaScript » 747 Kio = 100 % des fichiers
  `chrome-extension://`, cache de 10 min = imposé par GitHub Pages, minification
  CSS/JS = 12 Kio sur des fichiers écrits à la main.
- **Objectif SEO réaliste** : premier sur le nom et ses variantes, longue
  traîne localisée ("senior growth product manager Nantes"), lisible par les
  moteurs IA. Pas de course à "product manager Nantes" (page de résultats
  tenue par les job boards). Ce qui pèse le plus est hors code : liens
  depuis `antoine.berthaud.me` et `tourdegrowth.com`, LinkedIn, demandes
  d'indexation dans Search Console (propriété existante, accessible via le
  MCP SEO Gets). Dans `sitemap.xml`, les entrées des pages sont une zone
  générée par `generate-static.js` : le `lastmod` d'une page n'avance que si
  son HTML généré change (comparaison au fichier sur le disque), et le
  `dateModified` de l'accueil reprend exactement cette date ; le
  `dateCreated` vient du premier commit de `index.html`, d'où `fetch-depth: 0`
  dans les deux workflows (le générateur refuse un clone superficiel). Les
  deux sont une date **et une heure** avec fuseau (piège n° 16), comme le
  `lastmod` des pages depuis le 26/09/2026 ; les pages inchangées depuis
  gardent leur ancien `lastmod` sans heure, valide dans un sitemap. Le
  `lastmod` des deux PDF est posé par `generate-pdf.yml`. Jamais à la main.
  Avant sept. 2026, le workflow datait aussi les pages, mais seulement quand
  la CI elle-même les modifiait : une PR arrivée avec ses pages déjà
  régénérées laissait le `lastmod` figé (06/09 alors que la page avait changé
  le 07/09).
  Les PDF portent des métadonnées (titre, auteur, langue) posées par
  `scripts/generate-pdf.js` via `pdf-lib`. Titres ≤ 60 caractères,
  descriptions ≤ 160 (Google coupe au-delà ; textes de la mission SEO du
  24/09/2026 dans `PROFILE.seo` et `results.metaDescription`, suffixe des
  pages projet et description FR de l'accueil raccourcis le 25/09 avec
  l'accord d'Antoine), vérifiés sans exception par `check-seo.mjs` ; `favicon.ico`
  multi-tailles à la racine, rendu depuis `assets/favicon.svg`.
- **Site considéré fonctionnellement complet** (sept. 2026) : bilingue,
  PDF, Fit-Checker IA, hero cliquable + études de cas STAR, side project
  avec étude de cas, CI de génération/surveillance des PDF. Ne pas
  proposer de nouvelles features par défaut en début de session — les
  prochaines améliorations utiles dépendent de contenu qu'Antoine n'a pas
  encore (plus de recommandations LinkedIn dans `TESTIMONIALS`, un seul
  témoignage actuellement ; vrais chiffres d'usage de Tour de Growth),
  pas de design ou d'ingénierie supplémentaire sur l'existant.

## Pièges déjà rencontrés (vrais bugs, pas des principes génériques)

1. **`display` explicite + attribut `hidden`** : donner un `display:flex`
   (ou autre) à un élément qui utilise aussi `hidden` neutralise
   silencieusement le masquage natif du navigateur (même spécificité, la
   règle custom passe après dans la cascade). Symptôme : un élément censé
   disparaître reste affiché. Correctif : `.ma-classe[hidden]{display:none}`
   explicite. Repéré sur le statut de chargement du Fit-Checker.
2. **La largeur A4/Letter (~794px) tombe dans le breakpoint mobile**
   (≤800px) du CSS — le `@media print` doit forcer les layouts desktop
   (grilles en colonnes), sinon la pagination PDF explose (9 pages au
   lieu de 7 constaté une fois).
3. **Les halos de fond en `position:fixed` sont ré-encodés en image sur
   CHAQUE page PDF** — retirés pour le print, où `body` a un fond blanc
   uni (a fait passer un export de 4,7 Mo à 379 Ko ; un dégradé sur `body`
   a été essayé entre-temps et faisait une tache sous le contact en
   dernière page). Un fond peint dans la boîte du `body` reste blanc sur
   les pages suivantes, et `break-after:avoid` sur les titres de section
   coûte une page entière quand il ne rentre pas — mesuré.
4. **Les labels de compétences doivent passer par `tc()`**, pas juste
   `.label` brut — sinon un label bilingue `{fr, en}` s'affiche identique
   dans les deux langues (bug réel trouvé sur "Gestion de projet"/"Project
   Management").
5. **La langue ne se propage pas automatiquement entre `index.html` et
   `project-detail.html`** si les liens ne portent pas explicitement
   `?lang=${langue courante}` — sinon ça retombe sur la détection
   navigateur et peut contredire un choix de langue déjà fait.
6. **Toujours tester les deux langues**, pas seulement le français —
   plusieurs bugs ne sont apparus qu'en testant la bascule explicitement.
7. **Vérifier le rendu visuel réel** (capture d'écran, PDF converti en
   image) avant de considérer une étape terminée — la relecture de code
   seule a laissé passer plusieurs bugs listés ci-dessus.
8. **`padding: TOP 0 BOTTOM` sur un élément qui a aussi la classe `.wrap`**
   écrase le padding horizontal de `.wrap` (même spécificité, mais la
   règle spécifique à la section arrive après dans la feuille de style) —
   tout le contenu touchait le bord de l'écran sur mobile. Corriger avec
   des déclarations séparées `padding-top`/`padding-bottom`, jamais le
   raccourci `padding`, dès qu'un élément combine une classe de section
   et `.wrap`.
9. **`scroll-margin-top` (pour compenser le header sticky) ne vise que les
   `<section>`** dans la règle globale (`section[id]{scroll-margin-top:88px}`)
   — un `<article id="...">` (ou tout autre tag) ciblé par une ancre ou un
   `scrollIntoView()` se retrouve à moitié caché sous le header. Donner sa
   propre règle `scroll-margin-top` à tout élément non-`<section>` utilisé
   comme cible de scroll.
10. **Sur les pages `?lang=`-driven (`project-detail.js`, `results.js`)**,
    bien séparer `init()` (lit `?lang=` dans l'URL + pose le listener du
    bouton de langue, une seule fois au chargement) de `render()`
    (uniquement du DOM, jamais la langue, rappelée à chaque clic) — sinon
    le clic sur le bouton de langue relit `?lang=` (qui n'a pas changé) et
    s'annule aussitôt lui-même, en plus d'empiler un nouveau listener à
    chaque clic. Bug réel trouvé sur `project-detail.js`.
11. **Un `throw` volontaire pour arrêter une boucle de retry** (ex : erreur
    HTTP non-retriable dans `callGeminiWithFallback`, `gemini-fit/index.ts`)
    **reste piégé par le `catch` qui englobe cette même boucle** s'il n'est
    pas distingué d'une vraie erreur réseau à retenter — la boucle
    continuait sur le modèle suivant au lieu de s'arrêter. Utiliser un
    type d'erreur dédié (`class NonRetriableError extends Error`) que le
    `catch` reconnaît via `instanceof` et relance immédiatement.
12. **Googlebot navigue en anglais (`navigator.language` = en-US)** : une
    détection de la langue du navigateur "fr sinon en" lui faisait rendre et
    indexer la version anglaise à l'URL canonique, avec une meta description
    restée en français (vérifié en rendu Playwright avec `locale: "en-US"`).
    Sur un site rendu en JS, la langue par défaut doit être décidée par l'URL,
    jamais par le navigateur.
13. **(Historique : les pages projet sont statiques depuis la mission SEO de
    sept. 2026, le principe reste.)** **Un `<link rel="canonical">` statique sur une page gabarit pilotée par
    `?slug=`** (`project-detail.html`) pointait la page nue "Projet
    introuvable" comme version de référence de l'étude de cas — l'`id`
    `canonicalLink` existait mais n'était jamais mis à jour. Toute page dont
    l'URL porte un paramètre significatif doit poser son canonical en JS
    avec ce paramètre, et la variante sans paramètre doit être en `noindex`.
14. **`size-adjust` d'une police de secours ne se calcule pas depuis
    `xAvgCharWidth`** (tables OS/2 des `.ttf`) : cette moyenne est pondérée sur
    un jeu de caractères qui n'a rien à voir avec le texte du site et donnait
    ici 129 % / 138 % au lieu des 101 % / 109 % réels — la page devenait
    **plus haute** avec le secours « calibré » (+787 px) qu'avec Arial brut
    (-177 px). La bonne mesure : `canvas.measureText()` sur un vrai paragraphe
    du site, police web vs police de secours, à la même taille.
15. **Un lien relatif ou « absolu vers la racine du site » sous `/en/`**
    (sept. 2026, passage aux pages anglaises statiques) : `generate-pdf.js`
    résolvait les liens relatifs depuis `https://cv.antoine.berthaud.me/`,
    donc `results.html#…` du PDF anglais menait à la page française ; et le
    lien du site dans le contact (`PROFILE.contact.site`, adresse absolue)
    pointait la racine française depuis `/en/`. Tout lien écrit en dur vers le
    site doit dépendre de la langue, et `check-seo.mjs` (critère 8) compte les
    adresses absolues du domaine comme des liens internes.
16. **`dateCreated` / `dateModified` d'une `ProfilePage` en date seule**
    (26 sept. 2026, signalé par la Search Console : « Valeur de date et heure
    incorrecte ») : Google attend le type DateTime, date et heure avec fuseau
    (`2026-09-26T08:40:35Z`), alors que schema.org accepte une date seule et
    que le validateur schema.org ne dit rien. `profilePage()` refuse
    désormais une date sans heure et `check-seo.mjs` (3.2) vérifie le
    format. Vérifier le type attendu dans la documentation Google de chaque
    donnée structurée, pas seulement dans schema.org.

## Méthode de travail établie

Serveur local + Playwright pour vérifier tout changement visuel/fonctionnel
avant de le considérer fini. Antoine attend un retour direct et honnête,
pas de complaisance — il pousse activement si un texte ou un choix ne lui
convient pas, c'est normal et bienvenu (vécu sur plusieurs itérations de
l'effet de survol des chiffres du hero : aplat → box-shadow flouté → vrai
flou `filter:blur()`, avant d'arriver au bon rendu).

**Git** : une branche par changement (`claude/...`), commit, push, PR,
merge (squash) une fois les vérifications faites — jamais de commit
direct sur `main`. Si un changement touche `css/js/html/scripts`, le
workflow `generate-pdf.yml` se déclenche automatiquement (pré-rendu + PDF,
recommit) : vérifier qu'il passe avant de considérer la tâche terminée. **Si Antoine demande
explicitement de ne rien committer avant validation visuelle commune**
(cas des features nouvelles/designs pas encore vus), respecter ça même si
le stop-hook signale des changements non commités entre-temps — ce n'est
pas une erreur, c'est volontaire, tant que la validation n'est pas
arrivée.

**Contenu qu'Antoine fournit** (études de cas, témoignages, texte "à sa
voix") : préparer un brouillon à partir de ce qui existe déjà dans
`data.js` plutôt que de partir d'une page blanche. Poser une seule question
ciblée à la fois plutôt qu'un formulaire à remplir d'un coup, et proposer un
texte à corriger plutôt que de demander d'écrire depuis zéro — c'est la
méthode qui marche le mieux avec lui, ne pas la rouvrir.
