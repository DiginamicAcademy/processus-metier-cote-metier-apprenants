# M03 — AS-IS : contraintes, existant, vulnérabilités

Ce module vient après M02 : l'entretien de A2 a livré le processus tel
qu'il se travaille, le SIPOC — fournisseurs, entrées, processus, sorties, clients — produit en A3 en a
fixé les frontières. Il prépare M04, où l'on choisira ce qu'on modélise, et il produit l'une des pièces
du dossier de J2 : la fiche de l'état actuel (AS-IS), contraintes, existant et vulnérabilités.

## Sigles

| Sigle | Développé |
|---|---|
| ADSL | Asymmetric Digital Subscriber Line (ligne téléphonique numérique asymétrique) |
| AMDEC | Analyse des modes de défaillance, de leurs effets et de leur criticité |
| AS-IS | *as is* — état actuel du processus, tel qu'il est aujourd'hui, avant toute transformation |
| BC02 | Bloc de compétences 02 du référentiel RNCP 40573 |
| BC03 | Bloc de compétences 03 du référentiel RNCP 40573 |
| CDCT | Cahier des charges technique |
| CNIL | Commission nationale de l'informatique et des libertés |
| ISO | Organisation internationale de normalisation (International Organization for Standardization) |
| PDF | Portable Document Format (format de document électronique) |
| PFMEA | Process Failure Mode and Effects Analysis (analyse des modes de défaillance d'un processus) |
| PSH | Personne en situation de handicap |
| QCM | Questionnaire à choix multiples |
| RGAA | Référentiel général d'amélioration de l'accessibilité |
| RGESN | Référentiel général d'écoconception de services numériques |
| RGPD | Règlement général sur la protection des données |
| RNCP | Répertoire national des certifications professionnelles |
| SIPOC | Suppliers, Inputs, Process, Outputs, Customers (fournisseurs, entrées, processus, sorties, clients) |
| VBA | Visual Basic for Applications |

## Ancrage RNCP 40573 (répertoire national des certifications professionnelles) — BC03 « Concevoir et développer une application informatique »

> « Schématiser les processus métier en tenant compte des contraintes, des éléments existants, et des
> vulnérabilités, et en les priorisant pour garantir une conception efficace et un développement
> optimal, afin de décrire chaque fonctionnalité attendue. »

Le bloc BC03 est le seul du référentiel qui nomme les **vulnérabilités** : ce module en porte le cœur
littéral. Le référentiel ne nomme aucune notation — il dit « méthode de modélisation des processus
métier ». Ce qu'on évalue ici n'est donc pas un diagramme : c'est la capacité à voir ce qui casse, à
le prouver et à en tirer une fonctionnalité attendue. Le schéma sert la description des
fonctionnalités attendues, pas la gymnastique graphique ; la schématisation elle-même vient en M05.

## Objectifs

À l'issue de ce module, vous savez :

1. **distinguer** une contrainte, un élément de l'existant et une vulnérabilité, dans une fiche unique ;
2. **classer** les contraintes en quatre familles (réglementaires, techniques, organisationnelles,
   contractuelles) et citer la source de chacune ;
3. **reconnaître** les cinq familles de vulnérabilités et dire ce que chacune produit concrètement ;
4. **donner une destination** à chaque vulnérabilité : une exigence, un risque, un arbitrage assumé ;
5. **traiter** le RGPD, l'accessibilité PSH et la sobriété comme des dimensions du processus.

## 1. Trois familles à documenter, une seule fiche

La fiche de l'état actuel répond à trois questions différentes, et les mélanger est l'erreur la plus
coûteuse de l'exercice :

- une **contrainte** est ce que le processus ne peut pas ne pas respecter. Elle vient de l'extérieur
  de lui, elle ne se négocie pas dans la salle, et elle se documente **avec sa source** ;
- l'**existant** est ce qui est déjà là et qu'on ne remplace pas d'un revers de main : l'application
  en place, les données accumulées, les habitudes d'écran, les bricolages qui tiennent l'ensemble ;
- une **vulnérabilité** est un endroit où le processus ne tient pas — et elle ne vaut que par sa
  **preuve** : un cas daté, un chiffre du dossier, une phrase du référent métier.

Un même objet du réel se répartit souvent sur les trois. La sauvegarde de DIGICHEESE en donne
l'exemple : une sauvegarde hebdomadaire sur disque externe, le vendredi à 17h00, une seule copie sur
le site, est un **existant** ; le fait qu'aucune restauration n'ait été testée depuis 2019 est une
**vulnérabilité** ; les six jours de saisie qu'on peut perdre en sont la **conséquence** chiffrée.

La fiche tient en cinq rubriques : **identité du processus** (frontières héritées du SIPOC de A3),
**contraintes**, **existant**, **registre des vulnérabilités**, **questions ouvertes** ; la trame est
un support séparé, qui dit ce qui doit tenir et pas comment le remplir.

## 2. Contraintes

Une contrainte mal documentée devient une mauvaise surprise en conception : on la consigne avec ce
qu'elle interdit ou impose, sur quoi elle porte, et **d'où elle vient**. Quatre familles suffisent.

### 2.1 Contraintes réglementaires

- **Le règlement général sur la protection des données (RGPD)**, dès qu'une donnée personnelle
  circule : contacts clients (nom, fonction, téléphone, courriel), adresse de livraison et nom du
  destinataire sur l'étiquette, coordonnées bancaires, coordonnées des producteurs — qui sont des
  personnes physiques —, historique des commandes par client.
- **Ce que le cas ne collecte pas et qui doit le rester** : aucune donnée de santé, aucun numéro
  d'identification, aucune date de naissance, aucune donnée de paiement par carte — les règlements
  se font par virement, chèque ou espèces au quai.
- **La conservation des pièces comptables** : elles doivent être conservées plusieurs années, mais
  le dossier ne fixe **aucune durée** — elle doit être confirmée auprès du cabinet comptable avant
  d'être écrite dans un cahier des charges. Une durée inventée serait une contrainte fausse.

### 2.2 Contraintes techniques

- **Le réseau** : ligne téléphonique numérique asymétrique (ADSL), 8 Mbit/s descendant et 0,8 Mbit/s
  montant, pas de fibre annoncée avant longtemps, **une à trois coupures par mois**, de dix minutes à
  deux heures.
- **Le parc** : quatre postes fixes dont deux machines de 2016 avec 4 Go ; deux imprimantes, une A4 au
  bureau et une à étiquettes à l'atelier ; un lecteur de codes-barres acheté en 2021, jamais utilisé.
- **L'application en place** : Microsoft Access avec des formulaires en Visual Basic for Applications
  (VBA), mise en service en 2014, **un seul poste la fait tourner**, aucun accès distant.
- **Sa limite de charge** : trois à cinq incidents par mois — plantage à l'impression, verrouillage
  du fichier, lenteur dès qu'une liste dépasse 40 000 lignes.
- **La sauvegarde** : un disque externe, le vendredi à 17h00, une seule copie, sur le site.

### 2.3 Contraintes organisationnelles

- **Qui a le droit de faire quoi** : le tableau des droits par rôle est dans votre dossier. Il porte
  une troisième valeur, entre l'autorisation et l'interdiction : une fonction qui existe, mais dont
  personne n'a écrit qui peut l'exercer. C'est une contrainte à documenter, pas un détail.
- **Les horaires** : chargement de la tournée à 5h30, départ à 6h00, préparation de l'atelier à
  6h30, ouverture de la cave à 7h00, réception des producteurs le mardi et le jeudi de 7h30 à 9h00,
  départ de la seconde tournée à 13h30, fin de l'atelier à 15h00, enlèvement du transporteur à
  15h30, fermeture à 17h00.
- **Les absences** : le bureau est fermé le vendredi après-midi, et personne ne reprend la saisie.
  Une contrainte d'organisation devient une vulnérabilité dès qu'un chemin d'erreur passe par là.
- **La saison** : du 10 au 24 décembre les commandes doublent, en août elles sont divisées par
  trois, l'entreprise ferme trois semaines en août et travaille du mardi au samedi, 250 jours par an.
- **L'effectif** : neuf salariés plus le gérant, pour **trois comptes** prévus dans l'application
  cible — les autres travaillent sur papier.

### 2.4 Contraintes contractuelles

- **Le transporteur frigorifique** enlève à 15h30 : une heure limite dure, qui appartient au contrat.
- **La tournée** part en caisses bois que les clients rendent ; deux départs par jour, trois
  secteurs.
- **Le fournisseur d'emballages** livre une fois par mois : une rupture d'emballage est une rupture
  de colisage en pleine saison.
- **Le cabinet comptable** reçoit un export mensuel des ventes.
- **Parmi les refus du donneur d'ordre, deux ferment le périmètre** : on ne touche ni à ses
  fournisseurs d'emballages, ni à ses tournées. Un refus explicite se documente comme une contrainte
  de périmètre — et il se discute, il ne se prend pas pour une exigence ; sinon il se redécouvre en
  cours de projet sous forme de conflit.

## 3. Existant

L'existant n'est pas un décor. C'est l'ensemble de ce avec quoi la solution devra composer, et une
application de gestion vieille de onze ans en fait partie au même titre que les habitudes qu'elle a
créées.

- **La base existante** : six tables, et c'est tout ce que l'application sait modéliser — `Client`,
  `Objet`, `Entcde`, `Dltcode`, `Conditionnement`, `Rel_cond`. Les noms sont ceux d'Access et
  **personne ne se souvient plus de ce que certaines abréviations voulaient dire** : lire un modèle
  hérité mal nommé fait partie du travail, et la fiche AS-IS le dit tel quel plutôt que de combler
  le trou.
- **Le volume** : onze ans d'historique, environ 123 000 commandes et 680 000 lignes dans 50 à
  60 Mo. C'est ce volume qui rend la reprise de données discutable.
- **Le mono-poste** : un seul poste porte l'application. Tout ce que fait l'atelier entre 6h30 et
  15h00 n'existe informatiquement qu'une fois recopié, souvent le lendemain.
- **Les habitudes d'écran** : les opérateurs connaissent leurs cases par cœur. Le donneur d'ordre
  demande explicitement de retrouver ses écrans, ses mots et ses enchaînements — « mes gars ne sont
  pas informaticiens ».
- **Les intégrations bricolées**, qui sont souvent du papier : bloc de prise de commande, bon de
  préparation imprimé et posé dans la bannette, bordereau manuscrit remis au transporteur, cahier
  de cave, tableau blanc de l'atelier, factures PDF envoyées par messagerie, bons de livraison
  signés qui reviennent et qu'on confronte à la main.

**Bornage de ce module, à retenir tel quel.** Ici, l'existant est **nommé et décrit**, il n'est pas
retourné en contrainte de conception. L'exploitation a eu lieu en A3, dont les étapes du SIPOC sont
celles que l'application rend possibles, et elle a lieu en A4, où la base, ses tables et ses incidents
deviennent des vulnérabilités avec preuve. Ailleurs dans le cours, l'existant reste descriptif.

## 4. Vulnérabilités

C'est l'exigence que le bloc BC03 ajoute au bloc de compétences 02 (BC02). Une vulnérabilité n'est
pas une opinion sur la qualité du travail des gens : c'est un point où le processus produit autre
chose que ce qu'il promet, et qui se démontre. Cinq familles suffisent à faire le tour d'un processus
— et quand une famille ne donne rien, on l'écrit aussi : « examinée, rien trouvé » est un résultat.

| Famille | Ce qu'elle produit concrètement |
|---|---|
| **Chemins d'erreur** | une saisie fautive qui passe sans être vue, et ce qu'elle déclenche en aval : le mauvais objet préparé, la quantité fausse, la facture qui ne correspond pas au bon signé |
| **Points de contrôle** | un endroit où quelqu'un vérifie — et ce qui se passe quand personne ne vérifie : le contrôle qui n'existe que si la personne est là, celui qu'on fait de tête, celui qu'on saute les jours de pointe |
| **Dépendances externes** | ce qui vient d'un tiers et qu'on ne maîtrise pas : transporteur, fournisseur, hébergeur, prestataire — et la personne unique qui sait faire, dont l'absence bloque |
| **Ruptures de stock** | la matière ou le produit qui manque et qui bloque l'aval : la tournée chargée avant que la rupture soit connue, l'alerte qui arrive après la commande |
| **Doubles saisies** | la même information entrée deux fois, et le jour où les deux versions divergent : deux sources de vérité, aucune ne faisant foi |

**Deux repères, pour ne pas improviser.** L'**analyse des modes de défaillance, de leurs effets et de
leur criticité (AMDEC)**, dont la variante anglo-saxonne pour les processus est la **PFMEA** (analyse
des modes de défaillance d'un processus) : pour chaque étape, quel mode de défaillance existe, quel
effet il produit, quelle en est la cause, et comment — ou si — on le détecte. Le dernier point est le
plus utile : une défaillance que personne ne détecte est celle qui coûte. L'**ISO** (Organisation
internationale de normalisation) **31000** apporte le vocabulaire du risque — source, événement,
conséquence —, et sert à écrire la vulnérabilité de façon qu'un tiers puisse la contester.

**Ce que ce module ne fait pas** : il ne cote pas les vulnérabilités. Pas de gravité, pas de
criticité, pas de note. Une vulnérabilité se prouve d'abord ; le classement viendra en M04, et
seulement pour choisir les processus à modéliser.

## 5. Ce que devient une vulnérabilité dans un projet

Une vulnérabilité qui ne devient rien n'a pas été analysée, elle a été décorée. Toute ligne du
registre se termine donc par une **destination**, et il n'y en a que trois :

| Destination | Ce que ça veut dire | Où ça atterrit |
|---|---|---|
| **Exigence** | on décide que le système doit empêcher ou détecter la défaillance | le registre alimente le rapport d'évaluation des risques du cahier des charges technique (CDCT) |
| **Risque** | on ne sait pas encore quoi faire, mais on sait ce qu'on perd si ça arrive | la matrice des risques du projet, avec sa source et sa conséquence |
| **Arbitrage assumé** | on a décidé de ne pas traiter, pour un motif qu'on peut énoncer | la note d'arbitrage de J2, avec le motif — « on ne traite pas » est une décision, pas un oubli |

La destination se choisit avec le donneur d'ordre, pas à sa place : une vulnérabilité assumée sans
que personne ne l'ait assumée est un risque laissé dans un tiroir.

## 6. Trois dimensions du processus, et pas trois chapitres

Le RGPD, l'accessibilité des personnes en situation de handicap (PSH) et la sobriété ne sont pas des
annexes qu'on ajoute à la fin d'un dossier : ce sont des propriétés du processus — traitées ici, et
pas ailleurs dans le cours — et chacune se traite avec le vocabulaire des sections précédentes : elle
produit des vulnérabilités, donc des lignes de fiche.

### 6.1 RGPD : où circule une donnée personnelle

La question n'est pas « sommes-nous conformes ? », elle est **où, qui, combien de temps** : où la
donnée personnelle entre dans le processus, qui y accède à ce moment-là, et combien de temps on la
garde. Dans le cas, elle entre par le téléphone et le bloc de prise de commande, ressort sur le bon
de livraison et l'étiquette, se retrouve dans la facture, les relances et l'export mensuel du cabinet
comptable. La Commission nationale de l'informatique et des libertés (CNIL) donne le registre et les
principes ; le dossier donne les flux.

Une donnée personnelle mal maîtrisée est une **vulnérabilité de processus**, pas un chapitre
juridique : un compte unique pour tout le monde avec le mot de passe noté dans un tiroir ne dit pas
qui a consulté quoi — c'est une vulnérabilité de traçabilité, et elle s'écrit comme telle.

### 6.2 Accessibilité PSH : qui est empêché, et par quoi

Une tâche qui exige de distinguer deux lignes par la couleur, de viser une case à la souris, de lire
un texte fin dans une lumière faible ou de tenir une cadence devient, pour une partie des acteurs,
une **vulnérabilité du processus** — et une **contrainte pour l'écran cible**. Le cas en donne trois
occurrences ordinaires, qui ne sont pas des détails de confort : l'Opérateur Stock — une responsable
de cave aux verres progressifs, dans une cave à l'éclairage faible ; un opérateur debout, ganté, dans
le froid, pour qui remonter saisir une ligne coûte dix minutes ; 45 commandes par jour ouvré, 90 en
pointe, environ 250 lignes saisies. Le référentiel général d'amélioration de l'accessibilité (RGAA)
fournit les critères sur lesquels s'appuyer quand vient le moment de l'écran.

### 6.3 Sobriété : ce que le processus gaspille déjà

La sobriété ne se plaide pas, elle se constate. Une double saisie — le bloc papier puis la ressaisie
—, un bon réimprimé à chaque écart, une facture refaite à la main coûtent des ressources et du temps
avant même d'être un problème d'ergonomie. Le dossier chiffre deux de ces coûts : environ 180 € par
mois de papier et d'impressions, et environ 900 € de chiffre d'affaires non facturé plus deux heures
de saisie de retard pour une journée d'indisponibilité.

Le référentiel général d'écoconception de services numériques (RGESN) ne sert pas à plaquer un
chapitre : il donne le **vocabulaire** pour dire ces constats dans le processus cible — ce qu'on
supprime, ce qu'on cesse d'imprimer. Ce vocabulaire resservira en M05.

**Ces trois dimensions sont évaluées.** Le dossier de J2 compte pour la moitié de la note du cours,
avec le QCM, *questionnaire à choix multiples* ; il est lu sur cinq critères de poids égal — 20 % de
cette moitié chacun. Quatre portent sur une pièce : tenue de la fiche AS-IS avec ses preuves, cohérence
de la priorisation et du rattachement, lisibilité du processus cible, qualité de l'arbitrage. Le
cinquième est **transverse** : il porte sur ces trois dimensions-là — une vulnérabilité nommée, un
acteur empêché, une ressource gaspillée — et se lit dans les quatre pièces, pas dans un chapitre récité.

## 7. 🎬 Démo — d'un incident à trois lignes de fiche

Un extrait du cas est lu à voix haute : **le 23 décembre 2025**, en pleine pointe,
l'application se fige à 9h10. Deux heures d'arrêt. La sauvegarde disponible date du vendredi
précédent : **six jours** de commandes et de factures sont reconstitués à partir des bons papier ;
deux tournées partent sur des listes fausses, un client reçoit 40 tomes au lieu de 4, un autre n'est
jamais livré.

Puis, sur le tableau partagé, la transformation en trois lignes — c'est la méthode qui compte, pas
l'exemple :

1. **Contrainte** — sauvegarde hebdomadaire, disque externe, vendredi 17h00, une seule copie, sur le
   site ; aucun test de restauration depuis 2019.
2. **Vulnérabilité**, famille *points de contrôle* — personne ne vérifie ce que contient la dernière
   copie, et personne ne sait dire quand elle a été faite. **Preuve** : six jours reconstitués à la
   main le 23 décembre 2025, deux tournées parties sur des listes fausses.
3. **Destination** — exigence : une sauvegarde quotidienne, et une restauration réellement testée,
   posée comme critère d'acceptation et pas comme intention.

À chaque ligne, ce qui a été écarté est explicité : la même histoire aurait donné une
vulnérabilité de *chemin d'erreur* (les listes préparées à la main), une *dépendance externe* (le
cabinet informatique, deux personnes) ou une *double saisie* (les bons reconstitués). Le sujet de la
démo est le raisonnement, pas l'incident.

## 8. Atelier A4 — Cartographie des vulnérabilités (1 h 15)

*Ce que vous produisez ici alimente le **rapport d'évaluation des risques** du cahier des charges
technique (CDCT).*

**En 75 minutes, produisez la fiche de l'état actuel du processus que votre sous-groupe a documenté
en A2 et formalisé en A3** : contraintes, existant, registre des vulnérabilités. Pour chaque
vulnérabilité, la preuve de son existence et ce qu'elle devient pour le projet.

**La fiche se produit, elle ne se lit pas.** Les contraintes et l'existant viennent des documents que
vous avez en main ; les ruptures, les contournements et les rattrapages viennent de ce que le
référent métier a raconté en A2. **Ce que personne n'a dit apparaît comme une question ouverte**,
dans la cinquième rubrique de la fiche — jamais comme un vide comblé par une supposition plausible.

**Ici, l'existant est exploité** — avec A3, c'est le seul endroit du cours où cela se produit. La base
Access, ses six tables et ses incidents connus sont traités comme des vulnérabilités de processus,
avec preuve : ce que l'application interdit (un seul poste, aucun accès distant, aucun droit fin), ce
qu'elle perd, ce qu'elle plante, ce qu'elle oblige à ressaisir. L'écran existant de votre dossier est
une pièce à conviction comme une autre.

**Ce qui doit tenir :**

- chaque vulnérabilité est adossée à **un cas réel du dossier ou à ce que le référent a raconté** —
  pas à un principe général ;
- les **cinq familles ont été examinées**, et celles qui ne donnent rien sont dites absentes ;
- chaque ligne se termine par une **destination** : exigence, risque ou arbitrage assumé ;
- la fiche est lisible par **un développeur qui n'a pas assisté à l'entretien** — c'est le test : il
  doit pouvoir refaire le raisonnement sans vous demander qui est qui.

**Livrable** : la fiche AS-IS complète et le registre des vulnérabilités, avec preuves et
destinations.

## 9. Restitution et carnet de bord J1 → J2 (20 min)

Chaque sous-groupe présente sa fiche en deux minutes : le processus, la vulnérabilité la mieux
prouvée, et celle qu'il n'a pas su trancher. Les écarts entre fiches sont commentés, en insistant :
une famille non examinée ne se voit pas dans une fiche — elle se voit quand la question tombe et que
personne n'a la réponse.

Le **carnet de bord J1 → J2** recueille ce qui reste ouvert : questions sans réponse, preuves
manquantes, destinations non arbitrées. Il est rouvert au retour de J2, avant le choix définitif du
processus. C'est lui qui empêche une question ouverte de devenir, en une nuit, une certitude.

## Pour aller plus loin

- **ISO 31000** : méthode d'analyse et de traitement du risque — <https://www.iso.org/standard/65694.html>
- **CNIL, « RGPD : par où commencer ? »** : les obligations sur les données personnelles — <https://www.cnil.fr/fr/rgpd-par-ou-commencer>
- **RGAA** : accessibilité, cadre légal et critères de contrôle — <https://accessibilite.numerique.gouv.fr/>
- **RGESN** : sobriété numérique, critères d'écoconception — <https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/>

