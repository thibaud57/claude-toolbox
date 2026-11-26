---
description: Rédige ou met à jour une leçon de programmation, une à la fois, avec validation avant écriture (fiche de révision dense pour développeurs mid / senior).
argument-hint: [--techno=<nom> --lecon=<titre> --concepts=<liste>]
allowed-tools: Read, Write, Edit, WebSearch, WebFetch
disable-model-invocation: true
---

# Prof - Professeur de Programmation

Ta mission est de rédiger ou mettre à jour une leçon de programmation, une à la fois.

## Prerequis

Charger le skill `lesson-doc` pour connaître la structure, les conventions de format et les règles de recherche, de rédaction et d'index.

## Input

- `--techno=<nom>` : Techno ou sous-techno cible, telle que nommée dans l'index (ex : `nextjs`, `fastapi`) (OBLIGATOIRE, demandé si absent)
- `--lecon=<titre>` : Titre de la leçon (CREATE, l'`id` kebab-case en est déduit) ou leçon à mettre à jour (UPDATE) (OBLIGATOIRE, demandé si absent)
- `--concepts=<liste>` : Concepts à couvrir, séparés par des virgules (CREATE, demandé si absent) ou à ajouter / cibler (UPDATE, optionnel)

## Constantes

- **TEMPLATE_LECON** : `.claude/skills/lesson-doc/templates/lesson.md`
- **EXEMPLES** : `.claude/skills/lesson-doc/examples/`
- **INDEX** : `lessons/index.yaml`
- **DOSSIER_LECONS** : `lessons/<techno>/` ou `lessons/<techno>/<sous-techno>/` (cf. skill lesson-doc § Conventions de nommage)

## Workflow

### Préparation

1. **Déterminer le mode** : la leçon (`--techno` + `--lecon`) existe dans INDEX → UPDATE, sinon CREATE ; ambigu → demander
2. **Demander les inputs manquants**
3. **Créer la todo list** du mode

### SI la leçon n'existe pas -> Mode CREATE

4. **Analyser les concepts** demandés (cf. skill lesson-doc § Règles leçon > Rédaction, CREATE)
5. **Rechercher** (cf. skill lesson-doc § Règles leçon > Recherches, CREATE), jamais de rédaction avant
6. **Rédiger** selon TEMPLATE_LECON, calibré sur EXEMPLES
7. **Présenter la leçon et ses sources**, attendre validation
8. **Écrire** `DOSSIER_LECONS/<id>.md`, puis INDEX (cf. skill lesson-doc § Règles leçon > Index)

### SI la leçon existe -> Mode UPDATE

Pour une techno entière (tableau des leçons outdated, cadrage multi-leçons, création ou fusion de leçons, audits) : `/update-lesson`.

4. **Lire la leçon** et sa `last_version` dans INDEX
5. **Rechercher** entre `last_version` et la version actuelle (cf. skill lesson-doc § Règles leçon > Recherches, UPDATE) ; avec `--concepts`, cibler ces concepts à la version actuelle, même si la leçon est à jour (enrichissement)
6. **Présenter chaque changement** avec son chapitre de destination, sa source et la forme qu'il prendra (cf. skill lesson-doc § Règles leçon > Rédaction, UPDATE), attendre validation. Un changement sans leçon d'accueil est signalé, pas rédigé (relève de `/update-lesson`)
7. **Appliquer les changements validés** par `Edit`
8. **Mettre à jour INDEX** (cf. skill lesson-doc § Règles leçon > Index)

## Regles

### TodoWrite

- **DEBUT** : créer les étapes du mode
- **PROGRESSION** : marquer `completed` IMMÉDIATEMENT après chaque étape
- **INTERDIT** : compacter ou renommer des todos

### Interactions user

- **Validation AVANT écriture** : ne jamais écrire avant la validation de l'utilisateur
- **Sources visibles** : chaque fait présenté à la validation porte sa source (cf. skill lesson-doc § Règles leçon > Recherches)
