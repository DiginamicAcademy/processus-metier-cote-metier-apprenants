# A4 — Fiche de l'état actuel (AS-IS) et registre des vulnérabilités

**Cours P1 « Processus métier côté métier » · Jour 1 · Module M03 — AS-IS : contraintes, existant, vulnérabilités**

**Durée : 75 minutes, par sous-groupe.**

Sous-groupe : _______________________________________________

**Processus documenté** : ______________________________________

**Le livrable** : la **fiche AS-IS complète** — contraintes, existant, registre des vulnérabilités — et,
pour chaque vulnérabilité, **la preuve de son existence** et **ce qu'elle devient** pour le projet.

**Ce que cette fiche alimente** : au cahier des charges technique (CDCT), le composant **rapport
d'évaluation des risques**.

**Une fiche, cinq rubriques.** Identité du processus, contraintes, existant, registre des vulnérabilités,
questions ouvertes. La fiche **se produit** : elle ne se lit pas et elle ne s'annote pas.

**D'où vient chaque rubrique.** Les contraintes et l'existant viennent des documents que vous avez en
main ; les ruptures, les contournements et les rattrapages viennent de ce que le référent métier a raconté
en A2. Ce que personne n'a dit ne se comble pas : cela va au § 5.

**Les tableaux se prolongent** d'autant de lignes que nécessaire : leur nombre n'est pas un attendu.

---

## 1. Identité du processus

Les frontières sont **héritées du SIPOC** (fournisseurs, entrées, processus, sorties, clients) établi en
A3 : on ne les rouvre pas ici sans motif écrit.

| Élément | À compléter |
|---|---|
| Processus, désigné comme dans votre cartographie |  |
| Frontière de début — ce qui le déclenche |  |
| Frontière de fin — ce qui est obtenu, et pour qui |  |
| Acteurs qui le traversent — les rôles du dossier |  |
| Renvoi au SIPOC de A3 — date, version |  |

---

## 2. Contraintes

Une contrainte est ce que le processus **ne peut pas ne pas respecter**. Elle vient de l'extérieur de
lui, elle ne se négocie pas dans la salle, et elle se documente **avec sa source**. Quatre familles
suffisent : **réglementaires**, **techniques**, **organisationnelles**, **contractuelles**.

| Famille | Contrainte | Ce qu'elle impose ou interdit | Sur quoi elle porte | Source |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |

Une contrainte écrite sans sa source est une contrainte qu'on redécouvrira en cours de projet, sous
forme de mauvaise surprise.

---

## 3. Existant

L'existant est ce qui est déjà là et qu'on **ne remplace pas d'un revers de main** : l'application en
place, les données accumulées, les habitudes d'écran, les bricolages qui tiennent l'ensemble. Il est
**nommé et décrit** ici ; c'est le registre du § 4 qui l'exploite, avec preuve.

| Élément de l'existant | Nature — application, données, écran, pratique, intégration | Ce que le processus en attend aujourd'hui |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

Un nom de table, d'écran ou d'abréviation dont personne ne se souvient plus se note **tel quel** : lire un
modèle hérité mal nommé fait partie du travail, et le trou ne se comble pas par une supposition.

---

## 4. Registre des vulnérabilités

Une vulnérabilité est un endroit où **le processus ne tient pas** — et elle ne vaut que par sa **preuve** :
un cas daté du dossier, un chiffre du dossier, une phrase du référent métier. Ce n'est pas une opinion sur
la qualité du travail des gens.

**Aucune cotation ici.** Ni gravité, ni criticité, ni note : une vulnérabilité se prouve d'abord ; le
classement vient au module suivant, et seulement pour choisir les processus à modéliser.

| N° | Étape du processus | Famille | Vulnérabilité — ce qui ne tient pas | Preuve | Destination, et le motif s'il y a lieu |
|---|---|---|---|---|---|
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

### 4.1 Les trois destinations possibles — il n'y en a que trois

Une vulnérabilité qui ne devient rien n'a pas été analysée, elle a été décorée. Toute ligne du registre
se termine donc par une destination.

| Destination | Ce que ça veut dire | Où ça atterrit |
|---|---|---|
| **Exigence** | on décide que le système doit empêcher ou détecter la défaillance | le rapport d'évaluation des risques du cahier des charges technique |
| **Risque** | on ne sait pas encore quoi faire, mais on sait ce qu'on perd si ça arrive | la matrice des risques du projet, avec sa source et sa conséquence |
| **Arbitrage assumé** | on a décidé de ne pas traiter, pour un motif qu'on peut énoncer | la note d'arbitrage, avec son motif — « on ne traite pas » est une décision, pas un oubli |

La destination se choisit **avec** le donneur d'ordre, pas à sa place : une vulnérabilité assumée sans que
personne ne l'ait assumée est un risque laissé dans un tiroir.

### 4.2 Les cinq familles, examinées une par une

Cinq familles suffisent à faire le tour d'un processus. **Quand une famille ne donne rien, on l'écrit
aussi** : « examinée, rien trouvé » est un résultat, et une famille non examinée ne se voit pas dans une
fiche — elle se voit quand la question tombe et que personne n'a la réponse.

| Famille | Ce qu'elle produit concrètement | Lignes du registre, ou « examinée, rien trouvé » |
|---|---|---|
| **Chemins d'erreur** | une saisie fautive qui passe sans être vue, et ce qu'elle déclenche en aval |  |
| **Points de contrôle** | un endroit où quelqu'un vérifie — et ce qui se passe quand personne ne vérifie : le contrôle qui n'existe que si la personne est là, celui qu'on fait de tête, celui qu'on saute les jours de pointe |  |
| **Dépendances externes** | ce qui vient d'un tiers et qu'on ne maîtrise pas — et la personne unique qui sait faire, dont l'absence bloque |  |
| **Ruptures de stock** | la matière ou le produit qui manque et qui bloque l'aval |  |
| **Doubles saisies** | la même information entrée deux fois, et le jour où les deux versions divergent |  |

### 4.3 Trois dimensions du processus, pas trois chapitres

Le RGPD (règlement général sur la protection des données), l'accessibilité des personnes en situation de
handicap (PSH) et la sobriété ne forment **pas** une rubrique à part : ce sont des propriétés du
processus, et ce qu'elles produisent s'écrit comme des **lignes du registre**, avec la même preuve et la
même destination que les autres.

---

## 5. Questions ouvertes

Ce que **personne n'a dit** apparaît ici — jamais comme un vide comblé par une supposition plausible.

| Question ouverte | Ce qu'il faudrait pour y répondre | À qui la poser — rôle du dossier |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

---

## 6. Ce qui doit tenir

- chaque vulnérabilité est adossée à **un cas réel du dossier ou à ce que le référent a raconté**, pas à
  un principe général ;
- les **cinq familles ont été examinées**, et celles qui ne donnent rien sont dites absentes ;
- chaque ligne se termine par une **destination** : exigence, risque ou arbitrage assumé ;
- la fiche est **lisible par un développeur qui n'a pas assisté à l'entretien** — c'est le test : il doit
  pouvoir refaire le raisonnement sans vous demander qui est qui.
