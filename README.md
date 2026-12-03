# P1 — Processus métier côté métier

**Support apprenant** — 2 jours de cours (RNCP 40573, blocs BC02 « Piloter des projets informatiques »
et BC03 « Concevoir et développer une application informatique »).

Ce dossier contient tout ce qui vous est distribué pour ce cours : les six modules, les six pièces du
dossier de cas DIGICHEESE, et les supports de production des ateliers — la fiche mémo BPMN et les six
trames. Les corrigés des ateliers sont communiqués en séance.

## Organisation du dossier

| Dossier / fichier | Contenu |
|---|---|
| `modules/` | Les six modules du cours, M01 à M06 |
| `cas-digicheese/` | Les six pièces du dossier de cas DIGICHEESE (`00`, `01`, `02`, `05`, `06`, `07`) |
| `supports/` | La fiche mémo BPMN et les six trames d'atelier — détaillées plus bas |
| `supports/visuels/` | Les visuels du cours — la planche de la chaîne de valeur de Porter (`chaine-de-valeur-porter.svg`), citée par M01 |
| `evaluation/` | L'évaluation du cours — le QCM de fin de cours dans sa version remise en séance (`QCM-P1-APPRENANTS.md`) |
| `diginamic.config.json` | La fiche du cours : titre, année, contact pédagogique |

Le dossier de cas se lit dans l'ordre de ses numéros. Les pièces `03`, `04` et `08` n'en font pas
partie : ce sont des documents de conception tenus en interne, dont les codes (`Pxx`, `ENF-xx`, `Fxx`)
peuvent être cités sans que vous ayez à aller les chercher.

## Sommaire des modules

| Module | Titre | Apporte |
|---|---|---|
| **M01** | Processus, procédure, activité : de quoi parle-t-on ? | Les quatre mots du métier et leur niveau ; la chaîne de valeur comme première carte ; pourquoi on part des acteurs et des flux réels |
| **M02** | Cartographier l'existant : entretien (A2) puis SIPOC (A3) | Les trois cartes de l'existant et leur usage ; préparer et conduire un entretien avec un référent métier ; formaliser un processus en SIPOC |
| **M03** | AS-IS : contraintes, existant, vulnérabilités | Les quatre familles de contraintes, l'existant à décrire, les cinq familles de vulnérabilités et leur destination ; RGPD, accessibilité et sobriété traitées comme dimensions du processus |
| **M04** | Prioriser : quels processus, quelles fonctionnalités | Annoncer des critères avant de classer, matricer criticité et impact / effort ; reformuler un besoin en fonctionnalité et le rattacher à un processus (MoSCoW) |
| **M05** | TO-BE et restitution BPMN | Passer de l'état actuel à l'état cible ; la palette minimale BPMN pour restituer un processus lisible par un tiers |
| **M06** | Atelier intégratif : dossier de processus priorisé et note d'arbitrage | Assembler les pièces produites en A1 à A6 en un dossier tenu, et rendre l'arbitrage explicite dans une note d'une page |

## Déroulé des deux journées

- **Jour 1** — M01 à M03 : du vocabulaire à la fiche de l'état actuel, en passant par l'entretien avec
  le référent métier.
- **Jour 2** — M04 à M06 : prioriser, schématiser l'état cible, puis assembler le dossier et la note
  d'arbitrage.

Chaque module associe un exposé, une démonstration 🎬 et un atelier. Les durées indiquées dans les
modules sont des **contraintes de réalisation** — la durée de production d'un livrable, par exemple
« 60 minutes, par sous-groupe » — et non un découpage de la séance.

## Le dossier de cas DIGICHEESE

Fromagerie artisanale de l'Aveyron : achat de fromages fermiers à onze producteurs, affinage léger en
cave, reconditionnement en colis, vente à des professionnels. Neuf salariés plus le gérant, une seule
administratrice au bureau, une application de gestion installée en 2014.

| Pièce | Titre | Ce qu'elle contient |
|---|---|---|
| `00` | Données de référence | L'entreprise, les horaires de la journée, le système d'information existant, le stock et la conservation, les coûts, les données personnelles en jeu — les chiffres du cas, avec leur statut (fait établi, hypothèse de cas) |
| `01` | Brief d'entreprise | Le brief remis par le commanditaire : l'activité, l'organisation, le parc de matériel, l'application en place et ce qui ne tient plus, le déclencheur, ce que le gérant veut et ne veut pas, le vocabulaire de la maison |
| `02` | Rôles et droits | Les fiches des trois rôles — ce que chacun fait réellement, sa journée, ses interdits — et le tableau des droits par rôle |
| `05` | Dossier de besoins | Les notes brutes ramassées par l'administratrice à la demande du gérant : notes de réunion, verbatims, description du travail d'aujourd'hui, ce qu'ils veulent, les contraintes, et six annexes — dont le tableau des six tables de l'application, une fiche de procédure recopiée, le référentiel des conditionnements et la liste des questions qu'eux-mêmes se posent encore |
| `06` | L'écran existant : l'application Access | Les croquis de l'application en place — le menu, la saisie de commande, la préparation et le bon de préparation, le référentiel des conditionnements — l'enchaînement réel des écrans et les contournements qui les entourent |
| `07` | Catalogue des besoins d'action par rôle | Pour chaque rôle, l'inventaire de ce qu'une personne doit pouvoir décider ou faire — un inventaire de besoins, pas un découpage d'écrans |

## Les sept ateliers

| Atelier | Module | Ce que vous produisez |
|---|---|---|
| **A1** | M01 | Une liste classée d'éléments du cas — processus, procédure, activité, tâche — avec la justification de chaque classement |
| **A2** | M02 | La fiche du processus telle qu'elle sort de l'entretien, avec la liste des points restés flous |
| **A3** | M02 | Le SIPOC du processus documenté : 4 à 7 étapes, frontières explicites, une page |
| **A4** | M03 | La fiche de l'état actuel — contraintes, existant, registre des vulnérabilités avec preuves et destinations |
| **A5** | M04 | La grille de priorisation et la table de rattachement processus → fonctionnalité → priorité → justification |
| **A6** | M05 | L'état cible (TO-BE) du processus, en BPMN, sur une page |
| **A7** | M06 | Le dossier de processus priorisé et la note d'arbitrage d'une page |

## Les supports de production

`supports/` contient ce sur quoi vous produisez, atelier par atelier. Une trame dit **ce qui doit tenir**
dans le livrable ; elle ne donne ni les réponses, ni le contenu à recopier.

| Support | Atelier | À quoi il sert |
|---|---|---|
| `supports/trames/A2-grille-entretien-et-fiche-processus.md` | A2 | Préparer les trois listes de l'entretien, noter ce qu'il rapporte — cas daté, prescrit et réel, contournements — puis mettre la fiche processus en forme, points restés flous compris |
| `supports/trames/A3-sipoc.md` | A3 | Formaliser le SIPOC du processus documenté : frontières, cinq colonnes, 4 à 7 étapes, questions en marge |
| `supports/trames/A4-fiche-as-is-et-registre-des-vulnerabilites.md` | A4 | Produire la fiche AS-IS : identité, contraintes, existant, registre des vulnérabilités avec preuve et destination, questions ouvertes |
| `supports/trames/A5-grille-de-priorisation-et-table-de-rattachement.md` | A5 | Annoncer les critères avant de classer, puis tenir la grille de priorisation et la table `processus → fonctionnalité → priorité → justification` |
| `supports/fiche-bpmn-palette-minimale.md` | A6, puis le dossier | Dessiner le TO-BE sous draw.io / diagrams.net : les cinq éléments et les deux flux, la forme des noms, la mise en page, et l'annexe de notation d'une page à passer sur le diagramme avant de le rendre |
| `supports/trames/trame-note-arbitrage-A7.md` | A7 | Rédiger la note d'arbitrage : ses sept rubriques, trois décisions et trois risques résiduels au plus, une page |
| `supports/trames/grille-lecture-dossier-A7.md` | A7 | Le dossier attendu, ses quatre pièces et les cinq critères sur lesquels il est lu ; la même grille sert à relire le dossier d'un autre sous-groupe |

Deux ateliers n'ont pas de trame, et c'est voulu : **A1** se fait directement sur les pièces du dossier
de cas, et **A6** se dessine sous draw.io / diagrams.net à partir de la fiche mémo, qui est son support.

## L'évaluation

Le dossier produit en A7 compte pour la moitié de la note du cours, avec le QCM. Il est lu sur cinq
critères de poids égal — 20 % de cette moitié chacun. Quatre portent sur une pièce : tenue de la fiche
AS-IS avec ses preuves, cohérence de la priorisation et du rattachement, lisibilité du processus cible,
qualité de l'arbitrage. Le cinquième est **transverse** : il porte sur les trois dimensions du processus
— une vulnérabilité nommée, un acteur empêché, une ressource gaspillée — et se lit dans les quatre pièces.

Le QCM de fin de cours constitue l'autre moitié. Il est remis en séance et se fait **à la maison**,
rendu quelques jours après : ce n'est pas un quiz minuté. Son périmètre porte sur ce qui a été
manipulé en séance — vocabulaire, SIPOC, contraintes, existant et vulnérabilités, priorisation et
rattachement, lecture d'un diagramme de restitution.

## Mentions

- **Cas fictif.** L'entreprise DIGICHEESE, les personnes qui y travaillent, les incidents et les
  chiffres sont inventés pour les besoins du cours ; toute ressemblance avec une entreprise réelle
  serait fortuite. Les pièces `00` à `07` le rappellent chacune en tête.
- **Chiffres.** Ceux du cas sont portés par `00-donnees-de-reference.md` ; les autres pièces les
  citent sans les arrondir ni les recomposer.
- **Année et diffusion.** Support de cours Diginamic, 2026. Diffusion réservée au cadre de la
  formation ; reproduction ou réutilisation hors de ce cadre non autorisée.
- **Illustrations.** Les croquis d'écran de la pièce `06` sont des reconstitutions : libellés exacts,
  proportions approximatives, densité fidèle à l'application décrite.
