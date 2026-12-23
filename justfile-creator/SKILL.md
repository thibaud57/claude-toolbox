---
name: justfile-creator
description: Schémas et formats pour générer un Justfile projet, avec recettes just adaptées au stack, gestionnaire de paquets, infra, stratégie de test et type de repo. Utilisé quand un projet a besoin d'un Justfile.
allowed-tools: Read, Write, WebSearch, WebFetch
---

# Skill Justfile-Creator

Référence pour générer un `Justfile` à la racine du projet, adapté au contexte (STACK, PM, INFRA, TEST_STRATEGY, REPO_TYPE).

Version cible : Just 1.58.0, vérifié le 2026-09-06. Le Justfile généré l'impose par `set minimum-version`. Le catalogue des fonctionnalités de Just, avec version, piège et raison de l'avoir retenue ou écartée, vit dans `references/`.

## Structure

```
Justfile
├── Header
│   ├── set minimum-version
│   ├── set dotenv-load        (optionnel)
│   ├── set dotenv-required    (optionnel)
│   ├── set default-list
│   ├── set ignore-comments
│   ├── set shell
│   ├── set script-interpreter (optionnel, dès qu'une recette porte [script], dont _start)
│   └── <VAR> :=               (optionnel)
├── Dev                        (optionnel, absent pour une bibliothèque sans point d'entrée)
│   ├── dev
│   ├── stop                   (optionnel)
│   ├── logs                   (optionnel, process détaché)
│   └── _start, _stop          (optionnel, process détaché)
├── Quality
│   ├── build                  (optionnel)
│   ├── lint
│   ├── lint-code              (optionnel, si .github/ existe)
│   ├── lint-workflows         (optionnel, si .github/ existe)
│   ├── format                 (optionnel, si le formateur sait réécrire)
│   ├── typecheck              (optionnel)
│   ├── test
│   ├── test-*                 (optionnel)
│   ├── <runner> *ARGS         (un par runner de test, run ciblé)
│   ├── audit                  (optionnel, si le PM a une commande de vulnérabilités)
│   └── verify, verify-all     (optionnel, si des scénarios de vérification existent)
├── Infrastructure             (optionnel)
│   ├── docker-up
│   ├── docker-down
│   └── docker-*               (optionnel, logs…)
├── DB                         (optionnel)
│   ├── db
│   ├── db-migrate
│   ├── db-reset
│   ├── db-*                   (optionnel, outil de l'ORM : studio, seed…)
│   └── db-test*               (optionnel, DB de test séparée hors Python et TypeScript)
└── Setup
    ├── install
    ├── setup
    └── check
```

## Documentation officielle

- [Just Manual](https://just.systems/man/en/)
- [Changelog](https://github.com/casey/just/blob/master/CHANGELOG.md)

## Fichiers de référence

| Élément | Template | Exemples |
|---------|----------|---------|
| Justfile | `templates/Justfile` | `examples/fastapi-angular/Justfile`, `examples/go-docker-pg/Justfile` |
| Settings | `references/settings.md` | - |
| Attributs et sigils | `references/attributes.md` | - |
| Fonctions | `references/functions.md` | - |
| Modules et imports | `references/modules.md` | - |
| Ligne de commande | `references/cli.md` | - |

## Conventions de format

- **Placeholders** : `<texte>` pour les champs à remplir, distinct de l'interpolation Just `{{ NOM }}` d'une variable du header
- **Description par recette** : un commentaire court sur la ligne juste au-dessus, avant les attributs : `just` l'affiche dans `just --list`, c'est la doc automatique du projet
- **Commentaire en corps de recette** : uniquement pour un pourquoi non déductible de la ligne qu'il précède (flag imposé par un piège d'outil, ordre obligatoire, seuil justifié, etc.), indenté comme la commande
- **Séparateurs de section** `# ── Dev ──` : laisser une ligne vide après, sinon le séparateur devient la description de la recette suivante
- **Paramètre variadique** (`*ARGS`, `+ARGS`) transmis à une commande : `[positional-arguments]` et `"$@"`, ou `"${@:N}"` quand N-1 paramètres nommés le précèdent (`verify parcours *ARGS` → `"${@:2}"`). Jamais `{{ ARGS }}`, qui redécouperait un argument contenant une espace (cf. `references/attributes.md`)
- **Booléens en forme canonique** : `set default-list`, `set ignore-comments`, sans `:= true` (ce que produit `just --fmt`)
- **Pas de recette `default`** : `set default-list` fait lister les recettes par `just` seul

## Output

Fichier `Justfile` à la racine du projet.

## Règles

### Sections optionnelles

Recettes et sections marquées `(optionnel)` dans la Structure → omettre si non applicable selon les règles ci-dessous.

### Header

- `set minimum-version := "1.58.0"` : première ligne, message net au lieu d'une erreur de parsing sur un poste en retard
- `set dotenv-load` : dès que des recettes consomment `.env`, inoffensif sans lui. Omis quand le programme lit `.env` lui-même ou que les tests doivent tourner sans lui (ex: CLI, bibliothèque) : la recette qui en a besoin le passe à sa commande (ex: `uv run --env-file .env`)
- `set dotenv-required` : **optionnel**, si le projet ne tourne pas sans `.env` (ex: connexion d'un service INFRA, clés exigées au démarrage) : bloque toutes les recettes si `.env` manque, `check` compris, d'où le test du fichier par le hook SessionStart avant `just check`
- `set default-list` : toujours
- `set ignore-comments` : toujours : sans lui un commentaire en corps de recette part au shell et s'affiche, `check` cesserait d'être muet et le hook le lirait comme un avertissement
- `set shell := ["bash", "-cu"]` : toujours, tous OS confondus : sans lui Just prend `sh` ; `set windows-shell` est déprécié depuis 1.56 et ne s'écrit plus. Deux shells selon l'OS : `[unix]` et `[windows]` sur deux `set shell` (cf. `references/settings.md`). bash devient un prérequis du projet, à écrire dans son README et son CLAUDE.md, pas dans `check` : sans bash aucune recette ne s'exécute, `check` compris
- `set script-interpreter := ["bash", "-eu"]` : **optionnel**, dès qu'une recette porte `[script]`, donc toujours avec un process détaché (`_start`)
- Variables (**optionnel**) : `PORT := env("PORT", "<défaut>")` pour un serveur (omettre si CLI ou mobile), une variable par composant en multi-apps, un chemin binaire OS-dépendant via `if os_family() == "windows" { … } else { … }`. Jamais de variable `DOTENV_<SCOPE>`, cf. § Règles > Override d'env par recette
- `DEV_DIR` (**optionnel**, process détaché) : log, lanceur et pid des process détachés dans le dossier temporaire du système, un dossier par checkout (nom du dossier du projet et hash de son chemin), recopié du template. Jamais dans le dépôt : ce serait un fichier non suivi à ignorer dans chaque projet

### Dev

- **Deux formes de `dev`** : **détaché** pour un serveur web ou API, une SPA et un worker (aucune saisie clavier attendue) ; **premier plan** pour le reste (CLI, app desktop, bundler mobile qui lit le clavier comme Metro d'Expo et React Native, etc.)
- **Serveur détaché** : `dev` dépend de `stop` puis appelle `just _start <nom> {{ PORT }} <dossier> <commande>`. Il rend la main quand le port répond et échoue dans trois cas, les dernières lignes du log sur stderr : port encore tenu par un autre process, serveur arrêté au démarrage, serveur muet après 120 s. Jamais un `dev` qui garde la main sur un serveur : un appelant sans arrière-plan (agent, script, CI, etc.) resterait bloqué, et rien ne dirait si le serveur qui répond est celui qu'on vient de lancer ou un ancien resté sur le port
- **Process sans port** (worker) : `-` à la place du port, dans `_start` comme dans `_stop` ; prêt s'il tourne encore après 3 s
- **`_start` et `_stop`** : recettes `[private]` recopiées telles quelles du template, avec leurs deux branches d'OS même si ARCHITECTURE.md n'en déclare qu'un : le poste et un container ne partagent pas l'OS. Seuls le nom, le port, le dossier et la commande changent d'un projet à l'autre. `<commande>` : des mots simples, sans pipe ni redirection ni variable en préfixe, `_start` les reçoit en `"$@"`
- **`_stop` selon l'OS** : `[windows]` kill par port (`netstat` puis `taskkill //T //F`, le `//` est obligatoire depuis Git Bash, MSYS convertirait `/PID` en chemin Windows), le poste n'a qu'un serveur par port et le port se libère quel que soit son occupant ; un process sans port se tue par son pid, comparé à sa date de démarrage. `[linux]` kill du groupe de process lancé par `_start`, retrouvé par son pid et sa date de démarrage dans `DEV_DIR` : jamais par motif de commande, `pkill -f` tuerait le serveur du même framework d'un autre projet ou d'un autre checkout sur une machine partagée (container, worktrees, etc.), ni par port, qu'un autre checkout peut tenir. macOS n'est pas couvert, `_stop` lit `/proc`
- **Lancement sous Windows** : `Start-Process` et non `&`. Lancé par bash sous `just`, le serveur hérite de la sortie de `just` et la garde ouverte : l'appelant qui la lit (pipe, outil d'agent, etc.) ne rend jamais la main (relevé le 2026-12-01, Just 1.59.0 et Git Bash)
- **`logs`** : `tail -n 200 "$@"` sur les `*.log` de `DEV_DIR`, jamais sur un fichier nommé : un process pas encore lancé n'a pas de log et ferait échouer la recette. Rend la main par défaut, `just logs -f` suit. Jamais `-f` en dur, même blocage qu'un `dev` au premier plan
- **Premier plan** : `dev` lance la commande directement, sans `_start` ni `logs`. `stop` : inclure pour une app desktop ou un bundler mobile persistant sur un port, omettre pour une CLI (se termine seule) ou un mobile sans bundler local (Flutter, processus géré par le framework). Variantes `[windows]` et `[unix]`, sauf si ARCHITECTURE.md ne déclare qu'un seul OS de développement : une recette sans attribut, l'autre variante serait du code mort. Bundler sur un port : `[windows]` kill par port (la ligne `netstat` de `_stop`), `[unix]` `pkill -f "<process>"`. Desktop, kill par nom : `taskkill //IM <process>.exe //T //F` ou `pkill -f "<process>"`. Sigil `-` devant chaque ligne : rien à arrêter n'est pas une erreur. PowerShell ne sert que pour retrouver un processus par sa ligne de commande (`Get-CimInstance Win32_Process`), quand ni le port ni le nom ne suffisent
- **CLI** : `dev *ARGS:` passe ses arguments au programme (ex: `cargo run -- "$@"`, cf. § Conventions de format)
- **Python** : `uv run <script>` si le paquet déclare sa CLI dans `[project.scripts]`, `uv run python -m <paquet>` si le livrable est un binaire PyInstaller construit sur `__main__.py`

### Quality

- **`build`** : omettre si le STACK ne compile ni n'empaquette (Python, PHP, Ruby, etc.), omettre aussi si le build est délégué à une toolchain externe (EAS, Xcode, CI cloud, etc.), n'inclure que la part locale. Un package publié sur un registre garde son `build` local (`uv build`, `pnpm pack`, `cargo package`, etc.) ; la publication est le rôle du workflow CI déclenché par le tag, jamais d'une recette, un `publish` lancé d'un poste échappe à la CI et au tag
- **`lint` et `format`** : `lint` vérifie sans rien réécrire (`ruff check` + `ruff format --check`, `eslint` + `prettier --check`, etc.), c'est ce que la CI appelle. `format` réécrit (`ruff format` + `ruff check --fix`, `prettier --write`, etc.) : recette séparée, jamais dans `lint` et à omettre si le formateur du STACK ne sait que vérifier. Même partage pour un validateur de schéma : `prisma validate` dans `lint`, `prisma format` dans `format`, faute de mode vérification
- **`typecheck`** : inclure si un vérificateur de types existe hors du build (mypy, `tsc --noEmit`, etc.), omettre si le compilateur le fait (Go, Rust, etc.)
- **`lint-workflows`** : dès que `.github/` existe, recette à part même en repo mono-zone (le niveau léger la lance seule quand `.github/` change), `actionlint` sur `.github/workflows/*.yml` puis `uvx zizmor@{{ ZIZMOR_VERSION }} .` (variable en tête du Justfile, seule source de la version, que la CI appelle par cette même recette), avec `GH_TOKEN="${GH_TOKEN:-$(gh auth token)}"` pour les audits en ligne. `lint` devient l'alias `lint: lint-code lint-workflows` en mono-zone (`lint-<app>` en multi-apps). `check` avertit si `actionlint` ou `uv` manque (`command -v`), sans bloquer
- **`audit`** : inclure dès que le PM expose une commande de vulnérabilités sans outil à installer (`uv audit`, `pnpm audit`, `govulncheck`, etc. ; `cargo audit` exige `cargo install`, donc non) : seuil et flags identiques à la CI quand PRODUCTION.md documente une politique de dépendances, valeurs par défaut sinon
- **Tests** : nommage depuis TEST_STRATEGY (`test-unit`, `test-integration`, `test-e2e`, etc.), `test` joue en un seul run les suites sans serveur d'un même runner, couverture et seuil sur le tout ; `test-<type>` en est un run filtré (ex: `pytest -m "not integration"`, `vitest run --project <nom>`). `test` n'enchaîne des recettes que pour ce qui ne partage pas un run : autre runner, suite sur son propre `.env.<scope>`. `test-e2e`, qui exige des serveurs lancés, reste hors de `test`, gate du poste et de chaque PR. Un seul type → `test:` directe, sans alias redondant. Multi-apps : `test-<app>` prime, même à type unique
- **Couverture et workers** : mesure, seuil et workers portés par la recette `test` (`--cov --cov-fail-under=<seuil> -n {{ TEST_WORKERS }} --dist worksteal` en pytest, `--coverage --maxWorkers={{ TEST_WORKERS }}` en Vitest et Jest, `TEST_WORKERS={{ TEST_WORKERS }} pnpm exec ng test` avec le builder Angular, dont la config lit la variable et porte le seuil dans une configuration `coverage` que seule la recette active), jamais par les réglages par défaut du runner : un run ciblé paierait mesure et workers, et sa couverture partielle pousserait à couper le seuil. `TEST_WORKERS` en tête, formule du template : moitié des cœurs vus, quota d'un container compris, au moins 2. Au-delà, les workers se disputent base et vCPU. Mémoire serrée : l'environnement pose `TEST_WORKERS`. Jamais `-n auto` ni le défaut de Vitest et Jest. Go 1.25+ et Rust suivent déjà les cœurs : rien à passer. Suite de quelques secondes : en série, chaque worker repaie collecte et imports. La CI appelle cette même recette
- **Run ciblé** : une recette par runner de test qui lui passe ses arguments (fichier, dossier, motif), dans le dossier de sa zone : `pytest *ARGS`, `vitest *ARGS`, `go-test *ARGS`, etc., nommée d'après la zone (`web *ARGS`) quand le runner passe par le builder d'un framework. Elle porte l'environnement que Just charge, sans lequel un test qui touche un service ne se lance pas. Arguments transmis comme tout paramètre variadique (cf. § Conventions de format). Hors des alias `test`
- **Env de test isolé** : une recette qui a besoin d'un `.env.<scope>` est une recette `[script]`, cf. § Règles > Override d'env par recette

### Infrastructure

- Inclure si INFRA contient Docker : `docker-up` (`docker compose up -d`) et `docker-down`, plus `docker-logs` si l'image du projet est elle-même dans le compose
- Local dans `compose.dev.yaml` : `-f compose.dev.yaml` sur chaque commande `docker compose`
- Service sous `profiles:` dans le compose : `docker compose --profile <name> up -d`

### DB

**Périmètre**
- **DB au sens Justfile** = service avec migrations manuelles (Prisma, Alembic, golang-migrate…). Tout autre service stateful (Redis, Kafka, Mongo, etc.) relève de `docker-up` seul, avec sa ligne dans `check`
- Migrations automatiques au démarrage (Flyway, Spring Boot, etc.) : pas de section DB, `db:` lance seulement le service
- La section DB ne dépend pas de `.env` : une base fichier peut avoir des migrations sans variable d'environnement

**Recettes**
- **`db`** (readiness) : lance les services backing **et** applique les migrations existantes, idempotent : `docker compose up -d --wait <db-service>` puis la migration deploy de l'ORM (ex: `prisma migrate deploy`, `alembic upgrade head`). Sans Docker : la migration seule. C'est cette recette que `setup` appelle, jamais `docker-up`, réservé à la validation d'image
- **`db-migrate`** : création interactive d'une migration (ex: `prisma migrate dev --name <label>`, qui demande un nom sans `--name`), jamais appelée par `setup`
- **`db-reset`** : `[confirm('…')]`, drop et recreate et migrate, **sans seed** : vérifier que la commande recrée bien le schéma et neutraliser la confirmation propre à l'outil (`--force`) qui entrerait en conflit avec `[confirm]`

**DB de test séparée (optionnel)**
- Python et TypeScript : aucune recette, la suite recrée et migre sa base de test elle-même
- Autres stacks : inclure si les tests d'intégration tournent sur une base distincte de la dev (Postgres ou MySQL partagés, où le wipe gênerait le dev) ; inutile pour une base fichier ou un container éphémère par worker
- Recettes jumelles de celles de la dev, en `[script]` sourçant `.env.test` en première ligne ; `db-test-reset` neutralise le seed automatique si le CLI de l'ORM en a un (`--skip-seed` chez Prisma), les tests créant leurs fixtures

### Setup

- **`setup`** : tout ce qu'il faut pour que le projet tourne, dans l'ordre et sans `[parallel]` : `install`, puis `db` si base, puis la recette de build d'un **artefact croisé** s'il en existe un (binaire déclaré en `externalBin` Tauri, client généré par un ORM, package partagé, etc.), puis `db-seed` si le code lit des données au démarrage ou au build. La recette doit rendre le projet runnable à elle seule
- **`install`** : commande du PM, ou fetch des dépendances pour un runtime sans phase d'installation (`cargo fetch`, `go mod download`, etc.)
- **`check`** : ne modifie rien, n'échoue jamais, chaque ligne préfixée `@` pour ne pas échoer la commande. Pas de `set quiet` global, l'écho reste utile ailleurs
  - **Une ligne de sortie par anomalie seulement**, préfixée du marqueur `⚠️` que le hook SessionStart grep et portant le correctif (`⚠️ venv absent, lancer just install`). Pas de ligne de confirmation quand tout va bien : la sortie vide est le signal de succès et c'est elle que le développeur lit
  - Présence d'un outil : `command -v <outil> >/dev/null 2>&1 || echo "⚠️ …"`, jamais `require()` qui ferait échouer tout le justfile (cf. `references/functions.md`)
  - Couvrir chaque prérequis du projet : runtime, dépendances installées, variables requises (`[ -n "${VAR:-}" ]`, jamais `[ -f .env ]` avec `set dotenv-required`, qui a déjà refusé de lancer `check` si le fichier manque), chaque service INFRA (`docker info`, `(exec 3<>/dev/tcp/127.0.0.1/<port>) 2>/dev/null` plutôt que `nc`, absent de Git Bash, etc.), chaque artefact croisé attendu

### Override d'env par recette

`set dotenv-load` exporte `.env` avant chaque recette et les settings `dotenv-*` sont par module : Just ne sait pas charger un `.env.<scope>` sur une seule recette. Une variable déjà exportée prime d'ailleurs sur tout `.env.<scope>` que le loader du langage chargerait ensuite, qui l'ignore en silence.

La recette devient donc une recette `[script]` : son corps s'exécute dans un seul `bash -eu`, le sourcing de la première ligne vaut pour les suivantes, là où une recette shell relance un sous-shell à chaque ligne.

```just
set script-interpreter := ["bash", "-eu"]

[script]
test-integration:
    set -a && . ./.env.test && set +a
    <commande>
```

Jamais de sourcing sous condition (`if [ -f … ]`) : sans le fichier, la recette tournerait en silence sur le `.env` de dev. Réserver ce pattern aux recettes qui consomment réellement cet env (`test-integration`, `db-test`, etc.), inutile sur `lint`, `typecheck` ou `build`.

### Multi-apps

Plusieurs apps, ou plusieurs zones dans un monolithe (front, sidecar, coquille native, etc.), ou un worker séparé : décliner chaque recette en `-<app>` et ajouter un alias global. Si un orchestrateur de monorepo est déjà en place (Turborepo, Nx, etc.), les alias lui délèguent (`lint: turbo run lint`) : il connaît le graphe et le cache, le pattern `-<app>` les réimplémenterait à la main.

- **`dev`** : alias par dépendances (`dev: dev-api dev-web`), chaque `dev-<app>` dépend de son `stop-<app>`, démarre à son tour et rend la main une fois prêt. Un processus au premier plan (bundler interactif) reste hors de l'alias, qui ne rendrait plus la main
- **`lint`, `format`, `typecheck`, `test`, `audit`, `build`, `install`** : alias en `[parallel]`. Sortie entrelacée, la ligne finale `error: recipe X failed` nomme la zone fautive, `--jobs N` borne sur un poste modeste. Deux exceptions : un workspace PM (pnpm, npm, yarn, etc.) garde un `install` unique à la racine et `build` reste séquentiel quand une cible en consomme une autre (package partagé avant l'app qui l'importe)
- **`stop`** : `stop-<app>: (_stop "<app>" <APP>_PORT)` pour un process détaché, variantes OS pour un processus au premier plan, alias global ; rien pour une app mobile
- **`logs`** : la même recette qu'en mono-app, son glob couvre chaque process détaché
- **Sous-dossier** : `[working-directory('<app>')]` sur chaque recette concernée, jamais `cd <app> &&` répété, que le sous-shell par ligne obligerait à écrire partout. Exception : `dev-<app>` détaché passe son dossier en troisième argument de `_start`, l'attribut ne franchirait pas l'appel `just _start`
- **Multi-PM** : chaque recette `-<app>` utilise le PM de son manifeste (`pnpm install` ici, `uv sync` là) ; la table `Apps & Packages` d'ARCHITECTURE.md donne le PM par app, à défaut le manifeste de chaque dossier
- **Packages partagés** : hors des alias `test` et `build`, sauf s'ils ont les leurs
- **Workers** (Celery, BullMQ, Procrastinate, etc.) : `dev-<worker>` détaché avec `-` pour port, dans l'alias `dev` ; `stop-<worker>: (_stop "<worker>" "-")`
- **Alternative `mod`** : un justfile par app, sans settings ni variables partagés, à réserver aux apps qui ont besoin de settings différents (cf. `references/modules.md`)

### Commande incertaine

Si une commande n'apparaît ni dans les scripts du manifeste ni dans les standards connus du STACK, la confirmer sur la doc officielle de l'outil pour la version ciblée (flags, effets de bord, confirmation interactive, etc.) : WebSearch puis WebFetch.

### Montée de version de Just

Une nouveauté n'entre dans le skill que si elle remplace un contournement ou change une règle, comme l'ont fait `default-list`, `[script]` et `[working-directory]`. Mettre alors à jour la ligne Version cible, le `set minimum-version` du template et la table concernée dans `references/`.
