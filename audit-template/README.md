# Modèle d'audit marketing — à copier pour chaque nouveau client

C'est le modèle réutilisable derrière l'audit Néovia. Il contient tout ce qu'il faut
pour refaire le même travail pour un nouveau client, sans repartir de zéro.

## Comment faire un nouvel audit (2 étapes, aucun fichier à remplir à la main)

1. **Copier ce dossier `audit-template`** dans votre espace de travail (ex : iCloud Drive >
   Documents > Claude > Projets), et le renommer `audit-[nom-du-client]`.
2. **Ouvrir ce dossier avec Claude Code et dire** : "Lance l'audit marketing pour [nom du
   client]." Claude vous pose alors les questions une par une (site, secteur, cible, réseaux
   sociaux, emails à auditer...) — comme une discussion, pas un formulaire. Une fois les
   réponses données, il fait tout le reste : recherche, analyse, génération des pages HTML
   (index, présentation, audits), puis propose de déployer sur Vercel pour obtenir un lien
   à envoyer au client. Pas besoin de Git ni de GitHub pour tout ça.

## Ce que contient le modèle

- `.claude/CLAUDE.md` — les règles du projet (ton, contraintes, déroulé du travail)
- `.claude/skills/marketing-audit/SKILL.md` — le chef d'orchestre : pose les questions,
  lance la recherche et l'analyse, génère les livrables, déploie
- `.claude/skills/emailing-strategy/SKILL.md` — la méthode d'audit email, appelée par
  `marketing-audit` quand des emails sont fournis
- `briefs/marketing-audit-context.md` — modèle de fiche client (rempli automatiquement par
  le skill à partir de vos réponses, vous n'avez rien à y toucher)
- `index.html` — le gabarit de la page d'accueil (menu avec les boutons)
- `_research/` et `_analysis/` — dossiers vides où Claude range ses recherches et analyses
  pendant le travail

## Déploiement (une seule fois à configurer)

Le lien final type `[nom-client].vercel.app` est généré par la commande `vercel --prod`,
lancée par Claude à la fin. La toute première fois, il faut juste :
```
npm install -g vercel
vercel login
```
Ensuite chaque audit se déploie automatiquement, sans y repenser.

## Ce qui n'est pas dans ce modèle

Les livrables finaux eux-mêmes (Présentation, Audit Marketing Global, Audit Email...) ne
sont pas pré-écrits : ils sont générés à chaque fois par Claude à partir des vraies données
du client. Seule la structure et le design sont fixes.
