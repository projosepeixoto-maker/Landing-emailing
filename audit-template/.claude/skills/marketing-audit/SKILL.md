---
name: marketing-audit
description: Orchestre la production complète d'un audit marketing client (recherche, analyse, rewrites email, présentation, déploiement) en posant les questions nécessaires en conversation. Utiliser dès que l'utilisateur demande de lancer, faire, ou produire un audit marketing pour un client, même s'il ne donne au départ que le nom de la boîte.
---

# Marketing Audit — Orchestrateur

Ce skill fait tout le travail à partir d'une conversation simple. L'utilisateur n'a jamais
besoin d'éditer un fichier à la main ni de connaître Git/GitHub.

## Étape 0 — Poser les questions (à l'oral, pas de formulaire)

Si l'information n'est pas déjà connue, demander — une question à la fois, en langage
courant, pas en jargon :

1. Nom de l'entreprise cliente (et proposer un slug court dérivé, ex : "Neovia Retraite" →
   `neovia-retraite" — le confirmer plutôt que le redemander)
2. URL du site
3. Secteur d'activité (si pas évident depuis le site une fois consulté)
4. Cible : qui achète, quel profil/statut, quel âge, quel problème principal
5. Secteur réglementé ? (retraite, finance, santé, assurance, juridique) — si oui, activer
   les règles "secteur sensible" du skill `emailing-strategy`
6. Réseaux sociaux disponibles (LinkedIn, Facebook, Instagram, YouTube) — "aucun" est une
   réponse valide, ne pas insister
7. Emails à auditer : demander de les coller ou de dire "aucun pour l'instant" (dans ce cas,
   sauter les livrables email et le dire clairement à la fin)
8. Accès à des données (Analytics, Meta Ads) ? Simple oui/non/à vérifier

Ne pas reposer une question dont la réponse est déjà visible sur le site une fois consulté
(ex : ne pas redemander le secteur si la home page le dit clairement).

Une fois les réponses obtenues, les écrire dans `briefs/marketing-audit-context.md` (le
créer si besoin à partir du modèle du dossier). C'est la seule "administration" du process,
et c'est le skill qui s'en charge, pas l'utilisateur.

## Étape 1 — Créer le dossier de travail

Si pas déjà fait : dossier `audit-[slug]/` avec un `vercel.json` contenant
`{"cleanUrls": true}`.

## Étape 2 — Recherche

Utiliser WebFetch sur le site et les réseaux sociaux fournis. Un fichier par source dans
`_research/` (ex : `collect-website.md`, `collect-social-linkedin.md`). Extraire aussi le
logo du client depuis la page d'accueil — il remplacera le logo dans le bandeau des pages.

**Meta (Facebook, Instagram) bloque presque toujours les accès automatiques.** Si WebFetch
échoue dessus, ne pas insister avec des variantes d'URL : essayer plutôt d'y accéder via le
navigateur réel de l'utilisateur si l'outil est disponible (souvent plus fiable, vraie
session connectée). Si ça échoue quand même, le noter explicitement dans le fichier
`_research/` correspondant (ex : "Accès Facebook bloqué — non vérifié automatiquement,
à vérifier manuellement") plutôt que de laisser un vide ou de deviner.

## Étape 3 — Analyse

Un fichier par axe dans `_analysis/` : copywriting/CRO, SEO/contenu, délivrabilité,
réseaux sociaux/branding — et email si des emails ont été fournis.

**Règle stricte de scoring : une source inaccessible n'est jamais un 0.**
Un score bas (0, ou une mauvaise note) doit toujours refléter une vraie évaluation de ce
qui a été observé. Si une source n'a pas pu être consultée (Meta bloqué, site down, page
protégée par login...), ne jamais la noter comme si c'était un mauvais résultat. Dans ce
cas :
- Exclure cet axe du score agrégé plutôt que de compter un 0 qui fait baisser la moyenne
  injustement
- Écrire "Non accessible — à vérifier manuellement" à la place d'une note chiffrée
- Lister clairement, dans le rapport final, tout ce qui n'a pas pu être vérifié, pour que
  le client (ou l'utilisateur) sache quoi contrôler lui-même

## Étape 4 — Audit et réécriture email (si des emails ont été fournis)

Invoquer le skill `emailing-strategy` avec les emails bruts + le contexte cible. Vérifier
que les exemples/cas cités correspondent bien au profil réel de la cible (ex : ne pas citer
un régime ou un statut qui ne correspond pas à l'audience).

## Étape 5 — Livrables HTML

Générer, avec le même gabarit visuel que les audits précédents (bandeau logo, cartes) :

- `index.html` — sommaire avec un lien vers chaque document, toujours une carte
  "Présentation" en premier
- `PRESENTATION.html` — partir du template existant, garder la bio intacte, adapter
  uniquement les sections propres à ce client (pourquoi ce dossier, secteur, liens vers les
  livrables produits), et utiliser le logo du client dans le bandeau
- `MARKETING-AUDIT-REPORT.html` — audit global scoré + roadmap 30/60/90 jours
- `EMAIL-AUDIT-REPORT.html`, `EMAIL-REWRITES.html`, `EMAIL-TEMPLATES.html` — seulement si
  des emails ont été fournis à l'étape 0

## Étape 6 — Déploiement

Déployer directement depuis le dossier, sans Git ni GitHub :

```
vercel --prod --yes
```

Ça donne une URL publique du type `[slug].vercel.app`, prête à envoyer au client.

**Si c'est la toute première fois** que l'utilisateur déploie sur cette machine, il faut
d'abord (une seule fois, pas à chaque audit) :
```
npm install -g vercel
vercel login
```
Le dire clairement s'il n'a pas de compte Vercel, sinon ne pas en parler.

## À la fin

Résumer en 3 lignes simples : ce qui a été produit, ce qui a été sauté (ex : "pas d'audit
email, aucun email fourni"), et le lien final à envoyer au client.
