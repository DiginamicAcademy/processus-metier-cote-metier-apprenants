# QCM — Processus métier côté métier (copie apprenante)

> **Consigne de rendu.** Ce QCM est **individuel** et se fait **sur Moodle** (test en ligne : vous répondez
> directement dans le test, sans dépôt de fichier). La **date de rendu est précisée en séance**.

- **Modalité** : remis en séance à la clôture de J2 (fin de M06), **à faire chez soi et à rendre quelques
  jours après le cours** — pas de quiz minuté en séance (durée indicative ~45 min).
- **Poids** : **50 % de la note du cours**, à parts égales avec le dossier de A7 (l'autre moitié).
- **Format** : 20 questions à choix multiple — 4 options, **1 seule bonne réponse** par question, juste ou
  faux.
- **Répartition** :

| Module | Thème du QCM | Questions | Niveaux |
|---|---|---|---|
| **M01** | processus, procédure, activité, tâche, métier et support, chaîne de valeur | Q1–Q3 (3) | ★, ★★, ★★ |
| **M02** | entretien avec le référent, travail prescrit et réel, SIPOC | Q4–Q5 (2) | ★, ★★★ |
| **M03** | contraintes, existant, vulnérabilités et leurs destinations | Q6–Q11 (6) | ★★, ★★, ★★, ★, ★★★, ★★★ |
| **M04** | priorisation et rattachement des fonctionnalités | Q12–Q16 (5) | ★, ★★, ★★, ★★★, ★★ |
| **M05** | palette BPMN minimale et lecture d'un diagramme de restitution | Q17–Q20 (4) | ★, ★★, ★★, ★★★ |

- **Niveaux** : ★ facile (5) · ★★ moyen (10) · ★★★ exigeant (5) — le niveau figure dans le titre de
  chaque question.
- **Règle appliquée** : chaque question porte sur un contenu travaillé en séance (cours, démonstrations,
  ateliers). La provenance (module et section) figure sous chaque titre pour que vous puissiez y revenir.
- **Cas du cours** : DIGICHEESE (fromagerie, dix personnes, un gérant) pour tous les modules ; mêmes noms
  et mêmes faits que dans les modules et dans les pièces du dossier de cas.

---

## Q1 — Quatre mots, quatre niveaux · ★ facile

*Module M01 — § 1*

**Énoncé.** Sur un projet d'application métier, quatre mots sont employés tous les jours pour désigner
presque la même chose. Lequel de ces énoncés sépare correctement le **processus** de la **procédure** ?
*(1 bonne réponse)*

**Options.**
- A. Le processus est la version écrite de la procédure : sans document, il n'existe pas.
- B. Le processus transforme une entrée en un résultat destiné à un client, interne ou externe ; la procédure prescrit qui, quand, avec quel document et dans quel ordre.
- C. La procédure est une étape du processus, repérable par un verbe d'action et un résultat intermédiaire.
- D. Le processus décrit l'organisation par services ; la procédure décrit la suite des opérations dans l'application.

---

## Q2 — « Support » n'est pas « secondaire » · ★★ moyen

*Module M01 — § 2*

**Énoncé.** Un sous-groupe range trois processus du cas en « support » — tenir le stock de la cave,
administrer les comptes, sauvegarder les données — et conclut : « le client ne les paie pas, on les
traitera donc après les processus métier ». Que répond le module ? *(1 bonne réponse)*

**Options.**
- A. Non : ce n'est pas une hiérarchie — une rupture de stock en cave bloque la préparation de la tournée du matin, et une sauvegarde jamais restaurée depuis 2019 a laissé six jours de commandes et de factures à reconstituer.
- B. Oui : le client paie le résultat du processus métier, un processus support peut donc attendre une version ultérieure.
- C. Oui, à condition de l'assumer : un support non traité est un arbitrage, et la note d'arbitrage suffit à le fonder.
- D. Non : la sauvegarde est un processus métier, puisque sans elle l'entreprise ne peut plus facturer.

---

## Q3 — Ce que la chaîne de valeur apprend · ★★ moyen

*Module M01 — § 3 et démonstration (section non numérotée du module)*

**Énoncé.** La démo trace la chaîne de valeur de DIGICHEESE : réception en cave, préparation des colis,
tournée et facturation en activités principales ; sauvegarde, administration des comptes et gestion du
personnel en activités de soutien. Qu'apprend cette page qu'aucun organigramme ne dit ? *(1 bonne
réponse)*

**Options.**
- A. Qui fait quoi, dans quel ordre, et à quel moment de la journée.
- B. Combien de personnes tiennent chaque activité, et sous quelle responsabilité.
- C. Où la valeur se crée et où elle se perd, les dépendances réelles entre activités, et ce qui est mutualisé entre plusieurs activités principales.
- D. Quelles applications soutiennent chaque activité, et ce qu'elles coûtent.

---

## Q4 — Ce que le SIPOC fixe · ★ facile

*Module M02 — § 1.3 et § 1.4*

**Énoncé.** Le SIPOC tient sur une page, en cinq colonnes. Que fait-il exactement ? *(1 bonne réponse)*

**Options.**
- A. Il décrit les cinq colonnes dans l'ordre du flux, avec les couloirs, les passerelles et les événements.
- B. Il porte les exceptions — la fermeture du vendredi après-midi, le colis de 9,5 kg — et la condition de chaque étape.
- C. Il remplace la cartographie d'ensemble : une page par processus suffit à situer l'entreprise.
- D. Il fixe les frontières du processus — où il commence, où il finit — et il cadre sans expliquer.

---

## Q5 — Le contournement qui n'est pas daté · ★★★ exigeant

*Module M02 — § 3.2 et § 3.4*

**Énoncé.** En A2, le référent métier raconte : « Le poids, on le note au stylo sur le bon, et on le
ressaisit après. » Vous voulez en faire un **fait**, pas une impression. Quelle relance obtient ce que le
module demande ? *(1 bonne réponse)*

**Options.**
- A. « En moyenne, combien de fois par semaine ressaisissez-vous le poids ? »
- B. « La dernière fois, c'était quel jour ? À quelle heure avez-vous noté le poids, et à quelle heure la ressaisie a-t-elle eu lieu ? »
- C. « Est-ce que vous utilisez le champ poids de l'application, ou jamais ? »
- D. « Pourquoi ne saisissez-vous pas le poids directement à l'atelier ? »

---

## Q6 — La sauvegarde : trois lectures d'un même objet · ★★ moyen

*Module M03 — § 1 et démonstration du § 7*

**Énoncé.** Le dossier décrit la sauvegarde de DIGICHEESE ainsi : « un disque externe, le vendredi à
17 h 00, une seule copie sur le site ; aucune restauration testée depuis 2019 ». L'incident du
23 décembre 2025 a laissé **six jours** de commandes et de factures à reconstituer à partir des bons
papier. Quel découpage est celui du module ? *(1 bonne réponse)*

**Options.**
- A. La sauvegarde hebdomadaire d'une seule copie est un existant ; l'absence de restauration testée est une vulnérabilité ; les six jours reconstitués sont la conséquence chiffrée.
- B. La sauvegarde hebdomadaire est une contrainte contractuelle ; l'absence de restauration testée est un existant ; les six jours reconstitués sont la vulnérabilité.
- C. La sauvegarde hebdomadaire est une vulnérabilité ; l'absence de restauration testée est un risque ; les six jours reconstitués sont une contrainte.
- D. Les trois éléments sont trois vulnérabilités : chacune se prouve par le même incident.

---

## Q7 — Trois contraintes, trois familles · ★★ moyen

*Module M03 — § 2.2, 2.3 et 2.4*

**Énoncé.** Le module range les contraintes en quatre familles et demande de citer la source de chacune.
Trois contraintes du dossier : (1) « le transporteur frigorifique enlève à 15 h 30 » ; (2) « ADSL à
8 Mbit/s descendant et 0,8 Mbit/s montant, une à trois coupures par mois » ; (3) « le bureau est fermé le
vendredi après-midi, et personne ne reprend la saisie ». Quel classement est juste ? *(1 bonne réponse)*

**Options.**
- A. (1) organisationnelle, (2) technique, (3) contractuelle.
- B. (1) contractuelle, (2) organisationnelle, (3) technique.
- C. (1) technique, (2) contractuelle, (3) organisationnelle.
- D. (1) contractuelle, (2) technique, (3) organisationnelle.

---

## Q8 — Le contrôle qui existe quand la personne est là · ★★ moyen

*Module M03 — § 4*

**Énoncé.** Une ligne du registre de A4 : « Le bon de préparation est contrôlé par l'Opérateur Colis
quand l'Administratrice est encore au bureau ; en pointe de décembre, le contrôle est sauté. Preuve :
trois à six écarts par semaine, dont deux à quatre constatés par le client lui-même. » Quelle **famille**
de vulnérabilité est décrite ? *(1 bonne réponse)*

**Options.**
- A. Chemin d'erreur : une saisie fautive passe sans être vue et déclenche en aval le mauvais objet préparé ou la quantité fausse.
- B. Point de contrôle : un endroit où quelqu'un vérifie — et ce qui se passe quand personne ne vérifie.
- C. Dépendance externe : ce qui vient d'un tiers et qu'on ne maîtrise pas.
- D. Double saisie : la même information entrée deux fois, et le jour où les deux versions divergent.

---

## Q9 — « On ne traite pas » n'est pas un oubli · ★ facile

*Module M03 — § 5*

**Énoncé.** Chaque ligne du registre des vulnérabilités se termine par une **destination**, et il n'y en a
que trois. Que signifie la destination « arbitrage assumé » ? *(1 bonne réponse)*

**Options.**
- A. On n'a pas encore décidé : la ligne attend une réunion ultérieure, sans motif à écrire.
- B. On traite la vulnérabilité plus tard, dans une version suivante, sans condition ni échéance.
- C. On a décidé de ne pas traiter, pour un motif qu'on peut énoncer, et la décision passe dans la note d'arbitrage avec son motif.
- D. On la reporte au cahier des charges technique, où un développeur tranchera.

---

## Q10 — Les familles qui ne donnent rien · ★★★ exigeant

*Module M03 — § 4 et § 8*

**Énoncé.** Un sous-groupe rend son registre : quatre lignes, toutes de la famille « doubles saisies ». En
restitution, il annonce : « les chemins d'erreur, les points de contrôle, les dépendances externes et les
ruptures de stock ne donnent rien chez nous ». D'après le module, qu'est-ce qui manque à ce registre ?
*(1 bonne réponse)*

**Options.**
- A. Rien, à condition que ce soit écrit : une famille examinée qui ne donne rien est un résultat, et la fiche le dit.
- B. Il faut au moins une ligne par famille : une famille vide signale un examen bâclé.
- C. Il faut ajouter une ligne « autre » qui recueille ce qui ne rentre dans aucune des cinq familles.
- D. Il faut fusionner les quatre lignes en une seule vulnérabilité, pour ne pas répéter la même famille.

---

## Q11 — La case « Non prévu » · ★★★ exigeant

*Modules M03 — § 2.3 et M02 — § 3.3*

**Énoncé.** Dans le tableau des droits par rôle, une ligne porte « **Non prévu** » : la fonction existe,
mais personne n'a écrit qui peut l'exercer. Que doit en faire le sous-groupe dans la fiche AS-IS ?
*(1 bonne réponse)*

**Options.**
- A. La corriger : attribuer la fonction au rôle le plus élevé, puisqu'elle est indispensable au travail.
- B. La classer en vulnérabilité de chemin d'erreur : une fonction sans porteur produit forcément une erreur.
- C. La laisser hors de la fiche : une fonction non attribuée n'appartient encore à aucun processus.
- D. La documenter comme contrainte : constater l'écart, et noter quel geste doit rester possible, par qui et avec quelle trace.

---

## Q12 — Deux priorisations, deux objets · ★ facile

*Module M04 — § 1*

**Énoncé.** Le référentiel demande de prioriser **deux fois**, et l'objet change. Quels sont les deux
objets ? *(1 bonne réponse)*

**Options.**
- A. Les fonctionnalités attendues, et les exigences non fonctionnelles.
- B. Les processus à modéliser, et les fonctionnalités à livrer.
- C. Les risques du projet, et les vulnérabilités du processus.
- D. Les acteurs du processus, et les étapes de son SIPOC.

---

## Q13 — Un classement justifié après coup · ★★ moyen

*Module M04 — § 2.2*

**Énoncé.** Une grille rend le classement « 1. Expédition, 2. Prise de commande, 3. Facturation », avec
trois justifications : « expédition : c'est ce qui part » ; « prise de commande : on y passe du temps » ;
« facturation : le comptable s'en plaint ». Quel diagnostic est celui du module ? *(1 bonne réponse)*

**Options.**
- A. Le classement est bon : chaque rang porte une justification, et c'est la règle du module.
- B. Le défaut est l'absence de pondération : il faut noter chaque critère de 1 à 3 pour que la grille tienne.
- C. Les critères n'ont pas été annoncés avant le classement : les rangs voisins sont défendus par des arguments de nature différente.
- D. Le défaut est le critère unique : un seul critère sert à classer les trois processus.

---

## Q14 — La fréquence lue en moyenne · ★★ moyen

*Module M04 — § 2.1*

**Énoncé.** Un sous-groupe classe la prise de commande en tête « parce qu'il y a 45 commandes par jour
ouvré ». Le module donne trois régimes pour la même donnée. Comment la fréquence devient-elle un critère
qui **classe** ? *(1 bonne réponse)*

**Options.**
- A. En la lisant en amplitude : 45 commandes par jour ouvré en moyenne annuelle, 90 du 10 au 24 décembre, 15 en août.
- B. En la prenant en moyenne annuelle : c'est le volume réel à traiter, et c'est lui qui classe.
- C. En la corrigeant par le nombre de clients actifs, pour obtenir un nombre de commandes par client.
- D. En la remplaçant par le nombre de lignes saisies, seule mesure du travail réel.

---

## Q15 — Deux orphelines dans la table · ★★★ exigeant

*Module M04 — § 1, § 4.1 et § 4.2*

**Énoncé.** Une table de rattachement contient une ligne « Notifier le client d'une rupture de stock —
**Must** — processus : *(colonne vide)* ». Dans la même table, **aucune** ligne ne porte le processus
« Préparer la tournée », alors que la grille de priorisation le classe deuxième. D'après le module, quel
diagnostic ? *(1 bonne réponse)*

**Options.**
- A. Les deux cas sont le même défaut : une fonctionnalité sans processus et un processus sans fonctionnalité se corrigent en supprimant la ligne.
- B. La première ligne est acceptable : une fonctionnalité Must se justifie par sa priorité seule.
- C. Le second cas n'est pas un défaut : tous les processus de la grille n'ont pas à produire une fonctionnalité.
- D. La première ligne est une fonctionnalité orpheline ; « Préparer la tournée » est un processus muet — deux trous de périmètre différents.

---

## Q16 — De la vulnérabilité à la fonctionnalité · ★★ moyen

*Module M04 — § 5.2*

**Énoncé.** Quatre lignes du registre de A4, quatre familles différentes. Quel appariement
**famille → type de réponse** est celui du module ? *(1 bonne réponse)*

**Options.**
- A. Rupture de stock → détecter ; double saisie → alerter ; point de contrôle → prévenir.
- B. Rupture de stock → alerter ; point de contrôle → détecter ; double saisie → supprimer.
- C. Chemin d'erreur → se replier ; dépendance externe → prévenir ; rupture de stock → supprimer.
- D. Double saisie → prévenir ; chemin d'erreur → détecter ; dépendance externe → alerter.

---

## Q17 — Cinq éléments, deux flux · ★ facile

*Module M05 — § 4.3*

**Énoncé.** La palette minimale de restitution compte cinq éléments et deux flux. Quelles sont les deux
erreurs que le module interdit explicitement ? *(1 bonne réponse)*

**Options.**
- A. Un couloir qui contient deux activités ; une passerelle XOR qui porte deux branches de sortie.
- B. Une piscine boîte noire sans activité ; un événement de fin sans étiquette.
- C. Un flux de séquence qui franchit la limite d'une piscine ; un flux de message entre deux éléments de la même piscine.
- D. Deux événements de début dans la même piscine ; un flux de message qui relie deux piscines.

---

## Q18 — Le trait plein entre deux couloirs · ★★ moyen

*Module M05 — § 4.3 et § 5*

**Énoncé.** On décrit un diagramme : piscine « DIGICHEESE » avec deux couloirs, « Administratrice » et
« Opérateur Colis » ; piscine « Client », en boîte noire. Un **trait plein** va de l'activité « Imprimer le
bon de préparation » (couloir Administratrice) à l'activité « Préparer le colis » (couloir Opérateur
Colis). Un **trait pointillé** va de « Envoyer la commande » (client) à « Enregistrer la commande »
(DIGICHEESE). Ces deux tracés sont-ils conformes ? *(1 bonne réponse)*

**Options.**
- A. Oui : un flux de séquence traverse les couloirs d'une même piscine, et un flux de message relie deux piscines.
- B. Non : le trait plein devrait être pointillé, puisque deux acteurs différents sont concernés.
- C. Non : le trait pointillé devrait être plein, puisque les deux activités appartiennent au même processus.
- D. Oui, mais à condition de scinder DIGICHEESE en deux piscines, une par acteur.

---

## Q19 — Le client qu'on ne modélise pas · ★★ moyen

*Module M05 — § 4.3 et § 5*

**Énoncé.** Un sous-groupe a dessiné la piscine « Client » avec trois activités internes — « Choisir ses
fromages », « Appeler le bureau », « Vérifier la livraison » — et l'a reliée à la piscine DIGICHEESE par
deux flux de message. D'après le module, que faut-il corriger, et pourquoi ? *(1 bonne réponse)*

**Options.**
- A. Laisser la piscine telle quelle : plus le diagramme est détaillé côté client, plus le processus est compris.
- B. Supprimer la piscine Client : un participant externe n'a pas sa place dans un diagramme de restitution.
- C. Transformer les trois activités en couloirs à l'intérieur de la piscine DIGICHEESE, puisque le client fait partie du processus.
- D. Remplacer la piscine par une piscine boîte noire — une barre avec son nom : on ne modélise pas ce que le client fait chez lui.

---

## Q20 — Ce que le schéma ne porte pas · ★★★ exigeant

*Modules M05 — § 4.4 et M06 — § 1.7*

**Énoncé.** Le diagramme de A6 montre un flux nominal et deux issues, mais rien du fait que l'opérateur
corrige lui-même une ligne parce que le bureau est fermé le vendredi après-midi. Quel traitement le module
demande-t-il ? *(1 bonne réponse)*

**Options.**
- A. Ajouter une activité « Corriger la ligne » au diagramme, avec une note de bas de page qui explique la fermeture du bureau.
- B. Laisser le point de côté : un schéma de restitution ne porte que le chemin nominal.
- C. Écrire la raison dans la ligne de décision qui accompagne le diagramme : un diagramme dit ce qui se passe, jamais pourquoi le contournement existe.
- D. La dire à l'oral pendant la restitution, puisque le motif ne se modélise pas.

---

*Document apprenant — 20 questions, 4 options, une seule bonne réponse par question. Aucune note chiffrée
n'est portée dans ce fichier : la note est calculée par Moodle à partir du test en ligne.*
