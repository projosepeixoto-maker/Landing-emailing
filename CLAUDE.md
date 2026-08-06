# Landing-emailing — Méthode

## Objectif concret du projet

Produire des **audits marketing** livrés comme un mini-site : une page d'accueil avec un
menu, un bouton "Présentation", et un bouton par audit produit (Audit Marketing Global,
Audit Email, Rewrites Email, Templates Email...). C'est le format déjà utilisé pour le
client Néovia.

**Voir `audit-template/README.md` pour la marche à suivre : copier le dossier, remplir le
brief avec le nom de la boîte, dire à Claude de lancer l'audit.**

## Le reste : l'écosystème de Skills copywriting

En complément, ce projet s'appuie sur un **écosystème de Skills Claude Code** pour le
copywriting (landing pages, emails, tunnels de vente), construit en transformant des
livres/frameworks de référence en Skills réutilisables. Ces Skills nourrissent la qualité
des audits et des rewrites produits.

Les Skills elles-mêmes vivent au niveau du compte Claude (`~/.claude/skills/`), pas dans
ce repo (à l'exception de `audit-template/.claude/skills/emailing-strategy`, qui est propre
au modèle d'audit). Ce repo sert de mémoire durable de la méthode, pour la répliquer sur
d'autres domaines.

## Skills déjà créées

- `schwartz-niveaux-conscience` — Eugene Schwartz, *Breakthrough Advertising*
- `sugarman-copy-vivant` — Joe Sugarman, *The Adweek Copywriting Handbook*
- `headlines-accroches` — Caples + Hopkins + Bly
- `publicite-testee-copy-direct` — Hopkins + Caples
- `psychologie-persuasion` — Cialdini + Whitman (*Cashvertising*)
- `mom-test-recherche-client` — Rob Fitzpatrick, *The Mom Test*
- `vente-closing` — Neil Rackham, *SPIN Selling*
- `ecriture-hypnotique` — Joe Vitale, *Hypnotic Writing*
- `architecture-tunnel-vente` — synthèse perso (structure de tunnel)
- `analyseur-livres-copywriting` — meta-skill qui transforme un livre en Skill

## La méthode pour créer une nouvelle Skill à partir d'un livre

1. Soumettre le livre/résumé à la skill `analyseur-livres-copywriting`
2. Elle produit : sujet en 3-5 phrases, verdict (✅ à intégrer / ⚠️ partiel / ❌ pas prioritaire),
   et une recommandation — enrichir une Skill existante ou en créer une nouvelle
3. Valider la recommandation
4. Elle extrait : concept central, 5-10 principes actionnables, frameworks étape par étape,
   mécanismes psychologiques, application directe (email / page de vente / tunnel / cold email B2B)
5. Toujours en français, dense, zéro paraphrase inutile

## Comment démarrer un nouveau domaine (recréer ce projet ailleurs)

1. Choisir le domaine et lister les sources de référence (livres, docs)
2. Demander à Claude de créer une meta-skill "analyseur-X" sur le même modèle que
   `analyseur-livres-copywriting` (process en 2 étapes : analyse+verdict, puis extraction)
3. Soumettre les sources une par une à cette meta-skill, valider, laisser générer les Skills
4. Pour chaque nouvelle Skill, utiliser la skill `skill-creator` (outil Anthropic) pour la
   fiabiliser : draft → cas de test → review humaine via viewer HTML → itération →
   optimisation de la description (le champ qui déclenche la skill)

## Note

Les Skills sont liées au compte Claude, pas à ce repo — normal qu'il n'y ait pas d'autre
code ici. Pour voir/modifier une Skill, demander à Claude de l'ouvrir ou d'utiliser
`skill-creator`.
