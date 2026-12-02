# M02 — Cartographier l'existant : entretien (A2) puis SIPOC (A3)

Ce module vient après M01, qui a fixé le vocabulaire — processus, procédure,
activité, tâche — et situé l'entreprise dans sa chaîne de valeur. Il ouvre le **seul accès direct au
processus** dont vous disposerez de la journée : l'entretien. Aucune fiche de processus ne vous est
distribuée ; celle que vous produirez en A2 sera la matière de A3, puis de M03.

## Sigles

| Sigle | Développé |
|---|---|
| AS-IS | *as is* — état actuel du processus, tel qu'il est aujourd'hui, avant toute transformation |
| BABOK | *Business Analysis Body of Knowledge* — corpus de pratiques de l'analyse d'affaires |
| BC02 | bloc de compétences 02 du référentiel RNCP 40573, « Piloter des projets informatiques » |
| DLC | date limite de consommation |
| RNCP | répertoire national des certifications professionnelles |
| SIPOC | *Suppliers, Inputs, Process, Outputs, Customers* — fournisseurs, entrées, processus, sorties, clients |
| TPE | très petite entreprise |
| URL | *Uniform Resource Locator* — adresse web |

## Ancrage RNCP 40573

**BC02 « Piloter des projets informatiques »** — bloc de compétences 02 du référentiel RNCP 40573
(répertoire national des certifications professionnelles) :

> « Dans le cahier des charges technique, décrire chaque fonctionnalité attendue en les priorisant
> selon une méthode de modélisation des processus métier, et en tenant compte des contraintes et de
> l'existant, afin de garantir que toutes les exigences sont correctement spécifiées et que le projet
> peut être réalisé efficacement. »

Le référentiel ne nomme ni UML ni BPMN : il dit « méthode de modélisation des processus métier ». Ce
module en porte la première étape — cartographier, interroger, cadrer —, pas une notation. **Le
schéma sert la description des fonctionnalités attendues, pas la gymnastique graphique** : un SIPOC
dont on ne sait pas tirer une phrase de cahier des charges est un dessin raté.

## Objectifs

À l'issue de ce module, vous savez :

1. **distinguer** les trois cartes de l'existant — chaîne de valeur, cartographie des processus,
   SIPOC (fournisseurs, entrées, processus, sorties, clients) — et **choisir** celle qui répond à la
   question posée ;
2. **préparer et conduire** un entretien avec un référent métier : faire raconter un cas réel récent
   plutôt que la procédure officielle, séparer le travail prescrit du travail réel ;
3. **tracer** les contournements entendus et les reformuler comme des exigences à instruire ;
4. **formaliser** un processus en SIPOC à 4 à 7 étapes, frontières explicites, sans combler les trous ;
5. **consigner** ce qui reste flou comme point à vérifier, au lieu de l'inventer.

## 1. Trois cartes, trois usages

Trois cartes circulent dans les projets, et l'on croit souvent qu'elles se remplacent. Elles
répondent à trois questions différentes : on ne choisit pas entre elles, on les enchaîne.

### 1.1 La chaîne de valeur — où l'entreprise crée de la valeur

C'est la vue d'ensemble posée en M01 : pour DIGICHEESE, l'achat de fromages fermiers à onze
producteurs, l'affinage quelques semaines en cave, le reconditionnement — découpe, emballage,
colisage — et la vente aux professionnels, servie par trois canaux : la tournée (deux départs par
jour), l'expédition par transporteur, le retrait au quai.

Cette carte ne montre **ni acteurs ni exceptions** : elle situe une activité dans l'ensemble et repère
où se gagne la marge. Elle ne dit pas comment une commande se prend — c'est une autre question.

### 1.2 La cartographie des processus — combien, lesquels, comment ils s'enchaînent

C'est la carte des processus de l'entreprise : leurs frontières, leurs enchaînements, leurs
interfaces. « Le bon de préparation passe du bureau à l'atelier » est une information de
cartographie : elle dit qui fournit quoi à qui.

C'est là que se logent les erreurs. Dans le dossier, les écarts entre un bon et son colis sont de
**3 à 6 par semaine, dont 2 à 4 seulement sont signalés par le client** : le défaut ne naît pas dans
un service, il naît à l'interface entre deux. Une cartographie qui ne montre pas les interfaces ne
servira à rien à M03 ni à M04.

Vos documents de référence emploient déjà les codes `P01` à `P08` pour **huit processus**, et c'est
vous qui les dégagez : la liste produite en M01 en est le brouillon, et le codage sert ensuite à les
nommer de la même façon partout.

**La carte d'ensemble est projetée, pas produite en atelier.** Elle vous est **montrée** pendant cet
exposé : vous la lisez, vous la questionnez, et c'est sur elle que votre sous-groupe choisit le
processus qu'il documentera en A2 puis formalisera en A3. Ce que vous cartographiez, c'est **ce
processus-là** — sa fiche en A2, son SIPOC en A3 ; la carte des huit n'est le livrable d'aucune
séance. Les ordres de grandeur cités ici viennent des données de référence du dossier.

### 1.3 Le SIPOC — une page par processus

Le SIPOC (*Suppliers, Inputs, Process, Outputs, Customers* — fournisseurs, entrées, processus,
sorties, clients) tient sur **une page** et se lit en cinq colonnes :

| Colonne | Ce qu'elle contient | Ce qu'elle n'est pas |
|---|---|---|
| Fournisseurs | qui fournit une entrée : un service, un producteur, un client, un fournisseur d'emballages | une liste d'écrans |
| Entrées | ce qui entre : une matière, une information, un document, une décision | un flux dessiné |
| Processus | 4 à 7 étapes, chacune formulée par un verbe d'action | la procédure complète |
| Sorties | ce qui sort : un colis étiqueté, un bon, une facture, une information | un état de l'application |
| Clients | qui reçoit la sortie — **souvent en interne** : l'atelier est le client du bureau | seulement le client final |

La borne de **4 à 7 étapes** est un choix pédagogique de ce cours, pas une prescription des deux
sources citées : elles décrivent les cinq colonnes sans imposer de nombre. Elle force à nommer des
étapes qui changent d'état, là où un SIPOC à vingt lignes recopie la procédure. Cette borne s'annonce
à voix haute quand la question vient.

Le point à retenir est la dernière ligne : dans une très petite entreprise (TPE), le client d'un
processus est presque toujours le collègue d'à côté. Au bureau de DIGICHEESE, on prend une commande
pour l'atelier, qui prépare pour le livreur, qui livre pour le client : plusieurs « clients » pour un
seul flux, et pas un seul d'entre eux n'apparaît sur une facture.

Le SIPOC **n'explique pas : il cadre**. Il fixe les frontières — où le processus commence, où il
finit — avant qu'on entre dans le détail. C'est ce qui le rend tenable en une page.

### 1.4 Ce que le SIPOC n'est pas

Ce n'est pas un diagramme de flux : pas de couloirs, pas de passerelles, pas d'événements de bordure,
pas de notation ; ni un modèle détaillé — une étape de SIPOC ne porte ni condition ni exception. Les
exceptions (le vendredi après-midi de fermeture, le colis à 9,5 kg au lieu de 8, les 2 à 4 retours par
semaine) ne se dessinent pas : elles se **notent**, et deviennent la matière de la fiche AS-IS de M03.

---

## 2. Choisir son niveau

Trois niveaux, du plus large au plus fin :

| Niveau | Ce qu'il donne | Pour quelle question |
|---|---|---|
| Cartographie d'ensemble | les processus et leurs enchaînements | « quels processus prioriser ? » (M04) |
| Fiche processus (SIPOC) | les frontières et les cinq colonnes d'un processus | « qui fournit quoi à qui, et où ça casse ? » |
| Modèle détaillé | les étapes, les acteurs, les chemins d'erreur | « comment traiter le cas du bon faux ? » (M05) |

**On ne descend d'un cran que si la question l'exige.** Descendre trop vite coûte deux fois : le
travail est plus long, et le détail vieillit — un modèle qui décrit un écran meurt avec l'écran. Le
niveau choisi borne aussi l'entretien : quarante minutes de questions supposent un processus borné.

---

## 3. Conduire l'entretien avec le référent métier

L'entretien est un travail préparé. La partie difficile n'est pas de poser des questions : c'est
d'obtenir autre chose que la procédure officielle.

### 3.1 Préparer — trois listes

1. **Ce qu'on cherche** : les étapes réelles, l'ordre réel, qui décide, où ça casse, ce qui reste
   sur le papier.
2. **Ce qu'on ne comprend pas** : relisez la veille le brief de l'entreprise et la fiche des rôles, et
   notez vos questions : découvrir le sujet en séance se paie en compréhension, pas en écoute.
3. **Les documents à faire commenter** : le bloc papier sur lequel sont notées les commandes, la fiche
   affichée au-dessus du téléphone, le cahier de cave et le tableau blanc, un bon de préparation
   annoté au stylo, la liste des six tables de l'application — dont une dont personne ne se souvient
   de ce qu'elle contient. Un document qu'on fait commenter vaut dix questions.

**Les questions ouvertes dominent** : « comment se passe une commande, du coup de fil au bon ? »
ouvre ; « est-ce que vous utilisez le champ *conditionnement* ? » ferme, et n'obtient qu'un oui ou
un non.

### 3.2 Faire raconter un cas réel récent

Ne demandez pas « comment ça marche ? » : vous obtiendrez la procédure, c'est-à-dire ce qui devrait
se passer. Demandez **« la dernière fois que ça s'est mal passé »** — le bon qui annonce quatre tomes
quand le colis en contient quarante, l'objet absent de la cave, la quantité qui ne rentre pas dans
l'emballage prévu. Le cas réel fait sortir ce que la procédure cache : l'heure exacte, le geste de
contournement, le nom du document, la personne qu'on a appelée.

Faites préciser les heures et les quantités : une journée de DIGICHEESE est jalonnée — chargement à
5 h 30, tournée à 6 h, atelier à 6 h 30, réception des producteurs le mardi et le jeudi de 7 h 30 à
9 h, deuxième tournée à 13 h 30, enlèvement du transporteur à 15 h 30, fermeture à 17 h. Un
contournement qui n'est pas daté n'est pas un fait, c'est une impression.

### 3.3 Séparer le travail prescrit du travail réel

Le **prescrit**, c'est ce qui est écrit : la fiche de poste, le tableau des droits de la fiche des
rôles, la fiche punaisée au-dessus du téléphone, l'organisation annoncée. Le **réel**, c'est ce qui se
passe à 6 h 30 avec des gants, le vendredi après-midi quand le bureau est fermé, en pointe de décembre.

Le tableau des droits de la fiche des rôles emploie **trois valeurs** de cellule qui n'ont pas le même
sens : **« Oui »** ; **« Non »**, un interdit écrit ; **« Non prévu »**, qui veut dire que la fonction
existe et que personne n'a écrit qui peut l'exercer. Devant une ligne « Non prévu », la question utile
n'est pas « qui a le droit ? » mais « quel geste doit rester possible, par qui, et avec quelle
trace ? ». Vous n'avez pas à trancher ici : vous avez à noter la question et à la garder ouverte dans
votre fiche.

### 3.4 Tracer les contournements

Un contournement, c'est ce que l'organisation a ajouté pour que le travail tienne : le cahier de cave,
qui porte les familles, l'affinage et les DLC (dates limites de consommation) ; le tableau blanc avec
ses quatre ou cinq références critiques ; le bloc papier ; le stylo sur le bon ; le carnet du livreur ;
le mot de passe du tiroir ; les remises du gérant appliquées sans trace.

**Un contournement n'est pas une faute : c'est la réponse de l'organisation à un outil qui ne sait pas
faire.** Chacun est une **exigence déguisée** — et une exigence qu'aucun cahier des charges ne
contiendra si personne ne la note. Pour chacun, quatre informations : qui l'exerce, quand, pourquoi,
et ce qu'il coûte. Le dossier en donne la mesure : dix minutes d'aller-retour pour remonter saisir au
bureau ; deux à quatre heures entre le papier et l'écran ; deux à quatre retours par semaine, presque
jamais saisis.

### 3.5 Reformuler et faire valider avec le référent

Terminez chaque point par une reformulation à voix haute : « si je résume : le bon est imprimé la
veille, vous le corrigez au stylo, et le poids est ressaisi le lendemain — c'est bien ça ? ». Ce n'est
pas une politesse : c'est le seul moment où le référent peut vous contredire. Après l'entretien, il n'y
a plus personne.

### 3.6 Un seul rôle est joué — les deux autres se lisent

Le référent que vous allez interroger tient **le rôle de l'Opérateur Colis**, et lui seul : c'est le
rôle qui porte les ruptures et les contournements, et il suffit à remplir le temps d'entretien.

Les points de vue de l'**Administratrice** et de l'**Opérateur Stock** restent **documentaires** :
ils se lisent dans la fiche des rôles — gestes quotidiens, frise de la journée, interdits — et dans le
catalogue des besoins d'action par rôle, qui dit ce que chacun doit pouvoir décider ou faire. Une
question qui n'appelle qu'un de ces deux rôles se règle dans le document, pas à l'oral. Ce n'est pas
un repli : chercher dans le document qui porte l'information fait partie du métier.

---

## 4. Atelier A2 — Entretien avec le référent métier

**60 minutes : 40 min d'entretien collectif unique + 20 min de mise en forme par sous-groupe.**

- **40 min — l'entretien, en plénière, avec un créneau de questions par sous-groupe.** Un seul référent
  métier est interrogé, et il ne tient que ce rôle. **La répartition des processus est arrêtée avant
  l'entretien** : chaque sous-groupe a choisi le sien sur la carte projetée au § 1.2, et les doublons
  sont arbitrés de façon que les trois processus candidats — `P02` traiter une commande incorrecte,
  `P03` calculer le colisage et préparer les colis, `P04` expédier et livrer — soient couverts par au
  moins un sous-groupe. Votre sous-groupe prépare **sa** grille de questions avant que l'entretien ne
  commence ; chacun dispose ensuite d'un **créneau de questions de 10 minutes** (7 minutes à quatre
  sous-groupes), inscrit à son tour au tableau : c'est le temps où il interroge le référent sur son
  processus, et celui où les autres écoutent. Les questions qui portent sur les trois processus à la
  fois se posent en ouverture, avant les créneaux ; l'ouverture commune et la reformulation finale
  prennent le reste des 40 minutes. Un seul entretien pour toute la promo : il n'y a pas de binôme en
  salle, pas de référent joué par un autre sous-groupe, pas de fiche de rôle à endosser.
- **20 min — la mise en forme, par sous-groupe.** Chacun met en fiche ce qu'il a entendu, **avec ses
  propres mots**. C'est le moment où l'on trie : ce que le métier a dit, et ce que nous en déduisons.

**Livrable** : la fiche processus telle qu'elle sort de l'entretien, **avec la liste des points restés
flous**.

**Ce qui doit tenir :**

- au moins un **contournement réel** est documenté, rattaché à **un cas concret et daté** ;
- les questions ouvertes dominent, et l'on voit dans les notes ce qui a été demandé ;
- ce qui n'a pas été compris est écrit noir sur blanc, pas comblé au jugement ;
- la mise en forme **sépare** « ce que le métier a dit » de « ce que nous en déduisons ».

La trame de la fiche est un support à part : elle dit ce qui doit tenir, elle ne donne pas les
questions à poser — les questions, c'est votre travail, et elles se préparent.

---

## 5. 🎬 Démo — le SIPOC de la prise de commande, au tableau partagé

La démo vient **après** A2, jamais avant : elle réutilise les sorties de M01 et la matière que
l'entretien vient de livrer. La placer en amont reviendrait à donner la réponse avant la question.

Au tableau partagé, on construit le SIPOC de la prise de commande. La démonstration se fait dans la
peau du **donneur d'ordre** : il ne connaît pas le geste de l'atelier, il arbitre sur des chiffres, et
quand il ne sait pas, il le dit. Un « je ne sais pas » n'est pas un trou dans la démonstration : c'est
une **question en marge**, exactement ce que vous ferez en A3.

Ordre de construction : on part du **milieu** — les étapes —, puis on remonte vers les fournisseurs et
les entrées, puis on descend vers les sorties et les clients. L'ordre inverse donne des colonnes justes
et un processus faux ; c'est une commodité d'atelier, pas une règle des sources.

Quelques cases reçoivent leur contenu sur-le-champ : le téléphone et le bloc papier du côté des entrées,
le bon de préparation imprimé du côté des sorties, le client du processus qui n'est pas toujours le
client de l'entreprise. Les autres restent vides jusqu'à ce que vous les remplissiez — une case vide
avec sa question en marge vaut mieux qu'une case remplie au hasard.

---

## 6. Atelier A3 — SIPOC du processus documenté

**40 minutes, par sous-groupe.** Prenez un processus que le dossier laisse voir — le brief de
l'entreprise, la fiche des rôles, la partie « Comment on travaille aujourd'hui » des notes de réunion :
le matin au bureau, l'atelier à partir de 6 h 30, les tournées et le retour des bons, la cave et les
producteurs, le vendredi — **et que l'entretien collectif a documenté**. Ce n'est pas celui de la
démonstration : la prise de commande reste l'exemple de la démonstration. Puis mettez-le en SIPOC.

Le SIPOC **formalise** ce que l'entretien a livré : il n'interroge plus personne. Ce qui est resté
flou devient une question en marge de la fiche — jamais une invention.

**L'existant s'exploite ici**, et en A4 seulement. Les étapes de votre SIPOC sont celles que
l'application de gestion actuelle rend possibles : ce qu'elle enregistre, ce qu'elle imprime, ce
qu'elle oblige à ressaisir, ce qu'elle laisse au lendemain ou au jamais. Un processus dont aucune étape
ne ressemble à ça n'est pas le processus réel — c'est celui qu'on aimerait avoir.

**Livrable** : un SIPOC à 4 à 7 étapes, sur une page, avec ses frontières explicites.

**Ce qui doit tenir :**

- les **frontières** sont écrites : où le processus commence, où il finit ;
- chaque case renvoie à un **acteur, un document ou un flux réel** — cité par le référent en A2 ou lu
  dans le dossier ;
- un lecteur extérieur comprend **qui fournit quoi à qui** sans poser de question ;
- le processus est découpé en **4 à 7 étapes**, pas en vingt.

---

## 7. Restitutions croisées

Pendant les **20 min de mise en forme de A2**, les sous-groupes confrontent leurs fiches : d'un
sous-groupe à l'autre, les phrases retenues ne sont pas les mêmes, et l'écart est instructif — il
montre ce qui, dans l'entretien, était ambigu.

Pendant les **40 min de A3**, chaque SIPOC est présenté, puis confronté à ceux des autres sous-groupes.
On y regarde trois choses : les frontières, le nombre d'étapes, et les cases qui ne renvoient à rien de
cité. Les écarts ne se corrigent pas sur place : ils deviennent des points à vérifier, que vous
emportez en M03.

---

