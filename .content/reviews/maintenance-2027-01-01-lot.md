# Audit maintenance — 2027-01-01

## Méthode et périmètre

Audit manuel en mode `AUDIT` depuis `main` `26406d99824bfa92836f5df93e6b5800d255ccab`, après lecture de `AGENTS.md`, `docs/content-maintenance.md`, `maintenance.config.json`, de l’index et des cinq workflows d’analyse. Les PR ouvertes #30, #35 et #46 ont été examinées ; leurs lots ont été écartés. La PR #11 est un chantier de workflow, pas un audit de contenu.

Les dix URLs ci-dessous ont été choisies dans la rotation suivante et réellement relues dans leur HTML. Les sources instables concernant les produits ont été recoupées le 1 janvier 2027 auprès des pages officielles Kobo et reMarkable ; les prix et stocks ne sont pas repris comme faits éditoriaux sans registre dédié.

## Décisions

| URL | Workflow | Décision | Justification | Valeur à préserver |
|---|---|---|---|---|
| /bons-plans/remarkable/ | deal-analysis | KEEP | Page de veille ; aucune offre active nouvellement affirmée sans preuve de prix et de date. | Transparence sur le statut des offres |
| /comparatifs/boox-vs-supernote/ | comparison-analysis | KEEP | Rôle décisionnel distinct, critères et limites visibles ; pas de preuve GSC disponible. | Arbitrage Android vs carnet spécialisé |
| /guides/bloc-notes-numerique-onedrive/ | guide-analysis | KEEP | Guide documentaire, frontière claire avec les comparatifs. | Explication de compatibilité |
| /marques/kindle-scribe/ | brand-analysis | KEEP | Page d’écosystème ; les variantes restent explicitement séparées. | Distinction des générations |
| /usages/remplacer-cahiers-papier/ | usage-analysis | KEEP | Job et circonstances traités sans classement produit. | Alternatives et limites du remplacement |
| /comparatifs/kindle-scribe-vs-kobo-elipsa/ | comparison-analysis | KEEP | Comparaison traçable ; aucune modification de prix ou disponibilité. | Critères de choix |
| /guides/choisir-bloc-notes-numerique/ | guide-analysis | KEEP | Guide d’arbitrage, non transformé en podium. | Méthode de choix par usage |
| /marques/kobo-elipsa/ | brand-analysis | KEEP | Faits cohérents avec la page officielle actuelle ; aucune claim d’expérience ajoutée. | Annotation PDF et écosystème Kobo |
| /comparatifs/kindle-scribe-vs-remarkable/ | comparison-analysis | KEEP | Rôle head-to-head autonome, limites et conditions de choix présentes. | Comparaison nuancée |
| /guides/convertir-notes-manuscrites-en-texte/ | guide-analysis | KEEP | Procédure explicative ; pas de promesse universelle d’OCR. | Distinction entre fonctionnalité et résultat |

## Preuves, inconnues et limites

- Kobo confirme actuellement l’Elipsa 2E (écran 10,3 pouces, 32 Go, Stylet Kobo 2 inclus) mais la page de boutique affiche aussi un état de stock variable ; aucune disponibilité n’a été injectée dans le site.
- reMarkable confirme Paper Pro (écran couleur 11,8 pouces, applications et intégrations OneDrive/Dropbox/Google Drive) ; les prix régionaux et offres restent volatils et ne sont pas utilisés pour modifier les pages.
- Les informations GSC/SERP, tests physiques, mesures d’autonomie et expérience utilisateur ne sont pas disponibles dans ce run : elles restent `UNKNOWN`.
- Aucun changement de contenu, URL, canonical, robots, redirection ou noindex n’a été effectué. Les pages `/bons-plans/` restent soumises à validation humaine avant toute affirmation commerciale.

## Suite

`record` doit persister ces dix audits avant toute modification. Aucun `CONTENT_HANDOFF` n’est requis puisque toutes les décisions sont `KEEP`.
