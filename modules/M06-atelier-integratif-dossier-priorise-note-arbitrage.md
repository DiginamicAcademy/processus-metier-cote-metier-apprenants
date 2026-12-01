# M06 — Atelier intégratif : dossier de processus priorisé et note d'arbitrage

*Dernier module du cours : il n'apporte aucun contenu d'analyse — une trame et une grille (§ 1.4 et § 1.5) —, il fait tenir ensemble les pièces produites en A1 à A6 et il rend l'arbitrage explicite.*

## Sigles

| Sigle | Développé |
|---|---|
| AS-IS | état actuel d'un processus (*as is*, tel qu'il est) |
| TO-BE | état cible d'un processus (*to be*, tel qu'il doit être) |
| BPMN | *Business Process Model and Notation*, notation de modélisation des processus métier |
| UML | *Unified Modeling Language*, langage de modélisation unifié |
| XOR | *exclusive or*, ou exclusif : passerelle BPMN dont une seule branche est prise |
| CDC | cahier des charges (fonctionnel) |
| CDCT | cahier des charges technique |
| DP | Dossier Professionnel |
| E5 / E8 | composants du DP : E5, cahier des charges technique ; E8, schématisation des processus métier |
| RNCP | Répertoire national des certifications professionnelles |
| BC02 / BC03 | blocs de compétences n° 2 et n° 3 du RNCP 40573 |
| MoSCoW | *Must, Should, Could, Won't* — classement de priorité d'une fonctionnalité |
| SIPOC | *Suppliers, Inputs, Process, Outputs, Customers* — fournisseurs, entrées, processus, sorties, clients |
| RGPD | Règlement général sur la protection des données |
| PSH | personne en situation de handicap |
| RGAA | Référentiel général d'amélioration de l'accessibilité |
| RGESN | Référentiel général d'écoconception de services numériques |
| QCM | questionnaire à choix multiples |
| RTM | *requirements traceability matrix*, matrice de traçabilité des exigences |
| ISO | Organisation internationale de normalisation |
| OMG | *Object Management Group*, consortium qui publie la spécification BPMN |

## Ancrage RNCP 40573 — BC02 « Piloter des projets informatiques » et BC03 « Concevoir et développer une application informatique »

> **BC02** : « Dans le cahier des charges technique, décrire chaque fonctionnalité attendue en les priorisant
> selon une méthode de modélisation des processus métier, et en tenant compte des contraintes et de
> l'existant, afin de garantir que toutes les exigences sont correctement spécifiées et que le projet
> peut être réalisé efficacement. »
>
> **BC03** : « Schématiser les processus métier en tenant compte des contraintes, des éléments existants, et des
> vulnérabilités, et en les priorisant pour garantir une conception efficace et un développement
> optimal, afin de décrire chaque fonctionnalité attendue. »

**Pont méthode → compétence.** Le référentiel ne nomme ni UML (*Unified Modeling Language*) ni BPMN (*Business Process Model and Notation*) : il dit « méthode de modélisation des processus métier », et il demande trois choses en une — schématiser, tenir compte des contraintes, de l'existant et des vulnérabilités, prioriser. Les ateliers A1 à A6 ont produit chacune de ces choses séparément ; ce module les met dans un seul dossier et les adresse à quelqu'un qui doit décider. C'est là, et nulle part ailleurs, que la boucle se ferme : **le schéma sert la description des fonctionnalités attendues, pas la gymnastique graphique**.

## Objectifs

À l'issue de ce module, vous savez :

1. **Assembler** en un dossier unique les trois pièces produites séparément et la note d'arbitrage qu'il rédige, et vérifier que les quatre se répondent.
2. **Rattacher** chaque production au composant qu'elle alimente — composant du cahier des charges technique (E5) ou du Dossier Professionnel (E8) — et dire en une phrase ce qu'elle y apporte.
3. **Rédiger** une note d'arbitrage d'une page qui décide : ce qui est traité, ce qui est reporté, ce qui est refusé, et pourquoi.
4. **Relire** un dossier avec une grille plutôt qu'avec un avis, et formuler deux forces et deux points à retravailler sur le dossier d'un autre sous-groupe.

> Le dossier de A7 est **noté** : il pèse **50 % de la note du cours** (l'autre moitié : le QCM, *questionnaire à choix multiples*). La note est **unique par sous-groupe**, sans modulation individuelle — la convention d'un travail d'équipe. La grille de lecture part **avec le sujet** : elle dit ce qui doit tenir, pas comment le produire.

## Contenu

### 1. Consignes et grille de lecture

Rien de nouveau ne s'apprend ici. Tout a été produit : le processus interrogé auprès du référent métier (A2), sa mise en SIPOC (*fournisseurs, entrées, processus, sorties, clients*, A3), sa fiche AS-IS (*as is*, état actuel du processus) et ses vulnérabilités prouvées (A4), la priorisation et le rattachement au CDC (cahier des charges fonctionnel, A5), le TO-BE (*to be*, état cible du processus) en BPMN (A6). Ce qui manque, c'est ce qui ne se produit pas dans un atelier : **le moment où l'on décide, et où l'on écrit pourquoi**.

C'est aussi le moment le plus inconfortable du cours, et il faut le dire. Un atelier de production se termine quand la pièce existe ; celui-ci se termine quand on a tranché — c'est-à-dire quand on accepte d'écrire noir sur blanc ce qu'on ne fera pas, et ce que cela coûte. Un dossier qui ne refuse rien n'a rien arbitré : il a repoussé la décision sur celui qui le lira.

#### 1.1 Un livrable, quatre pièces

Un seul dossier par sous-groupe, quatre pièces. Elles ne s'ajoutent pas bout à bout comme quatre annexes : elles **se répondent**. Un dossier dont les pièces s'ignorent est un dossier de quatre documents, pas un dossier de conception.

Trois fils traversent les quatre pièces et se vérifient à la relecture :

- **aucune vulnérabilité orpheline** — ce que la fiche AS-IS signale trouve une suite dans la priorisation, le TO-BE ou la note, ou bien est explicitement mis de côté avec sa raison ;
- **aucune fonctionnalité priorisée sans processus porteur** — la table de rattachement dit par quel processus la fonctionnalité existe ; une fonctionnalité qui n'en a aucun est une fonctionnalité que personne ne peut spécifier ;
- **aucun choix non justifié** — un rang, un report, un refus : chacun s'explique par un critère énoncé, pas par un goût.

**Le test du lecteur.** Le dossier est écrit pour quelqu'un qui n'a pas suivi la formation : un donneur d'ordre, un développeur qui arrivera dans six mois, un jury. S'il peut refaire le raisonnement — pourquoi ce processus, pourquoi ces vulnérabilités, pourquoi ces fonctionnalités dans cet ordre, pourquoi ce report — le dossier tient. S'il doit demander, la pièce qui manquait est identifiable, et c'est celle-là qu'on complète.

**Votre sous-groupe.** Les sous-groupes sont constitués au début du cours, selon les présents. Le dossier est celui de **votre sous-groupe** : il n'est pas l'addition des travaux individuels des membres du sous-groupe recollés, mais un document dont chaque pièce a été lue par les autres avant d'être rendue.

#### 1.2 Les quatre pièces, et le composant du CDCT que chacune alimente

Le cours ne rédige pas un cahier des charges technique : il en produit trois extraits utiles. Chaque pièce du dossier sait ce qu'elle alimente, et le dossier le dit en tête de chaque pièce — un composant du cahier des charges technique (E5), ou le composant du Dossier Professionnel (E8) pour le TO-BE.

| # | Pièce | Ce qu'elle contient | Composant du CDCT (E5) alimenté |
|---|---|---|---|
| 1 | **Fiche AS-IS** du processus retenu | contraintes, existant, vulnérabilités avec leur preuve et leur destination (exigence / risque / arbitrage assumé) | *rapport d'évaluation des risques* |
| 2 | **Grille de priorisation** et **table de rattachement** `processus → fonctionnalité → priorité` | les critères de priorisation annoncés avant le classement, puis les fonctionnalités rattachées à leur processus, avec leur rang et leur justification | *validation des besoins fonctionnels traduits en techniques* |
| 3 | **TO-BE** du processus en BPMN, palette minimale, une page | les passages de main entre acteurs, les décisions, les issues autres que le chemin nominal, les points de contrôle | aucun à lui seul : il rend lisibles les processus que la table de rattachement nomme |
| 4 | **Note d'arbitrage**, une page, adressée au donneur d'ordre | ce qui est traité, ce qui est reporté, ce qui est refusé, et pourquoi | *recommandation argumentée* |

**Pourquoi le rattachement est la pièce qui décide de la valeur du dossier.** Un schéma de processus qui ne se rattache à aucune fonctionnalité décrite reste une illustration : il montre comment on travaille, il ne dit pas ce qu'il faut construire. La table de rattachement est ce qui transforme une cartographie en matière de cahier des charges technique — c'est elle qui répond au « afin de décrire chaque fonctionnalité attendue » que portent les deux blocs de compétences. Le jour où un développeur demande « cette fonctionnalité, elle vient d'où ? », la réponse est une ligne de cette table, pas un souvenir de réunion.

#### 1.3 La seconde lecture du TO-BE

Le diagramme de A6 se recopie dans le dossier tel qu'il a été produit, et il y entre avec la phrase qui en ouvre la seconde lecture. C'est cette phrase-là, et pas une autre, qu'on écrit dans le dossier :

> « ce diagramme se lit aussi comme un diagramme d'activité UML (couloirs = nageoires, passerelle XOR = nœud de décision) : c'est cette lecture-là que le Dossier Professionnel attend »

La citation nomme la passerelle **XOR** (*exclusive or*, ou exclusif : une seule branche est prise). Ce n'est pas un second diagramme à produire, et aucune forme UML supplémentaire n'est à apprendre : la lecture tient dans cette phrase. Le même dessin sert deux lecteurs — celui qui connaît le métier y retrouve qui passe la main à qui, celui qui connaît la notation y retrouve des couloirs et une décision.

Le TO-BE se produit avec l'outil de diagramme de la journée (draw.io / diagrams.net) ; le fichier et son export rejoignent le dossier.

#### 1.4 La note d'arbitrage : une page qui décide

Elle est adressée **au donneur d'ordre** — celui qui finance et qui tranche —, pas au développeur. Son objet n'est pas de raconter le travail : il est de permettre à quelqu'un qui n'a pas suivi la séance de décider sans appeler personne. Elle tient en **une page** : c'est la contrainte du livrable, pas une préférence de mise en page.

Trois verbes la structurent, et chacun porte sa raison :

- **traité** — ce qui entre dans le périmètre, et ce que ça règle ;
- **reporté** — ce qui attend, à quelle condition cela se rouvre ;
- **refusé** — ce qu'on écarte, ce que cela coûte, et qui porte ce coût.

Les rubriques sont celles du tableau ci-dessous, décrites ici pour que ce module se lise seul. La trame du dossier de A7 les reprend à l'identique et accompagne le sujet qui vous sera remis : il n'y a pas de mise en page à inventer d'ici là.

| Rubrique | Ce qu'elle porte |
|---|---|
| En-tête | projet, objet de la note, version, date |
| Le problème | en trois lignes : ce qui ne va pas aujourd'hui, pour qui, et ce que ça empêche |
| Le périmètre | ce qui est **dans le champ** de la décision, ce qui est **hors du champ** |
| Les décisions | une ligne par décision : objet, décision, raison, conséquence |
| Les risques résiduels | par risque : probabilité, impact, zone, stratégie (éviter, réduire, transférer, accepter), action préventive, action corrective, responsable |
| Les hypothèses et points ouverts | ce sur quoi la décision repose sans preuve, et ce qu'il reste à trancher |
| La question posée | ce que le donneur d'ordre doit décider, en une phrase, à la fin |

**L'échelle des risques est fixée, et elle part avec le sujet** : probabilité et impact de **1 à 3** (1 rare ou faible, 2 possible ou modéré, 3 probable ou fort), score = probabilité × impact, zone **1 vert**, **2 à 4 jaune**, **6 orange**, **9 rouge**, et quatre stratégies de réponse — éviter, réduire, transférer, accepter. C'est l'échelle de la trame de la note, remise avec le sujet de A7 : un sous-groupe ne fixe pas la sienne.

Ce qui distingue une décision d'une intention, sur une page : une décision nomme son objet et son effet ; un report dit **à quelle condition** il se rouvre ; un refus dit **ce qu'il coûte**. « À étudier plus tard », « à voir avec l'équipe » ne sont pas des arbitrages : ce sont des phrases qui renvoient la décision à celui qui les lit.

**La page tient à une condition, qui est un choix de rédaction** : au plus **trois décisions et trois risques résiduels** sur la page, une ligne chacun ; ce qui dépasse va en annexe et ne compte pas dans la page. Une note qui déborde cesse d'être lue par celui qui doit décider — et c'est lui qu'on perd, pas de la place.

Une note d'arbitrage se juge à une seule chose : le donneur d'ordre peut-il trancher après l'avoir lue, sans poser de question ? S'il doit appeler pour comprendre ce qu'on lui demande de décider, la note a manqué son objet — même si elle est exacte, complète et bien écrite. Ce n'est pas un document qu'on rédige pour prouver qu'on a travaillé : c'est un document qu'on rédige pour **faire décider quelqu'un d'autre**.

#### 1.5 Les cinq critères de la grille

Cinq critères de poids égal, **20 % chacun** — à eux cinq, ils font les 50 % du dossier dans la note du cours. Ils disent ce que le lecteur cherche, et où il le trouve.

| Critère | Ce que le lecteur regarde | Où ça se voit |
|---|---|---|
| **Tenue de la fiche AS-IS** | chaque vulnérabilité est adossée à un cas réel du dossier ou à ce que le référent a raconté — pas à un principe général | pièce 1 : la preuve, citée et localisée |
| **Cohérence priorisation / rattachement** | les critères de priorisation sont annoncés avant le classement ; chaque rang s'explique ; chaque fonctionnalité est rattachée ou écartée avec sa raison | pièce 2 : la grille et la table, lues ensemble |
| **Lisibilité du TO-BE** | le diagramme se lit sans légende, palette minimale, une page, frontières du processus identiques à celles de A3 — ou l'écart justifié par écrit dans le dossier | pièce 3, et la phrase de seconde lecture |
| **Qualité de l'arbitrage** | traité, reporté, refusé : les trois sont là, chacun avec sa raison ; le lecteur peut refaire le raisonnement | pièce 4, recoupée avec les pièces 1 et 2 |
| **Transverses** | RGPD (*Règlement général sur la protection des données*), accessibilité PSH (*personne en situation de handicap*) et sobriété sont traitées comme des dimensions du processus : une vulnérabilité nommée, un acteur empêché, une ressource gaspillée | les quatre pièces, pas un chapitre à part |

Sur le cinquième critère, une précision qui vaut pour les quatre autres : il ne se joue pas dans une section ajoutée à la fin. Un paragraphe sur la protection des données collé après la note d'arbitrage ne dit rien du processus — il dit qu'on a lu une consigne. Ce qui est regardé, c'est si la donnée personnelle, l'acteur empêché et la ressource gaspillée apparaissent là où le processus les produit : dans la vulnérabilité, dans le TO-BE, dans la fonctionnalité.

#### 1.6 🎬 Démonstration — deux rubriques de la note, remplies sur le cas

**L'artefact produit : deux rubriques de la note d'arbitrage, remplies sur la prise de commande de DIGICHEESE** — le processus dont la démonstration a construit le SIPOC, puis le TO-BE. Deux rubriques et non un dossier : ce qui se montre, c'est le geste d'assemblage — ce qui entre dans la note, et ce que chaque ligne doit à une pièce du dossier.

> **Le problème**
>
> - *Ce qui ne va pas aujourd'hui* : la commande est prise au téléphone, notée sur un bloc, puis ressaisie à l'écran **deux à quatre heures plus tard** ; quand une ligne ne colle pas, elle est corrigée à l'atelier et l'ancienne valeur disparaît.
> - *Pour qui* : l'Administratrice, qui ressaisit ce qu'elle a déjà noté ; l'Opérateur Colis, qui demande à « pouvoir le dire quelque part. Pas téléphoner » ; le gérant, qui paie les contestations.
> - *Ce que ça empêche* : « Un client me conteste une facture et je ne peux pas dire qui a modifié la ligne, ni quand, ni ce qu'il y avait avant. Alors je paie. »

> **Les décisions**
>
> - *Objet* : la double saisie de la commande. *Décision* : la commande est saisie une seule fois, à l'appel ; le bon papier reste imprimé pour l'atelier. *Raison* : le délai de ressaisie est ce qui fait partir des bons faux, et le papier est une dépendance que le dossier assume encore. *Conséquence* : un écran de saisie tenable pendant l'appel, une imprimante à l'atelier, une ressaisie en moins.

Les deux citations et le délai sont dans les documents que vous avez en main, mot pour mot.

**Ce que ces deux rubriques doivent aux trois autres pièces** — c'est là que le geste se voit. La première ligne du problème est une vulnérabilité de la fiche AS-IS (pièce 1) : elle porte sa preuve, le délai de ressaisie, et sa destination. La décision, elle, ne s'invente pas : elle cite la fonctionnalité et son rang de la table de rattachement (pièce 2), et l'activité que le TO-BE supprime (pièce 3). Retirez la pièce 2 et la décision devient un goût ; retirez la pièce 3 et plus personne ne sait ce qui change dans le flux. Une ligne de note qui ne renvoie à aucune pièce est une opinion.

**Si la prise de commande est le processus que votre sous-groupe a retenu**, ces deux rubriques ne sont pas votre note : elles montrent le geste, pas la réponse. Votre note porte vos décisions sur les points que la démonstration laisse ouverts, et elle doit dire, elle, ce qui est traité, ce qui est reporté et ce qui est refusé.

#### 1.7 Ce que le dossier n'a pas à être

- **Pas une nouvelle analyse.** Rien ne se ré-étudie : ce qui a été produit en A1 à A6 est repris, au besoin rectifié, jamais refait à zéro. Recommencer coûte le temps de l'arbitrage, et c'est l'arbitrage qui manque.
- **Pas un récit de la démarche.** On n'y raconte ni les réunions, ni les hésitations, ni l'ordre dans lequel le travail s'est fait : on y met ce qui permet à un autre de décider et de spécifier.
- **Pas un cahier des charges technique.** Le dossier en alimente trois composants, il ne les remplace pas : aucun choix de langage, de base de données, d'hébergement ou d'environnement n'y a sa place.
- **Pas une présentation.** Un dossier se lit seul, sans quelqu'un pour le commenter. Ce qui n'existe qu'à l'oral n'est pas dans le dossier ; ce qui est dans le dossier doit tenir sans l'oral.

### 2. Atelier A7 — dossier de processus priorisé et note d'arbitrage *(1 h 25)*

> **Composant du cahier des charges technique (E5) alimenté par cet atelier** : la *recommandation argumentée* — c'est la note d'arbitrage.

**En 1 h 25, produisez, par sous-groupe, le dossier du processus que vous défendez depuis hier : les quatre pièces de la section 1.2, la note d'arbitrage comprise.**

**Livrable attendu** : un dossier unique — fiche AS-IS, grille de priorisation et table de rattachement, TO-BE en BPMN avec sa phrase de seconde lecture, note d'arbitrage.

**Ce qui doit tenir** :

- les quatre pièces **se répondent** : aucune vulnérabilité orpheline, aucune fonctionnalité priorisée sans processus porteur, aucun choix non justifié ;
- un lecteur qui n'a pas suivi la formation peut **refaire le raisonnement** avec le dossier seul ;
- les points restés incertains sont **écrits comme incertains**.

**Ce que cet atelier n'est pas.** Ce n'est pas un atelier d'analyse supplémentaire : rien ne se ré-étudie ici. Les pièces produites en A1 à A6 se reprennent, se vérifient et se rangent ; la note d'arbitrage est ce qui s'écrit maintenant. Ce qui manque et qu'on n'a pas s'écrit comme un point ouvert au lieu d'être comblé. Un dossier qui invente une preuve pour éviter une ligne « incertain » se démonte à la première question.

**Un dossier honnête porte ses trous.** Ce qui n'a pas pu être tranché se nomme : ce qui a été décidé, ce qui reste à décider, et de quoi dépend la suite. C'est ce que regarde le critère de l'arbitrage — une décision assumée, même partielle, se lit et se discute ; une position floue ne se lit pas, et le lecteur la remplace par la sienne.

**La note de ce livrable** est celle du sous-groupe, sans modulation individuelle. La grille de la section 1.5 a été distribuée avec le sujet : elle n'est pas une grille de conformité à un modèle, elle dit ce qui doit tenir.

### 3. Revue croisée *(20 min)*

Chaque sous-groupe lit le dossier d'un autre **avec la grille**, et rend **deux forces et deux points à retravailler**. L'appariement est arrêté en séance selon les sous-groupes présents.

- Une **force** se cite : la pièce, le critère, et ce qui la rend vérifiable — « la preuve est datée », « le rang s'explique par les deux critères annoncés ». « C'est bien », « le diagramme est joli » n'est pas une force : c'est un avis, et il ne se discute pas.
- Un **point à retravailler** se localise : la pièce, l'endroit, et ce qui manque pour que le critère soit tenu. Un point qui ne se localise pas ne peut pas être rectifié.
- La revue ne produit pas de note : elle produit quatre phrases utilisables.

Relire avec une grille, c'est ce qu'on fera toute une carrière : un donneur d'ordre, un architecte, un auditeur lisent un dossier ainsi — en cherchant où la réponse manque, plutôt qu'en disant si le document plaît.

Les désaccords sont le moment utile de la revue, et ils se tranchent en revenant au texte : quand un critère est lu de deux façons, on ne vote pas — on revient à ce que la grille demande et à ce que le dossier montre. Un désaccord qui se règle en montrant une ligne du dossier a fait progresser les deux sous-groupes ; un désaccord qui se règle à l'autorité n'apprend rien à personne.

### 4. Ce que le cours laisse entre les mains *(clôture de la journée — hors des 2 h 05)*

Le cours a travaillé une continuité : un processus qu'on cartographie, qu'on interroge, qu'on ausculte, qu'on priorise, qu'on projette, puis qu'on défend. Le dossier de A7 est le seul livrable qui tienne les six gestes à la fois.

**Défendre, cela s'entend.** Deux questions reviennent toujours, et le dossier y répond déjà : *pourquoi ce processus et pas un autre* (la grille de priorisation), *qu'est-ce que vous avez écarté et qu'est-ce que cela coûte* (la note d'arbitrage). Une soutenance ne se joue pas sur le vocabulaire : elle se joue sur la capacité à montrer la ligne du dossier qui porte la réponse.

Ce que le DP (*Dossier Professionnel*) attend de ces pièces : le **CDCT (cahier des charges technique), composant E5**, pour les trois extraits qu'elles alimentent — rapport d'évaluation des risques, validation des besoins fonctionnels traduits en techniques, recommandation argumentée —, et le composant **E8, schématisation des processus métier**, pour le TO-BE et sa seconde lecture.

Le QCM est remis en séance et se fait à la maison. Ce qu'il interroge a été manipulé : vocabulaire du processus, de la procédure et de l'activité, SIPOC (*fournisseurs, entrées, processus, sorties, clients*), contraintes, existant et vulnérabilités, priorisation et rattachement (MoSCoW, *Must, Should, Could, Won't*), lecture d'un diagramme de restitution.

**Ce que ce cours ne fait pas, et qu'il faut aller chercher ailleurs.** Il ne rédige pas le cahier des charges technique : les choix techniques argumentés, les environnements et les exigences non fonctionnelles détaillées appartiennent au cours de cahier des charges technique. Il n'enseigne pas la notation : la palette minimale suffit à restituer un flux lisible, et les niveaux analytique et exécutable sont nommés puis renvoyés au cours de modélisation des processus métier. Il ne planifie pas : charges, jalons et budget viennent après, quand on sait ce qu'il faut construire.

## Pour aller plus loin

- **MoSCoW — Agile Business Consortium** : la priorisation du dossier — <https://www.agilebusiness.org/dsdm-project-framework/moscow-prioritisation.html>
- **ISO 31000** : qualifier et traiter les risques — <https://www.iso.org/standard/65694.html>
- **CNIL, « RGPD : par où commencer ? »** : les données personnelles dans le dossier — <https://www.cnil.fr/fr/rgpd-par-ou-commencer>
- **BPMN — OMG** : la notation du TO-BE — <https://www.omg.org/bpmn/>


