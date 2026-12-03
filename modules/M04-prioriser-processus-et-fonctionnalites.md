# M04 — Prioriser : quels processus, quelles fonctionnalités

Le module vient après le retour sur la journée 1 et le choix définitif du processus par sous-groupe. Il produit la deuxième pièce du dossier de M06 — la grille de priorisation et la table de rattachement — et prépare l'état cible (TO-BE) que M05 fera schématiser.

## Sigles

| Sigle | Développé |
|---|---|
| AS-IS | état actuel du processus, tel qu'il a été documenté en journée 1 |
| BABOK | *Business Analysis Body of Knowledge* — référentiel de l'analyse d'affaires |
| BC02 / BC03 | blocs de compétences 2 et 3 du référentiel RNCP 40573 |
| CDC | cahier des charges fonctionnel, celui de la journée 1 du parcours |
| CDCT | cahier des charges technique |
| IEC | Commission électrotechnique internationale |
| IEEE | *Institute of Electrical and Electronics Engineers* |
| IIBA | *International Institute of Business Analysis* |
| ISO | Organisation internationale de normalisation |
| MoSCoW | *Must have, Should have, Could have, Won't have* |
| RNCP | Répertoire national des certifications professionnelles |
| RTM | *Requirements Traceability Matrix* — matrice de traçabilité des exigences |
| SIPOC | *Suppliers, Inputs, Process, Outputs, Customers* |
| TO-BE | état cible du processus, celui que le projet vise |
| TTC | toutes taxes comprises |

## Ancrage RNCP 40573

**BC02 « Piloter des projets informatiques »** :

> « Dans le cahier des charges technique, décrire chaque fonctionnalité attendue en les priorisant selon une méthode de modélisation des processus métier, et en tenant compte des contraintes et de l'existant, afin de garantir que toutes les exigences sont correctement spécifiées et que le projet peut être réalisé efficacement. »

**BC03 « Concevoir et développer une application informatique »** :

> « Schématiser les processus métier en tenant compte des contraintes, des éléments existants, et des vulnérabilités, et en les priorisant pour garantir une conception efficace et un développement optimal, afin de décrire chaque fonctionnalité attendue. »

Le référentiel ne nomme ni notation ni langage : il dit « méthode de modélisation des processus métier », et il demande deux fois de **prioriser**. Ce module est celui des deux occurrences : il ne produit aucun schéma, et c'est cohérent avec la règle de la série — le schéma sert la description des fonctionnalités attendues, pas la gymnastique graphique. Ce qui est évalué ici n'est donc pas un classement, c'est la capacité à **défendre** un classement et à le rattacher à des fonctionnalités décrites.

## Objectifs

À l'issue de ce module, vous savez :

1. **Distinguer** les deux objets de la priorisation — les processus à modéliser, les fonctionnalités à livrer — et dire à quelle question chacun répond.
2. **Annoncer** les critères de priorisation avant de classer, puis **situer** des processus dans une matrice de criticité et une matrice impact / effort.
3. **Reformuler** un besoin exprimé en fonctionnalité, et **rattacher** chaque fonctionnalité à au moins un processus, ou l'écarter explicitement avec sa raison.
4. **Argumenter** chaque rang par les critères retenus, et **structurer** une défense de la grille en cinq minutes devant un donneur d'ordre.
5. **Arbitrer** le sort d'une vulnérabilité — traitée, reportée, assumée — et **tracer** cette décision.

**Pas de démonstration dans ce module.** La table de rattachement se travaille en atelier, jamais avant : une démonstration jouée en amont donnerait la réponse avant la question.

## 1. Deux priorisations, deux objets

Le référentiel demande de prioriser **deux fois**, et ce n'est pas une redondance. Dans BC02, ce sont les fonctionnalités attendues qu'on priorise ; dans BC03, ce sont les processus métier. Le mot est le même, l'objet ne l'est pas, et le travail non plus.

| Objet priorisé | La question à laquelle il répond | Ce qu'on produit | Ce sur quoi on s'appuie |
|---|---|---|---|
| **Les processus à modéliser** | que faut-il comprendre en profondeur, et dans quel ordre ? | une grille de criticité, une ligne par processus | la chaîne de valeur, l'entretien et la fiche de l'état actuel (AS-IS) de la journée 1 |
| **Les fonctionnalités à livrer** | que construit-on d'abord ? | un MoSCoW (*Must have, Should have, Could have, Won't have*) argumenté et une table de rattachement | la liste des besoins exprimés, et les processus retenus |

Deux erreurs symétriques, et elles coûtent cher toutes les deux :

- **prioriser les fonctionnalités sans les processus** donne une liste de souhaits numérotée. On ne sait pas dire pourquoi celle-ci passe avant celle-là, sinon « on nous l'a demandé plus fort ». Le classement tient jusqu'à la première réunion d'arbitrage ;
- **prioriser les processus sans les fonctionnalités** donne une belle analyse que personne ne construira. Le dossier ne décrit aucune fonctionnalité attendue, et les deux blocs de compétences restent non couverts.

L'articulation tient en deux phrases, à retenir telles quelles : une fonctionnalité « Must » sans processus rattaché est suspecte ; un processus critique sans fonctionnalité priorisée est un trou de périmètre. C'est exactement ce que la table du § 4 rend visible.

Les deux blocs du référentiel convergent d'ailleurs sur la même pièce. BC02 demande de décrire chaque fonctionnalité attendue en les priorisant ; BC03 demande de schématiser puis de prioriser **afin** de décrire chaque fonctionnalité attendue. La priorisation n'est jamais une fin en soi : c'est ce qui permet d'affirmer qu'une fonctionnalité est attendue **avant** une autre, et de le prouver autrement que par la conviction.

Ce que produit ce module n'est donc pas un exercice : la grille décide de ce que votre sous-groupe schématisera en M05, et la table de ce que le dossier de M06 défendra. Un classement fait ici sans conviction se paiera deux fois.

## 2. Quels processus modéliser

On ne modélise pas tout : chaque processus modélisé coûte une fiche AS-IS, un TO-BE et l'attention d'un lecteur. Le choix se défend, il ne se subit pas.

### 2.1 Six familles de critères

Le module ne donne pas de grille pondérée : la pondération est un choix, et ce choix appartient au sous-groupe qui devra le défendre. Ce qui suit est un **catalogue de familles**, à croiser et à trancher.

| Famille de critère | Ce qu'elle demande | Où ça se lit dans les documents que vous avez en main |
|---|---|---|
| Contribution à la valeur | ce processus est-il dans ce que le client paie, ou dans ce qui permet de le faire ? | la chaîne de valeur tracée en journée 1 : ce qui entre, ce qui sort, qui paie qui |
| Fréquence et volume | combien de fois par jour, et quel écart entre le creux et la pointe ? | 45 commandes par jour ouvré en moyenne annuelle, 90 par jour du 10 au 24 décembre, 15 par jour en août ; 5,5 lignes par commande, soit environ 250 lignes saisies par jour |
| Nombre d'acteurs traversés | combien de passages de main, donc combien d'occasions de perdre une information ? | trois rôles tenus dans l'entreprise, trois comptes prévus pour dix personnes |
| Densité de vulnérabilités | combien de lignes de votre registre de A4 pointent sur ce processus ? | le registre de A4, et les 3 à 5 incidents par mois de l'application en place |
| Contrainte réglementaire | une donnée personnelle circule-t-elle, une conservation est-elle obligatoire ? | les données personnelles en jeu : nom et fonction du contact, téléphone et courriel, adresse de livraison, coordonnées bancaires du client, coordonnées des producteurs |
| Appétence du donneur d'ordre | qu'est-ce que le dirigeant attend de voir réglé, et qu'est-ce qu'il refuse de voir changer ? | son attente dominante : « que ça ne s'arrête plus, sans changer les habitudes de l'atelier » |

Un critère qui ne sépare pas n'est pas un critère, c'est une politesse. « Fréquence » ne dit rien tant qu'on regarde la moyenne : 45 commandes par jour ouvré en moyenne annuelle, 90 en pointe du 10 au 24 décembre et 15 en août décrivent trois régimes différents, et un processus qui tient en août peut rompre en décembre. Lue en amplitude plutôt qu'en moyenne, la même donnée devient un critère qui classe.

La formulation compte aussi. « Densité de vulnérabilités, lue dans le registre de A4 » est un critère ; « les processus qui posent problème » n'en est pas un — n'importe qui peut ranger n'importe quoi dessous, et personne ne peut contester.

### 2.2 Annoncer les critères avant de classer

C'est la règle de tenue de tout l'atelier : **les critères s'écrivent avant le classement**, pas après, et pas au moment où il faut expliquer un rang qui surprend.

Un classement produit d'abord, justifié ensuite, se reconnaît à trois signes : les critères changent d'une ligne à l'autre ; les rangs voisins sont défendus par des arguments de nature différente ; le processus dont on parle le plus dans l'entreprise remonte sans qu'aucun critère ne l'explique. Ce n'est pas de la malhonnêteté, c'est de l'induction — et un donneur d'ordre le sent en deux minutes.

Annoncer les critères a un effet secondaire utile : cela oblige à décider lesquels pèsent le plus. Une grille sans hiérarchie de critères produit des ex æquo qu'on départage ensuite au feeling, et le feeling ne se défend pas à l'oral.

### 2.3 Deux matrices, deux usages

| Matrice | Ce qu'elle croise | La question à laquelle elle répond |
|---|---|---|
| **Criticité** | impact × fréquence, rapportés à la maîtrise actuelle | ce processus compte-t-il assez pour qu'on le modélise et qu'on le projette ? |
| **Impact / effort** | ce que ça apporte × ce que ça coûte à faire | par quoi commence-t-on, à effort comparable ? |

Les deux ne disent pas la même chose et ne se remplacent pas. La criticité est une propriété du processus : elle ne bouge pas parce que l'équipe est fatiguée. L'impact / effort est une décision de séquencement : le même processus peut être critique et coûteux, donc traité tard — mais alors on l'écrit.

La matrice de criticité reprend le principe de l'analyse de risque (**ISO**, Organisation internationale
de normalisation, **31000:2018**) : on croise une gravité et une probabilité, et on ne traite pas de la
même façon ce qui arrive tous les jours et ce qui arrive une fois par an. L'ajout d'une division par la maîtrise actuelle est, lui, **un écart assumé à la norme** : ISO 31000 croise une gravité et une probabilité, elle ne divise pas. Ce cours l'ajoute parce qu'elle évite de classer haut ce qui casse souvent mais que quelqu'un rattrape déjà à la main — c'est une commodité pédagogique, elle se dit à voix haute et elle ne se réclame pas de la norme.

**Faut-il chiffrer ?** C'est un choix, et il se dit. Noter chaque critère de 1 à 3 rend la grille calculable et les désaccords visibles ; ne pas noter oblige à écrire la raison de chaque rang. Les deux se défendent. Le seul cas qui ne se défend pas est le mélange : des notes dans les cellules, et un classement décidé à côté.

Ne mélangez pas non plus les deux jeux de critères. La facilité, le coût, le temps de développement appartiennent à l'impact / effort ; ils ne montent pas dans la grille de criticité pour faire remonter un processus qu'on a envie de traiter. Un processus critique reste critique même s'il est cher — c'est même souvent pour cela qu'il l'est.

### 2.4 Trois pièges à nommer

- **Le critère unique.** « On prend les plus fréquents » est un critère ; ce n'est pas une priorisation. Un processus rare et non maîtrisé peut coûter plus cher qu'un processus quotidien bien tenu.
- **Le dernier incident.** Le dossier s'ouvre sur un incident resté dans toutes les mémoires ; il ne définit pas à lui seul le périmètre. Un classement qui reproduit mot pour mot la dernière conversation avec le dirigeant n'est pas un classement, c'est un écho.
- **Tout prioriser.** Une grille dont toutes les lignes sont en tête ne hiérarchise rien. Si tout est critique, c'est que les critères n'ont pas été tranchés.

### 2.5 Ce que pèse l'effort, et ce que coûte l'inaction

L'axe « effort » ne se mesure pas en jours de développement. Il comprend la reprise de l'historique — environ 123 000 commandes et 680 000 lignes —, la formation sur les postes avec les données de l'entreprise, et l'exploitation ensuite : sauvegardes, mises à jour, corrections. C'est le même budget qui paie les trois.

Le cadre du projet donne l'ordre de grandeur : une enveloppe de **25 000 € TTC (toutes taxes comprises), reprise des données comprise**, et un délai de **9 mois**. À ce prix, tout ce qui entre dans le périmètre en fait sortir autre chose. C'est précisément ce plafond qui rend la priorisation nécessaire : sans plafond, on ne priorise pas, on liste.

L'autre plateau de la balance est ce que coûte l'inaction : une journée d'indisponibilité représente environ **900 € de chiffre d'affaires non facturé**, plus deux heures de saisie de retard.

Ces ordres de grandeur suffisent à classer deux processus l'un par rapport à l'autre. Ils ne suffisent pas à chiffrer un devis, et il ne faut pas leur demander : une grille de priorisation argumente un ordre, elle n'engage pas un montant. Le détail économique du projet — maintenance de l'existant, interventions, budget — appartient à la note de cadrage, pas à la grille.

## 3. Quelles fonctionnalités livrer d'abord

### 3.1 Le MoSCoW, en rappel

Le MoSCoW a été pratiqué dans le cours « CDC fonctionnel et priorisation » : quatre niveaux — *Must have*, *Should have*, *Could have*, *Won't have* — et une règle de bon sens, que le *Won't have* est un choix écrit et non un oubli. On ne le réenseigne pas ici. Ce que ce module ajoute, c'est ce qui manquait au cahier des charges fonctionnel (CDC) : la raison métier du niveau attribué.

Deux réflexes à conserver du cours précédent : un MoSCoW où tout est *Must* ne hiérarchise rien ; et le *Won't have* se justifie comme les autres niveaux, sinon il revient par la porte de derrière au premier comité.

### 3.2 Ce que le processus ajoute au MoSCoW

Dans le CDC fonctionnel, la priorité se décide sur la valeur perçue de l'exigence. Ici, elle se décide sur ce que le processus montre : où le travail se perd, où il se refait, où il dépend de quelqu'un qui n'est pas là. Une fonctionnalité qui supprime un contournement documenté en entretien n'a pas besoin d'être réclamée à voix haute pour être *Must*.

Le processus ne remplace donc pas le MoSCoW : il lui donne sa **justification métier**, celle qu'on peut opposer à un donneur d'ordre sans invoquer le goût. C'est la différence entre « c'est prioritaire » et « si cette fonctionnalité n'existe pas, tel acteur ne peut pas faire telle action, et tel effet s'ensuit ». La première phrase ne se discute pas ; la seconde se vérifie.

### 3.3 Un besoin exprimé n'est pas une fonctionnalité

La liste des besoins exprimés que vous avez en main est volontairement **sans hiérarchie**, et son auteur le dit lui-même : tout n'y est pas de la même nature, on s'en rend compte en la relisant. C'est le premier travail de l'atelier.

| Ce qu'on trouve dans une liste de besoins | Ce que ça devient dans une table de rattachement |
|---|---|
| une intention d'action (« qu'on arrête de… », « qu'on puisse… ») | une **fonctionnalité** : un verbe, un objet, une condition observable |
| une règle de gestion (qui a le droit de faire quoi, sur quoi) | une contrainte qui s'applique à plusieurs fonctionnalités, pas une ligne de plus |
| une exigence de qualité ou de sécurité (lisibilité, masquage, sauvegarde) | une exigence non fonctionnelle, rattachée au processus qu'elle protège |
| un souhait sans porteur ni échéance | rien, tant que personne ne l'a arbitré — et c'est une question ouverte, pas un vide à combler |

Ces quatre natures sont un **repère de séance**, pas une classification normée : aucune des sources de
ce cours ne les nomme ainsi. Elles servent à trier une liste en atelier et à dire à voix haute ce qu'une
ligne n'est pas — rien de plus, et cela se dit quand la question vient.

La transformation se fait avec trois questions, dans cet ordre : **qui** fait l'action ? **sur quoi** porte-t-elle ? **à quoi verra-t-on que c'est réussi ?** Une phrase qui ne répond pas aux trois n'est pas encore une fonctionnalité, c'est un besoin — et un besoin se discute, alors qu'une fonctionnalité se teste.

La différence n'est pas cosmétique : « je veux aller plus vite » est un besoin ; « la saisie d'une commande se termine sans changer d'écran, et le total de lignes s'affiche avant validation » est une fonctionnalité. La seconde peut être estimée, planifiée, refusée. La première, non.

**Écarter n'est pas supprimer.** Une fonctionnalité écartée garde sa ligne dans la table, avec sa raison et la condition qui la ferait revenir. Une ligne barrée ne se défend pas en revue croisée ; une ligne motivée se défend, et elle évite qu'on vous repose la question dans trois semaines.

## 4. Le rattachement au CDC : la table `processus → fonctionnalité → priorité → justification`

C'est la pièce que le dossier de M06 attend, et celle qui alimente, au cahier des charges technique (CDCT), la **validation des besoins fonctionnels traduits en techniques**.

| Colonne | Ce qu'on y met | Ce qu'on n'y met pas |
|---|---|---|
| Processus | le processus retenu, désigné comme dans votre cartographie | « le métier », « la gestion » |
| Fonctionnalité | la fonctionnalité reformulée, à l'infinitif | le besoin d'origine recopié tel quel |
| Priorité | le niveau MoSCoW, une valeur par ligne | un rang de 1 à 20 qui ne veut rien dire hors de la grille |
| Justification | une phrase qui nomme le mécanisme | un adjectif : « indispensable », « important », « critique » |

### 4.1 Quatre règles de tenue

1. **Une fonctionnalité est portée par au moins un processus, ou explicitement écartée.** Une fonctionnalité sans processus n'a pas d'origine ; une fonctionnalité écartée garde sa ligne, avec sa raison.
2. **Un processus modélisé porte au moins une fonctionnalité.** Sinon, à quoi sert sa fiche AS-IS et son TO-BE ? Un processus qu'on modélise sans rien en tirer est du travail de documentation, pas de la conception.
3. **Chaque ligne porte une justification en une phrase, pas un adjectif.** Une phrase de justification a une forme : si *telle fonctionnalité* n'existe pas, alors *tel acteur* ne peut pas *telle action*, et *tel effet* s'ensuit. Elle nomme un acteur, une étape et une conséquence. « Indispensable » ne nomme rien.
4. **Aucune ligne n'a un côté vide sans le dire.** La colonne *Processus* porte soit un processus, soit « écartée » : une fonctionnalité écartée garde donc sa ligne, et la colonne *Justification* porte alors la raison de l'écart et la condition qui la ferait revenir. Une ligne muette des deux côtés est une question déguisée en tableau.

### 4.2 Pourquoi cette table, et pas un tableau de plus

C'est le principe de la traçabilité des exigences, décrit par les référentiels d'ingénierie des exigences (BABOK — *Business Analysis Body of Knowledge* — v3 ; ISO/IEC/IEEE 29148:2018) et pratiqué sous le nom de matrice de traçabilité (RTM) : une exigence dont on ne peut pas désigner l'origine n'est pas défendable, et une exigence dont on ne peut pas désigner la destination ne sera pas construite. La table fait les deux sens à la fois.

Elle sert aussi de garde-fou de périmètre. Deux orphelines possibles, deux coûts différents :

- **la fonctionnalité orpheline** — personne ne sait d'où elle sort. Elle sera développée, puis personne ne saura dire si elle est utile, et elle sera maintenue par défaut ;
- **le processus muet** — il a coûté une fiche SIPOC (*fournisseurs, entrées, processus, sorties, clients*), une fiche AS-IS et bientôt un diagramme, et il n'a produit aucune fonctionnalité. Le travail d'analyse est perdu, et la ligne suivante du budget le paiera.

Une dernière chose qu'elle ne fait pas : elle ne dit pas **comment**. Une table de rattachement qui se met à décrire des écrans, des tables ou des technologies a quitté son objet — c'est le cahier des charges technique, et il n'est pas l'objet de ce cours.

## 5. Ce que la priorisation fait des vulnérabilités

Le registre de A4 a déjà donné à chaque vulnérabilité une destination : exigence, risque, ou arbitrage assumé. Ce module ne refait pas l'analyse ; il s'en sert comme d'une entrée du classement.

### 5.1 Le rang qui bouge

| Situation | Ce qu'on fait | Ce qu'on écrit |
|---|---|---|
| vulnérabilité sur un processus **critique** | elle remonte la priorité : soit le processus monte dans la grille, soit une fonctionnalité passe en *Must* | la ligne de la grille qui bouge, et pourquoi |
| vulnérabilité sur un processus **secondaire** | elle se documente et s'assume, sans être traitée maintenant | la décision, sa date, et ce qu'on accepte de perdre |
| vulnérabilité qui ne bouge **ni un rang ni une fonctionnalité** | on reprend la ligne, ou on l'assume par écrit | rien — et c'est le signal qu'elle n'a pas été analysée, seulement décorée |

Les familles repérées en A4 restent le vocabulaire commun : chemins d'erreur, points de contrôle, dépendances externes, ruptures de stock, doubles saisies. Une double saisie sur un processus quotidien et une rupture de stock en pleine pointe ne pèsent pas pareil, et c'est précisément ce que la grille doit rendre visible.

### 5.2 De la vulnérabilité à la fonctionnalité

Une vulnérabilité ne devient pas une ligne de table par décret. Chaque famille appelle un type de réponse différent, et nommer ce type évite d'écrire partout « fiabiliser la saisie » — une formulation qui ne se teste pas.

| Famille de vulnérabilité | Type de réponse appelé |
|---|---|
| Chemin d'erreur | prévenir |
| Point de contrôle | détecter |
| Dépendance externe | se replier |
| Rupture de stock | alerter |
| Double saisie | supprimer |

Le type de réponse ne dit pas la fonctionnalité : il dit ce qu'elle doit obtenir. La formulation, elle, se produit en atelier, à partir de ce que le dossier exprime et de ce que l'entretien a livré — c'est le travail du § 3.3, et il n'est pas fait ici.

Un processus dont aucune ligne ne découle d'une de ces cinq familles est rarement un processus sain : c'est plus souvent un processus qu'on n'a pas ausculté.

### 5.3 Assumer n'est pas oublier

Un piège d'inflation guette ici : transformer chaque vulnérabilité en fonctionnalité. Un processus auquel on ajoute une exigence par ligne devient impossible à livrer, et la grille cesse de hiérarchiser quoi que ce soit. Le tri se fait avec les mêmes critères que le reste — ce que ça coûte quand ça arrive, et combien de fois ça arrive.

**Dire « on ne traite pas » est une décision, pas un oubli.** Une ligne « reporté » sans raison est un oubli déguisé ; une ligne « reporté parce que tel effet est acceptable jusqu'à telle échéance » est un arbitrage — et c'est lui qui passera dans la note d'arbitrage de M06.

## 6. Atelier A5 — Prioriser et rattacher (60 min)

> **Ce que cet atelier alimente** : au cahier des charges technique, le composant **validation des besoins fonctionnels traduits en techniques**.

**En 60 minutes, produisez deux pièces, et rien de plus :**

1. la **grille de priorisation** des processus de votre sous-groupe — une page, une ligne par processus de
   la grille, les critères que vous avez annoncés, un rang, une justification par ligne ;
2. la **table de rattachement** `processus → fonctionnalité → priorité → justification`, en quatre colonnes.

**Trois processus, pas un seul — et la grille se remplit sans rien inventer.** « Situer » suppose d'avoir
des voisins : la grille porte les **trois processus** que les sous-groupes documentent depuis la journée 1
— `P02` traiter une commande incorrecte, `P03` calculer le colisage et préparer les colis, `P04` expédier
et livrer —, et chacun se renseigne dans un document que vous avez en main : le catalogue des besoins
d'action par rôle et la fiche des rôles pour les acteurs et les droits, la partie « Comment on travaille
aujourd'hui » des notes de réunion pour les étapes, les ruptures et les contournements, les données de
référence du dossier pour les volumes. **Votre ligne est la plus documentée** : c'est celle de votre
registre de A4. Les deux autres se remplissent au niveau que les documents permettent — une position
estimée avec sa source citée vaut mieux qu'une case vide, et une estimation sans source se voit en
restitution.

L'atelier a deux temps, et l'ordre compte : la grille d'abord, la table ensuite. Une table remplie avant la grille est une table sans critères — elle reproduit ce que tout le monde avait déjà en tête en arrivant.

**Rien n'est pré-classé.** Les fonctionnalités se formulent à partir de la liste des besoins exprimés et de ce que l'entretien de la journée 1 a livré — pas d'une liste de fonctionnalités toute faite, il n'y en a pas. Un besoin exprimé n'est pas une fonctionnalité : il faut le reformuler (§ 3.3), ou l'écarter avec sa raison. Puis votre sous-groupe **pose son propre MoSCoW** et le justifie : deux sous-groupes peuvent arriver à deux classements différents, à condition que chacun tienne debout.

**Ce qui doit tenir :**

- les critères de priorisation sont annoncés **avant** le classement ;
- chaque rang s'explique par les critères, et pas par le goût ;
- chaque besoin exprimé est devenu une fonctionnalité rattachée à un processus, ou explicitement écarté avec sa raison ;
- le MoSCoW est argumenté, pas décrété ;
- la grille tient sur une page et se défend en cinq minutes devant un donneur d'ordre.

**Deux points de méthode, pas de recette.** Le processus que votre sous-groupe a retenu au retour sur la journée 1 reste le vôtre : la grille sert à le situer parmi les autres, pas à le remplacer. Et l'atelier n'est pas noté — il nourrit le dossier de M06, où la même table sera reprise et lue avec la grille de notation.

La trame des deux pièces est un support à part : elle dit ce que chaque colonne doit tenir — les critères et leur rang d'un côté, les quatre colonnes de la table de l'autre —, elle ne classe pas, et elle ne formule aucune fonctionnalité à votre place.

## 7. Défendre la grille en cinq minutes — la grille d'écoute de la restitution

Cette grille est celle qu'on suit pendant la restitution et le débriefing (§ 8). En restitution, l'exposé tient en deux minutes : c'est l'ordre des cinq moments qu'on suit, pas leur minutage.

Une grille défendable se raconte dans un ordre qui n'est pas celui du tableau. Cinq minutes, cinq moments :

| Moment | Ce qu'on dit | Ce qu'on ne dit pas |
|---|---|---|
| 30 s | les deux objets : ce qu'on a priorisé, et pourquoi ces deux-là | l'historique du projet |
| 1 min | les critères retenus, et pourquoi ceux-là plutôt que d'autres | « on a suivi la méthode » |
| 1 min 30 | le classement, et les deux lignes qui ont bougé à cause d'une vulnérabilité | les rangs un par un |
| 1 min | ce qu'on écarte, et ce qu'on assume de ne pas traiter | « on verra plus tard » |
| 1 min | ce dont on n'est pas sûr, et ce qu'il faudrait pour lever le doute | rien — le silence se lit comme un oubli |

Un donneur d'ordre ne discute pas un classement dont il a entendu les critères avant les rangs. Il discute sans fin un classement qui commence par les rangs.

## 8. Restitution et débriefing (15 min)

**Deux sous-groupes exposent, sept minutes chacun** — désignés à la fin de l'atelier, et ce sont deux groupes aux classements divergents qui sont choisis, pas deux groupes d'accord. Les sept minutes se découpent ainsi : **deux minutes d'exposé** — les critères annoncés, le classement, et la ligne dont ils sont le moins sûr —, puis **cinq minutes de réactions et de corrigé commenté** avec la salle. La ligne dont on est le moins sûr est celle qui apprend le plus : elle indique où le raisonnement s'arrête. Les groupes qui n'exposent pas ne sont pas pour autant spectateurs : leurs trois questions du § 7 sont ce qu'ils viennent poser.

Un exemple de cahier des charges est ensuite comparé sur **deux processus** du cas, avec un cas de **fonctionnalité orpheline volontairement laissé visible** : une fonctionnalité priorisée que rien ne rattache à un processus. L'objectif est de montrer ce que ça coûte, pas de le cacher.

Le débriefing porte sur les **écarts** et sur ce qui les justifie, pas sur la conformité au modèle. Aucune grille n'est la seule défendable : un écart argumenté vaut mieux qu'une ressemblance obtenue en recopiant. Trois questions suffisent à mener le débat, et elles serviront aussi en revue croisée :

- sur quel critère nos deux classements divergent-ils, et lequel des deux est le mieux documenté ?
- quelle fonctionnalité de notre table ne tient que par un adjectif ?
- quel processus avons-nous modélisé sans rien en tirer ?

## Pour aller plus loin

- **MoSCoW — Agile Business Consortium** : la priorisation qui porte ce nom — <https://www.agilebusiness.org/dsdm-project-framework/moscow-prioritisation.html>
- **ISO 31000** : matrice de criticité, impact × probabilité — <https://www.iso.org/standard/65694.html>

