# Modèle d'audit marketing — à copier pour chaque nouveau client

C'est le modèle réutilisable derrière l'audit Néovia. Il contient tout ce qu'il faut
pour refaire le même travail pour un nouveau client, sans repartir de zéro.

## Comment faire un nouvel audit (3 étapes)

1. **Copier ce dossier `audit-template`** dans votre espace de travail (ex : iCloud Drive >
   Documents > Claude > Projets), et le renommer `audit-[nom-du-client]`.
2. **Remplir `briefs/marketing-audit-context.md`** avec le nom de la boîte, son site, son
   secteur et sa cible. C'est la seule chose à taper à la main.
3. **Ouvrir ce dossier avec Claude Code et dire** : "Lance l'audit marketing pour [nom du
   client], voici son site : [url]." Claude fait le reste : recherche, analyse, et génère
   les pages HTML (index, présentation, audits) avec le même design que Néovia.

## Ce que contient le modèle

- `.claude/CLAUDE.md` — les règles du projet (ton, contraintes, déroulé du travail)
- `.claude/skills/emailing-strategy/SKILL.md` — la méthode d'audit email, réutilisable telle
  quelle sur tous les clients
- `briefs/marketing-audit-context.md` — la fiche à remplir pour chaque client
- `index.html` — le gabarit de la page d'accueil (menu avec les boutons)
- `_research/` et `_analysis/` — dossiers vides où Claude range ses recherches et analyses
  pendant le travail

## Ce qui n'est pas dans ce modèle

Les livrables finaux eux-mêmes (Présentation, Audit Marketing Global, Audit Email...) ne
sont pas pré-écrits : ils sont générés à chaque fois par Claude à partir des vraies données
du client. Seule la structure et le design sont fixes.
