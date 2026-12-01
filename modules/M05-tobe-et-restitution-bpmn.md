# M05 — TO-BE et restitution BPMN

Ce module vient **après** la priorisation (M04, atelier A5) et **avant** l'atelier
intégratif (M06, atelier A7). Il transforme le processus que votre sous-groupe a documenté puis ausculté
en un **processus cible** lisible par un métier comme par un développeur. Il ne vous apprend pas une
notation : il vous apprend à **restituer**.

## Sigles

| Sigle | Développé |
|---|---|
| ADSL | *Asymmetric Digital Subscriber Line* — ligne d'accès numérique asymétrique (réseau du cas) |
| AS-IS | *as is* — le processus tel qu'il est aujourd'hui, documenté en A2 et formalisé en A3 |
| BC | bloc de compétences du référentiel de certification professionnelle |
| BPMN | *Business Process Model and Notation* — notation de modélisation des processus métier |
| IEC | *International Electrotechnical Commission* — Commission électrotechnique internationale |
| ISO | *International Organization for Standardization* — Organisation internationale de normalisation |
| OMG | *Object Management Group* — consortium qui maintient la spécification BPMN |
| PDF | *Portable Document Format* — format de document à mise en page fixe |
| PNG | *Portable Network Graphics* — format d'image |
| RNCP | Répertoire national des certifications professionnelles |
| SIPOC | *Suppliers, Inputs, Process, Outputs, Customers* — fournisseurs, entrées, processus, sorties, clients |
| TO-BE | *to be* — le processus cible, tel qu'on veut qu'il soit |
| XOR | *eXclusive OR* — ou exclusif : exactement un chemin pris parmi plusieurs |

## 1. Ancrage RNCP 40573

**BC03 « Concevoir et développer une application informatique »**

> « Schématiser les processus métier en tenant compte des contraintes, des éléments existants, et des
> vulnérabilités, et en les priorisant pour garantir une conception efficace et un développement
> optimal, afin de décrire chaque fonctionnalité attendue. »

Le bloc dit « schématiser » : c'est le seul endroit du référentiel où la **forme** du livrable est
nommée, et c'est ce que porte ce module. Autrement dit : **le schéma sert la description des
fonctionnalités attendues, pas la gymnastique graphique**.

## 2. Objectifs

À l'issue de ce module, vous savez :

1. **Distinguer** ce qui change de ce qui reste entre l'état documenté et le processus cible, et
   **justifier** chaque conservation.
2. **Restituer** un processus cible en **BPMN** (*Business Process Model and Notation*) avec la palette
   minimale — cinq éléments et deux flux — et sans légende.
3. **Donner une destination** à chaque vulnérabilité de la fiche AS-IS : visible sur le diagramme,
   reportée, ou assumée avec sa raison.
4. **Vérifier** qu'un diagramme se lit, en le faisant lire à voix haute par quelqu'un qui ne l'a pas
   produit.

## 4. Contenu

### 4.1 Du AS-IS au TO-BE : ce qu'on change, ce qu'on garde, ce qu'on assume

Le **TO-BE** (*to be*, l'état cible) est le processus que l'on veut, décrit de la même façon que le
**AS-IS** (*as is*, l'état actuel) : mêmes frontières, même niveau de détail, mêmes acteurs nommés. Ce
n'est ni une ambition ni un slogan — c'est un schéma qu'un développeur doit pouvoir implémenter sans
vous rappeler.

**Deux pièges, symétriques.** Le premier est le TO-BE qui corrige tout : chaque vulnérabilité trouve sa
solution, le diagramme devient un programme de refonte que neuf mois et une enveloppe fixée ne portent
pas. Le second est le TO-BE qui ne change rien : l'état actuel redessiné avec un écran neuf, où les
ruptures du dossier restent exactement là où elles étaient. Le module ne vous demande ni l'un ni l'autre ;
il vous demande de **choisir, et d'écrire pourquoi**.

**Deux colonnes, à tenir en parallèle.** Ce que le processus cible change, et ce qu'il garde. La seconde
colonne est la plus difficile à remplir, et c'est elle qui différencie un TO-BE crédible d'un TO-BE
théorique — un état cible se construit **avec** l'existant, pas contre lui. Trois exemples de ce qui
contraint une cible ici :

- l'application actuelle n'existe que sur **un poste** ; c'est ce mono-poste qui a fait naître le papier,
  et le papier ne disparaît pas d'un revers de main : les bons restent imprimés et conservés pendant la
  vérification ;
- le réseau est une **ADSL** (*Asymmetric Digital Subscriber Line*, ligne d'accès numérique asymétrique)
  à **8 Mbit/s en descendant et 0,8 Mbit/s en montant**, avec **1 à 3 coupures par mois** de dix minutes
  à deux heures : une cible qui suppose une connexion stable échoue au premier incident ;
- l'atelier et la cave travaillent les mains occupées, dans le froid et dans le noir : une cible qui
  ajoute un geste d'écran à chaque ligne n'est pas une amélioration.

**Ce qu'un processus cible doit aux vulnérabilités de A4.** Chacune a une destination, et cette
destination est **tracée**, pas sous-entendue :

| Destination | Ce qu'on en voit dans le dossier |
|---|---|
| **Traitée** | la vulnérabilité devient un élément du diagramme : un contrôle, une passerelle, une issue autre que le happy path |
| **Reportée** | elle reste ouverte, et le report est écrit avec ce qui le justifie (périmètre, calendrier, décision du donneur d'ordre) |
| **Assumée** | on sait qu'elle reste et on l'accepte, avec la raison écrite — un risque nommé n'est pas un oubli |

Une vulnérabilité sans destination n'a pas été traitée : elle a été recopiée. Et lorsqu'un point du
dossier porte **deux constats qui ne s'accordent pas**, le TO-BE dit ce qu'il en fait — il tranche, ou
il écrit noir sur blanc qu'il ne tranche pas encore. Un schéma qui laisse l'écart dans une note de bas de
page n'a rien décidé.

**Deux bornes, pour ne pas déborder.** D'abord, un TO-BE de processus n'est **pas une maquette** : il dit
qui fait quoi, dans quel ordre, avec quelles décisions et quelles issues — pas à quoi ressemble un écran.
Ensuite, il porte sur **le processus que la priorisation a retenu** (A5), pas sur les huit du dossier : un
sous-groupe qui redessine tout ne rend rien de défendable en cinquante minutes, et le dossier de A7 attend
un processus, pas un programme.

### 4.2 Restituer, pas modéliser pour modéliser

Pourquoi une notation, alors qu'une fiche **SIPOC** (*Suppliers, Inputs, Process, Outputs, Customers*)
et une liste de points suffisaient hier ? Parce que le destinataire change. Tant que le processus reste
dans la salle, la parole suffit. Dès qu'il doit être lu **par quelqu'un qui n'était pas là** — un
développeur, un dirigeant, le cabinet qui maintient l'application, le jury — il faut un document dont
chaque symbole veut dire la même chose pour tout le monde.

Le BPMN est ici une **langue de restitution**, pas un sujet d'étude : il est choisi parce que le métier et
le développeur le lisent pareil. C'est une spécification de l'**OMG** (*Object Management Group*),
devenue **norme internationale ISO/IEC 19510:2013** (*International Organization for Standardization* /
*International Electrotechnical Commission*) — une seule notation, publiée, partagée par les deux camps.
La discipline de notation (nommage, chemin par défaut, lisibilité en noir et blanc) est celle que décrit
Bruce Silver dans *BPMN Method and Style* : elle sert exactement notre problème, qui est de se faire
comprendre, pas de modeler pour modeler.

**Le test tient en une phrase** : un diagramme de restitution se lit **sans légende**, sur **une page**, à
**un seul niveau de détail**. Si votre lecteur demande ce que veut dire un losange, c'est le diagramme qui
a échoué, pas le lecteur.

### 4.3 La palette minimale BPMN — un rappel outillé

Le cours de modélisation des processus qui précède celui-ci dans la série a passé quatre heures et demie
sur cette notation : couloirs, régions, fork et join y ont été pratiqués. Ce qui suit est donc un **rappel
outillé**, pas un apprentissage. Cinq éléments et deux flux, et rien d'autre n'est exigé.

| Élément | Ce que ça dit | Règle d'écriture |
|---|---|---|
| **Piscine** | un participant : une organisation, un département autonome, un système indépendant | chaque piscine porte son propre processus ; un participant dont on ignore le fonctionnement interne reste une **piscine boîte noire** (une barre avec son nom) |
| **Couloir** | un rôle à l'intérieur d'une piscine | les flux de séquence traversent les couloirs, jamais les piscines |
| **Événement de début / de fin** | ce qui déclenche le processus, et les issues par lesquelles il se termine | chaque issue a **son** événement de fin, étiqueté : réussite, refus, correction |
| **Activité** | ce qu'on fait | **verbe + complément** : « Enregistrer la commande », jamais « Gestion commande » |
| **Passerelle XOR** (*eXclusive OR*, ou exclusif) | une décision : exactement un chemin pris | chaque branche de sortie est **étiquetée** par sa condition, et le chemin par défaut est marqué |

Et deux flux, qui ne se confondent jamais : le **flux de séquence** (trait plein) ordonne le travail
**à l'intérieur d'une piscine** ; le **flux de message** (trait pointillé) relie **deux piscines**. Les
deux erreurs à ne pas commettre dans votre diagramme : un flux de séquence qui franchit la limite d'une
piscine, et un flux de message entre deux éléments de la même piscine.

**Ce qui reste hors périmètre, nommé une fois pour que vous sachiez ce que vous ne faites pas** : les
niveaux analytique et exécutable, les passerelles parallèle et inclusive, les événements intermédiaires et
de bordure. Ils servent à spécifier finement un processus avant automatisation ; ils sont traités au cours
de modélisation des processus et n'ont pas leur place dans une page de restitution. Les cinq éléments
et les deux flux ci-dessus suffisent : gardez ce tableau sous la main pendant A6. La fiche mémo
*Restituer un processus en BPMN — palette minimale*, dans `supports/`, reprend ces éléments et les deux
flux.

**Micro-lecture — les cinq éléments sur un cas minuscule.** Le relevé des impayés, tel que le dossier le
décrit : les relances se font le vendredi, pour les impayés de plus de trente jours. En BPMN : un événement
de début « Vendredi de relance » → dans le couloir de l'Administratrice, l'activité « Relever les impayés de
plus de trente jours » → passerelle XOR « Réponse du client ? » → branche *règlement reçu* : activité
« Enregistrer le règlement » puis événement de fin « règlement enregistré » ; branche *sans réponse* :
activité « Envoyer la relance » puis événement de fin « relance envoyée ». Une piscine, un couloir,
trois activités, un losange, deux issues et six flux de séquence : c'est toute la grammaire du module, et
ça se lit sans légende.

### 4.4 Ce que la notation porte, et que le texte ne porte pas

Quatre choses disparaissent dès qu'on décrit un processus en paragraphe, et que le schéma rend visibles :

1. **Les passages de main.** Un texte dit « la commande est transmise à l'atelier » ; le diagramme montre
   **qui attend quoi de qui**, et sur quelle limite. C'est là que se logent les files d'attente et les
   dépendances à une seule personne.
2. **Les décisions.** Une décision implicite dans un texte devient un losange étiqueté, avec ses deux
   issues. Une décision non modélisée sera implémentée au hasard.
3. **Les issues autres que le happy path.** Refus, indisponibilité, correction, retour, absence : un
   **chemin d'erreur** non modélisé est un chemin que le futur système n'implémentera pas. C'est
   exactement la matière que A4 a produite — elle doit se retrouver sur la page.
4. **Les points de contrôle.** Trois questions à passer sur votre diagramme, et chaque réponse est un
   endroit où le futur système devra vérifier, notifier, journaliser ou alerter : où le processus
   **bloque**-t-il (file d'attente, validation unique, dépendance à une personne) ? où un **acteur
   externe** peut-il faire défaut (un livreur, un producteur, un transporteur) ? où une **contrainte**
   s'applique-t-elle (un horaire, un seuil de poids, une donnée à ne pas montrer) ?

Enfin la **mise en page** : une seule direction de lecture, le moins de croisements possible, une couleur
qui ne porte pas d'information vitale. Le diagramme doit rester lisible en noir et blanc — il finira
photocopié dans un dossier.

**Ce que le schéma ne porte pas, et qu'il faut donc écrire ailleurs.** Un diagramme dit *ce qui* se passe,
jamais *pourquoi* le contournement existe : que le mot de passe soit dans le tiroir, que l'opérateur
corrige une ligne lui-même parce que le bureau est fermé le vendredi après-midi. Ces raisons-là ne se
dessinent pas — elles vont dans la **ligne de décision** qui accompagne le diagramme, celle que le dossier
de A7 attend. Un schéma muet sur ses raisons se fait relire comme une erreur de conception.

## 5. Démo 🎬 — le TO-BE de la prise de commande, construit pas à pas

**Artefact produit : un seul diagramme, une page**, sous `draw.io` / `diagrams.net`
(bibliothèque BPMN native, même outil que le cours de modélisation). Le processus cible de la **prise
de commande** de DIGICHEESE est construit pas à pas, à partir de ce que le dossier dit d'elle : commandes
reçues au téléphone, ressaisies **deux à quatre heures plus tard**, bon papier imprimé pour l'atelier,
**trois à six écarts par semaine** dont deux à quatre constatés par le client lui-même. La volumétrie est
celle du dossier : **45 commandes par jour ouvré**, **5,5 lignes par commande**.

Les six étapes de la construction, dans cet ordre — c'est l'ordre qui compte, pas le résultat :

1. **Les frontières d'abord.** Où le processus commence (un client au téléphone), où il finit (le bon de
   préparation disponible pour l'atelier). Les mêmes frontières que celles du SIPOC produit en A3 : on ne
   redessine pas le périmètre en changeant d'outil.
2. **Les piscines ensuite.** Le client est un participant externe : une **piscine boîte noire**, on ne
   modélise pas ce qu'il fait chez lui. DIGICHEESE est une piscine unique, découpée en **couloirs** —
   l'Administratrice d'un côté, l'Opérateur Colis de l'autre — parce que c'est le même processus partagé,
   pas deux organisations distinctes.
3. **L'événement de début**, étiqueté : la commande reçue, avec son canal — téléphone, courriel, message
   de la veille, de vive voix au quai. Puis les **activités en verbe + complément** : prendre la commande,
   l'enregistrer, l'imprimer, la préparer.
4. **Les décisions et leurs issues.** Une passerelle sur la conformité de la commande — le bon et le colis
   qui ne collent pas, dont le dossier donne la fréquence — avec deux branches étiquetées : conforme → le
   bon part à l'atelier ; non conforme → correction, puis retour à l'impression. Chacune de ces branches
   porte son propre événement de fin, et le chemin par défaut est marqué : c'est ce que le TO-BE doit
   porter. Les points que la démo laisse ouverts, c'est votre sous-groupe qui les tranche en A6, dans le
   diagramme ou dans une ligne de décision.
5. **Les flux.** Flux de séquence à l'intérieur de la piscine DIGICHEESE, y compris pour passer d'un
   couloir à l'autre ; flux de message entre le client et DIGICHEESE : la commande dans un sens, la
   confirmation dans l'autre — cette confirmation est une décision de conception de la démo, pas une
   pratique que le dossier décrirait.
6. **La lecture à voix haute.** Un participant lit le diagramme comme il le découvrirait : il nomme le
   point de départ, suit les flux, bute sur ce qui n'est pas étiqueté. Ce qui se corrige à ce
   moment-là n'est pas le dessin, c'est **ce qui ne se lit pas** — une branche sans condition, une
   activité sans verbe, une issue sans fin.

**Si la prise de commande est le processus que votre sous-groupe a retenu**, votre diagramme de A6 ne peut
pas être la copie de celui-ci : il doit porter **vos** décisions sur les points que la démo a laissés
ouverts.

## 6. Ateliers

### A6 — TO-BE en BPMN (50 min)

**En 50 minutes, produisez le diagramme du processus cible de votre sous-groupe**, palette minimale, au
niveau descriptif, **une page**. Livrable : le diagramme exporté (**PNG**, *Portable Network Graphics*,
ou **PDF**, *Portable Document Format*) déposé au tableau partagé, accompagné d'une **ligne de décision**
par vulnérabilité de votre fiche AS-IS qui n'apparaît pas directement sur le schéma.

**Ce qui doit tenir :**

- le diagramme **se lit sans légende** par un lecteur du cours — cinq éléments et deux flux, pas trente ;
- **chaque vulnérabilité de A4** est soit visible sur le diagramme, soit tracée dans une ligne de décision
  (traitée, reportée, assumée) ;
- les **frontières du processus** sont les mêmes qu'en A3 — ou l'écart est justifié par écrit ;
- **une page, un niveau de détail** : ce qui ne tient pas est un sous-processus replié, pas un schéma plus
  petit ;
- les décisions du sous-groupe sont **dans le diagramme ou dans les lignes de décision**, jamais dans un
  commentaire oral que personne ne retrouvera.

**Ce qui n'est pas évalué** : la qualité graphique, le respect d'une charte, le nombre de formes. On évalue
ce que le document permet de décider — c'est la même règle qui s'appliquera au dossier de A7.

### Restitution croisée (10 min)

Chaque sous-groupe fait **lire son diagramme par un autre** ; l'appariement est arrêté en séance selon les
sous-groupes présents. Celui qui lit dit à voix haute ce qu'il comprend, dans l'ordre où il le comprend ;
celui qui a produit se tait et note les écarts entre ce qu'il a voulu dire et ce qui a été lu. On ne
commente pas le dessin : on relève ce qui n'a pas passé. Les relèves sont ensuite reprises à voix
haute et, sur un point, le diagramme produit est comparé à celui de la démo.
Le diagramme ainsi relu est celui qui part dans le dossier de A7.

## Pour aller plus loin

- **BPMN — OMG** : la spécification officielle de la notation — <https://www.omg.org/bpmn/>
- **ISO/IEC 19510:2013** : la norme qui fixe BPMN 2.0 — <https://www.iso.org/standard/62652.html>

