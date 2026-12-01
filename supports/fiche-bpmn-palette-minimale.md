# Fiche mémo — Restituer un processus en BPMN : palette minimale

**Cinq éléments et deux flux, rien d'autre.** Cette fiche ne remplace pas le cours de modélisation des
processus qui précède celui-ci : elle en isole la part strictement suffisante pour **restituer** un
processus cible sur une page. Elle se garde sous la main pendant l'atelier de production du TO-BE et pendant
la constitution du dossier.

| Sigle | Développé |
|---|---|
| AS-IS | état actuel d'un processus (*as is*, tel qu'il est) |
| BPMN | *Business Process Model and Notation*, notation de modélisation des processus métier |
| IEC | *International Electrotechnical Commission*, Commission électrotechnique internationale |
| ISO | *International Organization for Standardization*, Organisation internationale de normalisation |
| OMG | *Object Management Group*, consortium qui publie la spécification BPMN |
| PDF | *Portable Document Format*, format de document à mise en page fixe |
| PNG | *Portable Network Graphics*, format d'image |
| SIPOC | *Suppliers, Inputs, Process, Outputs, Customers* — fournisseurs, entrées, processus, sorties, clients |
| TO-BE | état cible d'un processus (*to be*, tel qu'il doit être) |
| XOR | *exclusive or*, ou exclusif : exactement un chemin pris parmi plusieurs |

---

## 1. À quoi sert un diagramme de restitution

Tant que le processus reste dans la salle, la parole suffit. Dès qu'il doit être lu par **quelqu'un qui
n'était pas là** — un développeur, un dirigeant, le cabinet qui maintient l'application, un jury —, il faut
un document dont chaque symbole veut dire la même chose pour tout le monde.

Le BPMN (*Business Process Model and Notation*) est ici une **langue de restitution**, pas un sujet d'étude :
il est choisi parce que le métier et le développeur le lisent pareil. C'est une spécification de l'**OMG**
(*Object Management Group*), devenue norme internationale **ISO/IEC 19510:2013** (*International Organization
for Standardization* / *International Electrotechnical Commission*) — une seule notation, publiée, partagée
par les deux camps.

**Le test tient en une phrase** : un diagramme de restitution se lit **sans légende**, sur **une page**, à
**un seul niveau de détail**. Si votre lecteur demande ce que veut dire un losange, c'est le diagramme qui a
échoué, pas le lecteur.

Un TO-BE (*to be*, état cible) se décrit de la même façon que le processus actuel : mêmes frontières, même
niveau de détail, mêmes acteurs nommés. Ce n'est ni une ambition ni un slogan — c'est un schéma qu'un
développeur doit pouvoir implémenter sans vous rappeler.

## 2. Les cinq éléments

| Élément | Ce que ça dit | Règle d'écriture |
|---|---|---|
| **Piscine** | un participant : une organisation, un département autonome, un système indépendant | chaque piscine porte son propre processus ; un participant dont on ignore le fonctionnement interne reste une **piscine boîte noire** — une barre avec son nom |
| **Couloir** | un rôle à l'intérieur d'une piscine | les flux de séquence traversent les couloirs, jamais les piscines |
| **Événement de début / de fin** | ce qui déclenche le processus, et les issues par lesquelles il se termine | chaque issue a **son** événement de fin, étiqueté : réussite, refus, correction |
| **Activité** | ce qu'on fait | **verbe + complément** : « Enregistrer la commande », jamais « Gestion commande » |
| **Passerelle XOR** (*eXclusive OR*, ou exclusif) | une décision : exactement un chemin pris | chaque branche de sortie est **étiquetée** par sa condition, et le chemin par défaut est marqué |

**Piscine ou couloir ?** La question se tranche sur la nature du participant, pas sur le dessin. Des
participants qui relèvent d'organisations ou de systèmes distincts — un client et l'entreprise, un
fournisseur et son transporteur — demandent des **piscines séparées**. Ceux qui partagent le même processus
et voient le travail les uns des autres — deux services d'une même entreprise — demandent des **couloirs**.

**Nommer les éléments.** Les noms portent la moitié de la lisibilité du diagramme, et ils suivent une forme
simple :

| Élément | Forme du nom | Exemple |
|---|---|---|
| événement de début | le déclencheur, tel qu'il arrive | « Vendredi de relance » |
| activité | verbe + complément | « Relever les impayés de plus de trente jours » |
| passerelle | la question posée | « Réponse du client ? » |
| branche de passerelle | la condition qui la prend | « règlement reçu », « sans réponse » |
| événement de fin | l'issue atteinte | « règlement enregistré », « relance envoyée » |

## 3. Les deux flux, et les deux erreurs

| Flux | Trait | Ce qu'il ordonne |
|---|---|---|
| **Flux de séquence** | plein | l'ordre du travail **à l'intérieur d'une piscine**, d'un couloir à l'autre |
| **Flux de message** | pointillé | un échange **entre deux piscines** : une commande, une confirmation, un accusé |

Les deux erreurs à ne pas commettre dans votre diagramme :

- un **flux de séquence qui franchit la limite d'une piscine** — entre deux participants, c'est un flux de
  message ;
- un **flux de message entre deux éléments de la même piscine** — dans une piscine, le travail s'enchaîne en
  flux de séquence.

## 4. Ce qui est hors périmètre

Nommé une fois, pour que vous sachiez ce que vous ne faites pas : les **niveaux analytique et exécutable**,
les **passerelles parallèle et inclusive**, les **événements intermédiaires et de bordure**. Ils servent à
spécifier finement un processus avant automatisation ; ils sont traités au cours de modélisation des
processus et n'ont pas leur place dans une page de restitution.

Deux bornes, pour ne pas déborder. D'abord, un TO-BE de processus n'est pas une **maquette** : il dit qui
fait quoi, dans quel ordre, avec quelles décisions et quelles issues — pas à quoi ressemble un écran. Ensuite,
il porte sur **le processus que la priorisation a retenu**, pas sur tous ceux que le dossier décrit : un
sous-groupe qui redessine tout ne rend rien de défendable dans le temps d'un atelier, et le dossier attend un
processus, pas un programme de refonte.

## 5. Comment lire un diagramme

On lit un diagramme dans l'ordre où le processus se déroule, en nommant à chaque étape ce qu'on comprend. Ce
que l'auteur voulait dire ne compte pas : seul compte ce qui se lit.

1. **L'événement de début.** Que déclenche le processus, et par quel canal ? Un début non étiqueté laisse le
   lecteur choisir à votre place.
2. **Les activités, dans l'ordre des flux de séquence.** Chacune dit-elle une action et son objet ? Une
   activité sans verbe est un dossier de traitement, pas une action.
3. **Les passerelles.** À chaque losange, deux questions : quelle est la condition de chaque branche ? quel
   chemin prend-on quand aucune condition n'est remplie ? Une branche sans condition est une décision que le
   futur système prendra au hasard.
4. **Les passages de main.** À chaque changement de couloir : qui passe la main à qui, et qu'attend celui qui
   reçoit ? À chaque flux de message : qu'est-ce qui est échangé, dans quel sens ?
5. **Les événements de fin.** Combien d'issues, et lesquelles ? Un processus qui ne se termine que par la
   réussite n'a pas décrit ses échecs.

**Les six signaux d'un diagramme qui ne se lit pas** : un losange sans étiquette ; une activité sans verbe ;
un flux de séquence entre deux piscines ; une issue sans événement de fin ; un chemin par défaut non marqué ;
une légende nécessaire — ou une deuxième page.

## 6. Micro-lecture — les cinq éléments sur un cas minuscule

Le relevé des impayés, tel que le dossier du cas le décrit : les relances se font le vendredi, pour les
impayés de plus de trente jours.

En BPMN : un événement de début « Vendredi de relance » → dans le couloir de l'Administratrice, l'activité
« Relever les impayés de plus de trente jours » → passerelle XOR (*eXclusive OR*) « Réponse du client ? » →
branche *règlement reçu* : activité « Enregistrer le règlement » puis événement de fin « règlement
enregistré » ; branche *sans réponse* : activité « Envoyer la relance » puis événement de fin « relance
envoyée ».

Une piscine, un couloir, trois activités, un losange, deux issues et six flux de séquence : c'est toute la
grammaire de cette fiche, et ça se lit sans légende.

## 7. Ce que la notation porte, et que le texte ne porte pas

Quatre choses disparaissent dès qu'on décrit un processus en paragraphe, et que le schéma rend visibles :

1. **Les passages de main.** Un texte dit « la commande est transmise à l'atelier » ; le diagramme montre
   **qui attend quoi de qui**, et sur quelle limite. C'est là que se logent les files d'attente et les
   dépendances à une seule personne.
2. **Les décisions.** Une décision implicite dans un texte devient un losange étiqueté, avec ses deux
   issues. Une décision non modélisée sera implémentée au hasard.
3. **Les issues autres que le chemin nominal.** Refus, indisponibilité, correction, retour, absence : un
   **chemin d'erreur** non modélisé est un chemin que le futur système n'implémentera pas.
4. **Les points de contrôle.** Trois questions à passer sur votre diagramme, et chaque réponse est un endroit
   où le futur système devra vérifier, notifier, journaliser ou alerter : où le processus **bloque**-t-il —
   file d'attente, validation unique, dépendance à une personne ? où un **acteur externe** peut-il faire
   défaut ? où une **contrainte** s'applique-t-elle — un horaire, un seuil, une donnée à ne pas montrer ?

## 8. Ce que le schéma ne porte pas, et qu'il faut écrire ailleurs

Un diagramme dit **ce qui** se passe, jamais **pourquoi** le contournement existe : que le mot de passe soit
dans le tiroir, que l'opérateur corrige une ligne lui-même parce que le bureau est fermé le vendredi
après-midi. Ces raisons-là ne se dessinent pas — elles vont dans la **ligne de décision** qui accompagne le
diagramme, celle que le dossier attend : par vulnérabilité, la destination retenue — traitée, reportée,
assumée — et ce qui la justifie.

Un schéma muet sur ses raisons se fait relire comme une erreur de conception.

## 9. Mise en page

- **Une seule direction de lecture** : de gauche à droite, ou de haut en bas, mais pas les deux.
- **Le moins de croisements possible** : un flux qui traverse trois fois la page cache un ordre mal posé.
- **Une couleur ne porte jamais une information vitale** : le diagramme doit rester lisible en **noir et
  blanc**, il finira photocopié dans un dossier.
- **Une page, un niveau de détail** : ce qui ne tient pas est un sous-processus replié, pas un schéma plus
  petit.
- Export **PNG** (*Portable Network Graphics*) ou **PDF** (*Portable Document Format*), avec le fichier
  source, pour que le diagramme reste modifiable par celui qui le reprendra.

## Sources

- **OMG**, page officielle BPMN — <https://www.omg.org/bpmn/>
- **ISO/IEC 19510:2013** (BPMN 2.0, norme internationale) — <https://www.iso.org/standard/62652.html>
- **Bruce Silver**, *BPMN Method and Style*, 2ᵉ édition, Cody-Cassidy Press, 2011 — discipline de notation
  (nommage, chemin par défaut, lisibilité en noir et blanc).
- Le dossier du cas : les constats cités dans la micro-lecture en viennent ; il est fictif.

---

## Annexe — notation d'une page

À imprimer seule, à garder à côté du diagramme en cours de production.

| Élément | Forme | Ce qu'il doit porter |
|---|---|---|
| Piscine | cadre large, nom en tête | un participant, et son propre processus |
| Piscine boîte noire | barre nommée | un participant externe dont on ne modélise pas l'intérieur |
| Couloir | bande dans la piscine | un rôle |
| Événement de début | cercle à bordure simple | le déclencheur, étiqueté |
| Événement de fin | cercle à bordure épaisse | l'issue, étiquetée — une par issue |
| Activité | rectangle arrondi | verbe + complément |
| Passerelle XOR | losange | la question posée, une étiquette par branche, le défaut marqué |
| Flux de séquence | trait plein | l'ordre, à l'intérieur d'une piscine |
| Flux de message | trait pointillé | l'échange, entre deux piscines |

**Les dix règles, à passer sur le diagramme avant de le rendre.**

1. Le diagramme se lit **sans légende**.
2. Il tient sur **une page**, à **un seul niveau de détail**.
3. Ses **frontières** sont celles du processus décrit plus tôt — ou l'écart est justifié par écrit.
4. Chaque **activité** est en verbe + complément.
5. Chaque **branche** de passerelle porte sa condition ; le **chemin par défaut** est marqué.
6. Chaque **issue** a son événement de fin, étiqueté.
7. Aucun **flux de séquence** ne franchit une piscine.
8. Aucun **flux de message** ne relie deux éléments d'une même piscine.
9. Les **passages de main** se voient : un changement de couloir ou un flux de message par passage.
10. Chaque **vulnérabilité** non visible sur le schéma a sa **ligne de décision**, avec sa destination et sa
    raison.

