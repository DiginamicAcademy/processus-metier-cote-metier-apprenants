# M01 — Processus, procédure, activité : de quoi parle-t-on ?

**Cours P1 « Processus métier côté métier »** · Série Gestion de projet (Diginamic). Ce module ouvre
le cours ; il prépare M02, la cartographie de l'existant. Avant d'interroger un opérateur, il faut
savoir de quoi on parle exactement — et quoi aller regarder.

Cas fictif : l'entreprise, les personnes et les incidents sont inventés. Tous les chiffres cités dans
ce module viennent du dossier du cas qui vous a été remis, et aucun n'y est arrondi.

## Sigles

| Sigle | Développé |
|---|---|
| AFNOR | Association française de normalisation |
| BC02 | Bloc de compétences n° 2 du RNCP 40573, « Piloter des projets informatiques » |
| CDC | Cahier des charges |
| ISO | Organisation internationale de normalisation (*International Organization for Standardization*) |
| RNCP | Répertoire national des certifications professionnelles |
| SIPOC | *Suppliers, Inputs, Process, Outputs, Customers* — fournisseurs, entrées, processus, sorties, clients (outil de cadrage étudié en M02) |

## Ancrage RNCP 40573 — BC02 « Piloter des projets informatiques »

Ce module installe le vocabulaire de la compétence du RNCP (Répertoire national des certifications
professionnelles) 40573 portée par le bloc **BC02 « Piloter des projets informatiques »**, citée en
formulation exacte :

> « Dans le cahier des charges technique, décrire chaque fonctionnalité attendue en les priorisant
> selon une méthode de modélisation des processus métier, et en tenant compte des contraintes et de
> l'existant, afin de garantir que toutes les exigences sont correctement spécifiées et que le projet
> peut être réalisé efficacement. »

**Pont méthode → compétence.** Le référentiel n'impose aucun formalisme : il demande une « méthode de
modélisation des processus métier », qui ne s'applique pas à des mots qu'on n'a pas définis. Ce module
fixe donc les objets sur lesquels la méthode travaillera — les mots d'abord, les cartes ensuite ; la
méthode elle-même vient en M02 et M03. Et il fixe la finalité : **le schéma sert la description des
fonctionnalités attendues, pas la gymnastique graphique**.

## Objectifs

À l'issue de ce module, vous savez :

1. **distinguer** processus, procédure, activité et tâche, et **justifier** un classement par ce que la
   chose transforme, prescrit ou découpe ;
2. **différencier** un processus métier d'un processus support, et expliquer pourquoi la frontière
   n'est pas une hiérarchie ;
3. **situer** les activités d'une entreprise dans une chaîne de valeur — activités principales,
   activités de soutien — et dire ce qu'elle apprend qu'aucun organigramme ne dit ;
4. **expliquer** pourquoi une analyse de processus part des acteurs et des flux réels plutôt que des
   seules exigences écrites ;
5. **reconnaître** qu'un système d'information existant contraint la conception, sans encore en tirer
   de conséquence de conception.

## Contenu

### 1. Quatre mots, quatre niveaux

Sur un projet d'application métier, ces quatre mots sont employés tous les jours, et presque jamais
pour la même chose. Ce n'est pas une question de purisme : un entretien mal cadré part sur une
procédure et revient sans le processus.

| Mot | Ce qu'il désigne | Ce qu'il fait | Le test qui le reconnaît |
|---|---|---|---|
| **Processus** | une suite d'activités corrélées qui transforme une entrée en un résultat destiné à un client, interne ou externe | il **transforme** | « quelqu'un reçoit-il quelque chose qui n'existait pas au début ? » — si la réponse est non, ce n'est pas un processus |
| **Procédure** | la manière spécifiée d'exécuter une activité ou un processus : qui, quand, avec quel document, dans quel ordre | elle **prescrit** | « est-ce que ça se lit comme une suite d'instructions ? qui l'applique, et que se passe-t-il si personne ne le fait ? » |
| **Activité** | ce qui se fait à l'intérieur d'un processus, repérable par un verbe d'action et un résultat intermédiaire | elle **produit une étape** | « est-ce que ce que je produis ici alimente l'étape suivante ? » |
| **Tâche** | la plus petite unité de travail assignable à une personne, avec un début et une fin observables | elle **occupe une personne** | « est-ce que ça s'assigne à quelqu'un, sur une fraction de journée ? » |

Trois précisions qui évitent les contresens les plus fréquents :

- **Une procédure peut porter sur un processus entier.** Dans une entreprise, une « procédure de
  prise de commande » est un document qui décrit tout le processus. Le niveau n'est donc pas dans le
  mot : il est dans ce que le document *fait*. S'il prescrit, c'est une procédure, quel que soit son
  titre.
- **Un processus se reconnaît à ses bornes, pas à son contenu.** Il commence à un déclencheur (une
  commande reçue, une livraison de producteur, une alerte de stock) et finit à un résultat constatable
  par un client. Sans bornes, on rédige une description de l'entreprise, pas un processus.
- **Un processus n'a pas besoin d'être écrit pour exister.** Chez DIGICHEESE, la préparation des
  colis existe tous les jours à l'atelier ; ce qui n'existe pas, c'est sa description.

Ce vocabulaire est normé. Le tableau ci-dessus **reformule** — il ne cite pas mot pour mot — les
définitions de « processus », « procédure » et « activité » du vocabulaire d'**ISO** (Organisation
internationale de normalisation) **9000:2015**. Le texte de cette norme n'est pas librement
consultable : les formulations retenues sont celles qui servent le propos du cours, et les tests de
reconnaissance sont les nôtres, pas ceux de la norme. Ce que le cours doit à la norme est la
distinction elle-même, pas la lettre de ses définitions. L'« approche
processus » est décrite par **ISO 9001:2015 § 4.4**, qui demande de considérer l'organisme comme un
ensemble de processus en interaction plutôt que comme une juxtaposition de services. Retenez-en
l'essentiel pour ce cours : *ce qui est corrélé à quoi* prime sur *qui dépend de qui*.

### 2. Processus métier, processus support

Deuxième distinction, souvent confondue avec une hiérarchie de valeur.

- Un **processus métier** est un processus qui produit ce que le client paie : chez DIGICHEESE,
  prendre une commande, la préparer, la livrer, la facturer. Il a un client identifiable et un
  résultat qu'il attend.
- Un **processus support** rend ces activités possibles sans produire lui-même le résultat vendu :
  tenir le stock de la cave, administrer les comptes, sauvegarder les données, tenir la comptabilité.

**Ce n'est pas une hiérarchie.** Un support peut arrêter l'entreprise entière : une rupture de stock
en cave bloque la préparation de la tournée du matin ; une sauvegarde du vendredi, une seule copie sur
un disque externe resté sur place, une restauration jamais testée depuis 2019 — et l'incident du
23 décembre 2025 a laissé six jours de commandes et de factures à reconstituer. Le client ne paie pas
le support, mais il en subit l'absence — d'où l'intérêt de savoir ranger chaque processus dans la
bonne famille, et de ne jamais conclure « support donc secondaire ».

**Attention à l'effet organigramme.** Dans une très petite entreprise, la même personne traverse
plusieurs supports. DIGICHEESE compte neuf salariés et un gérant, et l'application cible ne prévoit
que trois comptes pour dix personnes : l'organisation des rôles dans l'outil ne recouvre pas
l'organisation du travail. Une carte dessinée par service montre trois cases là où il n'y a qu'une
personne et quatre gestes.

### 3. La chaîne de valeur : une page qui dit ce que l'organigramme ne dit pas

La **chaîne de valeur** de Michael E. Porter (*Competitive Advantage*, 1985) est la première carte
d'une analyse de processus. Elle dispose les activités d'une entreprise en deux familles :

- les **activités principales** — celles qui transforment, déplacent et vendent : logistique interne,
  production, logistique externe, commercialisation et vente, services ;
- les **activités de soutien** — celles qui rendent les précédentes possibles : infrastructure de
  l'entreprise, gestion des ressources humaines, développement technologique, achats.

Ce qu'elle apprend en une page, et qu'aucun organigramme ne dit :

1. **où la valeur se crée**, et où elle se perd — un contrôle qualité coûte, une double saisie coûte
   deux fois ;
2. **les dépendances réelles** entre activités : une cave qui n'alimente pas l'atelier arrête une
   tournée, même si les deux activités sont tenues par deux personnes qui ne se parlent pas ;
3. **ce qui est mutualisé** : une activité de soutien sert plusieurs activités principales, ce qui
   explique qu'on la traite une fois pour toutes — ou qu'on la paie plusieurs fois ;
4. **que la marge est le résultat d'un enchaînement**, jamais celui d'un service isolé.

Ce qu'elle ne dit pas — et c'est ce qui rend M02 nécessaire : qui fait quoi, dans quel ordre, avec
quelles ruptures. La chaîne de valeur situe ; elle ne décrit pas.

La planche **`chaine-de-valeur-porter.svg`** donne les deux familles d'un coup d'œil, avec la
transposition DIGICHEESE case par case ; elle est fournie avec ce support et sert de référence
pendant la démonstration.
Deux règles de lecture suffisent à la tenir : les **cinq activités principales** se lisent dans
l'ordre du flux, de la réception du produit à sa remise au client ; les **quatre activités de
soutien** se lisent en appui, chacune servant plusieurs activités principales à la fois — c'est
pourquoi elles se traitent une fois pour toutes.

### 4. Pourquoi partir des acteurs et des flux réels

Un cahier des charges (CDC) dit ce que quelqu'un a **demandé**. Le processus dit ce que quelqu'un
**fait**. Le premier n'est pas faux : il est **incomplet par construction**, pour trois raisons qui
tiennent à la façon dont on parle de son propre travail.

- On ne demande pas ce qu'on ignore. Personne ne demande « je veux un journal des modifications »
  avant d'avoir eu à répondre à un client qui conteste.
- On ne demande pas ce qui va de soi. Le geste quotidien n'est pas un besoin : il est la vie.
- On ne demande pas ce qui est un contournement toléré — parce que ce contournement est souvent la
  seule façon de tenir la journée.

Ce que seul le terrain donne, ce sont donc trois objets que l'on retrouve dans tous les projets :
le **contournement** (le cahier parallèle, le papier qui double l'écran, l'appel téléphonique qui
remplace une saisie), la **double saisie** (la même information entrée deux fois, et le jour où les
deux versions divergent) et le **rattrapage** (ce qu'on fait quand la règle n'a pas tenu). Chez
DIGICHEESE, l'**Opérateur Colis** travaille debout, avec des gants, dans le froid : remonter au
bureau remplir un formulaire, c'est dix minutes perdues et un colis en retard. L'**Opérateur Stock**
tient un cahier de cave et alerte l'atelier de vive voix, parfois trop tard. Ces deux gestes ne sont
écrits nulle part — mais le besoin, lui, l'est : le dossier demande de « savoir ce qu'il reste en cave
sans descendre, être prévenu avant la rupture et non après ». Entre le besoin écrit et le geste réel,
il y a l'écart que l'entretien va chercher, et ce sont les deux qui décident de ce que l'application
devra supporter.

Le dossier de besoins de DIGICHEESE, lui, en dit plus qu'on ne le croit d'ordinaire. Il dit « que ça
ne s'arrête plus » et, dans « ce qu'on veut », « qui a modifié une ligne, quand, et ce qu'il y avait
avant ». Il va même plus loin : sa partie « Comment on travaille aujourd'hui » raconte à la première
personne les appels de sept heures et demie notés sur le bloc avant l'ouverture, la saisie qui suit,
en général entre neuf heures et onze heures et demie, et elle a une section intitulée « Quand un bon
ne colle pas ». Mais c'est le travail tel que l'**Administratrice** le raconte, d'un trait, dans
l'ordre où ça lui venait — et le dossier le dit lui-même : « ce n'est pas complet — ce qui manque, je
ne le vois plus, à force ». Ce qu'un document ne peut pas donner, c'est ce que personne n'a jamais eu
à formuler : le geste qu'on fait sans y penser, celui qui tient la journée. Cela ne se lit pas, cela se
fait raconter — c'est le travail de M02.

### 5. Ce que l'existant impose

Chez DIGICHEESE, l'outil de gestion est une base Microsoft Access mise en service en 2014, de 50 à
60 Mo, qui porte onze ans d'historique, tourne sur un seul poste et connaît trois à cinq incidents par
mois. Ce n'est pas un décor : ce sont trois choses qui sont là, et qu'on ne peut pas traiter comme si
elles n'y étaient pas.

1. **Les données.** Onze ans de commandes, avec les clients, les objets et les conditionnements,
   vivent dans une seule base : c'est l'état de la maison aujourd'hui.
2. **Les habitudes d'écran.** Le gérant l'a dit sans détour : « mes gars ne sont pas informaticiens,
   ils connaissent leurs cases par cœur, on ne va pas tout leur changer ». Les trois utilisateurs du
   quotidien travaillent sur des repères qu'ils n'ont pas appris dans un manuel.
3. **Les défauts devenus des procédures.** Dans cette entreprise, plusieurs « procédures » sont en
   réalité des contournements des défauts de l'application : le défaut d'hier est devenu la règle de
   demain.

**Bornage de ce module.** Il les **nomme**, il ne les **exploite** pas : ce que la cible doit
reprendre de ces données et dans quel état, ce qu'une interface doit préserver de ces repères, ce que
ces contournements deviennent — tout cela se travaille dans deux ateliers seulement, le SIPOC
(fournisseurs, entrées, processus, sorties, clients ; A3) et le registre des vulnérabilités (A4).
Partout ailleurs dans ce cours, l'existant est décrit, jamais retourné en contrainte de conception.

## Démo 🎬 — la chaîne de valeur de DIGICHEESE

**Artefact produit** : une page, deux colonnes, remplie au tableau partagé — à gauche les activités
principales, à droite les activités de soutien.

**Repères du cas utiles à la démonstration** (tous tirés du dossier remis) :

| Élément | Repère |
|---|---|
| Ce que l'entreprise fait | achète des fromages fermiers à onze producteurs (chèvres, brebis, vaches), les affine légèrement en cave, les reconditionne et les met en colis, les vend à des professionnels |
| Ce qu'elle vend | à des professionnels uniquement : 180 clients actifs, 45 commandes par jour ouvré, 5,5 lignes par commande en moyenne |
| Son catalogue | 120 objets actifs, 14 conditionnements |
| Comment elle livre | deux tournées par jour sur trois secteurs, expédition par transporteur à 15 h 30, retrait au quai |
| Ce qui l'entoure | cave d'affinage et quai dans le même bâtiment, une seule administratrice au bureau |

**Ce que la page porte :**

- elle est structurée par trois questions : *qu'est-ce qui entre ? qu'est-ce qui sort ? qui paie
  qui ?* ;
- chaque activité y figure **sous un critère explicite** — « ceci, le client le paie » dans la colonne
  de gauche, « ceci rend le reste possible » dans celle de droite ;
- elle se referme sur une question de contrôle, *qu'est-ce que cette page ne me dit pas ?*, dont la
  réponse est celle du § 3 : la chaîne de valeur **situe** les activités et rend visibles les
  dépendances ; elle ne décrit pas le travail.

## Atelier A1 — Processus, procédure, activité (25 min de réalisation)

En sous-groupes — les sous-groupes sont constitués au début du cours selon les présents ; votre
sous-groupe travaille sur le cas DIGICHEESE avec les documents que vous avez en main.

**En 25 minutes, produisez une liste classée** : prélevez dans le cas une dizaine d'éléments — des
choses qui se passent, des documents, des gestes, des règles — et rangez chacun dans une des
catégories suivantes : processus, procédure, activité, tâche. Pour chaque ligne, **justifiez le
classement par ce que la chose transforme ou ne transforme pas**, en une phrase. Une ligne dont vous
n'arrivez pas à écrire la justification est une ligne à déplacer ou à retirer — pas à garder « au
cas où ».

Une dernière colonne, à remplir pour les éléments que vous classez en **processus** : *que faudrait-il
aller observer sur le terrain pour le décrire vraiment ?* C'est la matière de M02.

**Ce qui doit tenir :**

- chaque ligne est **défendable devant le référent métier** : vous pourriez la lire à voix haute à
  l'Opérateur Colis sans qu'il vous contredise ;
- aucune ligne ne **mélange deux niveaux** — un document qui prescrit n'est pas un processus, un
  geste de dix minutes n'est pas une activité de bout en bout ;
- le classement **sert à décider quoi cartographier ensuite** : à la fin, votre sous-groupe doit
  pouvoir dire quel processus il retiendrait, et pourquoi celui-là.

**Restitution collective (10 min).** Chaque sous-groupe énonce son classement en une minute, puis
défend **la ligne la plus contestée** — celle sur laquelle vous hésitez encore. Les désaccords entre
sous-groupes sont le vrai sujet de la restitution : ils indiquent presque toujours un mot employé
dans deux sens.

## Pour aller plus loin

- **AFNOR — ISO 9001, l'approche processus** : ce qu'une cartographie doit couvrir — <https://www.afnor.org/qualite/processus-iso9001/>
- **La chaîne de valeur de Porter** : relier un processus à la valeur qu'il crée — <https://em-lyon.com/fr/executive/guides/chaine-de-valeur>

